# Project Management Module — Requirements Document

| | |
|---|---|
| **Document** | Software Requirements Specification (SRS) |
| **Module** | Project Management |
| **Version** | 1.0 |
| **Date** | 16 December 2026 |
| **Status** | Draft for review |
| **Tech stack** | Node.js, Express, Sequelize, SQL database (MySQL/PostgreSQL) |

---

## Table of Contents

1. Introduction
2. Stakeholders and User Roles
3. System Overview
4. Functional Requirements
5. Automation Requirements
6. Reporting Requirements
7. Notification Requirements
8. Non-Functional Requirements
9. Business Rules
10. Integration Requirements
11. Assumptions, Constraints and Risks
12. Acceptance Criteria
13. Glossary

---

## 1. Introduction

### 1.1 Purpose
This document defines the requirements for the Project Management module: planning projects, breaking them into tasks, assigning work, scheduling recurring work, tracking time, collecting daily work reports, and producing project reports, with maximum automation of routine activities.

### 1.2 Scope
**In scope:** Project, Task, Assignee, Task Scheduler, Timesheet, Work Report, Project Report, Master data, Notifications, Automation engine.

**Out of scope (this release):** Invoicing/billing, payroll, resource procurement, client-facing portal, mobile native apps (APIs will be mobile-ready).

### 1.3 Objectives
| ID | Objective |
|---|---|
| OBJ-1 | Single place to plan and track all projects and tasks |
| OBJ-2 | Clear ownership: every task has an accountable assignee |
| OBJ-3 | Accurate effort capture through approved timesheets |
| OBJ-4 | Daily visibility through work reports |
| OBJ-5 | Management reports without manual compilation |
| OBJ-6 | Reduce manual follow-up through automatic reminders, escalations and recurring task creation |

---

## 2. Stakeholders and User Roles

| Role | Description | Key permissions |
|---|---|---|
| **Admin** | Configures masters, automation rules, permissions | Everything |
| **Project Manager (Owner)** | Owns projects, plans tasks, approves timesheets, reviews work reports | Manage own projects, assign, approve, view reports |
| **Team Lead** | Leads a group within a project | Manage tasks, assign, review |
| **Team Member** | Executes tasks | View assigned tasks, update status, log time, submit work report |
| **Reviewer** | Reviews completed work | Comment, change status to Done/Rework |
| **Viewer / Stakeholder** | Read-only access | View projects, tasks, reports |
| **System** | Scheduler and automation engine | Creates tasks, sends notifications, generates reports |

Data visibility scopes: **Own**, **Project**, **All**.

---

## 3. System Overview

### 3.1 Module Map

```
                 ┌────────────── Masters ──────────────┐
                 │ Status, Priority, Type, Role, Cat.. │
                 └──────────────────┬──────────────────┘
                                    │
 ┌─────────┐   ┌────────┐   ┌───────▼──┐   ┌───────────┐
 │ Project ├──►│  Task  ├──►│ Assignee │   │ Scheduler │──creates──► Task
 └────┬────┘   └───┬────┘   └──────────┘   └───────────┘
      │            │
      │      ┌─────▼──────┐     ┌─────────────┐
      │      │ Timesheet  │────►│ Work Report │
      │      └─────┬──────┘     └──────┬──────┘
      │            │                   │
      └────────────▼───────────────────▼─────────► Project Report
                                                  Notifications + Automation Engine (cross-cutting)
```

### 3.2 Core Workflow
1. Manager creates a **Project** and adds members.
2. Manager/Lead creates **Tasks** (or the **Scheduler** creates recurring ones) and assigns **Assignees**.
3. Members work on tasks and log hours in the **Timesheet**.
4. Members submit a daily **Work Report** (pre-filled automatically).
5. Manager approves timesheets and reviews work reports.
6. System updates progress and health, and produces **Project Reports**.
7. Automation sends reminders, escalations and periodic report snapshots throughout.

### 3.3 Task Lifecycle (default, configurable via master)

```
Backlog → To Do → In Progress → In Review → Done
              ↘        ↓            ↓
               Blocked ←┴────────────┘      Any → Cancelled
```

---

## 4. Functional Requirements

Priority key: **M** = Must, **S** = Should, **C** = Could.

### 4.1 Masters (FR-MST)

| ID | Requirement | Pri |
|---|---|---|
| FR-MST-01 | Admin can create, edit, deactivate master values: project status, task status, priority, task type, project type, project role, assignee role, work category | M |
| FR-MST-02 | System-defined values are protected from deletion (`is_system`) | M |
| FR-MST-03 | Masters are referenced by ID; logic uses stable `code` values, never display names | M |
| FR-MST-04 | Admin can define allowed task status transitions and the role permitted to perform each | M |
| FR-MST-05 | Admin can maintain holiday calendar and working hours (days, hours per day) | M |
| FR-MST-06 | Deactivated master values stay visible on historical records but cannot be selected for new ones | M |
| FR-MST-07 | Default master data is seeded on installation | M |

### 4.2 Project (FR-PRJ)

| ID | Requirement | Pri |
|---|---|---|
| FR-PRJ-01 | Create/edit/view/archive projects with name, description, type, status, priority, owner, planned and actual dates, budget (amount and hours), billable flag | M |
| FR-PRJ-02 | Auto-generate unique project code (e.g. `PRJ-0001`) | M |
| FR-PRJ-03 | Add/remove project members with project role, allocation %, and optional hourly rate | M |
| FR-PRJ-04 | Define milestones with due date and achievement status | M |
| FR-PRJ-05 | Project progress % is calculated automatically from tasks | M |
| FR-PRJ-06 | Project health (Green/Amber/Red) is calculated automatically | M |
| FR-PRJ-07 | Project dashboard: tasks by status, overdue count, hours vs budget, upcoming milestones, member workload | M |
| FR-PRJ-08 | Clone a project (structure, optionally tasks and members) | S |
| FR-PRJ-09 | Prevent completing a project with open tasks unless forced by manager with reason | S |
| FR-PRJ-10 | Search and filter by status, owner, type, date range, health | M |

### 4.3 Task (FR-TSK)

| ID | Requirement | Pri |
|---|---|---|
| FR-TSK-01 | Create/edit/view/delete tasks: title, description, type, priority, status, milestone, start/due date, estimated hours, tags | M |
| FR-TSK-02 | Auto-generate task number (e.g. `PRJ-0001-T-0023`) | M |
| FR-TSK-03 | Sub-tasks with configurable maximum depth (default 3) | M |
| FR-TSK-04 | Task dependencies (Finish-to-Start default; SS/FF/SF optional) with circular-dependency prevention | M |
| FR-TSK-05 | Status changes follow configured transitions; invalid transitions are rejected | M |
| FR-TSK-06 | A task cannot be Done while a blocking dependency is not Done | M |
| FR-TSK-07 | Comments with @mentions; file attachments (type/size restricted) | M |
| FR-TSK-08 | Full activity history (who changed what, when, old/new value) | M |
| FR-TSK-09 | Views: List, Kanban board (drag to change status), My Tasks, Overdue, Due Today, Calendar | M |
| FR-TSK-10 | Bulk actions: assign, change status, priority, milestone | S |
| FR-TSK-11 | Task watchers who receive notifications | S |
| FR-TSK-12 | Checklist items inside a task | C |
| FR-TSK-13 | Task progress % (manual, or auto from sub-tasks) | M |

### 4.4 Assignee (FR-ASG)

| ID | Requirement | Pri |
|---|---|---|
| FR-ASG-01 | Assign one or more users to a task with a role (Assignee, Reviewer, Watcher) | M |
| FR-ASG-02 | Only active project members can be assigned | M |
| FR-ASG-03 | Reassignment preserves history (unassigned date, who changed) | M |
| FR-ASG-04 | Workload view: open tasks and estimated hours per user for a date range | M |
| FR-ASG-05 | Warn when assignment exceeds user's capacity (considering working hours, holidays, allocation %) | S |
| FR-ASG-06 | Optional allocated hours per assignee on a task | C |
| FR-ASG-07 | Optional auto-assignment (default assignee, round-robin) via scheduler/automation rule | S |

### 4.5 Task Scheduler (FR-SCH)

| ID | Requirement | Pri |
|---|---|---|
| FR-SCH-01 | Define schedules with a task template (title, description, type, priority, estimate, checklist) and default assignees | M |
| FR-SCH-02 | Recurrence: Daily, Weekly (select weekdays), Monthly (day of month / last day), Yearly, Custom interval, Cron expression | M |
| FR-SCH-03 | Start date, optional end date or maximum occurrences | M |
| FR-SCH-04 | Option to skip weekends and holidays (shift to next working day) | M |
| FR-SCH-05 | Due date = run date + configurable offset; create task N days in advance | M |
| FR-SCH-06 | Each occurrence is created exactly once (idempotent), even with multiple server instances | M |
| FR-SCH-07 | Pause, resume, run-now; preview next 10 occurrences | M |
| FR-SCH-08 | Run history with success/failed/skipped status and message | M |
| FR-SCH-09 | Catch-up policy for missed runs (default: create latest 1 only) | S |
| FR-SCH-10 | Schedules automatically pause when the project is On Hold, Completed or Cancelled | M |
| FR-SCH-11 | Optionally create next task only after previous occurrence is completed | C |

### 4.6 Timesheet (FR-TMS)

| ID | Requirement | Pri |
|---|---|---|
| FR-TMS-01 | Weekly timesheet per user, auto-created | M |
| FR-TMS-02 | Entry: date, project, task (optional), work category, hours, billable flag, description | M |
| FR-TMS-03 | Timer mode: start/stop converts to an entry | S |
| FR-TMS-04 | Validation: ≤ 24h per day, user must be a member, project must be open, date window limits (e.g. no future dates beyond N days, no back-dating beyond N days unless unlocked) | M |
| FR-TMS-05 | Submit for approval; manager approves or rejects with reason | M |
| FR-TMS-06 | Approved timesheets are locked; reopen requires manager action | M |
| FR-TMS-07 | On approval, actual hours roll up to tasks and projects | M |
| FR-TMS-08 | Copy previous week; fill from work report | S |
| FR-TMS-09 | Leave/holiday days shown pre-marked | S |
| FR-TMS-10 | Manager view: pending approvals, team submission status | M |

### 4.7 Work Report (FR-WRP)

| ID | Requirement | Pri |
|---|---|---|
| FR-WRP-01 | Daily work report per user: items (project, task, description, hours, status update, progress %), blockers, plan for tomorrow | M |
| FR-WRP-02 | **Auto pre-fill** from the day's timesheet entries, tasks updated/completed, and tasks due tomorrow | M |
| FR-WRP-03 | Submit and manager review with comment | M |
| FR-WRP-04 | One report per user per date; late submission flagged | M |
| FR-WRP-05 | Team view: who submitted, who is missing | M |
| FR-WRP-06 | Blockers raised in report notify the project manager | S |
| FR-WRP-07 | Consolidated project-wise daily summary | S |

### 4.8 Project Report (FR-RPT)

| ID | Requirement | Pri |
|---|---|---|
| FR-RPT-01 | Progress Report: % complete, tasks by status, milestones, burndown data | M |
| FR-RPT-02 | Effort Report: estimated vs actual by task, user, category | M |
| FR-RPT-03 | Delay Report: overdue tasks, slippage days, at-risk items | M |
| FR-RPT-04 | Utilization Report: hours vs capacity per user, billable vs non-billable | M |
| FR-RPT-05 | Budget Report: budget vs consumed hours/amount | S |
| FR-RPT-06 | Timesheet and Work Report summaries by user and period | M |
| FR-RPT-07 | Filters: project, date range, user, status, type | M |
| FR-RPT-08 | Export to PDF, XLSX, CSV | M |
| FR-RPT-09 | Scheduled snapshots (weekly/monthly) stored for history and optionally emailed | S |

---

## 5. Automation Requirements

All automations are logged, can be enabled/disabled per company, and must not block the user's primary action (executed asynchronously after commit).

### 5.1 Event-Driven Automations

| ID | Trigger | Automatic action |
|---|---|---|
| AUT-E01 | Task created | Generate task number; log activity; notify assignees/watchers; add creator as watcher |
| AUT-E02 | Task assigned / unassigned | Notify user; warn manager if over capacity |
| AUT-E03 | Task status changed | Validate; log; notify reporter/watchers; set/clear completed date |
| AUT-E04 | Task completed | Update parent and project progress/health; unblock dependents and notify; auto-complete parent when all sub-tasks done (configurable) |
| AUT-E05 | Due date changed | Log; notify assignees; optionally shift dependent tasks; update health |
| AUT-E06 | Comment / @mention | Notify watchers and mentioned users |
| AUT-E07 | Task blocked | Notify project manager; mark project health Amber |
| AUT-E08 | Timesheet submitted | Notify approver |
| AUT-E09 | Timesheet approved | Roll up hours to tasks/projects; lock entries; notify user |
| AUT-E10 | Timesheet rejected | Reopen as Draft; notify user with reason |
| AUT-E11 | Work report submitted | Notify manager; notify on blockers |
| AUT-E12 | Project status changed | Notify members; Completed → final report snapshot; On Hold → pause schedules; Cancelled → close open tasks (configurable) |
| AUT-E13 | Member added / removed | Notify; on removal reassign or flag open tasks |
| AUT-E14 | Milestone achieved / missed | Notify stakeholders; update health |
| AUT-E15 | Schedule created / updated | Recalculate next run |
| AUT-E16 | User deactivated (user module) | Reassign open tasks to manager; end memberships; pause their schedules |

### 5.2 Time-Based Automations

| ID | Job | Frequency | Action |
|---|---|---|---|
| AUT-T01 | Recurring task generator | Every 5–15 min | Create tasks from due schedules |
| AUT-T02 | Due-soon reminder | Daily 09:00 | Notify assignees of tasks due in 1 and 3 days |
| AUT-T03 | Overdue detector and escalation | Daily 09:30 | Notify assignee; escalate to manager after N days, to owner after M days |
| AUT-T04 | Stale task detector | Weekly | Flag In Progress tasks without activity for N days |
| AUT-T05 | Timesheet reminder | Fri 16:00, Mon 10:00 | Remind users with missing/draft timesheets |
| AUT-T06 | Approval escalation | Daily | Escalate timesheets pending > N days |
| AUT-T07 | Timesheet auto-lock | Weekly | Lock periods older than N days |
| AUT-T08 | Work report reminder | Daily 17:30 (working days) | Remind users who have not submitted |
| AUT-T09 | Missing report digest | Daily 09:00 | Send managers the list of yesterday's missing reports |
| AUT-T10 | Progress and health recalculation | Hourly/nightly | Safety-net recompute |
| AUT-T11 | Milestone watcher | Daily | Mark missed milestones; notify |
| AUT-T12 | Report snapshot | Weekly Mon 06:00, monthly 1st | Generate snapshots; email stakeholders |
| AUT-T13 | Daily digest | Daily 08:30 | Per-user summary of today's tasks, overdue items, pending approvals |
| AUT-T14 | Capacity alert | Weekly | Alert managers on over-allocated users next week |
| AUT-T15 | Cleanup | Nightly | Purge old read notifications and logs per retention policy |

### 5.3 Configurable Automation Rules (AUT-R)

| ID | Requirement |
|---|---|
| AUT-R01 | Admin can define rules: trigger event + conditions + actions |
| AUT-R02 | Supported actions: notify, assign, change status, change priority, create task, add comment, call webhook |
| AUT-R03 | Safeguards: loop detection, maximum chain depth of 3, per-rule rate limit |
| AUT-R04 | Every execution is recorded in the automation log (success/failure, message) |

### 5.4 Reliability Requirements for Automation
- Jobs are idempotent and safe when multiple application instances run.
- Failures retry with backoff; permanent failures are logged and visible to Admin.
- All time-based triggers use the company timezone; data is stored in UTC.

---

## 6. Reporting Requirements

| Report | Key metrics | Dimensions | Output |
|---|---|---|---|
| Progress | % complete, tasks by status, milestone status, burndown | Project, milestone | Screen, PDF, XLSX |
| Effort | Estimated vs actual hours, variance % | Project, task, user, category | Screen, XLSX |
| Delay | Overdue count, average delay days, at-risk tasks | Project, assignee | Screen, PDF |
| Utilization | Logged hours vs capacity, billable ratio | User, project, period | Screen, XLSX |
| Budget | Budget vs consumed hours/amount, forecast | Project | Screen, PDF |
| Timesheet summary | Hours by user/period/status | User, project | Screen, XLSX |
| Work report summary | Submission rate, blockers | User, date | Screen, CSV |

Performance target: any report over 12 months of data returns in under 5 seconds (using aggregates and snapshots).

---

## 7. Notification Requirements

| ID | Requirement |
|---|---|
| NTF-01 | Channels: in-app (mandatory), email; extensible to push/WhatsApp/Slack through adapters |
| NTF-02 | Templates are configurable per event and channel with placeholders |
| NTF-03 | Users can set preferences per event type and channel |
| NTF-04 | Unread count and mark read/mark all read |
| NTF-05 | Duplicate suppression: same event for same user not sent twice within a configurable window |
| NTF-06 | Digest mode for low-priority notifications |

---

## 8. Non-Functional Requirements

| Area | Requirement |
|---|---|
| **Performance** | List APIs respond < 500 ms for 10k tasks per project with pagination; dashboard < 2 s |
| **Scalability** | Support 500 concurrent users, 100k tasks, 1M timesheet entries without redesign |
| **Security** | JWT authentication, RBAC with data scope, input validation, file-upload validation, parameterised queries (ORM) |
| **Audit** | Status changes, approvals, assignments and deletions are logged with user and timestamp |
| **Availability** | Scheduler continues correctly after restarts (catch-up policy) |
| **Data integrity** | Foreign keys, unique constraints, soft delete, transactions for multi-step writes |
| **Time zones** | Stored in UTC, displayed in user/company timezone |
| **Maintainability** | Layered architecture, ≥ 80% unit test coverage on services, OpenAPI documentation |
| **Usability** | Consistent filters/pagination; Kanban with drag and drop; bulk actions |
| **Compatibility** | API-first (REST/JSON) so web and mobile clients can reuse it |
| **Retention** | Notifications 90 days, automation logs 180 days, others indefinite (configurable) |

---

## 9. Business Rules

| ID | Rule |
|---|---|
| BR-01 | Task due date must be on or after start date |
| BR-02 | Task dates should fall inside project dates (warn or block, configurable) |
| BR-03 | Only active project members can be assigned or log time on that project |
| BR-04 | Cannot log time to Cancelled/Completed projects unless allowed by setting |
| BR-05 | Task cannot be Done while blocking dependencies are open |
| BR-06 | Circular dependencies and circular parent-child links are rejected |
| BR-07 | Total hours per user per day ≤ 24 |
| BR-08 | Approved timesheets are immutable until reopened by a manager |
| BR-09 | Project progress = weighted average of task progress (weight = estimated hours, default 1) |
| BR-10 | Health = **Red** if overdue tasks > 20% or end date passed with progress < 100%; **Amber** if overdue > 10% or any blocked task; else **Green** (thresholds configurable) |
| BR-11 | A user cannot approve their own timesheet |
| BR-12 | One work report per user per date; one timesheet per user per week |
| BR-13 | Deletion is soft; hard delete only through admin purge |
| BR-14 | Deactivating a user triggers reassignment automation (AUT-E16) |

---

## 10. Integration Requirements

| System | Integration |
|---|---|
| User / Employee module | Source of users, reporting manager, status (active/inactive) |
| Client / Customer module (if present) | Link project to client |
| Leave / Attendance module (if present) | Pre-mark leave days in timesheets; capacity calculation |
| Email service | Notification delivery |
| File storage | Task attachments (local/S3) |
| Webhooks | Outbound events for external systems |

---

## 11. Assumptions, Constraints and Risks

**Assumptions**
- An authentication and user module already exist.
- Company-level (tenant) scoping is required (`company_id`); can be removed for single-tenant use.
- A background job runner (cron/queue) can run in the deployment.

**Constraints**
- Sequelize ORM with a relational database.
- Must follow existing code conventions of the host application.

**Risks**
| Risk | Mitigation |
|---|---|
| Duplicate recurring tasks with multiple instances | Unique key on (schedule, scheduled_for) plus row locking |
| Notification overload | Preferences, digest mode, duplicate suppression |
| Slow reports on large data | Aggregate SQL, indexes, snapshots |
| Automation loops | Chain depth limit and loop detection |
| Timezone errors in scheduling | UTC storage, company-timezone calculation, tests on DST/month-end |

---

## 12. Acceptance Criteria

| # | Criterion |
|---|---|
| AC-01 | All master data seeded and editable; system rows protected |
| AC-02 | A manager can create a project, add members, and create tasks with sub-tasks and dependencies |
| AC-03 | Tasks can be assigned to multiple users; non-members are rejected |
| AC-04 | Invalid status transitions and dependency violations are rejected |
| AC-05 | A weekly recurring schedule creates exactly one task per occurrence, skipping holidays |
| AC-06 | A timesheet can be submitted, approved/rejected; approval updates task and project hours |
| AC-07 | Work report is pre-filled from timesheet and task activity |
| AC-08 | Project progress and health update automatically on task changes |
| AC-09 | All automations in Section 5 are implemented, toggleable and logged |
| AC-10 | All reports in Section 6 produce correct numbers and export to XLSX/PDF |
| AC-11 | Notifications are delivered in-app and by email with user preferences respected |
| AC-12 | Migrations run up/down cleanly; tests pass; API documentation published |

---

## 13. Glossary

| Term | Meaning |
|---|---|
| Master | Configurable reference data stored in the database |
| Assignee | User responsible for (or involved in) a task |
| Scheduler | Component that creates recurring tasks automatically |
| Timesheet | Weekly record of hours worked, subject to approval |
| Work Report | Daily narrative and hours summary submitted by a user |
| Snapshot | Stored computed report data for a period |
| Health | Automatic Green/Amber/Red project indicator |
| Idempotent | Running the same operation more than once has the same result as running once |
