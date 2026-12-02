# NLD-M01-T01: Temporal Expression Detection

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-M01-T01` |
| **2. Task Name** | Temporal Expression Detection |
| **Module / Area** | Module 01: Temporal Expression Detection |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Detect explicit, relative, and contextual temporal spans in Arabic, English, and code-switched transcripts while retaining exact provenance.

---

## 4. Objectives

- Identify expression boundaries robustly in colloquial and formal language.
- Preserve segment, offsets, timestamps, and speaker reference.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-M01-T01-ST01` | Span Taxonomy & Detection Rules | Specify span boundary policy for composite expressions and corrections. | Detection rules and examples. | Guidelines cover Arabic digits, Arabic-Indic digits, punctuation, and mixed-script spans. |
| `NLD-M01-T01-ST02` | Detection Model/Rule Evaluation | Evaluate candidates against adjudicated span labels. | Detection benchmark report. | Report precision, recall, and F1 by language and expression type. |
| `NLD-M01-T01-ST03` | Provenance Output | Define source references and behavior when offsets are unavailable. | Detection output schema. | Every candidate links to a source segment; unavailable offsets remain null, not inferred. |

---

## 6. Acceptance Criteria

- [ ] [ ] Detection preserves raw expression exactly.
- [ ] [ ] Detection output includes stable segment reference and available location data.
- [ ] [ ] False positives on historical/meeting references are represented for role classification, not silently discarded.

---

## 7. Expected Deliverables

- Temporal Span Detection Specification and Output Schema.

---

## 8. Dependencies

- NLD-DE-T02
- Feature 01 Transcript Contract
