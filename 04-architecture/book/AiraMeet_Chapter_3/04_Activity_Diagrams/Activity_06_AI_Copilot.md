# Activity 06 — AI Meeting Copilot and Semantic Search

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Describe AI Meeting Copilot and Semantic Search as a control-flow model |
| **Why Needed** | Exposes normal, alternative, and failure paths for manual implementation and review |
| **Phase / Status** | **Planned post-MVP** |
| **Swimlanes (Left to Right)** | `Participant`, `Angular Frontend`, `.NET API/Authorization`, `Knowledge/Search Engine`, `LLM Service` |
| **Layout & Reading Direction** | Top-to-bottom; normal path central, exception/retry paths to the side |

---

## Workflow Steps & Swimlane Mapping

| Step | Swimlane | Node / Action | Decision & Guards | Next / Target |
|---|---|---|---|---|
| **Initial** | Participant | Authenticated user enters a query or copilot question | — | Step 1 |
| **1** | Participant → Angular Frontend → .NET API/Authorization | Submit question; API authenticates user and resolves permitted meeting scope | **Authorized scope available?**<br>• `[No]` → Return access-safe error<br>• `[Yes]` → Search transcript/knowledge index *(vector store tech TBD; `pgvector` is not repository-confirmed)* | Step 2 |
| **2** | Knowledge/Search Engine | Retrieve ranked evidence passages and their meeting/segment references | **Sufficient evidence?**<br>• `[No]` → Return `"insufficient evidence"` with no unsupported factual answer<br>• `[Yes]` → Send question plus retrieved evidence to LLM | Step 3 |
| **3** | LLM Service → .NET API/Authorization | LLM drafts answer constrained to evidence; API validates that answer includes source references and applies output safeguards | — | Step 4 |
| **4** | Angular Frontend | Return answer and evidence references to frontend; display links to relevant meeting/transcript locations | *(Loop allows a follow-up question; each turn repeats authorization and retrieval)* | Final |
| **Final** | Participant / Angular Frontend | Answer shown or safe no-answer response | — | End |

---

## Drawing & Connection Rules

| Rule Category | Guideline |
|---|---|
| **Control Flow** | Connect each ordered action with directed control-flow arrows |
| **Decisions & Guards** | Decision outgoing arrows must include exact guard labels; rework/retry arrows return to the named earlier action |
| **Merges** | Merge only branches that rejoin the same workflow |
| **UML Symbols** | Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s) |
| **Swimlanes** | Place each action strictly inside its owning swimlane and annotate `"Planned post-MVP"` visibly |

---

## Academic Explanation

This activity specification models **Activity 06 — AI Meeting Copilot and Semantic Search**, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
