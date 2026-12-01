# ATM-M01-T03: Task Description Extraction

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M01-T03` |
| **2. Task Name** | Task Description Extraction |
| **Module / Area** | Module 01: Task & Action Item Detection |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Transform raw spoken action spans—often fragmented or containing pronouns—into clean, concise, imperative task titles and contextual descriptions suitable for a task board.

---

## 4. Objectives

- Resolve coreferences (e.g., 'fix it' -> 'Fix WebSocket reconnection timeout') using preceding meeting context.
- Generate a crisp task title and detailed context summary preserving technical terms.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M01-T03-ST01` | Pronoun & Anaphora Coreference Resolution | Use preceding N conversation turns to resolve pronouns ('it', 'that', 'الموضوع ده') into explicit noun phrases. | Coreference resolution design and context window rules. | Resolved descriptions remain faithful without hallucinating unmentioned facts. |
| `ATM-M01-T03-ST02` | Title & Description Summarization | Generate concise actionable titles (max 12 words) plus optional multi-sentence description preserving English technical terms. | Title/description formatting specification and prompt/model templates. | Preserves code-switched technical identifiers (API names, tickets, repos) verbatim. |
| `ATM-M01-T03-ST03` | Evidence Quote Linking | Attach verbatim source transcript quote, `start_ms`, and `end_ms` alongside the generated clean description for auditability. | Evidence provenance schema definition. | Every generated description links back to exact source transcript offsets. |

---

## 6. Acceptance Criteria

- [ ] Generated titles are concise, grammatical, and faithful to source dialogue (ROUGE-L / BERTScore meets gate).
- [ ] 100% of extracted descriptions retain verifiable source transcript quotes and timestamps.

---

## 7. Expected Deliverables

- Task Description Normalization & Coreference Spec.

---

## 8. Dependencies

- `ATM-M01-T02` (Action Item Identification)
