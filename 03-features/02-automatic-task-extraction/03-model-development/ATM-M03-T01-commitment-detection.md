# ATM-M03-T01: Commitment Detection

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M03-T01` |
| **2. Task Name** | Commitment Detection |
| **Module / Area** | Module 03: Commitment & Deadline Extraction |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Detect verbal commitments and promises made by meeting participants—distinguishing firm commitments ('I'll deliver it tomorrow', 'هسلمها بكرة إن شاء الله') from tentative ideas or hypothetical suggestions.

---

## 4. Objectives

- Identify commitment utterances and link them to corresponding tasks or standalone promises.
- Measure commitment modality strength (firm vs. tentative vs. conditional).

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M03-T01-ST01` | Commitment Modality Cue Analysis | Catalog English and Egyptian Arabic commitment markers (e.g., 'I promise', 'commit', 'هتأكد إنها تخلص', 'عليا') vs. tentative markers ('maybe', 'ممكن نشوف'). | Bilingual commitment modality lexicon and cue examples. | Covers both formal promises and colloquial Egyptian commitment idioms. |
| `ATM-M03-T01-ST02` | Commitment Span Classifier | Design NLP classifier detecting commitment statements within dialogue context windows. | Commitment detection model design specification. | Achieves commitment detection F1 >= 0.83 on validation meetings. |
| `ATM-M03-T01-ST03` | Task-to-Commitment Association | Link detected commitments to extracted action items from Module 01 or emit standalone commitment entries. | Task-commitment linking rule specification. | No orphaned commitment signals when a matching task exists in the context window. |

---

## 6. Acceptance Criteria

- [ ] Commitment detection F1 >= 0.83 across bilingual dialogues.
- [ ] False positives on brainstorming/hypothetical statements < 10%.

---

## 7. Expected Deliverables

- Commitment Detection Model & Cue Specification.

---

## 8. Dependencies

- `ATM-DE-T02` (Gold Dataset)
- `ATM-M01-T01` (Task Detection)
