# ATM-M04-T04: Assignment Validation

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M04-T04` |
| **2. Task Name** | Assignment Validation |
| **Module / Area** | Module 04: User Assignment & Task Management |
| **9. Suggested Assignee Role** | Backend Security Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Enforce authorization policies, membership validation, account status checks, and business invariants before any automatic or manual task assignment is committed.

---

## 4. Objectives

- Ensure tasks can only be assigned to active, valid users authorized within the meeting/organization.
- Enforce RBAC permissions specifying who may assign, reassign, or unassign tasks.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M04-T04-ST01` | Assignee Eligibility & Membership Checks | Validate that target user exists, is active/non-deleted, and belongs to the meeting or authorized workspace. | FluentValidation and domain invariant ruleset. | Rejects assignment to deactivated or external unauthorized users with HTTP 400/403. |
| `ATM-M04-T04-ST02` | Role-Based Assignment Authorization Matrix | Enforce policy rules: Host/Co-Host can assign/reassign any meeting task; Participants can claim unassigned tasks or reassign their own tasks. | ASP.NET Core `AuthorizationHandler` policy specification. | Unauthorized callers consistently receive HTTP 403 Forbidden. |
| `ATM-M04-T04-ST03` | Terminal-State & Concurrency Guard | Block reassignment of `Completed` or `Archived` tasks and enforce optimistic concurrency tokens (`RowVersion`) on simultaneous edits. | Concurrency conflict (`HTTP 409 Conflict`) and state guard specification. | Zero lost updates when Host and Participant edit the same task concurrently. |

---

## 6. Acceptance Criteria

- [ ] 100% of assignment operations pass RBAC, user eligibility, and state invariant checks.
- [ ] Concurrent modification conflicts handled cleanly with HTTP 409.

---

## 7. Expected Deliverables

- Assignment Validation & Authorization Policy Matrix.

---

## 8. Dependencies

- `ATM-M04-T03` (Manual Assignment and Reassignment)
