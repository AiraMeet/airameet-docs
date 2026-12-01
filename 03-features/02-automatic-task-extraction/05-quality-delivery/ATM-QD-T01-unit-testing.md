# ATM-QD-T01: Unit Testing

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-QD-T01` |
| **2. Task Name** | Unit Testing |
| **Module / Area** | Quality & Delivery |
| **9. Suggested Assignee Role** | Backend / Frontend / AI Developers |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Define unit testing plans, mock strategies, and coverage gates across Python NLP helpers (temporal normalizers, roster matchers), ASP.NET Core domain/application handlers (state machine, validation, RBAC), and Angular components/services.

---

## 4. Objectives

- Isolate business invariants, temporal parsing rules, and UI state transitions with fast deterministic unit tests.
- Enforce minimum >= 85% unit code coverage on core domain and matching logic.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-QD-T01-ST01` | Python Extraction Helper Unit Test Plan | Specify `pytest` unit test cases for Arabic/English date normalization, coreference formatting, and deduplication logic. | Python `pytest` unit test matrix. | Covers >= 50 bilingual temporal and matching unit fixtures. |
| `ATM-QD-T01-ST02` | .NET Domain & Application Unit Test Plan | Specify `xUnit` test cases for task status state machine, assignment RBAC validators, overdue rules, and notification preferences. | .NET `xUnit` test specification. | 100% of legal and illegal state transitions covered. |
| `ATM-QD-T01-ST03` | Angular Component & Service Unit Test Plan | Specify `Jasmine/Karma` or `Jest` test cases for `TaskService` signals, assignment dropdowns, and `dir="auto"` rendering. | Frontend unit test specification. | Mocked HTTP/SignalR state transitions verified without flakiness. |

---

## 6. Acceptance Criteria

- [ ] Unit test suite executes completely offline in < 60 seconds.
- [ ] Core domain and NLP normalization layers achieve >= 85% coverage.

---

## 7. Expected Deliverables

- Cross-Stack Unit Testing Strategy & Case Matrix.

---

## 8. Dependencies

- All Module Implementation Specs
