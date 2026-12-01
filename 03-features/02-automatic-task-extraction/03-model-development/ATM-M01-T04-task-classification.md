# ATM-M01-T04: Task Classification

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M01-T04` |
| **2. Task Name** | Task Classification |
| **Module / Area** | Module 01: Task & Action Item Detection |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Medium` |

---

## 3. Description

Classify extracted tasks by operational category (e.g., Engineering/Development, Bug Fix, Documentation, Design, Follow-Up/Research, Meeting/Coordination) and inferred urgency level.

---

## 4. Objectives

- Assign structured category taxonomy labels to enable filtering and reporting.
- Infer preliminary priority/urgency cues from spoken phrasing (e.g., 'urgent', 'ضروري النهارده').

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M01-T04-ST01` | Task Taxonomy & Label Schema | Define fixed category enum and urgency cue taxonomy aligned with SQL Server domain models. | Canonical task category and priority taxonomy specification. | Covers all primary software/team meeting action types with 'General' fallback. |
| `ATM-M01-T04-ST02` | Multi-Class Classifier Design | Design lightweight classification head / zero-shot classifier predicting category and urgency with probability scores. | Classification model design and feature specification. | Achieves macro-F1 >= 0.80 on validation set across all primary categories. |
| `ATM-M01-T04-ST03` | Confidence Fallback & Override Rules | Ensure low-confidence predictions default to `General` / `Medium` priority and remain editable by users. | Fallback mapping policy. | Low-confidence classifications never block task creation. |

---

## 6. Acceptance Criteria

- [ ] Task classification macro-F1 >= 0.80 on test benchmark.
- [ ] Output schema enforces valid domain enum values.

---

## 7. Expected Deliverables

- Task Category & Urgency Classification Specification.

---

## 8. Dependencies

- `ATM-M01-T03` (Task Description Extraction)
