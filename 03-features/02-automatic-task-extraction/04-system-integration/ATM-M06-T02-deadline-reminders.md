# ATM-M06-T02: Deadline Reminders

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M06-T02` |
| **2. Task Name** | Deadline Reminders |
| **Module / Area** | Module 06: Notifications & Reporting |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Implement automated pre-deadline reminder scheduling (e.g., 24 hours before, 2 hours before, and overdue escalation) with deduplication tracking so assignees never receive repeated spam reminders for the same milestone window.

---

## 4. Objectives

- Trigger timely proactive reminders prior to commitment deadlines.
- Support configurable reminder offsets and overdue escalation to Meeting Hosts.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M06-T02-ST01` | Reminder Window & Escalation Policy | Define tiered reminder windows (`T-24h` to assignee, `T-2h` urgent alert to assignee, `Overdue` escalation to assignee + host). | Tiered reminder policy configuration schema. | Respects completed/cancelled task exclusions automatically. |
| `ATM-M06-T02-ST02` | Idempotent Reminder Dispatch Ledger | Design `TaskReminderLog` unique constraint `(TaskId, ReminderTier, DueAtUtc)` ensuring each reminder tier fires at most once per due-date version. | Reminder deduplication ledger schema and scheduler logic. | Rescheduling a due date allows fresh reminders; unchanged due dates never re-fire. |
| `ATM-M06-T02-ST03` | Bilingual Reminder Email & Push Templates | Design reminder notification payloads displaying task title, meeting source, remaining time, and one-click status update links. | Reminder template specification (RTL/LTR compatible). | Includes direct deep-link to task detail drawer. |

---

## 6. Acceptance Criteria

- [ ] Reminders fire accurately within configured +/- 5-minute window.
- [ ] Zero duplicate reminders emitted for identical task deadline tiers.

---

## 7. Expected Deliverables

- Deadline Reminder Scheduler & Deduplication Specification.

---

## 8. Dependencies

- `ATM-M05-T03` (Overdue Task Detection)
- `ATM-M06-T01` (Task Notifications)
