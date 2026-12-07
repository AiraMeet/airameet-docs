# Sequence 01 — User Registration and Login

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Define the order and responsibility of messages for User Registration and Login |
| **Why Needed** | Enables the team to draw lifelines and validate realistic cross-component behavior |
| **Phase / Status** | **MVP** |

---

## Lifelines (Left to Right)

| Order | Lifeline | Activation / Responsibility |
|---|---|---|
| 1 | **User** | Submits registration details or login credentials |
| 2 | **Angular Frontend** | Collects form input, sends HTTPS requests, displays errors/confirmation, routes to dashboard |
| 3 | **.NET Core Web API / Identity** | Active from request through validation, password hashing/verification, and token issuance |
| 4 | **SQL Server** | Active during each read query or write transaction (account & refresh-token persistence) |

---

## Message Sequence

### Part A — Registration

| # | From | To | Message / Interaction | Arrow / Fragment |
|---|---|---|---|---|
| 1 | User | Angular Frontend | Submit registration fields | Sync call (solid) |
| 2 | Angular Frontend | .NET Core Web API / Identity | `POST` registration over HTTPS | Sync call (solid) |
| 3 | .NET Core Web API / Identity | SQL Server | Check normalized email uniqueness | Sync call (solid) |
| 4 | SQL Server | .NET Core Web API / Identity | Return available / duplicate result | Return (dashed) |
| 5a | .NET Core Web API / Identity | Angular Frontend | Validation / conflict response | `alt [duplicate]` Return (dashed) |
| 5b | Angular Frontend | User | Display registration error | `alt [duplicate]` Return (dashed) |
| 6 | .NET Core Web API / Identity | .NET Core Web API / Identity | Hash password and create identity record | `alt [else]` Self-call (solid) |
| 7 | .NET Core Web API / Identity | SQL Server | Insert account record | `alt [else]` Sync call (solid) |
| 8 | SQL Server | .NET Core Web API / Identity | Return persisted account | `alt [else]` Return (dashed) |
| 9 | .NET Core Web API / Identity | Angular Frontend | Registration success response | `alt [else]` Return (dashed) |
| 10 | Angular Frontend | User | Show confirmation *(does not auto-authenticate unless confirmed)* | `alt [else]` Return (dashed) |

### Part B — Login

| # | From | To | Message / Interaction | Arrow / Fragment |
|---|---|---|---|---|
| 11 | User | Angular Frontend | Submit email/password credentials | Sync call (solid) |
| 12 | Angular Frontend | .NET Core Web API / Identity | `POST` login over HTTPS | Sync call (solid) |
| 13 | .NET Core Web API / Identity | SQL Server | Verify credentials and load user | Sync call (solid) |
| 14 | SQL Server | .NET Core Web API / Identity | Verification result | Return (dashed) |
| 15 | .NET Core Web API / Identity | Angular Frontend | Generic unauthorized result | `alt [invalid]` Return (dashed) |
| 16 | .NET Core Web API / Identity | SQL Server | Persist rotating refresh token | `alt [else]` Sync call (solid) |
| 17 | SQL Server | .NET Core Web API / Identity | Token stored confirmation | `alt [else]` Return (dashed) |
| 18 | .NET Core Web API / Identity | Angular Frontend | Return JWT + rotating refresh token | `alt [else]` Return (dashed) |
| 19 | Angular Frontend | User | Open authenticated dashboard | `alt [else]` Return (dashed) |

---

## Drawing Rules

| Element | Rule |
|---|---|
| **Lifelines** | Draw one vertical lifeline per named participant in the exact left-to-right order above; do not add non-participating lifelines |
| **Messages** | Solid arrows for synchronous/asynchronous calls; dashed arrows for return messages |
| **Activations** | Place activation bars on API from request through identity/DB work, and on SQL Server for each query/write |
| **Fragments** | Use `alt` combined fragments with explicit guards (`[duplicate]`, `[invalid]`, `[else]`) and label failure branches |

---

## Academic Explanation

This interaction model specifies how **Sequence 01 — User Registration and Login** is coordinated across users, client, backend, and data persistence services.
