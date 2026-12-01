# ATM-QD-T03: Model Testing

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-QD-T03` |
| **2. Task Name** | Model Testing |
| **Module / Area** | Quality & Delivery |
| **9. Suggested Assignee Role** | QA / ML Test Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Establish production-readiness model validation gates covering performance under concurrent meeting inference load, output schema compliance, hallucination checks, and reproducible release verification on unseen meeting recordings.

---

## 4. Objectives

- Verify AI extraction service returns strictly valid structured JSON under malformed or long transcript inputs.
- Ensure sustained extraction throughput and bounded GPU memory during peak meeting completions.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-QD-T03-ST01` | Schema Compliance & Malformed Input Stress Tests | Test extraction API with empty transcripts, pure noise, ultra-long 2-hour meetings, and mixed Unicode RTL/LTR strings. | Model resilience and schema fuzz-testing plan. | 0% unhandled exceptions or invalid JSON payloads across 1,000 stress inputs. |
| `ATM-QD-T03-ST02` | Hallucination & Faithfulness Audit | Verify extracted tasks, owners, and dates trace directly to input transcript evidence without fabricated action items. | Faithfulness verification checklist and automated evidence-span check. | 100% of emitted tasks contain verifiable transcript evidence spans. |
| `ATM-QD-T03-ST03` | Concurrent Inference Load Test | Simulate simultaneous end-of-meeting extraction bursts across 20 concurrent meetings, tracking queue depth, p95 latency, and GPU VRAM. | AI service load benchmark specification. | Zero OOM crashes; p95 latency stays within SLA. |

---

## 6. Acceptance Criteria

- [ ] AI service passes schema integrity, faithfulness, and 20-meeting burst concurrency gates.
- [ ] Release sign-off scorecard generated automatically.

---

## 7. Expected Deliverables

- Production Model Quality Gate & Load Test Specification.

---

## 8. Dependencies

- `ATM-ME-T01`
- `ATM-ME-T02`
- `ATM-ME-T03`
