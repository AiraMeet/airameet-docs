# NLD-SI-T01: Deadline Record Contract & Persistence

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-SI-T01` |
| **2. Task Name** | Deadline Record Contract & Persistence |
| **Module / Area** | System Integration & APIs |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Define the versioned Feature 03 deadline-record contract, storage ownership, idempotency, and consumer behavior.

---

## 4. Objectives

- Expose source traceability, task association, temporal role, granularity, status, confidence, timezone, and correction links.
- Align with existing task/commitment domain after Feature 02 ownership decision.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-SI-T01-ST01` | DTO & Schema Contract | Define request/response schema and required/nullable fields. | Versioned schema and examples. | Schema preserves raw expression and nulls for unavailable metadata. |
| `NLD-SI-T01-ST02` | Persistence & Idempotency | Specify record identity, update, correction history, and duplicate handling. | Persistence design. | Repeated ingestion of same source/revision is idempotent. |
| `NLD-SI-T01-ST03` | Consumer & Error Contract | Define validation errors, review statuses, and downstream compatibility. | API/event contract. | Invalid task IDs and schema versions receive deterministic errors. |

---

## 6. Acceptance Criteria

- [ ] [ ] Contract does not claim unsupported date/time precision.
- [ ] [ ] Each output links to Feature 1 provenance and Feature 2 task ID when associated.
- [ ] [ ] Ownership overlap decision is a prerequisite to production persistence.

---

## 7. Expected Deliverables

- Deadline Record API/DTO Contract and Persistence Specification.

---

## 8. Dependencies

- NLD-PD-T04
- Feature 02 Task/Commitment Schema
