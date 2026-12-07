# Meeting Lifecycle State Machine

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Define allowed meeting lifecycle states and operations so API, UI, and persistence use consistent transitions |
| **Scope** | Meeting-level lifecycle status only *(participant attendance sessions are tracked separately)* |
| **Phase / Status** | **MVP** |

> [!WARNING]
> **Vocabulary Conflict:** The repository database schema calls a successful terminal state `Completed`, whereas the meeting API documentation uses `Ended`. Resolve this mapping before implementation or place a visible side note on the diagram: *"Ended maps to persisted Completed — mapping TBD"*. Do **not** include `Waiting` as a separate persisted state (it may describe a scheduled room in the UI, not a confirmed canonical lifecycle state).

---

## States

| State | UML Node Type | Description | Notes |
|---|---|---|---|
| **Initial** | Filled circle (`●`) | Pseudostate before meeting creation | Triggers creation into `Scheduled` |
| **Scheduled** | State (Upper-Left) | Meeting is created and awaiting start | Can transition to `Active` or `Cancelled` |
| **Active** | State (Center) | Host has started; participants may join subject to access policy | Remains `Active` even if individual participants leave |
| **Ended** | Terminal State (Lower-Right) | Host ended meeting for everyone | Terminal; maps to `Completed` in current schema (`TBD`) |
| **Cancelled** | Terminal State (Lower-Left) | Host cancelled meeting before start | Terminal; cannot transition back to `Scheduled` or `Active` |

---

## Transitions

| From State | Event | Guard Condition | To State | Notes |
|---|---|---|---|---|
| **Initial** (`●`) | `createMeeting` | Authenticated user | **Scheduled** | Creator assigned host authority |
| **Scheduled** | `host starts` | `[authorized host]` | **Active** | Records `ActualStartTimeUtc` |
| **Scheduled** | `host cancels` | `[authorized host and not started]` | **Cancelled** | Terminal; no outgoing transitions |
| **Active** | `host ends for everyone` | `[authorized host]` | **Ended** | Records `ActualEndTimeUtc`; disconnects participants |
| **Active** | *(Self / Participant action: `leave`)* | — | *(No meeting state change)* | Participant `leave` updates `MeetingParticipant` session only |

---

## Layout & Drawing Guidelines

| Aspect | Guideline |
|---|---|
| **Placement** | Place `Scheduled` upper-left, `Active` center, `Ended` lower-right, `Cancelled` lower-left |
| **UML Markers** | Include UML initial filled circle and terminal final markers (`◉`) from `Ended` and `Cancelled` if convention calls for them |
| **Labels** | Label every transition arrow with `event [guard]` |
| **Side Note** | Add a visible note explaining the `Ended` (API) vs `Completed` (Schema) naming mismatch |

---

## Academic Explanation

The state machine represents only meeting-level status. It distinguishes a participant leaving from a host ending the meeting and makes the scheduled, active, and terminal transitions explicit.
