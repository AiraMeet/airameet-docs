# ATM-M01-T02: Action Item Identification

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M01-T02` |
| **2. Task Name** | Action Item Identification |
| **Module / Area** | Module 01: Task & Action Item Detection |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Extract discrete, atomic action item spans from detected task utterances, splitting compound multi-action statements into separate trackable items and deduplicating repetitive verbal confirmations.

---

## 4. Objectives

- Isolate exact action phrases from conversational filler.
- Decompose compound sentences containing multiple distinct action items.
- Deduplicate restated tasks across consecutive turns.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M01-T02-ST01` | Span Boundary Identification | Design sequence-labeling / structured extraction logic to pinpoint start and end character offsets of each action item. | Action item span extraction specification. | Accurately trims greetings, hesitations, and conversational fillers. |
| `ATM-M01-T02-ST02` | Compound Action Decomposition | Handle multi-clause directives (e.g., 'Fix the API bug and update the Swagger docs') by emitting distinct atomic action items. | Decomposition rules and test cases for compound utterances. | Each atomic action item maps to a single deliverable action. |
| `ATM-M01-T02-ST03` | Cross-Turn Action Deduplication | Apply semantic similarity filtering within a meeting window so repeated confirmations of the same task do not create duplicates. | Semantic deduplication strategy with similarity threshold specification. | Reiterated tasks merge evidence timestamps into a single canonical action item. |

---

## 6. Acceptance Criteria

- [ ] Exact/partial span overlap F1 >= 0.82 against gold annotations.
- [ ] Compound tasks cleanly split and duplicate confirmations consolidated.

---

## 7. Expected Deliverables

- Action Item Identification & Deduplication Design Spec.

---

## 8. Dependencies

- `ATM-M01-T01` (Task Detection)
