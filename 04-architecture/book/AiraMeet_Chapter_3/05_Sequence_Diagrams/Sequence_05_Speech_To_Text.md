# Sequence 05 — Audio Capture and Speech-to-Text Processing

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Define the order and responsibility of messages for Audio Capture and Speech-to-Text Processing |
| **Why Needed** | Enables the team to draw lifelines and validate realistic cross-component behavior |
| **Phase / Status** | **MVP** |

---

## Lifelines (Left to Right)

| Order | Lifeline | Activation / Responsibility |
|---|---|---|
| 1 | **Participant** | Speaks into microphone |
| 2 | **Angular Frontend / AudioWorklet** | Captures audio, encodes 16 kHz mono PCM, renders live transcript updates |
| 3 | **ASP.NET Core Audio Gateway** | Validates JWT/membership, binds connection to user/participant session, forwards audio |
| 4 | **Python FastAPI Speech Service (VAD + STT)** | Buffers transiently, normalizes, runs VAD + STT + text normalization *(repeats activation per chunk)* |
| 5 | **Transcript Dispatcher / SignalR** | Associates server-derived speaker identity, dispatches SQL writes and live broadcasts |
| 6 | **SQL Server** | Persists **only finalized** transcript segments |
| 7 | **Other Authorized Participants** | Receive and render live partial/final transcript updates |

---

## Message Sequence

| # | From | To | Message / Interaction | Arrow / Fragment |
|---|---|---|---|---|
| 1 | Participant | Angular Frontend / AudioWorklet | Speak | User action |
| 2 | Angular Frontend / AudioWorklet | ASP.NET Core Audio Gateway | Binary PCM audio chunk over authenticated WSS *(no client-supplied speaker ID)* | `loop [stream open]` Async stream |
| 3 | ASP.NET Core Audio Gateway | ASP.NET Core Audio Gateway | Validate JWT/meeting membership and bind connection to user/participant session | Self-call (solid) |
| 4 | ASP.NET Core Audio Gateway | Python FastAPI Speech Service | Forward audio chunk via internal gRPC or persistent WebSocket *(choice TBD; do not imply both)* | Sync/Stream call |
| 5 | Python FastAPI Speech Service | Python FastAPI Speech Service | Transiently buffer, normalize, and run VAD → STT inference on speech → normalize partial/final text + timing/confidence | `loop [each chunk]` Self-call |
| 6 | Python FastAPI Speech Service | ASP.NET Core Audio Gateway | Return transcript payload (`partial`/`final`, timing, confidence) | Return (dashed) |
| 7 | ASP.NET Core Audio Gateway | Transcript Dispatcher / SignalR | Associate server-derived authenticated participant | Sync call (solid) |
| 8 | Transcript Dispatcher / SignalR | SQL Server | Persist finalized transcript segment *(skip if partial)* | `opt [segment is final]` Sync call |
| 9 | Transcript Dispatcher / SignalR | Angular Frontend & Other Authorized Participants | Broadcast live partial/final transcript update via SignalR | Event (solid) |
| 10 | Angular Frontend & Other Participants | — | Render transcript segment with speaker & timestamp | Local action |

---

## Alternative & Failure Branches

| Fragment | Guard / Condition | Behavior |
|---|---|---|
| `alt` | `[no speech in chunk]` | VAD emits no transcript event; await next audio chunk |
| `alt` | `[AI service unavailable]` | Gateway reports degraded transcription status while **WebRTC conferencing continues** |
| `loop` | `[until stream closure]` | Finalization loop ends when participant leaves or meeting closes |

---

## Drawing Rules

| Element | Rule |
|---|---|
| **Protocol Note** | Show internal API-to-AI link as `gRPC or persistent WebSocket (TBD)` — never imply both simultaneously |
| **Activations** | Place activation bars on gateway/service/dispatcher during processing; repeat AI service activation per chunk |
| **Security & Privacy** | Emphasize no client-supplied speaker ID and transient audio buffering |

---

## Academic Explanation

This interaction model specifies how **Sequence 05 — Audio Capture and Speech-to-Text Processing** is coordinated across participants, the AudioWorklet client, ASP.NET Core gateway, Python FastAPI speech service, SignalR dispatcher, and SQL Server.
