# ATM-M02-T04: Responsibility Mapping

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M02-T04` |
| **2. Task Name** | Responsibility Mapping |
| **Module / Area** | Module 02: Responsibility Extraction |
| **9. Suggested Assignee Role** | NLP / Backend Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Synthesize signals from speaker turns, detected responsibility roles, and recognized user mentions to produce a ranked mapping linking each extracted task to candidate responsibility owners with explainable evidence.

---

## 4. Objectives

- Bind each extracted task to either a direct `speaker_id`, a mentioned person string, or `Unassigned`.
- Output ranked candidate owners with confidence scores and attribution rationale.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M02-T04-ST01` | Signal Fusion & Priority Scoring | Combine speaker ownership, explicit mention proximity, and turn-acceptance confirmation into a unified confidence score. | Responsibility scoring matrix specification. | Explicit acceptance by mentioned person scores higher than unconfirmed delegation. |
| `ATM-M02-T04-ST02` | Multi-Owner & Shared Responsibility Representation | Represent tasks shared between two attendees by emitting ranked primary and secondary owner candidates. | Multi-candidate owner JSON payload schema. | Preserves primary owner plus optional co-owner candidates. |
| `ATM-M02-T04-ST03` | Attribution Evidence & Confidence Packaging | Attach attribution type (`SelfClaimed`, `DirectDelegation`, `Mentioned`, `Unassigned`) and evidence span to output. | Structured `ResponsibilityMapping` output contract. | Every mapped responsibility includes explainable attribution metadata for UI review. |

---

## 6. Acceptance Criteria

- [ ] End-to-end responsibility attribution accuracy >= 0.82 on multi-speaker validation meetings.
- [ ] Output conforms strictly to canonical `ResponsibilityMapping` schema.

---

## 7. Expected Deliverables

- Responsibility Mapping & Attribution Schema Specification.

---

## 8. Dependencies

- `ATM-M02-T02` (Responsible Person Detection)
- `ATM-M02-T03` (User Mention Recognition)
