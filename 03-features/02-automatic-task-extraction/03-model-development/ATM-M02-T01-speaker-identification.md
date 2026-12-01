# ATM-M02-T01: Speaker Identification

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M02-T01` |
| **2. Task Name** | Speaker Identification |
| **Module / Area** | Module 02: Responsibility Extraction |
| **9. Suggested Assignee Role** | NLP / Backend Integration Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Consume and validate speaker metadata attached to transcript segments from Feature 01 (authenticated session `user_id` or diarization `speaker_id`), normalizing speaker turns into a structured participant context map for responsibility extraction.

---

## 4. Objectives

- Ingest Feature 01 speaker labels reliably across single-stream and diarized multi-speaker audio.
- Merge consecutive micro-segments from the same speaker into coherent speaker turns.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M02-T01-ST01` | Transcript Speaker Schema Ingestion | Define parser ingesting `user_id`, `speaker_id`, `display_name`, and timestamps from Feature 01 transcript payloads. | Speaker-turn data structure specification. | Supports both authenticated `user_id` and anonymous diarization labels (`speaker_1`). |
| `ATM-M02-T01-ST02` | Consecutive Turn Merging | Merge adjacent transcript segments from the same speaker separated by brief pauses (< 1.5s) into unified utterances. | Turn-consolidation algorithm specification. | Preserves exact `start_ms` of first segment and `end_ms` of last segment. |
| `ATM-M02-T01-ST03` | Participant Roster Context Injection | Supply active meeting participant list (full names, first names, aliases) alongside transcript turns to assist downstream NER. | Roster context schema passed to NLP inference. | Enables disambiguation when speakers address attendees by first name or nickname. |

---

## 6. Acceptance Criteria

- [ ] 100% of transcript turns carry valid speaker identifiers prior to responsibility inference.
- [ ] Participant roster metadata available for all active meeting rooms.

---

## 7. Expected Deliverables

- Speaker Turn Normalization & Roster Context Spec.

---

## 8. Dependencies

- Feature 01 (`01-speech-to-text`) Speaker Attribution Contract
