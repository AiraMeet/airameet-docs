# NLD-M04-T02: Deadline Correction & Validation

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-M04-T02` |
| **2. Task Name** | Deadline Correction & Validation |
| **Module / Area** | Module 04: Deadline Association & Validation |
| **9. Suggested Assignee Role** | NLP / Backend Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Represent in-meeting corrections and validate deadline records without discarding original evidence.

---

## 4. Objectives

- Resolve explicit self-corrections such as “Thursday, no, Friday”.
- Retain prior interpretation and correction provenance.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-M04-T02-ST01` | Correction Span Detection | Specify correction markers and corrected span relation. | Correction annotation rules. | Arabic, English, and mixed-language correction examples are covered. |
| `NLD-M04-T02-ST02` | Precedence & Supersession | Define corrected/current and superseded record states. | Correction state-transition rules. | Current value is unambiguous when correction cue is explicit; original remains auditable. |
| `NLD-M04-T02-ST03` | Validation Rules | Define consistency checks across date/time, timezone, task link, and source. | Validation matrix. | Invalid/missing fields are rejected or flagged, never silently filled. |

---

## 6. Acceptance Criteria

- [ ] [ ] Explicit corrections produce linked records with source provenance.
- [ ] [ ] Non-explicit disagreement is flagged rather than force-resolved.

---

## 7. Expected Deliverables

- Correction & Validation Specification.

---

## 8. Dependencies

- NLD-M01-T01
- NLD-M03-T02
- NLD-M04-T01
