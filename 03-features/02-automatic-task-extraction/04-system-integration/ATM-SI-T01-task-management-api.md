# ATM-SI-T01: Task Management API

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-SI-T01` |
| **2. Task Name** | Task Management API |
| **Module / Area** | System Integration & APIs |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Design the ASP.NET Core Clean Architecture domain entities, SQL Server EF Core schema, AI-to-Backend ingestion bridge, and RESTful Task Management APIs supporting CRUD, filtering, meeting-scoped task boards, and idempotent AI extraction persistence.

---

## 4. Objectives

- Model `ExtractedTask`, `TaskAssignment`, `TaskCommitment`, and `TaskHistory` in `AiraMeet.Domain`.
- Expose paginated, RBAC-protected REST endpoints in `AiraMeet.Api` for tasks across meetings and personal dashboards.
- Design the internal ingestion endpoint/worker receiving AI extraction outputs idempotently.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-SI-T01-ST01` | Domain Entities & EF Core Schema Design | Specify `ExtractedTask`, `TaskCommitment`, `TaskHistory`, and `TaskNotification` entities, foreign keys to `Meeting` and `ApplicationUser`, and SQL Server indexes. | Database schema & EF Core entity configuration specification. | Supports soft-delete, audit columns, source transcript segment links, and optimistic concurrency. |
| `ATM-SI-T01-ST02` | AI-to-Backend Extraction Ingestion Contract | Define internal webhook/gRPC consumer ingesting NLP extraction bundles and deduplicating against existing tasks by `source_segment_hash`. | Idempotent ingestion flow and error dead-letter design. | Re-running extraction on the same transcript produces zero duplicate database rows. |
| `ATM-SI-T01-ST03` | RESTful Task CRUD & Query Endpoints | Specify OpenAPI contracts for `GET /api/meetings/{id}/tasks`, `GET /api/tasks/my`, `POST /api/tasks`, `PATCH /api/tasks/{id}`, and `DELETE /api/tasks/{id}`. | OpenAPI REST endpoint contract matrix with request/response DTOs. | All endpoints enforce JWT authentication and meeting/task authorization policies. |

---

## 6. Acceptance Criteria

- [ ] Complete SQL Server schema and OpenAPI specification aligned with ASP.NET Core Clean Architecture.
- [ ] Idempotency and RBAC rules defined for every API route.

---

## 7. Expected Deliverables

- Task Management Database Schema & EF Migration Design.
- Task Management REST & Internal Ingestion API Contract.

---

## 8. Dependencies

- `ATM-PD-T04` (System Workflow)
- Feature 01 Backend Core & Auth
