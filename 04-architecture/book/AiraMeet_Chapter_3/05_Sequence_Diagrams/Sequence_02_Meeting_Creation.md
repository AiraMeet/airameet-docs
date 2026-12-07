# Sequence 02 — Create Meeting

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Define the order and responsibility of messages for Create Meeting |
| **Why Needed** | Enables the team to draw lifelines and validate realistic cross-component behavior |
| **Phase / Status** | **MVP** |

---

## Lifelines (Left to Right)

| Order | Lifeline | Activation / Responsibility |
|---|---|---|
| 1 | **Host** | Active while entering meeting metadata and submitting |
| 2 | **Angular Frontend** | Collects title/description/schedule, attaches JWT, displays shareable link/code |
| 3 | **.NET Core API** | Active throughout JWT validation, input checks, code generation, and transaction orchestration |
| 4 | **SQL Server** | Active during query and atomic insert transaction |

---

## Message Sequence

| # | From | To | Message / Interaction | Arrow / Fragment |
|---|---|---|---|---|
| 1 | Host | Angular Frontend | Enter title, optional description/schedule; submit | Sync call (solid) |
| 2 | Angular Frontend | .NET Core API | Authenticated create request with JWT | Sync call (solid) |
| 3 | .NET Core API | .NET Core API | Validate JWT, title, schedule, and permissions; generate unique code/ID | Self-call (solid) |
| 4 | .NET Core API | SQL Server | Transactionally insert `Meeting` and creator host/admin participant relation | Sync call (solid) |
| 5 | SQL Server | .NET Core API | Commit / persistence result *(collision path retries within policy or fails)* | Return (dashed) |
| 6 | .NET Core API | Angular Frontend | Return meeting ID, unique code, and `Scheduled` state | Return (dashed) |
| 7 | Angular Frontend | Host | Show success and shareable identifier/link | Return (dashed) |

---

## Alternative & Failure Branches

| Fragment | Guard / Condition | Behavior |
|---|---|---|
| `alt` | `[invalid input]` | `.NET Core API` returns field validation errors to `Angular Frontend` |
| `alt` | `[persistence failure / code collision]` | Rollback transaction, retry within documented policy or return service error |

---

## Drawing Rules

| Element | Rule |
|---|---|
| **Lifelines** | Draw one vertical lifeline per named participant in the stated order; avoid non-participating lifelines |
| **Messages** | Solid arrows for calls; dashed arrows for returns |
| **Activations** | Host active while submitting; API active throughout validation/transaction; SQL active during query/transaction |
| **Fragments** | Show alternative/failure branches inside labeled `alt` combined fragments with guards |

---

## Academic Explanation

This interaction model specifies how **Sequence 02 — Create Meeting** is coordinated across the host, frontend client, backend API, and database.
