# ATM-SI-T02: Frontend Integration

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-SI-T02` |
| **2. Task Name** | Frontend Integration |
| **Module / Area** | System Integration & Frontend |
| **9. Suggested Assignee Role** | Frontend Engineer (Angular) |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Design and integrate Angular 17+ Standalone UI components, Reactive Signals state stores, and SignalR listeners for reviewing AI-extracted tasks, confirming/reassigning owners, tracking progress boards, viewing notification bells, and rendering activity dashboards with bidirectional Arabic/English (RTL/LTR) support.

---

## 4. Objectives

- Deliver a cohesive UI across post-meeting review drawer, personal 'My Tasks' board, and analytics view.
- Bind real-time SignalR task and notification updates into Angular Signals cleanly.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-SI-T02-ST01` | Angular Task & Notification State Services | Specify `TaskService.ts` and `NotificationService.ts` using Angular Signals (`signal`, `computed`), HTTP client methods, and SignalR subscriptions. | Frontend service interfaces and Signal store design. | Handles optimistic UI updates with automatic rollback on API failure. |
| `ATM-SI-T02-ST02` | Meeting Action-Item Review & Assignment UI | Design components displaying extracted tasks, AI confidence badges, clickable evidence transcript timestamps, inline assignee selector, and due-date picker. | Component tree and UX state specification for Meeting Task Panel. | Supports `dir="auto"` bilingual rendering for mixed Arabic/English task titles. |
| `ATM-SI-T02-ST03` | Task Tracking Board, Notification Center & Activity View | Design 'My Tasks' Kanban/list view, navbar notification bell popover with unread badges, task history drawer, and KPI activity charts. | Component specifications and route guards configuration. | All task views responsive across desktop and tablet breakpoints. |

---

## 6. Acceptance Criteria

- [ ] All Angular views strictly consume documented Backend REST and SignalR contracts.
- [ ] Full RTL/LTR support verified for Arabic and English task descriptions.

---

## 7. Expected Deliverables

- Angular Feature Component Architecture & State Management Spec.

---

## 8. Dependencies

- `ATM-SI-T01`
- `ATM-M04-T03`
- `ATM-M05-T01`
- `ATM-M06-T01`
