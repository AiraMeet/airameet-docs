# ATM-ME-T01: Extraction Evaluation

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-ME-T01` |
| **2. Task Name** | Extraction Evaluation |
| **Module / Area** | Model Development & Evaluation |
| **9. Suggested Assignee Role** | NLP Evaluation Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Design and execute end-to-end extraction evaluation metrics measuring joint extraction quality across Task Span F1, Responsibility Attribution Accuracy, and Deadline Normalization Accuracy on bilingual meeting transcripts.

---

## 4. Objectives

- Define strict and relaxed span-matching evaluation protocols.
- Measure joint tuple accuracy `(Task, Owner, Deadline)` across Arabic, English, and code-switched segments.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-ME-T01-ST01` | Joint Extraction Metric Definitions | Formalize precision, recall, F1 (exact and token-overlap >= 0.7), and end-to-end tuple match metrics. | Extraction Evaluation Protocol specification. | All three extraction dimensions scored both individually and jointly. |
| `ATM-ME-T01-ST02` | Language-Stratified Extraction Benchmark | Evaluate extraction performance separately across Egyptian Arabic, English, and mixed code-switching dialogues. | Stratified extraction evaluation scorecard template. | Identifies any accuracy gap between pure English and colloquial Arabic. |
| `ATM-ME-T01-ST03` | Error Taxonomy & Failure Mode Report | Categorize extraction errors (missed implicit tasks, wrong owner, misparsed relative dates) for iterative refinement. | Structured Extraction Error Analysis Report. | Top failure modes ranked by impact with remediation actions. |

---

## 6. Acceptance Criteria

- [ ] Joint extraction evaluation harness runs reproducibly on `test` split.
- [ ] Detailed language-stratified scorecard and error taxonomy produced.

---

## 7. Expected Deliverables

- Extraction Evaluation Protocol & Stratified Scorecard.

---

## 8. Dependencies

- `ATM-M01-T04`
- `ATM-M02-T04`
- `ATM-M03-T04`
