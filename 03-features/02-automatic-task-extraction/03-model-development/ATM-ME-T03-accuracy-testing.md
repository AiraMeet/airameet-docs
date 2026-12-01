# ATM-ME-T03: Accuracy Testing

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-ME-T03` |
| **2. Task Name** | Accuracy Testing |
| **Module / Area** | Model Development & Evaluation |
| **9. Suggested Assignee Role** | QA / ML Test Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Conduct adversarial, ASR-noise robustness, and regression accuracy testing simulating real Feature 01 ASR transcription errors (punctuation omissions, word substitutions, speaker flips) prior to system integration.

---

## 4. Objectives

- Quantify extraction accuracy degradation under realistic ASR Word Error Rates (10%–20% WER).
- Establish automated accuracy regression gates for CI/CD model updates.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-ME-T03-ST01` | Noisy ASR-Output Robustness Suite | Test extraction models on raw Feature 01 ASR outputs (not only clean human transcripts) to measure real-world accuracy. | Clean vs. ASR-noisy extraction accuracy comparison report. | Accuracy drop on noisy ASR transcripts remains within acceptable tolerance (<= 5% F1 drop). |
| `ATM-ME-T03-ST02` | Adversarial & Edge-Case Accuracy Suite | Test sarcastic remarks, negated commitments ('I will NOT do that'), and code-switching boundary cases. | Adversarial accuracy test suite specification. | Pass rate >= 90% on negation and non-commitment rejection cases. |
| `ATM-ME-T03-ST03` | Regression Gate Threshold Definition | Define automated pass/fail CI thresholds blocking model promotion if any metric regresses below baseline. | Automated accuracy regression gate policy. | Thresholds encoded for Task F1, Owner accuracy, and Deadline normalization. |

---

## 6. Acceptance Criteria

- [ ] Robustness verified on real ASR-transcribed meeting recordings.
- [ ] Zero regressions on golden adversarial test cases.

---

## 7. Expected Deliverables

- ASR Robustness & Adversarial Accuracy Report.
- Model Regression Gate Specification.

---

## 8. Dependencies

- `ATM-ME-T02` (Model Evaluation)
