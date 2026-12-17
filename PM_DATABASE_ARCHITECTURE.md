# Project Management Module — Database Architecture

| | |
|---|---|
| **Module** | Project Management |
| **ORM** | Sequelize v6 |
| **Database** | MySQL 8 / PostgreSQL 14+ (dialect-agnostic design) |
| **Table prefix** | `pm_` |
| **Version** | 1.0 — 16 December 2026 |

---

## 1. Design Principles

1. **Master-driven:** statuses, priorities, types, roles and categories live in master tables. Code looks them up by `code`, never by name or hard-coded ID.
2. **Normalized (3NF)** for transactional data; deliberate denormalization only for rollups (`progress_percent`, `actual_hours`, `total_hours`) and report snapshots.
3. **Tenant scoped:** every table carries `company_id` (remove for single-tenant).
4. **Audit-ready:** all tables have `created_at`, `updated_at`, `created_by`, `updated_by`; soft delete via `deleted_at`.
5. **Append-only logs:** activity, schedule runs, automation logs are never updated.
6. **UTC everywhere:** DATETIME/TIMESTAMP in UTC; DATE columns are business dates in company timezone.
7. **Idempotency by constraint:** uniqueness enforced in the database (e.g. one run per schedule occurrence).

## 2. Naming and Type Conventions

| Item | Convention |
|---|---|
| Table | `pm_` + plural snake_case (`pm_tasks`) |
| Column | snake_case |
| Primary key | `id BIGINT UNSIGNED AUTO_INCREMENT` (PostgreSQL: `BIGSERIAL`) |
| Foreign key | `<entity>_id`, index created on every FK |
| Booleans | `is_` / `has_` prefix, default explicit |
| Money | `DECIMAL(15,2)`; hours `DECIMAL(8,2)`; percent `DECIMAL(5,2)` |
| Enums | Prefer master tables; use `ENUM`/`STRING + CHECK` only for fixed system states (timesheet status, health) |
| JSON | `JSON` (MySQL) / `JSONB` (PostgreSQL) for flexible payloads only |
| Soft delete | `deleted_at DATETIME NULL` (Sequelize `paranoid: true`) |

### Common audit columns (on every table, not repeated below)
| Column | Type | Notes |
|---|---|---|
| `company_id` | BIGINT, NOT NULL, idx | tenant |
| `created_at` / `updated_at` | DATETIME | UTC |
| `deleted_at` | DATETIME NULL | soft delete |
| `created_by` / `updated_by` | BIGINT NULL | FK `users.id` |

---

## 3. Entity Relationship Diagram

### 3.1 Core (Project → Task → Assignee)

```mermaid
erDiagram
    USERS ||--o{ PM_PROJECTS : owns
    PM_PROJECTS ||--o{ PM_PROJECT_MEMBERS : has
    USERS ||--o{ PM_PROJECT_MEMBERS : joins
    PM_PROJECTS ||--o{ PM_MILESTONES : has
    PM_PROJECTS ||--o{ PM_TASKS : contains
    PM_MILESTONES ||--o{ PM_TASKS : groups
    PM_TASKS ||--o{ PM_TASKS : "parent of"
    PM_TASKS ||--o{ PM_TASK_ASSIGNEES : assigned
    USERS ||--o{ PM_TASK_ASSIGNEES : works
    PM_TASKS ||--o{ PM_TASK_DEPENDENCIES : "depends"
    PM_TASKS ||--o{ PM_TASK_COMMENTS : has
    PM_TASKS ||--o{ PM_TASK_ATTACHMENTS : has
    PM_TASKS ||--o{ PM_TASK_ACTIVITY_LOGS : logs
    PM_PROJECT_STATUSES ||--o{ PM_PROJECTS : status
    PM_TASK_STATUSES ||--o{ PM_TASKS : status
    PM_PRIORITIES ||--o{ PM_TASKS : priority
    PM_TASK_TYPES ||--o{ PM_TASKS : type
```

### 3.2 Scheduler, Time, Reports

```mermaid
erDiagram
    PM_PROJECTS ||--o{ PM_TASK_SCHEDULES : defines
    PM_TASK_SCHEDULES ||--o{ PM_TASK_SCHEDULE_RUNS : executes
    PM_TASK_SCHEDULE_RUNS }o--|| PM_TASKS : creates
    USERS ||--o{ PM_TIMESHEETS : submits
    PM_TIMESHEETS ||--o{ PM_TIMESHEET_ENTRIES : contains
    PM_TIMESHEET_ENTRIES }o--|| PM_PROJECTS : "booked to"
    PM_TIMESHEET_ENTRIES }o--o| PM_TASKS : "booked to"
    PM_WORK_CATEGORIES ||--o{ PM_TIMESHEET_ENTRIES : category
    USERS ||--o{ PM_WORK_REPORTS : writes
    PM_WORK_REPORTS ||--o{ PM_WORK_REPORT_ITEMS : contains
    PM_PROJECTS ||--o{ PM_PROJECT_REPORT_SNAPSHOTS : snapshots
    USERS ||--o{ PM_NOTIFICATIONS : receives
    PM_AUTOMATION_RULES ||--o{ PM_AUTOMATION_LOGS : logs
```

### 3.3 Table Groups

| Group | Tables |
|---|---|
| Masters | `pm_project_statuses`, `pm_task_statuses`, `pm_task_status_transitions`, `pm_priorities`, `pm_task_types`, `pm_project_types`, `pm_project_roles`, `pm_assignee_roles`, `pm_work_categories`, `pm_recurrence_types`, `pm_report_types`, `pm_holiday_calendars`, `pm_holidays`, `pm_working_hours`, `pm_notification_templates` |
| Project | `pm_projects`, `pm_project_members`, `pm_milestones` |
| Task | `pm_tasks`, `pm_task_assignees`, `pm_task_dependencies`, `pm_task_comments`, `pm_task_attachments`, `pm_task_activity_logs` |
| Scheduler | `pm_task_schedules`, `pm_task_schedule_runs` |
| Time | `pm_timesheets`, `pm_timesheet_entries` |
| Reporting | `pm_work_reports`, `pm_work_report_items`, `pm_project_report_snapshots` |
| Platform | `pm_notifications`, `pm_notification_preferences`, `pm_automation_rules`, `pm_automation_logs`, `pm_sequences` |

Total: **36 tables**.

---

## 4. Master Tables

### 4.1 Generic master structure
Applies to: `pm_project_statuses`, `pm_task_statuses`, `pm_priorities`, `pm_task_types`, `pm_project_types`, `pm_project_roles`, `pm_assignee_roles`, `pm_work_categories`, `pm_recurrence_types`, `pm_report_types`.

| Column | Type | Constraint | Notes |
|---|---|---|---|
| id | BIGINT | PK | |
| code | VARCHAR(40) | NOT NULL | stable key used in code, e.g. `IN_PROGRESS` |
| name | VARCHAR(100) | NOT NULL | display |
| description | VARCHAR(255) | NULL | |
| color | VARCHAR(10) | NULL | UI badge |
| sort_order | INT | DEFAULT 0 | |
| is_active | BOOLEAN | DEFAULT true | |
| is_system | BOOLEAN | DEFAULT false | cannot delete/rename code |

**Unique:** `(company_id, code)` · **Index:** `(company_id, is_active, sort_order)`

### 4.2 Master-specific extra columns

| Table | Extra columns |
|---|---|
| `pm_task_statuses` | `category` ENUM('todo','in_progress','review','blocked','done','cancelled') — drives progress, health, "open/closed" logic; `is_default` BOOLEAN; `is_final` BOOLEAN |
| `pm_project_statuses` | `category` ENUM('planning','active','on_hold','completed','cancelled'); `is_default` |
| `pm_priorities` | `level` INT (1 = lowest … 4 = critical); `sla_hours` INT NULL |
| `pm_task_types` | `icon` VARCHAR(40) |
| `pm_project_roles` | `can_manage_project`, `can_manage_tasks`, `can_approve_time` BOOLEAN |
| `pm_assignee_roles` | `is_primary` BOOLEAN; `receives_notifications` BOOLEAN |
| `pm_work_categories` | `is_billable_default` BOOLEAN |
| `pm_recurrence_types` | `frequency` ENUM('daily','weekly','monthly','yearly','custom','cron') |

### 4.3 `pm_task_status_transitions`
| Column | Type | Notes |
|---|---|---|
| id | BIGINT PK | |
| from_status_id | BIGINT FK → pm_task_statuses | |
| to_status_id | BIGINT FK → pm_task_statuses | |
| required_project_role_id | BIGINT NULL FK | NULL = any member |
| requires_comment | BOOLEAN | e.g. reopen needs reason |
| is_active | BOOLEAN | |

**Unique:** `(company_id, from_status_id, to_status_id)`

### 4.4 `pm_holiday_calendars` / `pm_holidays`
- `pm_holiday_calendars`: `id`, `name`, `is_default`, `timezone`.
- `pm_holidays`: `id`, `calendar_id` FK, `holiday_date` DATE, `name`, `is_optional`. **Unique** `(calendar_id, holiday_date)`.

### 4.5 `pm_working_hours`
`id`, `calendar_id` FK (or company default), `day_of_week` TINYINT (0–6), `is_working_day` BOOLEAN, `start_time` TIME, `end_time` TIME, `hours_per_day` DECIMAL(4,2). **Unique** `(calendar_id, day_of_week)`.

### 4.6 `pm_notification_templates`
`id`, `event_code` VARCHAR(60), `channel` ENUM('in_app','email','push'), `subject` VARCHAR(200), `body` TEXT (placeholders like `{{task.title}}`), `is_active`. **Unique** `(company_id, event_code, channel)`.

### 4.7 Seed Data (default masters)

| Master | Values (code) |
|---|---|
| Project status | DRAFT, PLANNED, ACTIVE, ON_HOLD, COMPLETED, CANCELLED |
| Task status | BACKLOG, TODO, IN_PROGRESS, IN_REVIEW, BLOCKED, DONE, CANCELLED |
| Priority | LOW(1), MEDIUM(2), HIGH(3), CRITICAL(4) |
| Task type | TASK, BUG, FEATURE, IMPROVEMENT, SUPPORT, MEETING |
| Project type | INTERNAL, CLIENT, MAINTENANCE, RND |
| Project role | OWNER, MANAGER, LEAD, MEMBER, REVIEWER, VIEWER |
| Assignee role | ASSIGNEE, REVIEWER, WATCHER |
| Work category | DEVELOPMENT, TESTING, DESIGN, MEETING, SUPPORT, DOCUMENTATION, OTHER |
| Recurrence | DAILY, WEEKLY, MONTHLY, YEARLY, CUSTOM, CRON |
| Report type | PROGRESS, EFFORT, DELAY, UTILIZATION, BUDGET, TIMESHEET_SUMMARY, WORKREPORT_SUMMARY |

---

## 5. Transactional Tables (Data Dictionary)

Legend: **PK** primary key · **FK** foreign key · **UQ** unique · **NN** not null

### 5.1 `pm_projects`
| Column | Type | Constraints / Notes |
|---|---|---|
| id | BIGINT | PK |
| code | VARCHAR(30) | NN, UQ(company_id, code) — `PRJ-0001` |
| name | VARCHAR(200) | NN |
| description | TEXT | |
| project_type_id | BIGINT | FK pm_project_types |
| status_id | BIGINT | NN, FK pm_project_statuses |
| priority_id | BIGINT | FK pm_priorities |
| owner_id | BIGINT | NN, FK users |
| client_id | BIGINT | NULL, FK clients (if exists) |
| start_date / end_date | DATE | planned; CHECK end ≥ start |
| actual_start_date / actual_end_date | DATE | NULL |
| budget_amount | DECIMAL(15,2) | DEFAULT 0 |
| budget_hours | DECIMAL(10,2) | DEFAULT 0 |
| actual_hours | DECIMAL(10,2) | rollup from approved timesheets |
| progress_percent | DECIMAL(5,2) | rollup, 0–100 |
| health | ENUM('green','amber','red') | rollup, DEFAULT 'green' |
| is_billable | BOOLEAN | |
| is_archived | BOOLEAN | DEFAULT false |

**Indexes:** `(company_id, status_id)`, `(owner_id)`, `(client_id)`, `(company_id, end_date)`

### 5.2 `pm_project_members`
| Column | Type | Notes |
|---|---|---|
| project_id | BIGINT | NN, FK |
| user_id | BIGINT | NN, FK users |
| project_role_id | BIGINT | NN, FK |
| allocation_percent | DECIMAL(5,2) | DEFAULT 100 |
| hourly_rate | DECIMAL(10,2) | NULL |
| joined_on / left_on | DATE | left_on NULL while active |
| is_active | BOOLEAN | |

**UQ** `(project_id, user_id)` · **Idx** `(user_id, is_active)`

### 5.3 `pm_milestones`
`project_id` FK, `name`, `description`, `due_date` DATE, `status` ENUM('pending','achieved','missed'), `achieved_on` DATE NULL, `sort_order`.
**Idx** `(project_id, due_date)`, `(status, due_date)`

### 5.4 `pm_tasks`
| Column | Type | Constraints / Notes |
|---|---|---|
| id | BIGINT | PK |
| project_id | BIGINT | NN, FK pm_projects |
| milestone_id | BIGINT | NULL, FK |
| parent_task_id | BIGINT | NULL, FK pm_tasks (self) |
| depth | TINYINT | DEFAULT 0 — enforce max depth |
| task_no | VARCHAR(40) | NN, UQ(company_id, task_no) |
| title | VARCHAR(250) | NN |
| description | TEXT | |
| task_type_id | BIGINT | NN, FK |
| status_id | BIGINT | NN, FK |
| priority_id | BIGINT | NN, FK |
| reporter_id | BIGINT | NN, FK users |
| start_date / due_date | DATE | CHECK due ≥ start |
| completed_at | DATETIME | NULL |
| estimated_hours | DECIMAL(8,2) | DEFAULT 0 |
| actual_hours | DECIMAL(8,2) | rollup |
| progress_percent | DECIMAL(5,2) | |
| is_overdue | BOOLEAN | maintained by overdue job (query speed) |
| is_recurring_instance | BOOLEAN | |
| schedule_id | BIGINT | NULL, FK pm_task_schedules |
| schedule_run_id | BIGINT | NULL |
| sort_order | INT | Kanban position |
| tags | JSON | |
| last_activity_at | DATETIME | stale-task detection |

**Indexes:** `(project_id, status_id)`, `(project_id, milestone_id)`, `(parent_task_id)`, `(due_date, status_id)`, `(is_overdue)`, `(schedule_id)`, `(reporter_id)`, FULLTEXT/GIN on `title` (optional)

### 5.5 `pm_task_assignees`
| Column | Type | Notes |
|---|---|---|
| task_id | BIGINT | NN, FK |
| user_id | BIGINT | NN, FK users |
| assignee_role_id | BIGINT | NN, FK |
| allocated_hours | DECIMAL(8,2) | NULL |
| assigned_by | BIGINT | FK users |
| assigned_at | DATETIME | |
| unassigned_at | DATETIME | NULL |
| is_active | BOOLEAN | |

**UQ** `(task_id, user_id, assignee_role_id, is_active)` · **Idx** `(user_id, is_active)`, `(task_id, is_active)`

### 5.6 `pm_task_dependencies`
`task_id`, `depends_on_task_id` (both FK pm_tasks), `dependency_type` ENUM('FS','SS','FF','SF') DEFAULT 'FS', `lag_days` INT DEFAULT 0.
**UQ** `(task_id, depends_on_task_id)` · **CHECK** `task_id <> depends_on_task_id` · cycle check in service layer.

### 5.7 `pm_task_comments`
`task_id` FK, `user_id` FK, `parent_comment_id` NULL, `comment` TEXT, `mentions` JSON. **Idx** `(task_id, created_at)`

### 5.8 `pm_task_attachments`
`task_id` FK, `file_name`, `file_path`, `file_size` BIGINT, `mime_type`, `uploaded_by` FK. **Idx** `(task_id)`

### 5.9 `pm_task_activity_logs` (append-only)
| Column | Type | Notes |
|---|---|---|
| id | BIGINT | PK |
| task_id | BIGINT | FK |
| project_id | BIGINT | FK (denormalized for project feed) |
| user_id | BIGINT | NULL = system |
| action | VARCHAR(40) | created, updated, status_changed, assigned, unassigned, commented, time_logged, due_date_changed… |
| field_name | VARCHAR(60) | |
| old_value / new_value | TEXT | |
| meta | JSON | |
| created_at | DATETIME | no updated_at/deleted_at |

**Idx** `(task_id, created_at)`, `(project_id, created_at)`, `(user_id, created_at)`. Consider partitioning by month when > 10M rows.

### 5.10 `pm_task_schedules`
| Column | Type | Notes |
|---|---|---|
| id | BIGINT | PK |
| project_id | BIGINT | NN, FK |
| name | VARCHAR(200) | NN |
| template | JSON | title, description, type_id, priority_id, estimated_hours, checklist |
| default_assignee_ids | JSON | array of user ids |
| assignment_mode | ENUM('fixed','round_robin') | |
| recurrence_type_id | BIGINT | NN, FK |
| interval_value | INT | DEFAULT 1 |
| days_of_week | JSON | e.g. [1,3,5] |
| day_of_month | TINYINT | NULL; 0 = last day |
| month_of_year | TINYINT | NULL (yearly) |
| cron_expression | VARCHAR(100) | NULL |
| timezone | VARCHAR(60) | |
| start_date | DATE | NN |
| end_date | DATE | NULL |
| max_occurrences | INT | NULL |
| occurrences_count | INT | DEFAULT 0 |
| due_offset_days | INT | DEFAULT 0 |
| create_before_days | INT | DEFAULT 0 |
| skip_weekends / skip_holidays | BOOLEAN | |
| catchup_limit | TINYINT | DEFAULT 1 |
| next_run_at | DATETIME | UTC, drives job |
| last_run_at | DATETIME | NULL |
| is_active | BOOLEAN | |

**Idx** `(is_active, next_run_at)`, `(project_id)`

### 5.11 `pm_task_schedule_runs` (append-only)
`schedule_id` FK, `scheduled_for` DATETIME, `executed_at` DATETIME, `status` ENUM('success','failed','skipped'), `task_id` NULL FK, `message` VARCHAR(500), `attempt` INT.
**UQ** `(schedule_id, scheduled_for)` ← guarantees exactly-once task creation. **Idx** `(schedule_id, executed_at)`

### 5.12 `pm_timesheets`
| Column | Type | Notes |
|---|---|---|
| id | BIGINT | PK |
| user_id | BIGINT | NN, FK users |
| week_start_date / week_end_date | DATE | NN |
| total_hours | DECIMAL(6,2) | rollup |
| billable_hours | DECIMAL(6,2) | rollup |
| status | ENUM('draft','submitted','approved','rejected') | DEFAULT 'draft' |
| submitted_at | DATETIME | NULL |
| approver_id | BIGINT | NULL FK users |
| approved_at | DATETIME | NULL |
| rejection_reason | VARCHAR(500) | NULL |
| is_locked | BOOLEAN | |

**UQ** `(user_id, week_start_date)` · **Idx** `(status, week_start_date)`, `(approver_id, status)`

### 5.13 `pm_timesheet_entries`
| Column | Type | Notes |
|---|---|---|
| id | BIGINT | PK |
| timesheet_id | BIGINT | NN, FK |
| user_id | BIGINT | NN (denormalized for reports) |
| project_id | BIGINT | NN, FK |
| task_id | BIGINT | NULL, FK |
| work_category_id | BIGINT | NN, FK |
| work_date | DATE | NN |
| hours | DECIMAL(4,2) | NN, CHECK 0 < hours ≤ 24 |
| is_billable | BOOLEAN | |
| description | VARCHAR(500) | |
| timer_started_at / timer_ended_at | DATETIME | NULL |
| source | ENUM('manual','timer','work_report','auto') | |

**Idx** `(timesheet_id)`, `(user_id, work_date)`, `(project_id, work_date)`, `(task_id)`
Day-total ≤ 24h is enforced in the service inside a transaction (lock timesheet row).

### 5.14 `pm_work_reports`
`user_id` FK, `report_date` DATE, `summary` TEXT, `blockers` TEXT, `plan_for_tomorrow` TEXT, `total_hours` DECIMAL(5,2), `status` ENUM('draft','submitted','reviewed'), `is_late` BOOLEAN, `submitted_at`, `reviewer_id`, `reviewed_at`, `review_comment`.
**UQ** `(user_id, report_date)` · **Idx** `(report_date, status)`, `(reviewer_id, status)`

### 5.15 `pm_work_report_items`
`work_report_id` FK, `project_id` FK, `task_id` NULL FK, `description` VARCHAR(500), `hours` DECIMAL(4,2), `status_update` ENUM('in_progress','completed','blocked'), `progress_percent`. **Idx** `(work_report_id)`, `(project_id)`, `(task_id)`

### 5.16 `pm_project_report_snapshots`
`project_id` FK (NULL = company-wide), `report_type_id` FK, `period_type` ENUM('weekly','monthly','custom','final'), `period_start`, `period_end`, `data` JSON, `file_path` NULL, `generated_by` NULL (NULL = system), `emailed_at` NULL.
**UQ** `(project_id, report_type_id, period_type, period_start)` · **Idx** `(project_id, period_end)`

### 5.17 `pm_notifications`
`user_id` FK, `event_code`, `title`, `message` TEXT, `entity_type` VARCHAR(40), `entity_id` BIGINT, `channel`, `status` ENUM('pending','sent','failed'), `is_read`, `read_at`, `sent_at`, `dedupe_key` VARCHAR(120).
**Idx** `(user_id, is_read, created_at)`, `(status, channel)`, `(dedupe_key)`

### 5.18 `pm_notification_preferences`
`user_id`, `event_code`, `channel`, `is_enabled`, `digest_mode` ENUM('instant','daily'). **UQ** `(user_id, event_code, channel)`

### 5.19 `pm_automation_rules`
`name`, `description`, `trigger_event` VARCHAR(60), `conditions` JSON, `actions` JSON, `scope_project_id` NULL (NULL = all), `max_runs_per_hour` INT, `priority` INT, `is_active`, `is_system`.
**Idx** `(trigger_event, is_active)`

### 5.20 `pm_automation_logs` (append-only)
`rule_id` NULL FK (NULL = built-in automation), `automation_code` VARCHAR(40) (e.g. AUT-T03), `entity_type`, `entity_id`, `status` ENUM('success','failed','skipped'), `message` VARCHAR(500), `duration_ms`, `chain_depth` TINYINT, `executed_at`.
**Idx** `(automation_code, executed_at)`, `(entity_type, entity_id)`, `(status, executed_at)`

### 5.21 `pm_sequences`
Used for generating codes safely: `sequence_key` VARCHAR(60) (e.g. `PROJECT`, `TASK:<project_id>`), `current_value` BIGINT. **UQ** `(company_id, sequence_key)`. Increment with row lock (`SELECT … FOR UPDATE`) inside the creating transaction.

---

## 6. Constraints Summary

| Type | Examples |
|---|---|
| Unique | project code, task number, member per project, timesheet per user/week, work report per user/date, schedule occurrence, master code per company |
| Check | `end_date ≥ start_date`, `due_date ≥ start_date`, `0 < hours ≤ 24`, `progress_percent BETWEEN 0 AND 100`, `task_id <> depends_on_task_id` |
| FK delete rule | Masters: `RESTRICT`. Project → members/milestones/tasks: `RESTRICT` (soft delete only). Task → comments/attachments/assignees: `CASCADE` on hard purge. Logs: `NO ACTION` |
| Service-enforced | max sub-task depth, dependency cycles, 24h/day total, member-only assignment, transition rules |

---

## 7. Sequelize Association Map

```js
// Project
Project.belongsTo(User, { as: 'owner', foreignKey: 'owner_id' });
Project.belongsTo(ProjectStatus, { as: 'status', foreignKey: 'status_id' });
Project.hasMany(ProjectMember, { as: 'members', foreignKey: 'project_id' });
Project.hasMany(Milestone, { as: 'milestones', foreignKey: 'project_id' });
Project.hasMany(Task, { as: 'tasks', foreignKey: 'project_id' });

// Task
Task.belongsTo(Project, { foreignKey: 'project_id' });
Task.belongsTo(Task, { as: 'parent', foreignKey: 'parent_task_id' });
Task.hasMany(Task, { as: 'subtasks', foreignKey: 'parent_task_id' });
Task.belongsTo(TaskStatus, { as: 'status', foreignKey: 'status_id' });
Task.belongsTo(Priority, { as: 'priority', foreignKey: 'priority_id' });
Task.belongsTo(TaskType, { as: 'type', foreignKey: 'task_type_id' });
Task.hasMany(TaskAssignee, { as: 'assignees', foreignKey: 'task_id' });
Task.belongsToMany(Task, { as: 'dependencies', through: TaskDependency,
                           foreignKey: 'task_id', otherKey: 'depends_on_task_id' });
Task.hasMany(TaskActivityLog, { as: 'activities', foreignKey: 'task_id' });
TaskAssignee.belongsTo(User, { as: 'user', foreignKey: 'user_id' });

// Scheduler
TaskSchedule.hasMany(TaskScheduleRun, { as: 'runs', foreignKey: 'schedule_id' });
TaskSchedule.hasMany(Task, { foreignKey: 'schedule_id' });

// Time & reports
Timesheet.hasMany(TimesheetEntry, { as: 'entries', foreignKey: 'timesheet_id' });
TimesheetEntry.belongsTo(Project); TimesheetEntry.belongsTo(Task);
WorkReport.hasMany(WorkReportItem, { as: 'items', foreignKey: 'work_report_id' });
```

Model options: `underscored: true`, `paranoid: true`, `timestamps: true`, table name explicit. Add a `defaultScope`/hook that injects `company_id` so queries cannot leak across tenants.

---

## 8. Calculated (Rollup) Fields

| Field | Calculated from | When updated |
|---|---|---|
| `pm_tasks.actual_hours` | SUM approved `pm_timesheet_entries.hours` by task | Timesheet approved/reopened |
| `pm_tasks.progress_percent` | Sub-tasks average, or 100 when Done | Task/sub-task change |
| `pm_tasks.is_overdue` | `due_date < today` and status not final | Overdue job, status change |
| `pm_projects.progress_percent` | Weighted avg of root tasks (weight = estimated_hours, min 1) | Task completion, nightly job |
| `pm_projects.actual_hours` | SUM approved entries by project | Timesheet approved |
| `pm_projects.health` | BR-10 thresholds | Task change, nightly job |
| `pm_timesheets.total_hours` | SUM entries | Entry insert/update/delete |
| `pm_work_reports.total_hours` | SUM items | Item change |

All rollups are recomputed in the service within the same transaction, and the nightly job re-validates them (self-healing).

---

## 9. Indexing and Performance Strategy

1. Index every FK and every column used in filters or sorts (listed per table above).
2. Use **composite indexes** with the most selective / equality column first, e.g. `(project_id, status_id)`.
3. Reports use aggregate SQL (`GROUP BY`) on `pm_timesheet_entries` indexed by `(project_id, work_date)` and `(user_id, work_date)`; heavy periodic reports are served from `pm_project_report_snapshots`.
4. Avoid N+1: use `include` with `attributes` limits, `separate: true` for large hasMany.
5. Pagination: keyset pagination (`id < :cursor`) for activity logs and notifications; offset pagination elsewhere.
6. Growth tables (`pm_task_activity_logs`, `pm_timesheet_entries`, `pm_notifications`, `pm_automation_logs`): plan monthly partitioning or archival when > 10M rows.
7. Cache masters in memory (invalidate on master update).
8. Scheduler query uses `(is_active, next_run_at)` with `LIMIT` and `FOR UPDATE SKIP LOCKED` (PostgreSQL / MySQL 8).

---

## 10. Concurrency and Integrity

| Scenario | Technique |
|---|---|
| Duplicate recurring tasks | Unique `(schedule_id, scheduled_for)` + row lock on schedule |
| Code/number generation | `pm_sequences` row lock inside transaction |
| Concurrent timesheet entries (24h rule) | Lock timesheet row, recheck day total, then insert |
| Kanban reorder | Update `sort_order` in one transaction; optimistic `version` column optional |
| Approval double-click | Status check inside transaction (`WHERE status = 'submitted'`) |
| Rollup race | Recalculate from source rows (SUM) rather than increment |

---

## 11. Data Retention and Archival

| Data | Retention | Action |
|---|---|---|
| Notifications (read) | 90 days | Purge (AUT-T15) |
| Automation logs | 180 days | Purge |
| Schedule runs | 12 months | Archive/purge |
| Activity logs, timesheets, work reports | Indefinite | Partition/archive after 3 years (optional) |
| Soft-deleted rows | 1 year | Admin purge |

---

## 12. Migration Order

Run in this sequence so foreign keys resolve:

| # | Migration |
|---|---|
| 01 | `pm_sequences` |
| 02 | Masters: statuses, priorities, types, roles, categories, recurrence, report types |
| 03 | `pm_task_status_transitions` |
| 04 | `pm_holiday_calendars`, `pm_holidays`, `pm_working_hours` |
| 05 | `pm_notification_templates` |
| 06 | `pm_projects` |
| 07 | `pm_project_members`, `pm_milestones` |
| 08 | `pm_task_schedules` |
| 09 | `pm_tasks` |
| 10 | `pm_task_schedule_runs` (then add FK `pm_tasks.schedule_run_id`) |
| 11 | `pm_task_assignees`, `pm_task_dependencies` |
| 12 | `pm_task_comments`, `pm_task_attachments`, `pm_task_activity_logs` |
| 13 | `pm_timesheets`, `pm_timesheet_entries` |
| 14 | `pm_work_reports`, `pm_work_report_items` |
| 15 | `pm_project_report_snapshots` |
| 16 | `pm_notifications`, `pm_notification_preferences` |
| 17 | `pm_automation_rules`, `pm_automation_logs` |
| 18 | Seeders: masters, transitions, working hours, notification templates, system automation rules |

Every migration must provide a working `down`. Seeders must be idempotent (`findOrCreate` by `company_id + code`).

---

## 12.1 Seed: Default Task Status Transitions

| From | Allowed To |
|---|---|
| BACKLOG | TODO, CANCELLED |
| TODO | IN_PROGRESS, BLOCKED, CANCELLED |
| IN_PROGRESS | IN_REVIEW, DONE, BLOCKED, TODO, CANCELLED |
| IN_REVIEW | DONE, IN_PROGRESS (requires comment), CANCELLED |
| BLOCKED | TODO, IN_PROGRESS, CANCELLED |
| DONE | IN_PROGRESS (reopen, requires comment, manager only) |

---

## 13. Sample Queries (Reference)

**Overdue tasks per assignee**
```sql
SELECT ta.user_id, COUNT(*) AS overdue_tasks
FROM pm_tasks t
JOIN pm_task_assignees ta ON ta.task_id = t.id AND ta.is_active = 1
JOIN pm_task_statuses s ON s.id = t.status_id AND s.is_final = 0
WHERE t.due_date < CURRENT_DATE AND t.deleted_at IS NULL
GROUP BY ta.user_id;
```

**Estimated vs actual hours by project**
```sql
SELECT p.id, p.name,
       SUM(t.estimated_hours) AS estimated,
       SUM(t.actual_hours)    AS actual
FROM pm_projects p
JOIN pm_tasks t ON t.project_id = p.id AND t.deleted_at IS NULL
WHERE p.company_id = :companyId
GROUP BY p.id, p.name;
```

**Schedules due to run**
```sql
SELECT * FROM pm_task_schedules
WHERE is_active = 1 AND next_run_at <= UTC_TIMESTAMP()
ORDER BY next_run_at
LIMIT 100
FOR UPDATE SKIP LOCKED;
```

---

## 14. Checklist

- [ ] All 36 tables migrated with FKs, uniques, checks, indexes
- [ ] Masters seeded; transitions seeded; system rows protected
- [ ] `company_id` scoping enforced on every model
- [ ] Associations defined as in Section 7
- [ ] Rollup fields recomputed in services and by nightly job
- [ ] Sequence generation concurrency-safe
- [ ] Scheduler uniqueness verified by test (parallel runs create one task)
- [ ] Retention jobs configured
- [ ] Rollback (`down`) verified on an empty database
