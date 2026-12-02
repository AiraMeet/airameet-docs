# NLD-PD-T03: Use Cases

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-PD-T03` |
| **2. Task Name** | Use Cases |
| **Module / Area** | Planning & Design |
| **9. Suggested Assignee Role** | Systems Architect / Business Analyst |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Specify actor and system interactions for the temporal pipeline and human confirmation.

---

## 4. Objectives

- Define successful and alternate flows for resolution.
- Capture unavailable context and uncertain task association.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-PD-T03-ST01` | Primary Use Cases | Specify detect, resolve, associate, and emit record flows. | Use-case specifications. | Each use case defines preconditions, trigger, main flow, and postconditions. |
| `NLD-PD-T03-ST02` | Alternate & Failure Flows | Specify missing meeting date/timezone, ambiguous phrase, no task link, and correction flows. | Alternate-flow catalog. | Every failure flow abstains safely and retains source traceability. |
| `NLD-PD-T03-ST03` | Review & Correction Use Cases | Define human confirmation and correction outcomes. | Review workflow use cases. | Confirmed changes are attributable and superseded interpretations remain traceable. |

---

## 6. Acceptance Criteria

- [ ] [ ] Use cases cover ST01–ST04.
- [ ] [ ] Feature 03 never creates or edits task identity as a substitute for Feature 02.

---

## 7. Expected Deliverables

- Use Case Catalog with alternate flows.

---

## 8. Dependencies

- NLD-PD-T01
- NLD-PD-T02
