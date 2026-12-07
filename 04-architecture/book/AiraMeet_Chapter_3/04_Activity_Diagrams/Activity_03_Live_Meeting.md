# Activity 03 — Live Meeting Workflow

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Describe Live Meeting Workflow as a control-flow model |
| **Why Needed** | Exposes normal, alternative, and failure paths for manual implementation and review |
| **Phase / Status** | **MVP** *(Chat path is **Proposed** per repository API)* |
| **Swimlanes (Left to Right)** | `Host/Participant`, `Angular Client`, `ASP.NET Core/SignalR`, `WebRTC media service`, `SQL Server` |
| **Layout & Reading Direction** | Top-to-bottom; normal path central, exception/retry paths to the side |

---

## Workflow Steps & Swimlane Mapping

| Step | Swimlane | Node / Action | Decision & Guards | Next / Target |
|---|---|---|---|---|
| **Initial** | Host/Participant | Participant has joined an `Active` meeting | — | Step 1 |
| **1** | Angular Client | Obtain local microphone/camera permissions | **Permission granted?**<br>• `[No]` → Show device error; allow retry or continue without unavailable media<br>• `[Yes]` → Establish WebRTC media | Step 2 |
| **2** | Host/Participant ↔ WebRTC media service | Publish/receive media; user may toggle microphone, camera, or screen share | *(Loop while meeting remains `Active`)* | Step 3 / Step 4 / Step 5 |
| **3** | Angular Client → ASP.NET Core/SignalR → SQL Server | *(Optional chat path — Proposed scope)* Send text → API validates active membership → Persist → SignalR broadcasts event | — | Loop |
| **4** | ASP.NET Core/SignalR → SQL Server | Record join/leave events and update participant session state | — | Step 5 |
| **5** | Host/Participant → ASP.NET Core/SignalR → SQL Server | Exit or host control action | **Participant leaves or host ends for everyone?**<br>• `[Participant leaves]` → Record `LeftAt`, close that participant connection, other participants continue *(loop)*<br>• `[Host ends]` → Validate host, set terminal meeting state/time, notify room, and close all sessions | Final |
| **Final** | Host/Participant / Services | Participant session closed / meeting ended | — | End |

> [!IMPORTANT]
> AI processing failure is a separate condition and must **not** terminate the media loop.

---

## Drawing & Connection Rules

| Rule Category | Guideline |
|---|---|
| **Control Flow** | Connect each ordered action with directed control-flow arrows |
| **Decisions & Guards** | Decision outgoing arrows must include exact guard labels; rework/retry arrows return to the named earlier action |
| **Merges** | Merge only branches that rejoin the same workflow |
| **UML Symbols** | Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s) |
| **Swimlanes** | Place each action strictly inside its owning swimlane and annotate MVP/proposed status visibly |

---

## Academic Explanation

This activity specification models **Activity 03 — Live Meeting Workflow**, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
