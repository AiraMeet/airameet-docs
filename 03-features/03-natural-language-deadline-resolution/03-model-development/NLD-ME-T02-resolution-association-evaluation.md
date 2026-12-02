# NLD-ME-T02: Resolution & Association Evaluation

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-ME-T02` |
| **2. Task Name** | Resolution & Association Evaluation |
| **Module / Area** | Model Development & Evaluation |
| **9. Suggested Assignee Role** | NLP Evaluation Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Evaluate normalized temporal values, task links, corrections, and safe abstention against adjudicated annotations.

---

## 4. Objectives

- Measure exact date/time correctness only on resolvable cases.
- Track false precision and association error.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-ME-T02-ST01` | Resolution Scoring | Define exact date, date-time, timezone, and granularity metrics. | Resolution metric protocol. | Date-only and date-time cases are scored separately. |
| `NLD-ME-T02-ST02` | Association Scoring | Define correct task link, unassociated, and multi-milestone metrics. | Association scorecard. | Incorrect links and abstentions are separately reported. |
| `NLD-ME-T02-ST03` | Abstention Safety Evaluation | Measure unsupported exact outputs on ambiguous/unresolvable cases. | Safety evaluation report. | Fabricated exact-value rate is explicitly reported. |

---

## 6. Acceptance Criteria

- [ ] [ ] Metrics are stratified by expression class and language.
- [ ] [ ] Ambiguous/unresolvable cases are evaluated for abstention behavior.

---

## 7. Expected Deliverables

- Resolution & Association Scorecard.

---

## 8. Dependencies

- NLD-DE-T02
- NLD-M03-T01
- NLD-M04-T01
