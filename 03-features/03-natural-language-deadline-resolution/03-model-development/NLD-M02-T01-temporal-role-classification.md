# NLD-M02-T01: Temporal Role Classification

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-M02-T01` |
| **2. Task Name** | Temporal Role Classification |
| **Module / Area** | Module 02: Temporal Role Classification |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Classify detected temporal expressions as task deadline, review/milestone, meeting schedule, historical/reference, or unknown.

---

## 4. Objectives

- Prevent ordinary time references from becoming task deadlines.
- Use surrounding transcript and available Feature 02 task context.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-M02-T01-ST01` | Role Label Policy | Define mutually understandable labels and multi-role handling where needed. | Role taxonomy. | Every role has positive, negative, and ambiguous examples. |
| `NLD-M02-T01-ST02` | Contextual Classification | Specify context features and boundary with task extraction. | Classification behavior specification. | Classifier consumes task context but does not create tasks. |
| `NLD-M02-T01-ST03` | Error and Unknown Handling | Define abstention and unknown behavior. | Fallback matrix. | Uncertain role may remain unknown and is not emitted as a confirmed deadline. |

---

## 6. Acceptance Criteria

- [ ] [ ] Evaluation reports per-role precision/recall/F1.
- [ ] [ ] Meeting schedules and historical references are not automatically deadlines.

---

## 7. Expected Deliverables

- Temporal Role Classification Specification.

---

## 8. Dependencies

- NLD-M01-T01
- NLD-DE-T02
- Feature 02 Task Contract
