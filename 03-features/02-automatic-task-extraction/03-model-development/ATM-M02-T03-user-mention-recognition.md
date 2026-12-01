# ATM-M02-T03: User Mention Recognition

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M02-T03` |
| **2. Task Name** | User Mention Recognition |
| **Module / Area** | Module 02: Responsibility Extraction |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Detect explicit person names, team roles, and `@mentions` in Arabic and Latin scripts (including transliterated English/Arabic names like 'أحمد' / 'Ahmed', 'مؤمن' / 'Moamen') via bilingual Named Entity Recognition (NER) and phonetic fuzzy matching.

---

## 4. Objectives

- Extract person entity spans across Arabic and English text.
- Normalize transliterated name variants against meeting participant rosters.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M02-T03-ST01` | Bilingual Person NER Pipeline | Design NER extraction targeting `PER` entities and vocative constructions ('يا كريم', 'Hey Sarah') in transcript text. | Bilingual Person NER specification. | Captures vocatives and inline name mentions across both scripts. |
| `ATM-M02-T03-ST02` | Cross-Script Transliteration & Alias Normalization | Design Arabic-Latin phonetic normalization (e.g., mapping ASR variations 'يوسف'/'Youssef'/'Yusef') against the room's participant list. | Phonetic/transliteration matching specification. | Handles common Egyptian Arabic spelling variations of participant names. |
| `ATM-M02-T03-ST03` | Role & Team Reference Flagging | Identify non-individual mentions ('backend team', 'فريق الـ QA') and tag them as `RoleMention` instead of a single user. | Entity type distinction (`PersonMention` vs `RoleMention`). | Role mentions flagged for manual assignee selection in Module 04. |

---

## 6. Acceptance Criteria

- [ ] Person mention recall >= 0.88 on bilingual transcripts.
- [ ] Transliterated Arabic/English names successfully normalized for roster matching.

---

## 7. Expected Deliverables

- Bilingual Mention Recognition & Transliteration Matching Spec.

---

## 8. Dependencies

- `ATM-M02-T01` (Speaker Identification)
