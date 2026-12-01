# ATM-M04-T03: Manual Assignment and Reassignment

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M04-T03` |
| **2. Task Name** | Manual Assignment and Reassignment |
| **Module / Area** | Module 04: User Assignment & Task Management |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Provide APIs and business rules enabling Meeting Hosts, Co-Hosts, or current assignees to manually assign unassigned tasks, accept/reject AI suggestions, or reassign tasks to another user with optional reassignment rationale.

---

## 4. Objectives

- Support seamless human-in-the-loop correction of AI-suggested ownership.
- Notify both previous and new assignees upon reassignment and log the change.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M04-T03-ST01` | Manual Assignment & Suggestion Confirmation API | Define `POST /api/tasks/{id}/assign` and `POST /api/tasks/{id}/confirm-suggestion` endpoints accepting target `assigneeUserId`. | API endpoint specification for manual assignment and confirmation. | Updates assignment source to `Manual` or `Confirmed`. |
| `ATM-M04-T03-ST02` | Reassignment Workflow & Rationale Capture | Define `POST /api/tasks/{id}/reassign` capturing `previousAssigneeId`, `newAssigneeId`, `reassignedByUserId`, and optional `reason`. | Reassignment command contract and transition rules. | Prevents no-op reassignment to the identical active assignee. |
| `ATM-M04-T03-ST03` | Bulk Assignment Operations | Support post-meeting host review where multiple suggested tasks are confirmed or assigned in a single batch API call. | Batch assignment endpoint specification (`POST /api/meetings/{id}/tasks/batch-assign`). | Executes transactionally with per-item validation feedback. |

---

## 6. Acceptance Criteria

- [ ] Manual assignment/reassignment updates ownership atomically with complete audit trail.
- [ ] Previous and new owners receive appropriate reassignment events.

---

## 7. Expected Deliverables

- Manual Assignment, Batch Confirmation & Reassignment API Spec.

---

## 8. Dependencies

- `ATM-M04-T02` (Task Assignment)
