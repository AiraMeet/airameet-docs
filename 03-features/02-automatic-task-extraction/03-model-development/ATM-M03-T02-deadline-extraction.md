# ATM-M03-T02: Deadline Extraction

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M03-T02` |
| **2. Task Name** | Deadline Extraction |
| **Module / Area** | Module 03: Commitment & Deadline Extraction |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Extract explicit, relative, and event-anchored temporal deadline expressions from meeting dialogue (e.g., 'by Friday 5 PM', 'بكرة الضهر', 'قبل السبرنت الجاي', 'end of day').

---

## 4. Objectives

- Identify exact temporal text spans associated with tasks and commitments.
- Distinguish due-date constraints from historical dates or meeting scheduling mentions.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M03-T02-ST01` | Temporal Expression NER (Arabic & English) | Design temporal entity recognition supporting Gregorian dates, weekdays, times of day, and Egyptian Arabic relative phrases ('بكرة', 'بعد بكرة', 'الأسبوع الجاي'). | Bilingual temporal span extraction specification. | Recognizes both explicit dates and colloquial relative time expressions. |
| `ATM-M03-T02-ST02` | Deadline vs. Non-Deadline Disambiguation | Filter out non-deadline timestamps (past events, durations like 'takes 2 hours') so only target due dates attach to tasks. | Relation classification specification (`IsDeadlineOf`). | Precision >= 0.85 on distinguishing due dates from duration/past dates. |
| `ATM-M03-T02-ST03` | Event-Anchored Deadline Flagging | Identify milestone-anchored deadlines lacking calendar dates (e.g., 'before the demo') and mark as `RelativeMilestone`. | Milestone-anchored deadline representation schema. | Preserves raw phrase for user date confirmation when calendar date is unknown. |

---

## 6. Acceptance Criteria

- [ ] Deadline span extraction F1 >= 0.84 on bilingual test corpus.
- [ ] Clean separation between task due dates and general temporal mentions.

---

## 7. Expected Deliverables

- Bilingual Deadline Span Extraction Specification.

---

## 8. Dependencies

- `ATM-M01-T01` (Task Detection)
- `ATM-M03-T01` (Commitment Detection)
