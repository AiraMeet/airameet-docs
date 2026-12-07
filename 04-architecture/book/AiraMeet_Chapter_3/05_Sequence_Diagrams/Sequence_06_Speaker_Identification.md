# Sequence 06 — Speaker Identification

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Define the order and responsibility of messages for deterministic Speaker Identification |
| **Why Needed** | Enables the team to draw lifelines and validate secure, server-derived speaker attribution |
| **Phase / Status** | **MVP** *(Optional Redis registry is architectural; SQL Server is durable source)* |

> [!IMPORTANT]
> Do **not** depict acoustic diarization as required: the repository explicitly uses **deterministic authenticated-session attribution** instead of acoustic speaker recognition.

---

## Lifelines (Left to Right)

| Order | Lifeline | Activation / Responsibility |
|---|---|---|
| 1 | **Participant Browser** | Initiates authenticated WSS handshake and sends raw PCM frames without user ID |
| 2 | **ASP.NET Core Audio Gateway / Auth** | Validates JWT & meeting access, attaches trusted correlation/session metadata |
| 3 | **Meeting Session Registry (Redis)** | Maps socket/session ID to `(UserId, MeetingId, ParticipantId)` *(if deployed per architecture)* |
| 4 | **Python FastAPI Speech Service** | Transcribes audio and echoes correlation ID *(never client identity)* |
| 5 | **Transcript Dispatcher** | Resolves correlation ID back to authenticated participant and publishes attributed segment |

---

## Message Sequence

| # | From | To | Message / Interaction | Arrow / Fragment |
|---|---|---|---|---|
| 1 | Participant Browser | ASP.NET Core Audio Gateway / Auth | WSS audio handshake with JWT and `MeetingId` | Sync call (solid) |
| 2 | ASP.NET Core Audio Gateway / Auth | ASP.NET Core Audio Gateway / Auth | Validate JWT signature/expiry and meeting authorization | Self-call (solid) |
| 3 | ASP.NET Core Audio Gateway / Auth | Participant Browser | Reject handshake | `alt [invalid]` Return (dashed) |
| 4 | ASP.NET Core Audio Gateway / Auth | Meeting Session Registry (Redis) | Bind socket/session ID to authenticated `UserId`, `MeetingId`, `ParticipantId` | `alt [else]` Sync call (solid) |
| 5 | ASP.NET Core Audio Gateway / Auth | Participant Browser | Stream accepted | `alt [else]` Return (dashed) |
| 6 | Participant Browser | ASP.NET Core Audio Gateway / Auth | Send PCM audio frame **without** user ID | `loop [stream active]` Async stream |
| 7 | ASP.NET Core Audio Gateway / Auth | Python FastAPI Speech Service | Forward audio + trusted server-side correlation/session metadata | Sync/Stream call |
| 8 | Python FastAPI Speech Service | Transcript Dispatcher | Return recognized text and correlation ID *(not client identity)* | Return (dashed) |
| 9 | Transcript Dispatcher | Meeting Session Registry / Gateway | Resolve correlation ID to authenticated participant | Sync call (solid) |
| 10 | Transcript Dispatcher | Transcript Dispatcher | Create transcript segment with `UserId`/`ParticipantId` and timestamp; publish it | Self-call / Event |

---

## Drawing Rules

| Element | Rule |
|---|---|
| **Identity Boundary** | Clearly show that `Participant Browser` never sends a trusted `UserId` inside PCM frames |
| **Lifelines** | Draw in exact left-to-right order; annotate Redis registry as optional/architectural (`SQL` holds durable entities) |
| **Fragments** | Show `[invalid]` handshake rejection inside an `alt` fragment |

---

## Academic Explanation

This interaction model specifies how **Sequence 06 — Speaker Identification** is coordinated across the browser, ASP.NET Core audio gateway/auth, session registry, Python speech service, and transcript dispatcher without relying on acoustic diarization.
