# Activity 05 — Task Extraction and Management

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Describe Task Extraction and Management as a control-flow model |
| **Why Needed** | Exposes normal, alternative, and failure paths for manual implementation and review |
| **Phase / Status** | **Planned post-MVP** *(Draw with a clear `"Planned Extension"` note)* |
| **Swimlanes (Left to Right)** | `Transcript Store`, `Python NLP Service`, `Knowledge/Data Store`, `Host/Assigned Participant` |
| **Layout & Reading Direction** | Top-to-bottom; normal path central, exception/retry paths to the side |

---

## Workflow Steps & Swimlane Mapping

| Step | Swimlane | Node / Action | Decision & Guards | Next / Target |
|---|---|---|---|---|
| **Initial** | Transcript Store | Finalized transcript is available and analysis is enabled | — | Step 1 |
| **1** | Transcript Store → Python NLP Service | Submit transcript and speaker/timing metadata for analysis | — | Step 2 |
| **2** | Python NLP Service | Detect candidate action, task description, responsible person, commitment/deadline, and possible issue | **Candidate has sufficient evidence?**<br>• `[No]` → Retain as unresolved / omit according to review policy *(TBD)*<br>• `[Yes]` → Associate supporting transcript segment/timestamp | Step 3 |
| **3** | Knowledge/Data Store | Persist candidate task with extraction status and meeting relationship | — | Step 4 |
| **4** | Host/Assigned Participant | Notify/display candidate for authorized review | **Reviewer accepts, edits, or rejects?**<br>• `[Accept]` → Confirm task<br>• `[Edit]` → Validate corrected fields then save<br>• `[Reject]` → Mark rejected / omit from active list | Step 5 |
| **5** | Host/Assigned Participant → Knowledge/Data Store | Authorized user updates task status/assignee/deadline if supported | **Task changed?**<br>• `[Yes]` → Validate permission and persist audit/update<br>• `[No]` → Return to task list | Final |
| **Final** | Knowledge/Data Store | Reviewed task state saved | — | End |

> [!CAUTION]
> Do **not** add reminders, external issue tracker sync, or notifications unless the proposal explicitly includes them.

---

## Drawing & Connection Rules

| Rule Category | Guideline |
|---|---|
| **Control Flow** | Connect each ordered action with directed control-flow arrows |
| **Decisions & Guards** | Decision outgoing arrows must include exact guard labels; rework/retry arrows return to the named earlier action |
| **Merges** | Merge only branches that rejoin the same workflow |
| **UML Symbols** | Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s) |
| **Swimlanes** | Place each action strictly inside its owning swimlane and annotate `"Planned Extension"` visibly |

---

## Academic Explanation

This activity specification models **Activity 05 — Task Extraction and Management**, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
