# ATM-M02-T02: Responsible Person Detection

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M02-T02` |
| **2. Task Name** | Responsible Person Detection |
| **Module / Area** | Module 02: Responsibility Extraction |
| **9. Suggested Assignee Role** | NLP / ML Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Determine who is responsible for each detected task by analyzing first-person ownership ('I will...', 'أنا هعمل...'), second-person delegation ('You handle...', 'انت هتعمل...'), and third-person assignment patterns within the dialogue.

---

## 4. Objectives

- Identify ownership semantics across self-assignment, direct delegation, and third-party mention.
- Handle Egyptian Arabic and English grammatical person markers accurately.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M02-T02-ST01` | First-Person Self-Assignment Detection | Detect self-commitments ('I'll take care of', 'هخلص أنا الجزء ده') and bind candidate owner directly to the speaking participant. | Self-assignment linguistic pattern & model classification spec. | Correctly binds speaker as owner in >= 90% of explicit first-person cases. |
| `ATM-M02-T02-ST02` | Second-Person & Conversational Turn Delegation | Resolve 'you' / 'إنت' directives by inspecting preceding/following addressed vocatives and responding confirmations. | Dialogue-turn owner resolution specification. | Correctly resolves 2-turn request+acceptance pairs ('Ali, can you deploy?' -> 'Sure'). |
| `ATM-M02-T02-ST03` | Unassigned / Collective Ownership Handling | Distinguish vague collective statements ('We should look into this') from assigned ownership, flagging as `Unassigned` rather than guessing. | Unassigned confidence threshold and null-owner rule. | Collective/ambiguous tasks emit `owner_candidate: null` with reason code. |

---

## 6. Acceptance Criteria

- [ ] Responsible person detection F1 >= 0.83 on held-out multi-speaker meetings.
- [ ] Ambiguous collective tasks cleanly marked for human review.

---

## 7. Expected Deliverables

- Responsibility Role Detection Architecture & Linguistic Rules Spec.

---

## 8. Dependencies

- `ATM-M01-T01` (Task Detection)
- `ATM-M02-T01` (Speaker Identification)
