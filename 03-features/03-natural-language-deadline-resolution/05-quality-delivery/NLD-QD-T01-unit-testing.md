# NLD-QD-T01: Unit & Deterministic Resolution Testing

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-QD-T01` |
| **2. Task Name** | Unit & Deterministic Resolution Testing |
| **Module / Area** | Quality & Delivery |
| **9. Suggested Assignee Role** | QA / AI Developers |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Specify unit tests for span metadata, temporal policy rules, date arithmetic, timezone boundaries, corrections, and abstention.

---

## 4. Objectives

- Cover deterministic resolver rules independently of model behavior.
- Use approved policy examples as fixtures.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-QD-T01-ST01` | Date/Timezone Test Matrix | Cover relative dates, weekdays, month/year boundaries, offsets, and DST where applicable. | Deterministic test cases. | Every approved policy rule has at least one positive and one boundary case. |
| `NLD-QD-T01-ST02` | Provenance & Schema Tests | Check raw span, offsets, null handling, and status validity. | Schema/unit test matrix. | Missing metadata is never substituted from machine clock or defaults. |
| `NLD-QD-T01-ST03` | Correction & Abstention Tests | Check explicit corrections and ambiguous/unresolvable examples. | Correction/abstention suite. | Unsupported exact date/time output fails acceptance. |

---

## 6. Acceptance Criteria

- [ ] [ ] Test fixtures are tied to approved interpretation policy.
- [ ] [ ] Timezone/date-only/ambiguous branches are covered.

---

## 7. Expected Deliverables

- Unit Test Specification and Deterministic Fixture Catalog.

---

## 8. Dependencies

- NLD-PD-T01
- NLD-M03-T01
- NLD-M03-T02
