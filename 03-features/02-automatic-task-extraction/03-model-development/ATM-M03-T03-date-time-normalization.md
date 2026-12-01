# ATM-M03-T03: Date & Time Normalization

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M03-T03` |
| **2. Task Name** | Date & Time Normalization |
| **Module / Area** | Module 03: Commitment & Deadline Extraction |
| **9. Suggested Assignee Role** | NLP / Backend Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Resolve extracted natural-language deadline strings into standardized ISO-8601 UTC timestamps anchored to the meeting's reference timestamp and host timezone (e.g., `Africa/Cairo`).

---

## 4. Objectives

- Convert relative phrases ('tomorrow', 'بكرة', 'next Monday', 'EOD') deterministically using meeting reference time.
- Handle default end-of-workday times when only a date is mentioned, and preserve timezone offsets.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M03-T03-ST01` | Reference Time & Timezone Anchoring | Anchor relative date resolution to `meeting_start_utc` combined with user/room IANA timezone (`Africa/Cairo` default). | Timezone-aware temporal resolution algorithm spec. | Zero off-by-one day errors around midnight UTC transitions. |
| `ATM-M03-T03-ST02` | Bilingual Temporal Parser Rules | Specify normalization rules (e.g., `dateparser` + custom Egyptian Arabic calendar grammar) mapping phrases to ISO-8601. | Normalized parsing rules table covering 40+ Arabic/English phrases. | Deterministically resolves weekdays ('الخميس الجاي'), 'EOD' (17:00 local), and 'EOW'. |
| `ATM-M03-T03-ST03` | Ambiguity & Precision Granularity Metadata | Attach granularity (`ExactDateTime`, `DateOnly`, `WeekGranularity`, `Unresolved`) to each normalized deadline. | Normalized deadline payload with granularity and confidence fields. | Enables UI to highlight approximate dates for optional user refinement. |

---

## 6. Acceptance Criteria

- [ ] Normalization exact-match accuracy >= 0.90 on unambiguous relative and explicit dates.
- [ ] All normalized outputs conform to ISO-8601 UTC format.

---

## 7. Expected Deliverables

- ISO-8601 Date & Time Normalization Specification.
- Bilingual Temporal Parsing Rule Matrix.

---

## 8. Dependencies

- `ATM-M03-T02` (Deadline Extraction)
