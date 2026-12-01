# 06. Project Management

This directory tracks delivery milestones, execution phases, cross-team coordination, and governance for **Feature 02: Automatic Task, Responsibility, and Commitment Extraction with User Assignment and Task Tracking**.

- **Live Task Status & Assignments**: See [`../TASK-TRACKER.md`](../TASK-TRACKER.md).
- **Feature Entry Point & Architecture Overview**: See [`../README.md`](...md).

## Execution Phases

| Phase | Scope | Primary Task Groups | Exit Gate |
| :--- | :--- | :--- | :--- |
| **Phase 1: Planning & Data Foundation** | Requirements, User Stories, Use Cases, System Workflow, Gold Corpus | `ATM-PD-T01..04`, `ATM-DE-T01..02` | Approved contracts & gold evaluation corpus (IAA >= 0.80). |
| **Phase 2: AI Extraction Modules** | Modules 01–03 (Task, Responsibility, Commitment Extraction) & Model Evaluation | `ATM-M01..M03`, `ATM-ME-T01..03` | Extraction F1 >= 0.85, Owner >= 0.82, Date Norm >= 0.90. |
| **Phase 3: Backend API & Core Modules** | Task API, Modules 04–06 (Matching, Assignment, Tracking, Notifications, Reports) | `ATM-SI-T01`, `ATM-M04..M06` | All REST, SignalR, RBAC, and worker specs verified. |
| **Phase 4: Frontend & Quality Delivery** | Angular UI integration, Unit/Integration/Model/E2E testing, Documentation | `ATM-SI-T02`, `ATM-QD-T01..05` | All E2E user journeys green; production runbook complete. |
