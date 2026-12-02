# NLD-M03-T02: Ambiguity, Granularity & Abstention

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-M03-T02` |
| **2. Task Name** | Ambiguity, Granularity & Abstention |
| **Module / Area** | Module 03: Contextual Date Resolution |
| **9. Suggested Assignee Role** | NLP / Product Analyst |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Define statuses and granularity so the system can represent partial, competing, or unavailable temporal interpretations without false precision.

---

## 4. Objectives

- Separate detection confidence from resolution confidence.
- Define resolved, ambiguous, unresolved, and review-needed states.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-M03-T02-ST01` | Status & Granularity Taxonomy | Define status and precision fields for date-only, time, range, and partial dates. | Status/granularity schema. | Each state has machine-readable meaning and transition conditions. |
| `NLD-M03-T02-ST02` | Abstention Rules | Define when to return alternatives, unresolved, or human review. | Abstention decision table. | Insufficient evidence never produces a fabricated exact date/time. |
| `NLD-M03-T02-ST03` | Confidence Dimensions | Specify independently interpretable confidence components. | Confidence semantics. | Scores have documented meaning and calibration plan; no unsupported precision claim. |

---

## 6. Acceptance Criteria

- [ ] [ ] Ambiguous and unresolved are distinguishable.
- [ ] [ ] Date-only expressions remain date-only.
- [ ] [ ] Human review trigger is explicit and testable.

---

## 7. Expected Deliverables

- Ambiguity, Granularity & Confidence Specification.

---

## 8. Dependencies

- NLD-M03-T01
- NLD-PD-T01
