# ATM-M04-T01: User Matching

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M04-T01` |
| **2. Task Name** | User Matching |
| **Module / Area** | Module 04: User Assignment & Task Management |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Resolve extracted owner candidates (authenticated `speaker_id`, recognized text mentions, and phonetic aliases) to concrete `ApplicationUser` accounts within the meeting roster or workspace directory.

---

## 4. Objectives

- Guarantee 100% deterministic matching when `speaker_id` is already an authenticated `Guid`.
- Perform fuzzy, bilingual, and alias-based matching for verbal mentions against room attendees first, then organization members.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M04-T01-ST01` | Deterministic Session-ID Resolution | Directly resolve authenticated `speaker_id` claims from Feature 01 to `ApplicationUser` records when ownership is self-assigned. | Direct identity lookup rule specification. | Zero ambiguity when owner is the authenticated speaker. |
| `ATM-M04-T01-ST02` | Fuzzy & Cross-Script Roster Matching | Design matching pipeline (Levenshtein + Jaro-Winkler + Arabic/Latin transliteration normalization) scoped prioritized to `MeetingParticipants`. | Ranked user-matching scoring pipeline specification. | Correctly matches Arabic ASR name renderings to English user profiles (e.g., 'كريم' -> 'Karim'). |
| `ATM-M04-T01-ST03` | Ambiguity & Collision Disambiguation Policy | Define tie-breaking rules when multiple participants share a first name (e.g., two 'Ahmed's in one meeting), returning ranked suggestions for review. | Collision resolution and candidate ranking policy. | Never auto-assigns silently on tied scores; marks candidate list for confirmation. |

---

## 6. Acceptance Criteria

- [ ] User matching accuracy >= 92% on multi-participant meetings with mixed Arabic/English names.
- [ ] Tied or low-confidence matches cleanly flagged as `PendingConfirmation`.

---

## 7. Expected Deliverables

- User Matching & Cross-Script Disambiguation Specification.

---

## 8. Dependencies

- `ATM-M02-T04` (Responsibility Mapping)
- `ATM-SI-T01` (Task Management API)
