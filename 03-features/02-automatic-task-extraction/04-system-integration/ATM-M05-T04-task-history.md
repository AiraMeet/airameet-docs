# ATM-M05-T04: Task History

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M05-T04` |
| **2. Task Name** | Task History |
| **Module / Area** | Module 05: Task Tracking & Status Management |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `Medium` |

---

## 3. Description

Build an immutable, append-only audit trail (`TaskHistory`) recording every lifecycle event (creation from AI extraction, manual edits, assignments, reassignments, status shifts, deadline extensions, and overdue alerts) with actor attribution.

---

## 4. Objectives

- Provide complete accountability and traceability from spoken meeting quote to final completion.
- Expose chronological task timeline APIs for frontend activity drawers.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M05-T04-ST01` | Append-Only Audit Event Schema | Design `TaskHistoryEntry` entity capturing `EventType`, `ActorUserId` (`System/AI` vs `User`), `FieldName`, `OldValue`, `NewValue`, and `OccurredAtUtc`. | Immutable audit table schema and EF Core interceptor/handler design. | History records are strictly insert-only; updates/deletes disallowed at application layer. |
| `ATM-M05-T04-ST02` | Domain Event Audit Subscribers | Wire MediatR notification handlers for all task mutation commands so history entries persist within the same unit of work. | Audit event coverage matrix mapping every mutation to a history event. | 100% of task state, assignee, deadline, and description mutations generate audit rows. |
| `ATM-M05-T04-ST03` | Timeline Query & Evidence Linking Endpoint | Define `GET /api/tasks/{id}/history` returning chronological timeline items with actor profiles and original transcript jump-links. | Task history REST endpoint contract. | Returns paginated chronological events ordered by `OccurredAtUtc`. |

---

## 6. Acceptance Criteria

- [ ] Zero unlogged mutations across assignment, deadline, and status fields.
- [ ] Audit timeline queryable in < 100ms per task.

---

## 7. Expected Deliverables

- Task Audit History Schema & Timeline API Specification.

---

## 8. Dependencies

- `ATM-M04-T03`
- `ATM-M05-T01`
