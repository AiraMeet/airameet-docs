# ATM-M01-T01: Task Detection

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M01-T01` |
| **2. Task Name** | Task Detection |
| **Module / Area** | Module 01: Task & Action Item Detection |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Design and develop the core NLP detection capability to classify transcript utterances and multi-turn dialogue segments into actionable vs. non-actionable statements across Egyptian Arabic, English, and code-switched conversations.

---

## 4. Objectives

- Distinguish genuine tasks from casual chatter, rhetorical questions, and informational updates.
- Produce calibrated confidence scores for downstream review thresholds.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M01-T01-ST01` | Candidate Model Architecture Selection | Evaluate multilingual encoder classifiers (e.g., XLM-RoBERTa / AraBERT) vs. instruction-tuned LLM extraction for Egyptian Arabic + English task detection. | Model selection ADR comparing F1, latency, and VRAM trade-offs. | Selected primary and fallback detection architecture documented with benchmarks. |
| `ATM-M01-T01-ST02` | Context-Windowed Task Classifier Pipeline | Design the sequence-classification pipeline ingesting target utterance plus preceding/following dialogue turns for disambiguation. | Pipeline architecture specification for context-aware task detection. | Handles multi-turn ellipsis (e.g., 'Yeah, I'll handle that') via prior turn context. |
| `ATM-M01-T01-ST03` | Confidence Calibration & Threshold Tuning | Calibrate softmax/logit probabilities on the validation split and set operating thresholds for auto-accept vs. 'Needs Review'. | Precision-Recall curve analysis and optimal threshold configuration. | Validation threshold maximizes F1 while keeping false positives below target rate. |

---

## 6. Acceptance Criteria

- [ ] Achieves Task Detection F1 >= 0.85 on held-out bilingual evaluation meetings.
- [ ] Outputs deterministic JSON payload with binary label, confidence score, and source segment ID.

---

## 7. Expected Deliverables

- Task Detection Model Architecture Specification.
- Threshold Calibration Report.

---

## 8. Dependencies

- `ATM-DE-T02` (Gold Dataset)
- `ATM-PD-T04` (System Workflow)
