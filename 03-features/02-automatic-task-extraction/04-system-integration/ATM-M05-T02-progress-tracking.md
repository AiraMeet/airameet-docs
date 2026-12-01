# ATM-M05-T02: Progress Tracking

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M05-T02` |
| **2. Task Name** | Progress Tracking |
| **Module / Area** | Module 05: Task Tracking & Status Management |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Provide task progress tracking capabilities including completion percentage (0–100%), progress check-in notes, blocker flags, and aggregated meeting/sprint completion rollups.

---

## 4. Objectives

- Track granular progress updates beyond binary open/done states.
- Compute real-time completion ratios per meeting, per user, and per commitment priority.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M05-T02-ST01` | Completion Percentage & Check-In Notes | Define `TaskProgressUpdate` model storing `progressPercent` (0–100), `note`, `isBlocked`, and automatic status alignment (100% -> `Completed`). | Progress update DTO and domain invariant specification. | Progress constrained to [0, 100]; setting 100% prompts or transitions to `Completed`. |
| `ATM-M05-T02-ST02` | Meeting & User Progress Rollup Queries | Specify optimized SQL/EF aggregation endpoints (`GET /api/meetings/{id}/tasks/metrics`) returning total, open, completed, blocked, and overdue counts. | Task metrics aggregation query specification. | Aggregation query executes in < 50ms using indexed status/meeting columns. |
| `ATM-M05-T02-ST03` | Cross-Meeting Follow-Up Linking | Allow recurring meetings to surface unresolved tasks carried over from prior sessions in the same series. | Carry-over open-task query specification. | Unfinished tasks from previous meetings linked cleanly for follow-up. |

---

## 6. Acceptance Criteria

- [ ] Granular progress check-ins and blockers recorded chronologically.
- [ ] Meeting and user progress rollups accurately reflect current task states.

---

## 7. Expected Deliverables

- Progress Tracking & Rollup Metrics Specification.

---

## 8. Dependencies

- `ATM-M05-T01` (Task Status Management)
