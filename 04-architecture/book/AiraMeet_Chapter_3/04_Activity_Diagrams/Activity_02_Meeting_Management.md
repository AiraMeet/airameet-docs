# Activity 02 — Meeting Creation and Joining

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Describe Meeting Creation and Joining as a control-flow model |
| **Why Needed** | Exposes normal, alternative, and failure paths for manual implementation and review |
| **Phase / Status** | **MVP** |
| **Swimlanes (Left to Right)** | `Host/Participant`, `Angular Frontend`, `.NET Core API`, `SQL Server`, `WebRTC Gateway (join branch)` |
| **Layout & Reading Direction** | Top-to-bottom; normal path central, exception/retry paths to the side |

---

## Workflow Steps & Swimlane Mapping

| Step | Swimlane | Node / Action | Decision & Guards | Next / Target |
|---|---|---|---|---|
| **Initial** | Host/Participant | Authenticated user opens meeting dashboard | **Create or Join?**<br>• `[Create]` → Step 1a<br>• `[Join]` → Step 1b | Branching |
| **1a** | Host/Participant → Angular Frontend | *(Create branch)* Enter title and optional description/schedule; submit | — | Step 2a |
| **2a** | .NET Core API | Validate identity and fields | **Valid?**<br>• `[No]` → Return errors to form<br>• `[Yes]` → Generate unique meeting code/ID | Step 3a |
| **3a** | SQL Server → Host/Participant | Persist `Meeting` and host participant relationship; return confirmation/link/code; host chooses `Start now` or `schedule/wait` | — | Merge |
| **1b** | Host/Participant → .NET Core API | *(Join branch)* Enter/open code or link; API resolves meeting | **Exists and join permitted?**<br>• `[No]` → Display rejection<br>• `[Yes]` → Verify lifecycle and admission rules | Step 2b |
| **2b** | SQL Server → WebRTC Gateway | Record participant session; return room details; negotiate WebRTC connection | — | Merge |
| **Merge** | .NET Core API | Merge successful branches at `"Room ready"` | **Host starts meeting?**<br>• `[Yes]` → API changes `Scheduled` to `Active` and records start time<br>• `[No]` → Remain `Waiting`/`Scheduled` | Final |
| **Final** | Host/Participant | User is in room or sees a handled rejection | — | End |

> [!NOTE]
> Do **not** assume guest access or lobby semantics unless the proposal explicitly confirms them.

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

This activity specification models **Activity 02 — Meeting Creation and Joining**, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
