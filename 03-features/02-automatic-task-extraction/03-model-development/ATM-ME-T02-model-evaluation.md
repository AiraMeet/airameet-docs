# ATM-ME-T02: Model Evaluation

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-ME-T02` |
| **2. Task Name** | Model Evaluation |
| **Module / Area** | Model Development & Evaluation |
| **9. Suggested Assignee Role** | ML / Inference Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Benchmark candidate NLP models (zero-shot baselines vs. fine-tuned models/adapters and quantized variants) on accuracy, inference latency, throughput, and GPU VRAM footprint.

---

## 4. Objectives

- Compare baseline vs. fine-tuned models under identical hardware and dataset splits.
- Verify production inference latency and VRAM budgets.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-ME-T02-ST01` | Baseline vs. Fine-Tuned Model Comparison | Establish zero-shot baseline scores and quantify relative improvement after domain adaptation on AiraMeet data. | Comparative model benchmark matrix. | Demonstrates measurable F1 gain over zero-shot baseline. |
| `ATM-ME-T02-ST02` | Latency & GPU Memory Profiling | Measure p50/p95 inference time per transcript window and peak VRAM allocation under concurrent meeting loads. | Hardware performance profile report. | Meets target batch/streaming latency and fits within provisioned GPU VRAM. |
| `ATM-ME-T02-ST03` | Model Artifact Selection & Versioning | Select the best-performing model configuration and define immutable model registry metadata and SHA256 checksums. | Model release scorecard and versioning manifest. | Selected model artifact passes all quantitative accuracy and latency gates. |

---

## 6. Acceptance Criteria

- [ ] Selected model meets both F1 accuracy and p95 latency/VRAM constraints.
- [ ] Reproducible model benchmark report documented.

---

## 7. Expected Deliverables

- Model Benchmark & Hardware Profiling Report.
- Model Selection Sign-Off Manifest.

---

## 8. Dependencies

- `ATM-ME-T01` (Extraction Evaluation)
