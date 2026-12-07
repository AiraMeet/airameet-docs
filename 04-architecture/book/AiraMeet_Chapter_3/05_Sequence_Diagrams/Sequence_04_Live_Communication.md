# Sequence 04 — Live Meeting Communication

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Define the order and responsibility of messages for Live Meeting Communication |
| **Why Needed** | Enables the team to draw lifelines and validate realistic cross-component behavior |
| **Phase / Status** | **MVP** *(Optional chat step is **Proposed**; media is WebRTC, SignalR is control/events only)* |

---

## Lifelines (Left to Right)

| Order | Lifeline | Activation / Responsibility |
|---|---|---|
| 1 | **Participant A Angular Client** | Publishes media, toggles tracks, sends chat/leave requests |
| 2 | **ASP.NET Core API / SignalR Hub** | Validates room membership, dispatches control/chat events, handles leave/end |
| 3 | **WebRTC Gateway / SFU** | Routes live audio/video/screen-share streams and track-state updates |
| 4 | **Participant B Angular Client** | Receives forwarded media, track state, and SignalR events |
| 5 | **SQL Server** | Used **only** for attendance (`LeftAt`) and chat persistence (if confirmed) |

---

## Message Sequence

> **Precondition:** Both clients have authenticated active sessions and have joined the room.

| # | From | To | Message / Interaction | Arrow / Fragment |
|---|---|---|---|---|
| 1 | Participant A Angular Client | WebRTC Gateway / SFU | Publish audio/video tracks | `loop [meeting active]` Stream |
| 2 | WebRTC Gateway / SFU | Participant B Angular Client | Forward live media streams | `loop [meeting active]` Stream |
| 3 | Participant A Angular Client | WebRTC Gateway / SFU | Change microphone / camera / screen-share track state | Sync/Async call (solid) |
| 4 | WebRTC Gateway / SFU | Participant B Angular Client | Reflect available track state | Event (solid) |
| 5 | Participant A Angular Client | ASP.NET Core API / SignalR Hub | *(Optional chat — Proposed)* Send text with JWT | `opt [chat in scope]` Sync call |
| 6 | ASP.NET Core API / SignalR Hub | SQL Server | Validate membership & persist chat message | `opt [chat in scope]` Sync call |
| 7 | SQL Server | ASP.NET Core API / SignalR Hub | Commit message | `opt [chat in scope]` Return (dashed) |
| 8 | ASP.NET Core API / SignalR Hub | Participant A & B Clients | Broadcast `MessageCreated` event | `opt [chat in scope]` Event |
| 9 | Participant A Angular Client | ASP.NET Core API / SignalR Hub | Leave meeting request | Sync call (solid) |
| 10 | ASP.NET Core API / SignalR Hub | SQL Server | Update `LeftAt` timestamp on participant session | Sync call (solid) |
| 11 | ASP.NET Core API / SignalR Hub | WebRTC Gateway / SFU & Clients | Remove participant from room and media | Notification (solid) |

---

## Combined Fragments & Edge Cases

| Fragment | Guard / Condition | Behavior |
|---|---|---|
| `loop` | `[while meeting active]` | Continuous media exchange and track control |
| `alt` | `[network interruption]` | Connection re-established where possible; attendance reconnect policy `TBD` |
| `alt` | `[host ends meeting]` | API records terminal state and signals all clients to disconnect |

---

## Drawing Rules

| Element | Rule |
|---|---|
| **Transport Separation** | Media transport is strictly via WebRTC; SignalR carries control/events, **not** media |
| **Lifelines** | Draw in exact left-to-right order; keep SQL Server restricted to attendance/chat persistence |
| **Fragments** | Use `loop` for active session and `alt` for network interruption and host-end branches; mark chat as `Proposed` |

---

## Academic Explanation

This interaction model specifies how **Sequence 04 — Live Meeting Communication** is coordinated across participants, the Angular clients, ASP.NET Core/SignalR, the WebRTC SFU, and SQL Server.
