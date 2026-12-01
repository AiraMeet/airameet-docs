# ATM-QD-T02: Integration Testing

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-QD-T02` |
| **2. Task Name** | Integration Testing |
| **Module / Area** | Quality & Delivery |
| **9. Suggested Assignee Role** | QA / Backend Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Define API, database, Redis, SignalR, email queue, and AI-to-Backend bridge integration tests verifying multi-component interactions in containerized test environments.

---

## 4. Objectives

- Verify SQL Server persistence, EF migrations, Redis distributed locks, and SignalR broadcasts end-to-end across service boundaries.
- Validate authorization enforcement across all REST and SignalR hubs.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-QD-T02-ST01` | AI-to-Backend Contract Integration Tests | Verify schema serialization, error handling, retries, and idempotent ingestion between FastAPI extraction service and ASP.NET Core. | Cross-service contract integration test plan. | Verifies duplicate submission produces zero extra DB tasks. |
| `ATM-QD-T02-ST02` | Database, Scheduler & Audit Integration Tests | Test EF Core queries, optimistic concurrency (`409 Conflict`), background overdue/reminder workers, and append-only `TaskHistory`. | Testcontainers SQL Server + Redis integration test specification. | All concurrency, migration, and scheduler lock tests pass reproducibly. |
| `ATM-QD-T02-ST03` | RBAC Security & Notification Hub Tests | Test unauthorized cross-meeting access attempts, unauthorized reassignments, and real-time SignalR group isolation. | Integration security & SignalR verification matrix. | Zero cross-room notification leakage or privilege escalation. |

---

## 6. Acceptance Criteria

- [ ] 100% of API endpoints and background workers verified against real SQL Server & Redis containers.
- [ ] Security integration suite confirms RBAC enforcement.

---

## 7. Expected Deliverables

- System Integration Test Plan & Security Verification Matrix.

---

## 8. Dependencies

- `ATM-SI-T01`
- `ATM-M05-T03`
- `ATM-M06-T01`
