# NLD-M04-T01: Task Association & Multi-Milestone Handling

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-M04-T01` |
| **2. Task Name** | Task Association & Multi-Milestone Handling |
| **Module / Area** | Module 04: Deadline Association & Validation |
| **9. Suggested Assignee Role** | NLP Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Associate temporal records to Feature 02 task IDs using transcript context and task evidence, including multiple milestones for one task.

---

## 4. Objectives

- Avoid task extraction duplication.
- Represent uncertain association without choosing arbitrarily.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-M04-T01-ST01` | Task Link Evidence Policy | Define task description, source span, discourse proximity, and context evidence. | Association policy. | No new task IDs are created by Feature 03. |
| `NLD-M04-T01-ST02` | Association and Abstention | Define association scoring and unassociated outcome. | Association behavior spec. | Ambiguous competing task candidates are returned for review/unassociated. |
| `NLD-M04-T01-ST03` | Milestone Relations | Represent review, interim delivery, and final delivery when evidence supports them. | Milestone relation schema. | One task can carry multiple independently sourced temporal records. |

---

## 6. Acceptance Criteria

- [ ] [ ] Task association is evaluated independently from detection and resolution.
- [ ] [ ] Every associated ID exists in Feature 02 input.
- [ ] [ ] Multiple milestones remain distinct and traceable.

---

## 7. Expected Deliverables

- Task Association & Milestone Specification.

---

## 8. Dependencies

- Feature 02 Task Contract
- NLD-M02-T01
- NLD-M03-T01
