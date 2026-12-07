# Sequence 07 — AI Decision and Task Extraction

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Define the order and responsibility of messages for AI Decision and Task Extraction |
| **Why Needed** | Enables the team to draw lifelines and validate realistic cross-component behavior |
| **Phase / Status** | **Planned post-MVP** *(Mark planned scope visibly in a note)* |

---

## Lifelines (Left to Right)

| Order | Lifeline | Activation / Responsibility |
|---|---|---|
| 1 | **Transcript Store** | Provides finalized transcript segments with speaker and timing metadata |
| 2 | **.NET Core Analysis Coordinator / API** | Orchestrates extraction, validates provenance, persists candidates, and handles review updates |
| 3 | **Python NLP Service** | Detects candidate decisions, actions, tasks, assignees, deadlines, and open issues |
| 4 | **Knowledge / Relational Store** | Persists candidate insights and review updates linked to meeting and transcript evidence |
| 5 | **Host / Participant Frontend** | Displays reviewable candidates and submits user accept/edit/reject decisions |

---

## Message Sequence

> **Precondition:** Finalized transcript exists and becomes eligible for post-meeting analysis.

| # | From | To | Message / Interaction | Arrow / Fragment |
|---|---|---|---|---|
| 1 | .NET Core Analysis Coordinator | Transcript Store | Retrieve finalized transcript segments with speaker/timing | Sync call (solid) |
| 2 | Transcript Store | .NET Core Analysis Coordinator | Return ordered transcript segments | Return (dashed) |
| 3 | .NET Core Analysis Coordinator | Python NLP Service | Submit transcript content and context | Sync call (solid) |
| 4 | Python NLP Service | Python NLP Service | Detect candidate decisions, actions, task descriptions, assignees, deadlines, and open issues | Self-call (solid) |
| 5 | Python NLP Service | .NET Core Analysis Coordinator | Return candidates + confidence + evidence segment references | Return (dashed) |
| 6 | .NET Core Analysis Coordinator | .NET Core Analysis Coordinator | Validate fields and provenance | Self-call (solid) |
| 7 | .NET Core Analysis Coordinator | Knowledge / Relational Store | Persist candidate linked to meeting and evidence | `loop [each candidate]` Sync call |
| 8 | Host / Participant Frontend | .NET Core Analysis Coordinator | Authorized user requests extraction results | Sync call (solid) |
| 9 | .NET Core Analysis Coordinator | Knowledge / Relational Store | Retrieve authorized candidates | Sync call (solid) |
| 10 | Knowledge / Relational Store → API | Host / Participant Frontend | Return and display reviewable candidates | Return (dashed) |
| 11 | Host / Participant Frontend | .NET Core Analysis Coordinator | User submits accept / edit / reject update | Sync call (solid) |
| 12 | .NET Core Analysis Coordinator | Knowledge / Relational Store | Validate authorization and save updated state | Sync call (solid) |

---

## Alternative & Failure Branches

| Fragment | Guard / Condition | Behavior |
|---|---|---|
| `alt` | `[low confidence / ambiguous extraction]` | Mark item unresolved or request human review *(exact policy TBD)* |
| `alt` | `[AI failure]` | Transcript remains intact and stored; analysis can be retried *(retry policy TBD)* |

> [!CAUTION]
> Do **not** portray automatic task assignment or external reminders/notifications as confirmed behavior.

---

## Drawing Rules

| Element | Rule |
|---|---|
| **Planned Scope** | Add a visible `"Planned post-MVP"` note and use dashed/annotated framing where appropriate |
| **Fragments** | Use `loop [each candidate]` for persistence and `alt` blocks for ambiguity and AI failure |
| **Lifelines** | Draw in exact left-to-right order without adding unconfirmed notification services |

---

## Academic Explanation

This interaction model specifies how **Sequence 07 — AI Decision and Task Extraction** is coordinated across the transcript store, .NET analysis coordinator, Python NLP service, knowledge/relational store, and user frontend.
