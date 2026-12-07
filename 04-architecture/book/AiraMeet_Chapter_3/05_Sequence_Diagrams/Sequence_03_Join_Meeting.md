# Sequence 03 — Join Meeting and Establish WebRTC Connection

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Define the order and responsibility of messages for Join Meeting and Establish WebRTC Connection |
| **Why Needed** | Enables the team to draw lifelines and validate realistic cross-component behavior |
| **Phase / Status** | **MVP** *(SFU product is TBD; label generic media service)* |

---

## Lifelines (Left to Right)

| Order | Lifeline | Activation / Responsibility |
|---|---|---|
| 1 | **Participant** | Opens meeting invitation/code |
| 2 | **Angular Frontend** | Sends join request, connects to SignalR Hub, negotiates WebRTC media |
| 3 | **.NET Core Web API** | Active from join request to response; checks state/admission and authorizes hub connection |
| 4 | **SQL Server** | Active only during reads/writes (meeting lookup & participant session record) |
| 5 | **SignalR Hub** | Active during connection authorization and meeting group membership |
| 6 | **WebRTC Gateway / SFU** | Active during ICE/SDP negotiation and DTLS-SRTP media setup *(product TBD)* |

---

## Message Sequence

| # | From | To | Message / Interaction | Arrow / Fragment |
|---|---|---|---|---|
| 1 | Participant | Angular Frontend | Open meeting code or link | Sync call (solid) |
| 2 | Angular Frontend | .NET Core Web API | Request join with JWT and meeting code/ID | Sync call (solid) |
| 3 | .NET Core Web API | SQL Server | Load meeting and participant/access state | Sync call (solid) |
| 4 | SQL Server | .NET Core Web API | Return meeting status and access data | Return (dashed) |
| 5 | .NET Core Web API | .NET Core Web API | Check authenticated identity and whether scheduled/active/admission permitted | Self-call (solid) |
| 6a | .NET Core Web API | Angular Frontend | Return rejection | `alt [reject]` Return (dashed) |
| 6b | Angular Frontend | Participant | Explain rejection | `alt [reject]` Return (dashed) |
| 7 | .NET Core Web API | SQL Server | Create/update `MeetingParticipant` session with join time | `alt [else]` Sync call (solid) |
| 8 | SQL Server | .NET Core Web API | Persisted session confirmation | `alt [else]` Return (dashed) |
| 9 | Angular Frontend | SignalR Hub | Connect using authenticated token | Sync call (solid) |
| 10 | SignalR Hub | .NET Core Web API | Validate token and meeting membership | Sync call (solid) |
| 11 | SignalR Hub | Angular Frontend | Connection accepted; join meeting group | Return (dashed) |
| 12 | Angular Frontend | WebRTC Gateway / SFU | ICE/SDP negotiation and DTLS-SRTP media setup | Bidirectional call |
| 13 | WebRTC Gateway / SFU | Angular Frontend | Connection established / media flows | Bidirectional return |

---

## Alternative & Failure Branches

| Fragment | Guard / Condition | Behavior |
|---|---|---|
| `alt` | `[reject]` | Invalid/closed meeting or unauthorized access → explain rejection without leaking membership |
| `alt` | `[media failure]` | Retain participant record or compensate according to session policy *(TBD)*; show connection failure |

---

## Drawing Rules

| Element | Rule |
|---|---|
| **Lifelines** | Draw one vertical lifeline per named participant in the stated order; label SFU generically (`TBD`) |
| **Messages** | Solid arrows for calls; dashed arrows for returns |
| **Activations** | API from join request to response; SQL during reads/writes; Hub during auth; SFU during negotiation |
| **Fragments** | Show `[reject]` and `[media failure]` as `alt` combined fragments with clear guards |

---

## Academic Explanation

This interaction model specifies how **Sequence 03 — Join Meeting and Establish WebRTC Connection** is coordinated across the participant, Angular client, backend API, database, SignalR hub, and WebRTC media service.
