# NLD-M03-T01: Contextual Date & Time Resolution

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-M03-T01` |
| **2. Task Name** | Contextual Date & Time Resolution |
| **Module / Area** | Module 03: Contextual Date Resolution |
| **9. Suggested Assignee Role** | NLP / Backend Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Resolve supported temporal expressions using the actual meeting date and explicit timezone/context, preserving date/time granularity.

---

## 4. Objectives

- Specify deterministic date arithmetic and supported anchors.
- Handle timezone conversion without relying on host-local settings.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-M03-T01-ST01` | Reference Date & Timezone Contract | Define required meeting date/timezone inputs and missing-input behavior. | Resolver input contract. | Missing reference date or timezone produces unresolved/ambiguous as policy dictates; no system clock substitution. |
| `NLD-M03-T01-ST02` | Relative & Calendar Expression Rules | Specify `بكرة`, `بعد يومين`, weekdays, month expressions, and explicit dates. | Temporal rule matrix. | Each rule states required anchor, output granularity, and ambiguity behavior. |
| `NLD-M03-T01-ST03` | Contextual Anchor Resolution | Specify `قبل الميتينج الجاي` and similar anchors. | Context anchor contract. | Resolution requires an explicit upstream anchor; missing next-meeting metadata remains unresolved. |
| `NLD-M03-T01-ST04` | Timezone & Boundary Cases | Specify local date conversion, offset, daylight-saving handling where applicable. | Timezone test vectors. | All deterministic vectors produce expected local date and offset. |

---

## 6. Acceptance Criteria

- [ ] [ ] Meeting date, not execution date, is the reference for relative expressions.
- [ ] [ ] No default timezone or invented time is added without approved policy.
- [ ] [ ] Exact output is emitted only when all required context is present.

---

## 7. Expected Deliverables

- Contextual Resolution Rules and Deterministic Test Vectors.

---

## 8. Dependencies

- NLD-PD-T04
- NLD-DE-T02
- Feature 01 Meeting Metadata
