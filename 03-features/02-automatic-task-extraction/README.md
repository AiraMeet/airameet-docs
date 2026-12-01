# Feature 02: Automatic Task, Responsibility, and Commitment Extraction with User Assignment and Task Tracking

**Transform bilingual meeting conversations into verified, assigned, and trackable team commitments.**

---

## 1. Feature Overview

Feature 02 extends AiraMeet's speech-to-text foundation ([Feature 01](../01-speech-to-text/README.md)) by automatically analyzing timestamped, speaker-attributed meeting transcripts (Egyptian Arabic, English, and Arabic-English code-switching) to extract actionable **tasks**, **responsible owners**, and **commitments/deadlines**, match them to platform users, manage execution lifecycles, and deliver reminders and activity reports.

### Architectural Alignment
- **Upstream Input**: Speaker-attributed transcript segments (`meeting_id`, `user_id` / `speaker_id`, `text`, `start_ms`, `end_ms`) produced by Feature 01.
- **AI Extraction Engine**: Python 3.11+, FastAPI, PyTorch/Transformers serving context-aware NLP extraction models for bilingual task, owner, and temporal inference.
- **Backend Governance**: ASP.NET Core 8/9 Clean Architecture (`Domain`, `Application`, `Infrastructure`, `Api`), SQL Server 2022, Redis 7.2, SignalR hubs, and background hosted workers.
- **Frontend Experience**: Angular 17+ Standalone Components, Reactive Signals, Tailwind CSS with full RTL/LTR (`dir="auto"`) rendering.

---

## 2. Feature Objectives

1. **Automated Action Capture**: Detect tasks and decompose compound action items accurately across Arabic, English, and mixed technical speech without losing source transcript provenance.
2. **Accountable Ownership Resolution**: Identify self-assignments, direct delegations, and bilingual user mentions, resolving candidates deterministically or via human-in-the-loop confirmation.
3. **Structured Commitment & Deadline Governance**: Distinguish firm commitments from tentative ideas and normalize natural-language due dates into timezone-aware ISO-8601 UTC timestamps.
4. **End-to-End Task Lifecycle Tracking**: Enforce validated task statuses, track progress percentages and blockers, detect overdue tasks automatically, and maintain an immutable audit trail.
5. **Proactive Notifications & Reporting**: Deliver real-time in-app/email notifications, pre-deadline reminders, post-meeting task summaries, and privacy-respecting user activity analytics.

---

## 3. Module Breakdown

The core feature capabilities are decomposed into **six functional modules**, complemented by **Planning & Design**, **Data Engineering**, **Model Evaluation**, **Integration APIs/UI**, and **Quality & Delivery**:

| Module | Name | Directory Location | Core Responsibility |
| :--- | :--- | :--- | :--- |
| **Module 01** | **Task & Action Item Detection** | [`03-model-development/module-01-task-action-item-detection/`](03-model-development/module-01-task-action-item-detection/) | Classify actionable utterances, split compound tasks, resolve coreferences into clean titles/descriptions, and categorize tasks. |
| **Module 02** | **Responsibility Extraction** | [`03-model-development/module-02-responsibility-extraction/`](03-model-development/module-02-responsibility-extraction/) | Process speaker turns, detect self/delegated ownership, recognize bilingual `@mentions`, and map tasks to ranked owner candidates. |
| **Module 03** | **Commitment & Deadline Extraction** | [`03-model-development/module-03-commitment-deadline-extraction/`](03-model-development/module-03-commitment-deadline-extraction/) | Detect verbal commitments, extract deadline expressions, normalize relative/explicit dates to UTC, and classify certainty. |
| **Module 04** | **User Assignment & Task Management** | [`04-system-integration/module-04-user-assignment-task-management/`](04-system-integration/module-04-user-assignment-task-management/) | Match extracted candidates to `ApplicationUser` profiles, auto-assign or queue for confirmation, handle manual reassignments, and validate RBAC/concurrency. |
| **Module 05** | **Task Tracking & Status Management** | [`04-system-integration/module-05-task-tracking-status-management/`](04-system-integration/module-05-task-tracking-status-management/) | Enforce finite-state status transitions, track progress/blockers, detect overdue tasks via distributed workers, and persist immutable `TaskHistory`. |
| **Module 06** | **Notifications & Reporting** | [`04-system-integration/module-06-notifications-reporting/`](04-system-integration/module-06-notifications-reporting/) | Dispatch SignalR/email alerts, schedule pre-deadline reminders, generate post-meeting summaries, and compute user activity KPIs. |

### Supporting Directory Responsibilities
- [`01-planning-design/`](01-planning-design/README.md) — Feature requirements, user stories, use cases, and end-to-end system workflow.
- [`02-data-engineering/`](02-data-engineering/README.md) — Transcript preprocessing, context windowing, and bilingual gold-standard annotation guidelines.
- [`03-model-development/`](03-model-development/README.md) — Modules 01–03 plus Extraction Evaluation, Model Evaluation, and Accuracy Testing.
- [`04-system-integration/`](04-system-integration/README.md) — Task Management API, Modules 04–06, and Angular Frontend Integration.
- [`05-quality-delivery/`](05-quality-delivery/README.md) — Unit, Integration, Model, and End-to-End testing specs plus feature documentation.
- [`06-project-management/`](06-project-management/README.md) — Delivery phase governance and cross-reference to [`TASK-TRACKER.md`](TASK-TRACKER.md).

---

## 4. Task Breakdown

A total of **40 structured tasks** (each in its own folder with a detailed `README.md` and actionable subtasks) cover the full feature lifecycle. See [`TASK-TRACKER.md`](TASK-TRACKER.md) for live status tracking.

| Task ID | Task Name | Module / Area | Suggested Role | Priority | Subtasks |
| :--- | :--- | :--- | :--- | :---: | :---: |
| `ATM-PD-T01` | [Feature Requirements](01-planning-design/ATM-PD-T01-feature-requirements.md) | Planning & Design | Product Analyst / Systems Architect | `Critical` | 3 |
| `ATM-PD-T02` | [User Stories](01-planning-design/ATM-PD-T02-user-stories.md) | Planning & Design | Product Analyst / Technical PM | `High` | 3 |
| `ATM-PD-T03` | [Use Cases](01-planning-design/ATM-PD-T03-use-cases.md) | Planning & Design | Systems Architect / Business Analyst | `High` | 3 |
| `ATM-PD-T04` | [System Workflow](01-planning-design/ATM-PD-T04-system-workflow.md) | Planning & Design | Systems Architect | `Critical` | 3 |
| `ATM-DE-T01` | [Transcript Corpus Curation & Preprocessing](02-data-engineering/ATM-DE-T01-transcript-corpus-curation.md) | Data Engineering | Data / NLP Engineer | `High` | 3 |
| `ATM-DE-T02` | [Extraction Annotation Schema & Gold Dataset](02-data-engineering/ATM-DE-T02-annotation-schema-and-gold-dataset.md) | Data Engineering | NLP Annotation Lead / Data Engineer | `Critical` | 3 |
| `ATM-M01-T01` | [Task Detection](03-model-development/ATM-M01-T01-task-detection.md) | Module 01: Task & Action Item Detection | NLP / ML Engineer | `Critical` | 3 |
| `ATM-M01-T02` | [Action Item Identification](03-model-development/ATM-M01-T02-action-item-identification.md) | Module 01: Task & Action Item Detection | NLP / ML Engineer | `Critical` | 3 |
| `ATM-M01-T03` | [Task Description Extraction](03-model-development/ATM-M01-T03-task-description-extraction.md) | Module 01: Task & Action Item Detection | NLP / ML Engineer | `High` | 3 |
| `ATM-M01-T04` | [Task Classification](03-model-development/ATM-M01-T04-task-classification.md) | Module 01: Task & Action Item Detection | NLP / ML Engineer | `Medium` | 3 |
| `ATM-M02-T01` | [Speaker Identification](03-model-development/ATM-M02-T01-speaker-identification.md) | Module 02: Responsibility Extraction | NLP / Backend Integration Engineer | `Critical` | 3 |
| `ATM-M02-T02` | [Responsible Person Detection](03-model-development/ATM-M02-T02-responsible-person-detection.md) | Module 02: Responsibility Extraction | NLP / ML Engineer | `Critical` | 3 |
| `ATM-M02-T03` | [User Mention Recognition](03-model-development/ATM-M02-T03-user-mention-recognition.md) | Module 02: Responsibility Extraction | NLP / ML Engineer | `High` | 3 |
| `ATM-M02-T04` | [Responsibility Mapping](03-model-development/ATM-M02-T04-responsibility-mapping.md) | Module 02: Responsibility Extraction | NLP / Backend Engineer | `Critical` | 3 |
| `ATM-M03-T01` | [Commitment Detection](03-model-development/ATM-M03-T01-commitment-detection.md) | Module 03: Commitment & Deadline Extraction | NLP / ML Engineer | `High` | 3 |
| `ATM-M03-T02` | [Deadline Extraction](03-model-development/ATM-M03-T02-deadline-extraction.md) | Module 03: Commitment & Deadline Extraction | NLP / ML Engineer | `Critical` | 3 |
| `ATM-M03-T03` | [Date & Time Normalization](03-model-development/ATM-M03-T03-date-time-normalization.md) | Module 03: Commitment & Deadline Extraction | NLP / Backend Engineer | `Critical` | 3 |
| `ATM-M03-T04` | [Commitment Classification](03-model-development/ATM-M03-T04-commitment-classification.md) | Module 03: Commitment & Deadline Extraction | NLP / ML Engineer | `Medium` | 3 |
| `ATM-ME-T01` | [Extraction Evaluation](03-model-development/ATM-ME-T01-extraction-evaluation.md) | Model Development & Evaluation | NLP Evaluation Engineer | `Critical` | 3 |
| `ATM-ME-T02` | [Model Evaluation](03-model-development/ATM-ME-T02-model-evaluation.md) | Model Development & Evaluation | ML / Inference Engineer | `High` | 3 |
| `ATM-ME-T03` | [Accuracy Testing](03-model-development/ATM-ME-T03-accuracy-testing.md) | Model Development & Evaluation | QA / ML Test Engineer | `High` | 3 |
| `ATM-SI-T01` | [Task Management API](04-system-integration/ATM-SI-T01-task-management-api.md) | System Integration & APIs | Backend Engineer (.NET) | `Critical` | 3 |
| `ATM-M04-T01` | [User Matching](04-system-integration/ATM-M04-T01-user-matching.md) | Module 04: User Assignment & Task Management | Backend Engineer (.NET) | `Critical` | 3 |
| `ATM-M04-T02` | [Task Assignment](04-system-integration/ATM-M04-T02-task-assignment.md) | Module 04: User Assignment & Task Management | Backend Engineer (.NET) | `Critical` | 3 |
| `ATM-M04-T03` | [Manual Assignment and Reassignment](04-system-integration/ATM-M04-T03-manual-assignment-reassignment.md) | Module 04: User Assignment & Task Management | Backend Engineer (.NET) | `High` | 3 |
| `ATM-M04-T04` | [Assignment Validation](04-system-integration/ATM-M04-T04-assignment-validation.md) | Module 04: User Assignment & Task Management | Backend Security Engineer (.NET) | `High` | 3 |
| `ATM-M05-T01` | [Task Status Management](04-system-integration/ATM-M05-T01-task-status-management.md) | Module 05: Task Tracking & Status Management | Backend Engineer (.NET) | `Critical` | 3 |
| `ATM-M05-T02` | [Progress Tracking](04-system-integration/ATM-M05-T02-progress-tracking.md) | Module 05: Task Tracking & Status Management | Backend Engineer (.NET) | `High` | 3 |
| `ATM-M05-T03` | [Overdue Task Detection](04-system-integration/ATM-M05-T03-overdue-task-detection.md) | Module 05: Task Tracking & Status Management | Backend Engineer (.NET) | `High` | 3 |
| `ATM-M05-T04` | [Task History](04-system-integration/ATM-M05-T04-task-history.md) | Module 05: Task Tracking & Status Management | Backend Engineer (.NET) | `Medium` | 3 |
| `ATM-M06-T01` | [Task Notifications](04-system-integration/ATM-M06-T01-task-notifications.md) | Module 06: Notifications & Reporting | Backend Engineer (.NET) | `High` | 3 |
| `ATM-M06-T02` | [Deadline Reminders](04-system-integration/ATM-M06-T02-deadline-reminders.md) | Module 06: Notifications & Reporting | Backend Engineer (.NET) | `High` | 3 |
| `ATM-M06-T03` | [Task Summary](04-system-integration/ATM-M06-T03-task-summary.md) | Module 06: Notifications & Reporting | Backend / AI Integration Engineer | `Medium` | 3 |
| `ATM-M06-T04` | [User Activity Reports](04-system-integration/ATM-M06-T04-user-activity-reports.md) | Module 06: Notifications & Reporting | Backend Engineer (.NET) | `Medium` | 3 |
| `ATM-SI-T02` | [Frontend Integration](04-system-integration/ATM-SI-T02-frontend-integration.md) | System Integration & Frontend | Frontend Engineer (Angular) | `Critical` | 3 |
| `ATM-QD-T01` | [Unit Testing](05-quality-delivery/ATM-QD-T01-unit-testing.md) | Quality & Delivery | Backend / Frontend / AI Developers | `High` | 3 |
| `ATM-QD-T02` | [Integration Testing](05-quality-delivery/ATM-QD-T02-integration-testing.md) | Quality & Delivery | QA / Backend Engineer | `High` | 3 |
| `ATM-QD-T03` | [Model Testing](05-quality-delivery/ATM-QD-T03-model-testing.md) | Quality & Delivery | QA / ML Test Engineer | `Critical` | 3 |
| `ATM-QD-T04` | [End-to-End Testing](05-quality-delivery/ATM-QD-T04-end-to-end-testing.md) | Quality & Delivery | QA Automation Lead | `Critical` | 3 |
| `ATM-QD-T05` | [Documentation](05-quality-delivery/ATM-QD-T05-documentation.md) | Quality & Delivery | Technical Writer / Systems Architect | `Medium` | 3 |

---

## 5. Dependencies Between Modules

```mermaid
flowchart TD
    F1["Feature 01: Speech-to-Text<br/>(Speaker-Attributed Transcripts)"] --> PD["01-planning-design<br/>(Requirements & Workflow)"]
    PD --> DE["02-data-engineering<br/>(Gold Corpus & Annotation)"]
    
    DE --> M01["Module 01: Task & Action<br/>Item Detection"]
    F1 --> M02["Module 02: Responsibility<br/>Extraction"]
    M01 --> M02
    M01 --> M03["Module 03: Commitment &<br/>Deadline Extraction"]
    DE --> M03
    
    M01 --> EVAL["Model & Extraction<br/>Evaluation (ATM-ME)"]
    M02 --> EVAL
    M03 --> EVAL
    
    PD --> SIAPI["Task Management API<br/>(ATM-SI-T01)"]
    M02 --> M04["Module 04: User Assignment<br/>& Task Management"]
    SIAPI --> M04
    
    M03 --> M05["Module 05: Task Tracking<br/>& Status Management"]
    M04 --> M05
    
    M04 --> M06["Module 06: Notifications<br/>& Reporting"]
    M05 --> M06
    
    SIAPI --> FE["Frontend Integration<br/>(ATM-SI-T02)"]
    M04 --> FE
    M05 --> FE
    M06 --> FE
    
    EVAL --> QA["05-quality-delivery<br/>(Unit, Integration, Model, E2E)"]
    FE --> QA
```

### Key Cross-Module Dependency Rules
1. **Extraction Pipeline Coupling**: Module 02 (Responsibility) and Module 03 (Commitment/Deadline) depend on Module 01 (Task Detection) to anchor owners and due dates to discrete atomic task spans.
2. **Identity & Matching Bridge**: Module 04 (User Assignment) bridges AI-extracted speaker/mention candidates from Module 02 with ASP.NET Core `ApplicationUser` and `MeetingParticipant` records.
3. **Deadline & Overdue Chain**: Module 05 (Overdue Detection) and Module 06 (Deadline Reminders) rely strictly on ISO-8601 UTC normalized timestamps produced by Module 03 (`ATM-M03-T03`).
4. **Frontend Parallelism**: Once `ATM-PD-T04` (System Workflow) and `ATM-SI-T01` (OpenAPI/SignalR contracts) are frozen, Frontend integration (`ATM-SI-T02`) can develop against mock DTOs in parallel with Modules 04–06.

---

## 6. Overall Workflow

```mermaid
sequenceDiagram
    participant F1 as Feature 01 (Transcripts)
    participant AI as FastAPI NLP Extraction<br/>(Modules 01–03)
    participant BE as ASP.NET Core Task API<br/>(Modules 04–05)
    participant DB as SQL Server / Redis
    participant BG as Background Workers<br/>(Overdue & Reminders)
    participant Notify as SignalR & Email<br/>(Module 06)
    participant UI as Angular Client

    F1->>AI: Finalized speaker-attributed transcript segments
    AI->>AI: M01 Detect & classify tasks<br/>M02 Map speaker/mentions<br/>M03 Extract & normalize deadlines
    AI->>BE: Structured extraction payload (idempotent batch)
    BE->>BE: M04 Match users & validate assignment
    BE->>DB: Persist Tasks, Commitments, History & Audit
    BE->>Notify: Emit TaskCreated / TaskAssigned events
    Notify-->>UI: Push live SignalR updates + Email alerts
    UI->>BE: Host confirms/reassigns; Assignee updates progress
    BE->>DB: Validate state transition (M05) & log TaskHistory
    BG->>DB: Scan deadlines every 15m (Overdue & T-24h/T-2h)
    BG->>Notify: Trigger Deadline Reminders & Overdue Escalations
```

1. **Transcript Ingestion**: Completed or segmented speaker-attributed transcripts arrive from Feature 01 with meeting timezone and participant roster context.
2. **AI Extraction (Modules 01–03)**: The NLP pipeline identifies actionable items, resolves coreferences, maps responsible owners, detects commitment certainty, and normalizes deadlines to UTC.
3. **Validation & Assignment (Module 04)**: The ASP.NET Core backend deduplicates incoming candidates, matches owners to `ApplicationUser` IDs, auto-assigns high-confidence items, and queues ambiguous items for Host review.
4. **Lifecycle Tracking (Module 05)**: Users confirm, reassign, update progress percentages, flag blockers, and transition statuses through a validated state machine backed by append-only `TaskHistory`.
5. **Proactive Engagement & Reporting (Module 06)**: Multi-channel alerts, scheduled deadline reminders, post-meeting task summaries, and user activity KPIs keep teams aligned after every meeting.

---

## 7. Expected Deliverables

- **Planning Artifacts**: Traceable FR/NFR specs, Agile user stories, use case specifications, and system architecture/workflow diagrams (`01-planning-design/`).
- **Data Assets**: Preprocessing rules, context-windowing specs, annotation guidelines, and IAA-verified gold evaluation corpus (`02-data-engineering/`).
- **AI Extraction Specifications & Benchmarks**: Module 01–03 architectures, model selection ADRs, stratified F1 scorecards, and ASR-noise robustness reports (`03-model-development/`).
- **Backend & Frontend Integration Specifications**: SQL Server EF schema, OpenAPI/SignalR contracts, user-matching/RBAC policies, background reminder/overdue workers, and Angular component specs (`04-system-integration/`).
- **Quality & Operational Assets**: Unit, Integration, Model Load, and Playwright E2E test matrices plus developer/operations runbooks (`05-quality-delivery/`).
- **Project Tracking**: Centralized task register in [`TASK-TRACKER.md`](TASK-TRACKER.md).

---

## 8. Feature Completion Criteria

Feature 02 documentation and delivery planning are considered complete when:
- [ ] All 6 functional modules and supporting directories are fully decomposed into atomic tasks and subtasks with zero circular dependencies.
- [ ] Every task folder contains a standardized `README.md` with all 10 mandatory sections and verifiable acceptance criteria.
- [ ] Every task is indexed in [`TASK-TRACKER.md`](TASK-TRACKER.md) with valid links and consistent IDs.
- [ ] Cross-service contracts align cleanly with Feature 01 (`01-speech-to-text`), ASP.NET Core Clean Architecture, FastAPI AI service, and Angular 17+ frontend standards.
