# Knowledge Graph Diagram

## Diagram Overview

| Property | Specification |
|---|---|
| **Status** | **Planned post-MVP** *(Graph schema and storage technology are not confirmed)* |
| **Purpose / Need** | Illustrate a proposed semantic model for linking knowledge extracted from meetings while preserving provenance |
| **Example Trace** | `Meeting M1` —`CONTAINS_SEGMENT`→ `Segment S7` —`SPOKEN_BY`→ `Participant P2`; `S7` —`SUPPORTS`→ candidate `Decision D1` —`RELATED_TO`→ `Topic "deployment"` |

---

## Candidate Node Types

| Node Type | Role in Graph | Notes |
|---|---|---|
| **Meeting** | Anchor node for a meeting session | Linked to participants, topics, and segments |
| **Participant / User** | Person participating or assigned | Linked via participation, speech, or resolved assignment |
| **TranscriptSegment / Evidence** | Verifiable source utterance | Provides provenance for extracted items |
| **Topic** | Subject discussed in meetings | Enables cross-meeting thematic linking |
| **Decision** | Extracted decision candidate | Must link back to supporting segment evidence |
| **Task** | Extracted action item / commitment | Assignee link created only when confidently resolved |
| **OpenIssue** | Unresolved question or blocker | Linked to supporting segment evidence |

---

## Candidate Edge Types

| Edge Label | From Node | To Node | Constraints / Notes |
|---|---|---|---|
| `PARTICIPATED_IN` | `Participant` | `Meeting` | Represents meeting attendance/membership |
| `CONTAINS_SEGMENT` | `Meeting` | `TranscriptSegment` | Connects meeting to ordered evidence segments |
| `SPOKEN_BY` | `TranscriptSegment` | `Participant` | Derived from authenticated speaker attribution |
| `MENTIONS_TOPIC` | `TranscriptSegment` | `Topic` | Links utterance to topic |
| `SUPPORTS` | `TranscriptSegment` | `Decision` / `Task` / `OpenIssue` | Mandatory provenance link |
| `ASSIGNED_TO` | `Task` | `Participant` | Created **only** when assignee is confidently resolved |
| `DISCUSSED_IN` | `Topic` | `Meeting` | Summarizes topic presence at meeting level |
| `RELATED_TO` | `Decision` / `Task` / `OpenIssue` | `Topic` / other items | Include only if relation semantics are formally defined |

---

## Common Properties & Privacy Rules

| Aspect | Specification |
|---|---|
| **Common Properties** | Stable ID, `MeetingId`, timestamp range, text/name, created time, extraction confidence/status, provenance segment IDs |
| **Privacy Constraint** | Avoid storing sensitive raw audio in the graph |
| **Open Design Choices** | Edge vocabulary, access controls, conflict resolution, and graph DB choice remain `TBD` |

---

## Drawing Guidelines

| Aspect | Guideline |
|---|---|
| **Outline Style** | Use **dashed outlines** for all nodes and edges to signify **Planned post-MVP** status |
| **Notes** | Include an explicit diagram note stating that graph DB selection, access controls, and vocabulary require design |

---

## Academic Explanation

The conceptual graph shows how planned AiraMeet knowledge objects may be connected while preserving links to meeting evidence; it is not a statement of implemented persistence.
