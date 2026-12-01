# ATM-PD-T04: System Workflow

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-PD-T04` |
| **2. Task Name** | System Workflow |
| **Module / Area** | Planning & Design |
| **9. Suggested Assignee Role** | Systems Architect |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Design the end-to-end technical workflow and cross-service data flow connecting Feature 01 transcripts, the FastAPI NLP Extraction pipeline, ASP.NET Core Task Engine, SQL Server / Redis persistence, background schedulers, SignalR notifications, and Angular UI.

---

## 4. Objectives

- Establish clear service boundaries between AI Extraction (Python/FastAPI) and Business Governance (.NET).
- Define canonical JSON/Protobuf payload schemas for extracted tasks, responsibilities, and commitments.
- Design asynchronous event workflows for task persistence, reminders, and overdue detection.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-PD-T04-ST01` | End-to-End Sequence & Data Flow Diagrams | Create Mermaid sequence and architecture diagrams tracing transcript segments through NLP inference to database persistence and UI updates. | Architecture and sequence diagrams covering live-trigger and post-meeting batch flows. | Diagrams clearly depict transport protocols (REST, gRPC, SignalR) and failure queues. |
| `ATM-PD-T04-ST02` | Canonical Extraction Payload & Domain Data Model | Define the contract schema between AI Service and Backend (`TaskCandidate`, `ResponsibilityClaim`, `CommitmentDeadline`, `TaskEntity`, `TaskHistory`). | JSON contract schema and conceptual ER diagram. | All required fields (`source_segment_id`, `confidence`, `evidence_span`, `normalized_due_utc`) included. |
| `ATM-PD-T04-ST03` | Workflow State Machine & Idempotency Rules | Define state transitions (`Suggested` -> `Open` -> `InProgress` -> `Blocked` -> `Completed` / `Overdue` / `Archived`) and deduplication keys. | Task lifecycle state diagram and idempotency specification. | Prevents duplicate task creation when transcript chunks are re-processed. |

---

## 6. Acceptance Criteria

- [ ] Cross-service contracts aligned with ASP.NET Core Clean Architecture and FastAPI AI service.
- [ ] Idempotent extraction ingestion and strict audit trail design verified by architecture review.

---

## 7. Expected Deliverables

- System Workflow Architecture Document with Mermaid diagrams and canonical payload schemas.

---

## 8. Dependencies

- `ATM-PD-T01` (Feature Requirements)
- `ATM-PD-T03` (Use Cases)
