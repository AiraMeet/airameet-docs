# ATM-M05-T01: Task Status Management

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M05-T01` |
| **2. Task Name** | Task Status Management |
| **Module / Area** | Module 05: Task Tracking & Status Management |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Implement the finite state machine governing task lifecycle statuses (`Draft/Suggested`, `Pending`, `InProgress`, `Blocked`, `InReview`, `Completed`, `Overdue`, `Cancelled`) with validated transitions and real-time SignalR status broadcasts.

---

## 4. Objectives

- Enforce valid state transitions via domain methods rather than arbitrary status overwrites.
- Broadcast live status updates to connected clients via SignalR.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M05-T01-ST01` | Status Transition Matrix & State Machine | Define allowed `(FromStatus -> ToStatus)` transition table, required transition metadata (e.g., blocker reason for `Blocked`), and invalid transition errors. | Formal Task Status State Machine diagram and transition table. | Illegal jumps (e.g., `Draft` -> `Completed` without confirmation or invalid rollback) rejected cleanly. |
| `ATM-M05-T01-ST02` | Status Update API & Authorization | Specify `PATCH /api/tasks/{id}/status` enforcing that only the Assignee, Host, or Co-Host can change task status. | Status update endpoint contract and authorization policy. | Non-owners/non-hosts attempting status mutation receive HTTP 403. |
| `ATM-M05-T01-ST03` | Real-Time SignalR Status Sync | Define SignalR event `TaskStatusUpdated` multicasted to active meeting/workspace dashboard subscribers. | SignalR hub event payload specification. | Status changes reflect in connected UI boards within < 500ms. |

---

## 6. Acceptance Criteria

- [ ] All task statuses governed by strict state-machine validation.
- [ ] Every transition emits an audit record and real-time UI update.

---

## 7. Expected Deliverables

- Task Status State Machine & Update API Specification.

---

## 8. Dependencies

- `ATM-SI-T01` (Task Management API)
- `ATM-M04-T02` (Task Assignment)
