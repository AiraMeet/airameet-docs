# Activity 01 — User Registration and Authentication

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Describe User Registration and Authentication as a control-flow model |
| **Why Needed** | Exposes normal, alternative, and failure paths for manual implementation and review |
| **Phase / Status** | **MVP** |
| **Swimlanes (Left to Right)** | `Visitor/User`, `Angular Frontend`, `.NET Core API / Identity`, `SQL Server` |
| **Layout & Reading Direction** | Top-to-bottom; normal path central, exception/retry paths to the side |

---

## Workflow Steps & Swimlane Mapping

| Step | Swimlane | Node / Action | Decision & Guards | Next / Target |
|---|---|---|---|---|
| **Initial** | Visitor/User | Initial node: `Open AiraMeet` | — | Step 1 |
| **1** | Visitor/User | Select `Register` or `Login` | — | Step 2 |
| **2** | Angular Frontend | Display selected form and validate required fields | **Form valid?**<br>• `[No]` → Show validation errors → Return to form<br>• `[Yes]` → Submit over HTTPS | Step 3 |
| **3a** | .NET Core API / Identity | *(Registration)* Validate request and query unique email | **Duplicate email?**<br>• `[Yes]` → Return conflict/error → Return to form<br>• `[No]` → Hash password and create account | Step 4 |
| **3b** | .NET Core API / Identity | *(Login)* Validate request and verify password | **Credentials valid?**<br>• `[No]` → Generic authentication failure → Return to form<br>• `[Yes]` → Issue JWT and rotating refresh token | Step 4 |
| **4** | SQL Server | Persist account and/or refresh-token record as applicable | — | Return success to API → Step 5 |
| **5** | Angular Frontend | Receive result/token response | **Operation is registration?**<br>• `[Registration]` → Show confirmation; user may proceed to login<br>• `[Login]` → Establish client session and route to dashboard | Merge / Final |
| **Merge** | Angular Frontend | Merge at `"Authenticated dashboard available"` **only** if registration auto-login is confirmed; otherwise keep registration ending at confirmation | — | Final |
| **Final** | Visitor/User / Angular | Final nodes: `Registration complete` (account created) and `Authentication complete` (session established) | — | End |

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

This activity specification models **Activity 01 — User Registration and Authentication**, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
