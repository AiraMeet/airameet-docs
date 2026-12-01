# ATM-M06-T01: Task Notifications

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M06-T01` |
| **2. Task Name** | Task Notifications |
| **Module / Area** | Module 06: Notifications & Reporting |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Build a multi-channel notification engine delivering real-time in-app alerts (SignalR + persisted Notification Center) and transactional emails for task creation, assignment, reassignment, status updates, and `@mentions`, respecting user notification preferences.

---

## 4. Objectives

- Deliver instant in-app notifications via SignalR `/hubs/notifications` plus durable read/unread inbox storage.
- Reuse AiraMeet's existing asynchronous `IEmailService` channel worker for email alerts.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M06-T01-ST01` | Notification Entity & Preference Model | Define `UserNotification` and `NotificationPreference` entities supporting per-channel toggles (`InApp`, `Email`) and read/dismiss state. | Notification & preference database schema. | Supports pagination, unread counts, and deep-link `targetUrl` metadata. |
| `ATM-M06-T01-ST02` | Real-Time SignalR & Email Dispatchers | Subscribe to task domain events (`TaskAssigned`, `TaskReassigned`, `TaskCompleted`) to push SignalR messages and enqueue HTML emails. | Multi-channel notification dispatcher design. | Dispatch executes asynchronously without slowing REST API responses. |
| `ATM-M06-T01-ST03` | Notification Inbox & Mark-Read Endpoints | Specify `GET /api/notifications`, `PATCH /api/notifications/{id}/read`, `POST /api/notifications/read-all`, and `PUT /api/notifications/preferences`. | Notification REST & SignalR contract. | Users can only access and mutate their own notification records. |

---

## 6. Acceptance Criteria

- [ ] In-app notifications delivered in < 1 second; email alerts queued via resilient Polly-backed worker.
- [ ] User opt-out preferences honored across all task event types.

---

## 7. Expected Deliverables

- Multi-Channel Task Notification Architecture & API Spec.

---

## 8. Dependencies

- `ATM-M04-T02`
- `ATM-M05-T01`
- Feature 01 Transactional Email & SignalR Infrastructure
