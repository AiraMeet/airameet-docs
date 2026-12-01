# Feature 02 — Task Tracker

**Feature**: Automatic Task, Responsibility, and Commitment Extraction with User Assignment and Task Tracking  
**Total Tasks**: 40  
**Initial Baseline**: All tasks initialized as `Unassigned` and `Not Started`.

---

## Master Task Status Table

| Task ID | Task Name | Module | Assignee | Priority | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`ATM-PD-T01`](01-planning-design/ATM-PD-T01-feature-requirements.md) | Feature Requirements | Planning & Design | Unassigned | Critical | Not Started |
| [`ATM-PD-T02`](01-planning-design/ATM-PD-T02-user-stories.md) | User Stories | Planning & Design | Unassigned | High | Not Started |
| [`ATM-PD-T03`](01-planning-design/ATM-PD-T03-use-cases.md) | Use Cases | Planning & Design | Unassigned | High | Not Started |
| [`ATM-PD-T04`](01-planning-design/ATM-PD-T04-system-workflow.md) | System Workflow | Planning & Design | Unassigned | Critical | Not Started |
| [`ATM-DE-T01`](02-data-engineering/ATM-DE-T01-transcript-corpus-curation.md) | Transcript Corpus Curation & Preprocessing | Data Engineering | Unassigned | High | Not Started |
| [`ATM-DE-T02`](02-data-engineering/ATM-DE-T02-annotation-schema-and-gold-dataset.md) | Extraction Annotation Schema & Gold Dataset | Data Engineering | Unassigned | Critical | Not Started |
| [`ATM-M01-T01`](03-model-development/ATM-M01-T01-task-detection.md) | Task Detection | Module 01: Task & Action Item Detection | Unassigned | Critical | Not Started |
| [`ATM-M01-T02`](03-model-development/ATM-M01-T02-action-item-identification.md) | Action Item Identification | Module 01: Task & Action Item Detection | Unassigned | Critical | Not Started |
| [`ATM-M01-T03`](03-model-development/ATM-M01-T03-task-description-extraction.md) | Task Description Extraction | Module 01: Task & Action Item Detection | Unassigned | High | Not Started |
| [`ATM-M01-T04`](03-model-development/ATM-M01-T04-task-classification.md) | Task Classification | Module 01: Task & Action Item Detection | Unassigned | Medium | Not Started |
| [`ATM-M02-T01`](03-model-development/ATM-M02-T01-speaker-identification.md) | Speaker Identification | Module 02: Responsibility Extraction | Unassigned | Critical | Not Started |
| [`ATM-M02-T02`](03-model-development/ATM-M02-T02-responsible-person-detection.md) | Responsible Person Detection | Module 02: Responsibility Extraction | Unassigned | Critical | Not Started |
| [`ATM-M02-T03`](03-model-development/ATM-M02-T03-user-mention-recognition.md) | User Mention Recognition | Module 02: Responsibility Extraction | Unassigned | High | Not Started |
| [`ATM-M02-T04`](03-model-development/ATM-M02-T04-responsibility-mapping.md) | Responsibility Mapping | Module 02: Responsibility Extraction | Unassigned | Critical | Not Started |
| [`ATM-M03-T01`](03-model-development/ATM-M03-T01-commitment-detection.md) | Commitment Detection | Module 03: Commitment & Deadline Extraction | Unassigned | High | Not Started |
| [`ATM-M03-T02`](03-model-development/ATM-M03-T02-deadline-extraction.md) | Deadline Extraction | Module 03: Commitment & Deadline Extraction | Unassigned | Critical | Not Started |
| [`ATM-M03-T03`](03-model-development/ATM-M03-T03-date-time-normalization.md) | Date & Time Normalization | Module 03: Commitment & Deadline Extraction | Unassigned | Critical | Not Started |
| [`ATM-M03-T04`](03-model-development/ATM-M03-T04-commitment-classification.md) | Commitment Classification | Module 03: Commitment & Deadline Extraction | Unassigned | Medium | Not Started |
| [`ATM-ME-T01`](03-model-development/ATM-ME-T01-extraction-evaluation.md) | Extraction Evaluation | Model Development & Evaluation | Unassigned | Critical | Not Started |
| [`ATM-ME-T02`](03-model-development/ATM-ME-T02-model-evaluation.md) | Model Evaluation | Model Development & Evaluation | Unassigned | High | Not Started |
| [`ATM-ME-T03`](03-model-development/ATM-ME-T03-accuracy-testing.md) | Accuracy Testing | Model Development & Evaluation | Unassigned | High | Not Started |
| [`ATM-SI-T01`](04-system-integration/ATM-SI-T01-task-management-api.md) | Task Management API | System Integration & APIs | Unassigned | Critical | Not Started |
| [`ATM-M04-T01`](04-system-integration/ATM-M04-T01-user-matching.md) | User Matching | Module 04: User Assignment & Task Management | Unassigned | Critical | Not Started |
| [`ATM-M04-T02`](04-system-integration/ATM-M04-T02-task-assignment.md) | Task Assignment | Module 04: User Assignment & Task Management | Unassigned | Critical | Not Started |
| [`ATM-M04-T03`](04-system-integration/ATM-M04-T03-manual-assignment-reassignment.md) | Manual Assignment and Reassignment | Module 04: User Assignment & Task Management | Unassigned | High | Not Started |
| [`ATM-M04-T04`](04-system-integration/ATM-M04-T04-assignment-validation.md) | Assignment Validation | Module 04: User Assignment & Task Management | Unassigned | High | Not Started |
| [`ATM-M05-T01`](04-system-integration/ATM-M05-T01-task-status-management.md) | Task Status Management | Module 05: Task Tracking & Status Management | Unassigned | Critical | Not Started |
| [`ATM-M05-T02`](04-system-integration/ATM-M05-T02-progress-tracking.md) | Progress Tracking | Module 05: Task Tracking & Status Management | Unassigned | High | Not Started |
| [`ATM-M05-T03`](04-system-integration/ATM-M05-T03-overdue-task-detection.md) | Overdue Task Detection | Module 05: Task Tracking & Status Management | Unassigned | High | Not Started |
| [`ATM-M05-T04`](04-system-integration/ATM-M05-T04-task-history.md) | Task History | Module 05: Task Tracking & Status Management | Unassigned | Medium | Not Started |
| [`ATM-M06-T01`](04-system-integration/ATM-M06-T01-task-notifications.md) | Task Notifications | Module 06: Notifications & Reporting | Unassigned | High | Not Started |
| [`ATM-M06-T02`](04-system-integration/ATM-M06-T02-deadline-reminders.md) | Deadline Reminders | Module 06: Notifications & Reporting | Unassigned | High | Not Started |
| [`ATM-M06-T03`](04-system-integration/ATM-M06-T03-task-summary.md) | Task Summary | Module 06: Notifications & Reporting | Unassigned | Medium | Not Started |
| [`ATM-M06-T04`](04-system-integration/ATM-M06-T04-user-activity-reports.md) | User Activity Reports | Module 06: Notifications & Reporting | Unassigned | Medium | Not Started |
| [`ATM-SI-T02`](04-system-integration/ATM-SI-T02-frontend-integration.md) | Frontend Integration | System Integration & Frontend | Unassigned | Critical | Not Started |
| [`ATM-QD-T01`](05-quality-delivery/ATM-QD-T01-unit-testing.md) | Unit Testing | Quality & Delivery | Unassigned | High | Not Started |
| [`ATM-QD-T02`](05-quality-delivery/ATM-QD-T02-integration-testing.md) | Integration Testing | Quality & Delivery | Unassigned | High | Not Started |
| [`ATM-QD-T03`](05-quality-delivery/ATM-QD-T03-model-testing.md) | Model Testing | Quality & Delivery | Unassigned | Critical | Not Started |
| [`ATM-QD-T04`](05-quality-delivery/ATM-QD-T04-end-to-end-testing.md) | End-to-End Testing | Quality & Delivery | Unassigned | Critical | Not Started |
| [`ATM-QD-T05`](05-quality-delivery/ATM-QD-T05-documentation.md) | Documentation | Quality & Delivery | Unassigned | Medium | Not Started |
