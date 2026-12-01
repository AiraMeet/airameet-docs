# ATM-M03-T04: Commitment Classification

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M03-T04` |
| **2. Task Name** | Commitment Classification |
| **Module / Area** | Module 03: Commitment & Deadline Extraction |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Medium` |

---

## 3. Description

Classify extracted commitments by certainty level (`Firm`, `Conditional`, `Tentative`) and commitment type (`Deliverable`, `DecisionFollowUp`, `Approval`, `Investigation`) to help teams prioritize confirmed obligations.

---

## 4. Objectives

- Differentiate firm binding commitments from conditional ('if the client approves...') or tentative promises.
- Categorize commitment nature for downstream filtering and summary reporting.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M03-T04-ST01` | Commitment Certainty & Type Taxonomy | Define classification labels for certainty (`Firm`, `Conditional`, `Tentative`) and type (`Deliverable`, `Review`, `Investigation`, `DecisionFollowUp`). | Commitment classification taxonomy specification. | Taxonomy maps cleanly to database enum columns and UI badges. |
| `ATM-M03-T04-ST02` | Conditional Clause Detection | Detect conditional antecedents ('لو الـ API خلص', 'assuming QA passes') to classify conditional commitments accurately. | Conditional commitment extraction rules and condition-text field. | Extracts both the commitment and its dependency condition. |
| `ATM-M03-T04-ST03` | Classifier Evaluation & Confidence Scoring | Define scoring rules and thresholds ensuring high precision on `Firm` commitments. | Classification threshold and scoring criteria. | Macro-F1 >= 0.78 on commitment certainty classification. |

---

## 6. Acceptance Criteria

- [ ] Commitment certainty and type classification integrated into unified AI extraction output.
- [ ] Conditional commitments preserve prerequisite conditions.

---

## 7. Expected Deliverables

- Commitment Classification & Condition Extraction Spec.

---

## 8. Dependencies

- `ATM-M03-T01` (Commitment Detection)
- `ATM-M03-T03` (Date & Time Normalization)
