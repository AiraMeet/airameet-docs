# ATM-M05-T03: Overdue Task Detection

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M05-T03` |
| **2. Task Name** | Overdue Task Detection |
| **Module / Area** | Module 05: Task Tracking & Status Management |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Implement a scheduled background worker (`OverdueTaskDetectionWorker`) that periodically scans open commitments against current UTC time, marks breached tasks as overdue, and emits escalation events without duplicate firing.

---

## 4. Objectives

- Detect missed deadlines accurately across timezones using normalized UTC due dates.
- Prevent duplicate overdue transitions or alert storms via idempotent flags.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M05-T03-ST01` | Background Scanner & Cron Architecture | Design `IHostedService` / Hangfire/Quartz recurring job running every 15 minutes querying active tasks where `DueAtUtc < UtcNow` and `IsOverdue == false`. | Overdue detection scheduler architecture specification. | Indexed SQL query processes due-date scan efficiently without table locks. |
| `ATM-M05-T03-ST02` | Idempotent Overdue Marking & Grace Period | Apply configurable grace period (e.g., 15 minutes), set `IsOverdue = true` / status transition, and record `OverdueDetectedAtUtc`. | Idempotency and distributed locking policy (Redis lock for multi-instance APIs). | Running multiple backend replicas never emits duplicate overdue events. |
| `ATM-M05-T03-ST03` | Due-Date Extension & Overdue Recovery | Clear `IsOverdue` flag cleanly when an authorized Host extends `DueAtUtc` into the future. | Deadline extension recovery rules. | Overdue state clears immediately upon valid future deadline extension. |

---

## 6. Acceptance Criteria

- [ ] Overdue tasks flagged within <= 15 minutes of deadline expiration.
- [ ] Distributed lock prevents duplicate detection across clustered instances.

---

## 7. Expected Deliverables

- Overdue Task Detection Worker & Distributed Locking Spec.

---

## 8. Dependencies

- `ATM-M03-T03` (Date & Time Normalization)
- `ATM-M05-T01` (Task Status Management)
