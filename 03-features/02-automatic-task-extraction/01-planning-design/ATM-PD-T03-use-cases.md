# ATM-PD-T03: Use Cases

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-PD-T03` |
| **2. Task Name** | Use Cases |
| **Module / Area** | Planning & Design |
| **9. Suggested Assignee Role** | Systems Architect / Business Analyst |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Specify detailed system use cases describing actors, preconditions, main success flows, alternative paths, and exception flows for automated extraction, human-in-the-loop assignment, status lifecycle transitions, and notification dispatch.

---

## 4. Objectives

- Document step-by-step actor-system interactions for all critical operational paths.
- Define exception and fallback flows when AI confidence is low or user matching is ambiguous.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-PD-T03-ST01` | Post-Meeting & Near-Real-Time Extraction Use Cases | Detail preconditions, main flows, and exception paths for extracting tasks, owners, and commitments from meeting transcripts. | Use Case specifications `UC-01` through `UC-04`. | Includes confidence-threshold fallback to 'Needs Review' state. |
| `ATM-PD-T03-ST02` | Assignment & Reassignment Use Cases | Detail flows for automatic speaker/mention resolution, manual assignment, and host reassignment with authorization checks. | Use Case specifications `UC-05` through `UC-07`. | Covers unmatched guest speaker fallback and RBAC rejection flows. |
| `ATM-PD-T03-ST03` | Tracking, Overdue Escalation & Reporting Use Cases | Detail flows for task status transition, overdue job detection, reminder notifications, and activity report generation. | Use Case specifications `UC-08` through `UC-10`. | All state transitions, audit logs, and failure recovery steps documented. |

---

## 6. Acceptance Criteria

- [ ] Every use case defines Actor, Preconditions, Trigger, Main Flow, Alternative Flows, Exception Flows, and Postconditions.
- [ ] Zero conflicting state transitions across use cases.

---

## 7. Expected Deliverables

- Comprehensive Use Case Specification Set (`UC-01`–`UC-10`).

---

## 8. Dependencies

- `ATM-PD-T01` (Feature Requirements)
- `ATM-PD-T02` (User Stories)
