# Activity 04 — AI Meeting Processing Workflow

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Describe AI Meeting Processing Workflow as a control-flow model |
| **Why Needed** | Exposes normal, alternative, and failure paths for manual implementation and review |
| **Phase / Status** | **MVP** *(Post-MVP analysis is a separate optional downstream workflow, not an MVP stage)* |
| **Swimlanes (Left to Right)** | `Participant Browser`, `ASP.NET Core Audio Gateway`, `Python FastAPI Speech Service`, `Transcript Dispatcher/Database` |
| **Layout & Reading Direction** | Top-to-bottom; normal path central, exception/retry paths to the side |

---

## Workflow Steps & Swimlane Mapping

| Step | Swimlane | Node / Action | Decision & Guards | Next / Target |
|---|---|---|---|---|
| **Initial** | Participant Browser | Authenticated participant is speaking in `Active` meeting | — | Step 1 |
| **1** | Participant Browser | `AudioWorklet` captures participant audio and encodes 16 kHz mono PCM chunks | — | Step 2 |
| **2** | ASP.NET Core Audio Gateway | Receive chunk over authenticated WSS; validate token and meeting membership | **Authorization valid?**<br>• `[No]` → Reject stream<br>• `[Yes]` → Bind stream to server-derived user and participant session | Step 3 |
| **3** | Python FastAPI Speech Service | Forward audio internally to AI service; transiently buffer and normalize/resample as needed | **AI service unavailable?**<br>• `[Yes]` → Mark/defer transcription path and continue conferencing *(no raw audio persistence by default)*<br>• `[No]` → Continue to VAD | Step 4 |
| **4** | Python FastAPI Speech Service | VAD classifies speech | **Speech present?**<br>• `[No]` → Discard / no transcript output → Await next chunk<br>• `[Yes]` → Inference engine transcribes | Step 5 |
| **5** | Python FastAPI Speech Service | Normalize/deduplicate text and set `partial`/`final` status with timestamps | — | Step 6 |
| **6** | Transcript Dispatcher/Database | Return transcript payload to backend; associate authenticated speaker; broadcast to authorized room clients | **Final segment?**<br>• `[No]` → Update live UI and continue audio loop<br>• `[Yes]` → Persist SQL segment and broadcast final update | Loop / Final |
| **Final** | Transcript Dispatcher/Database | Meeting stream closes and final segments are committed | — | End |

> [!NOTE]
> Post-MVP NLP analysis is a separate optional downstream workflow and must not be shown as an MVP stage. Raw audio is not persisted by default.

---

## Drawing & Connection Rules

| Rule Category | Guideline |
|---|---|
| **Control Flow** | Connect each ordered action with directed control-flow arrows |
| **Decisions & Guards** | Decision outgoing arrows must include exact guard labels; rework/retry arrows return to the named earlier action |
| **Merges** | Merge only branches that rejoin the same workflow |
| **UML Symbols** | Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s) |
| **Swimlanes** | Place each action strictly inside its owning swimlane and annotate MVP/planned status visibly |

---

## Academic Explanation

This activity specification models **Activity 04 — AI Meeting Processing Workflow**, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
