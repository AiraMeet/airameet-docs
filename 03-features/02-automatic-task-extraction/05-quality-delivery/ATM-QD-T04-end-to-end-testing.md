# ATM-QD-T04: End-to-End Testing

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-QD-T04` |
| **2. Task Name** | End-to-End Testing |
| **Module / Area** | Quality & Delivery |
| **9. Suggested Assignee Role** | QA Automation Lead |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Design full-stack End-to-End (E2E) Playwright/browser verification scenarios tracing the complete user journey from meeting transcript ingestion through task extraction, user assignment, status tracking, overdue alerts, and reporting.

---

## 4. Objectives

- Validate real user journeys across Frontend, Backend, Database, and AI Extraction services together.
- Verify real-time notifications, RTL/LTR rendering, and summary exports in live browsers.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-QD-T04-ST01` | Meeting-to-Task Extraction E2E Journey | Simulate meeting completion with bilingual transcript -> verify extracted tasks appear in review panel with matched assignees and normalized due dates. | Playwright E2E scenario specification `E2E-01`. | Tasks, owners, and deadlines render accurately and persist across page reloads. |
| `ATM-QD-T04-ST02` | Reassignment, Status & Notification E2E Journey | Test Host reassigning task -> verify Assignee receives live SignalR notification bell alert -> Assignee updates progress to Completed -> verify History & Report. | Multi-browser Playwright scenario `E2E-02`. | Real-time notification arrives without manual refresh; history and KPIs update accurately. |
| `ATM-QD-T04-ST03` | Overdue Escalation & Summary Export E2E Journey | Simulate deadline expiration -> verify Overdue badge, reminder trigger, and post-meeting CSV/Markdown summary export. | E2E scenario `E2E-03`. | Exported files open cleanly with valid Arabic/English UTF-8 characters. |

---

## 6. Acceptance Criteria

- [ ] All critical E2E user journeys pass deterministically in staging CI pipeline.
- [ ] Zero Severity-1 or Severity-2 defects open at release.

---

## 7. Expected Deliverables

- End-to-End Automated Test Suite Specification (`E2E-01`–`E2E-03`).

---

## 8. Dependencies

- `ATM-SI-T02`
- `ATM-QD-T02`
- `ATM-QD-T03`
