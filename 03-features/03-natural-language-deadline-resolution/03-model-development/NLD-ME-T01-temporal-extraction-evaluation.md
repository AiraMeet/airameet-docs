# NLD-ME-T01: Temporal Extraction Evaluation

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-ME-T01` |
| **2. Task Name** | Temporal Extraction Evaluation |
| **Module / Area** | Model Development & Evaluation |
| **9. Suggested Assignee Role** | NLP Evaluation Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Define and run evaluation for temporal span detection and temporal-role classification.

---

## 4. Objectives

- Measure performance per language and expression type.
- Establish baseline before approving release gates.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-ME-T01-ST01` | Metric Protocol | Define exact and overlap span matching plus role metrics. | Evaluation protocol. | Metric definitions are reproducible and versioned. |
| `NLD-ME-T01-ST02` | Stratified Benchmark | Score Egyptian Arabic, MSA, English, and code-switch where sample sizes allow. | Stratified scorecard. | Small strata are marked insufficient rather than over-interpreted. |
| `NLD-ME-T01-ST03` | Error Analysis | Classify misses, false spans, and role confusions. | Error taxonomy report. | Report includes examples, impact, and corrective action candidates. |

---

## 6. Acceptance Criteria

- [ ] [ ] Results include precision, recall, F1, and dataset/model version.
- [ ] [ ] Baseline and confidence intervals/sample counts are reported.

---

## 7. Expected Deliverables

- Temporal Extraction Evaluation Protocol & Scorecard.

---

## 8. Dependencies

- NLD-DE-T02
- NLD-M01-T01
- NLD-M02-T01
