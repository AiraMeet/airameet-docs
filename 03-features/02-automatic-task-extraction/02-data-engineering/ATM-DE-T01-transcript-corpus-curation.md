# ATM-DE-T01: Transcript Corpus Curation & Preprocessing

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-DE-T01` |
| **2. Task Name** | Transcript Corpus Curation & Preprocessing |
| **Module / Area** | Data Engineering |
| **9. Suggested Assignee Role** | Data / NLP Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Prepare and preprocess bilingual meeting transcript datasets (Egyptian Arabic, English, and code-switched dialogues) with speaker turns and millisecond timestamps for training and evaluating extraction models without data leakage.

---

## 4. Objectives

- Ingest multi-turn meeting transcripts preserving speaker boundaries and temporal order.
- Normalize Arabic/English text while retaining temporal expressions, pronouns, and mentions.
- Build leak-free meeting-grouped train/validation/test splits.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-DE-T01-ST01` | Transcript Schema & Context Windowing | Design sliding conversation-context window formatter (e.g., 5–10 utterances with speaker tags) preserving cross-turn context. | Context-windowed JSONL preprocessing specification. | Speaker IDs, timestamps, and meeting IDs preserved across every context window. |
| `ATM-DE-T01-ST02` | Bilingual Text Cleaning & PII Redaction | Clean transcript noise and fillers while preserving date/time phrases, imperative verbs, and `@mentions`; redact sensitive PII. | Preprocessing ruleset and PII masking checklist. | Zero distortion of temporal markers or English technical terms. |
| `ATM-DE-T01-ST03` | Meeting-Grouped Dataset Splitting | Define deterministic 70/15/15 split grouped strictly by `meeting_id` to prevent cross-split context leakage. | Split manifest policy and distribution statistics targets. | Zero meeting ID overlap between train, validation, and test partitions. |

---

## 6. Acceptance Criteria

- [ ] Preprocessing preserves speaker attribution and original timestamps for evidence linking.
- [ ] Zero data leakage across training, validation, and held-out test meetings.

---

## 7. Expected Deliverables

- Transcript Preprocessing & Splitting Pipeline Specification.
- Corpus Quality & Split Statistics Report template.

---

## 8. Dependencies

- `ATM-PD-T01` (Feature Requirements)
