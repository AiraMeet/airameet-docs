# ATM-M04-T02: Task Assignment

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M04-T02` |
| **2. Task Name** | Task Assignment |
| **Module / Area** | Module 04: User Assignment & Task Management |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Implement automatic and confirmation-based assignment workflows linking resolved users to extracted tasks, supporting single-owner, multi-assignee/collaborator, and unassigned queue states.

---

## 4. Objectives

- Persist validated task assignments with attribution metadata (`AutoAssigned` vs `Confirmed`).
- Emit domain events (`TaskAssignedEvent`) to trigger audit logging and notifications.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M04-T02-ST01` | Auto-Assignment Confidence Threshold Rules | Specify exact confidence thresholds separating immediate `AutoAssigned` tasks from `SuggestedAssignee` awaiting host approval. | Assignment confidence threshold policy table. | Policy configurable per workspace/meeting setting. |
| `ATM-M04-T02-ST02` | Assignment Persistence & Domain Event Dispatch | Design MediatR command `AssignTaskCommand` persisting `AssigneeId`, `AssignedBy`, `AssignedAtUtc`, and publishing `TaskAssignedDomainEvent`. | Command handler and domain event contract. | Atomic transaction commits both assignment and history audit entry. |
| `ATM-M04-T02-ST03` | Unassigned Triage Queue Handling | Route tasks lacking a clear owner into a dedicated 'Unassigned Action Items' queue visible to the Meeting Host and Co-Hosts. | Unassigned queue query specification. | Zero extracted tasks dropped solely because an assignee was unrecognized. |

---

## 6. Acceptance Criteria

- [ ] Every assigned task triggers an audit record and notification event.
- [ ] Unassigned tasks remain discoverable in meeting triage view.

---

## 7. Expected Deliverables

- Task Assignment Workflow & Domain Event Specification.

---

## 8. Dependencies

- `ATM-M04-T01` (User Matching)
