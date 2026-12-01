# Feature 03: Natural Language Deadline Detection and Intelligent Date Resolution

**Detect temporal expressions in meeting transcripts and resolve task deadlines using meeting context, with traceable uncertainty handling.**

---

## 1. Feature Overview

Feature 03 consumes the speaker-attributed transcript and meeting metadata produced by [Feature 01](../01-speech-to-text/README.md), plus existing task and responsibility records produced by [Feature 02](../02-automatic-task-extraction/README.md). It detects temporal expressions, classifies their role, resolves eligible expressions against the actual meeting date and available context, associates deadline records with Feature 02 task IDs, and returns provenance-rich records for downstream review and task tracking.

Feature 03 does **not** detect, create, split, describe, classify, or assign tasks. It does not replace Feature 01's ASR, diarization, transcript timestamps, or meeting metadata production. Feature 02 currently documents commitment/deadline extraction and date normalization; the ownership boundary for that overlapping functionality is an explicit architecture decision tracked in this feature. Until that decision is approved, Feature 03's scope is the temporal-resolution contract and must not cause two independent deadline records to be persisted for the same expression.

### Architectural Alignment
- **Upstream transcript**: Feature 01 transcript segments with meeting ID, segment ID, speaker reference, text, offsets/timestamps, and meeting date/timezone when available.
- **Task association input**: Feature 02 task IDs, task descriptions, source references, and responsibility context. Feature 03 uses these records; it does not recreate them.
- **Temporal understanding**: Feature 03 detects and classifies expressions, resolves dates/times when evidence is sufficient, handles corrections, and records uncertainty.
- **Downstream**: Feature 02 task lifecycle and other consumers receive versioned deadline records with source provenance and status.
- **Technology**: Reuse the existing AI service, backend, database, and frontend architecture selected by the project. No new library or service is mandated by this planning document.

---

## 2. Feature Objectives

1. Detect temporal expressions in Egyptian Arabic, Modern Standard Arabic, English, and Arabic-English code-switching.
2. Preserve raw text and transcript location for every candidate.
3. Distinguish delivery deadlines, review/milestone dates, meeting schedules, historical references, and non-deadline mentions.
4. Resolve supported expressions against the meeting date and an explicit timezone; abstain when required context is absent or ambiguous.
5. Associate temporal records only with existing Feature 02 task IDs when transcript/task evidence supports the link.
6. Represent corrections, multiple milestones, confidence, unresolved cases, and human confirmation without fabricating dates or times.

---

## 3. Module Breakdown

| Module | Name | Directory Location | Core Responsibility |
|---|---|---|---|
| Planning & Design | Requirements and Workflow | `01-planning-design/` | Requirements, user stories, use cases, integration boundaries, and temporal interpretation policy. |
| Data Engineering | Corpus and Annotation | `02-data-engineering/` | Temporal corpus curation, schema, annotation guidance, and adjudicated gold set. |
| Module 01 | Temporal Expression Detection | `03-model-development/` | Detect multilingual spans and preserve transcript provenance. |
| Module 02 | Temporal Role Classification | `03-model-development/` | Distinguish deadline, review/milestone, meeting schedule, historical/reference, and unknown. |
| Module 03 | Contextual Date Resolution | `03-model-development/` | Resolve supported relative/contextual dates and times using meeting metadata. |
| Module 04 | Task Association & Validation | `03-model-development/` | Link temporal records to Feature 02 tasks, support corrections and multiple milestones. |
| Model Evaluation | Evaluation | `03-model-development/` | Evaluate span detection, classification, resolution, association, abstention, and calibration. |
| System Integration | Deadline Contract & Review | `04-system-integration/` | Define versioned payload/persistence boundaries and human review handoff. |
| Quality & Delivery | Verification & Documentation | `05-quality-delivery/` | Unit, integration, model, end-to-end plans, and delivery documentation. |
| Project Management | Tracking | `06-project-management/` | Milestones, dependencies, and status governance. |

---

## 4. Task Breakdown

The proposed task register contains 20 tasks. See [`TASK-TRACKER.md`](TASK-TRACKER.md) for the initial status register and task links.

| Task ID | Task Name | Module / Area | Suggested Role | Priority |
|---|---|---|---|---|
| `NLD-PD-T01` | Feature Requirements | Planning & Design | Product Analyst / Systems Architect | Critical |
| `NLD-PD-T02` | User Stories | Planning & Design | Product Analyst / Technical PM | High |
| `NLD-PD-T03` | Use Cases | Planning & Design | Systems Architect / Business Analyst | High |
| `NLD-PD-T04` | System Workflow & Integration Boundary | Planning & Design | Systems Architect | Critical |
| `NLD-DE-T01` | Temporal Corpus Curation & Preprocessing | Data Engineering | Data / NLP Engineer | High |
| `NLD-DE-T02` | Temporal Annotation Schema & Gold Dataset | Data Engineering | NLP Annotation Lead / Data Engineer | Critical |
| `NLD-M01-T01` | Temporal Expression Detection | Module 01: Detection | NLP / ML Engineer | Critical |
| `NLD-M02-T01` | Temporal Role Classification | Module 02: Classification | NLP / ML Engineer | Critical |
| `NLD-M03-T01` | Contextual Date & Time Resolution | Module 03: Resolution | NLP / Backend Engineer | Critical |
| `NLD-M03-T02` | Ambiguity, Granularity & Abstention | Module 03: Resolution | NLP / Product Analyst | Critical |
| `NLD-M04-T01` | Task Association & Multi-Milestone Handling | Module 04: Association | NLP Engineer | Critical |
| `NLD-M04-T02` | Deadline Correction & Validation | Module 04: Association | NLP / Backend Engineer | High |
| `NLD-ME-T01` | Temporal Extraction Evaluation | Model Evaluation | NLP Evaluation Engineer | Critical |
| `NLD-ME-T02` | Resolution & Association Evaluation | Model Evaluation | NLP Evaluation Engineer | High |
| `NLD-ME-T03` | Confidence Calibration & Error Analysis | Model Evaluation | ML / QA Engineer | High |
| `NLD-SI-T01` | Deadline Record Contract & Persistence | System Integration | Backend Engineer (.NET) | Critical |
| `NLD-SI-T02` | Human Review Integration | System Integration | Frontend / Backend Engineer | Medium |
| `NLD-QD-T01` | Unit & Deterministic Resolution Testing | Quality & Delivery | QA / AI Developers | High |
| `NLD-QD-T02` | Integration & Contract Testing | Quality & Delivery | QA / Backend Engineer | High |
| `NLD-QD-T03` | End-to-End Testing & Documentation | Quality & Delivery | QA Lead / Technical Writer | High |

---

## 5. Dependencies Between Modules

```mermaid
flowchart TD
    F1["Feature 01<br/>Transcript + meeting metadata"] --> PD["Planning & Design<br/>Policy and contracts"]
    F2["Feature 02<br/>Existing tasks + responsibility context"] --> PD
    PD --> DE["Corpus and Annotation"]
    DE --> DET["M01 Temporal Detection"]
    DET --> ROLE["M02 Temporal Role Classification"]
    ROLE --> RES["M03 Contextual Date Resolution"]
    F1 --> RES
    RES --> ASSOC["M04 Association, Corrections & Validation"]
    F2 --> ASSOC
    DET --> EVAL["Evaluation"]
    RES --> EVAL
    ASSOC --> EVAL
    ASSOC --> API["Deadline Contract & Review"]
    API --> QA["Quality & Delivery"]
    EVAL --> QA
```

**Boundary rule:** Feature 03 receives task IDs and task context from Feature 02, then returns deadline records keyed to those IDs. If Feature 02 remains the owner of initial deadline detection/normalization, Feature 03 must be defined as its temporal-resolution component or a replacement agreed through an ADR; duplicate extraction ownership is not permitted.

---

## 6. Overall Workflow

1. Receive transcript segments and meeting metadata from Feature 01, and task records/context from Feature 02.
2. Detect temporal expression spans and preserve exact source text/location.
3. Classify each expression's role, including non-deadline roles.
4. Resolve dates/times using meeting date, explicit timezone, and available contextual anchors.
5. Associate eligible deadline/milestone records with existing task IDs; retain unassociated candidates when evidence is insufficient.
6. Apply correction precedence, compute confidence, and set resolved/ambiguous/unresolved/review status.
7. Emit versioned structured records for persistence, review, and downstream task consumers.

---

## 7. Expected Deliverables

- Traceable functional and non-functional requirements, temporal interpretation policy, user stories, use cases, and workflow.
- Feature 1/2 input and Feature 3 output contracts, including timezone, provenance, status, and correction semantics.
- Bilingual/cross-lingual annotation handbook, corpus manifest, gold dataset, and agreement report.
- Detection, role classification, contextual resolution, task association, correction, and confidence specifications.
- Evaluation protocol and language-/expression-stratified scorecards.
- Integration, human-review, testing, and operational documentation.
- Feature task tracker and dependency plan.

### Integration Contract Outline

**Feature 01 input:** `meeting_id`, transcript `segment_id`, text, speaker reference, available timestamp/offsets, transcript revision, and meeting start date/timezone when provided. Feature 03 must preserve absent values as absent; it must not infer missing meeting metadata from the current date, machine locale, or speaker location.

**Feature 02 input:** existing `task_id`, task description, source transcript references, and available task/responsibility context. Feature 03 may associate temporal candidates to these IDs but may not create or alter task identity.

**Feature 03 output (illustrative):**

```json
{
  "schema_version": "1.0",
  "meeting_id": "meeting-456",
  "task_id": "task-123",
  "milestone_type": "final_delivery",
  "deadline": {
    "raw_expression": "بكرة قبل الساعة 5",
    "source": {
      "segment_id": "segment-42",
      "start_ms": 182000,
      "end_ms": 184500,
      "speaker_id": "speaker-2"
    },
    "resolved_date": "2026-12-02",
    "resolved_time": "17:00:00",
    "timezone": "Africa/Cairo",
    "resolved_at": "2026-12-02T17:00:00+02:00",
    "granularity": "minute",
    "confidence": {
      "detection": 0.98,
      "classification": 0.94,
      "resolution": 0.96,
      "task_association": 0.91
    },
    "status": "resolved",
    "ambiguity_reasons": [],
    "correction_of": null
  }
}
```

The example illustrates field intent only. The concrete schema, required/nullable fields, ID formats, timestamps, and confidence semantics must be approved in `NLD-SI-T01`. Unassociated candidates use a null task ID; date-only or unresolved expressions use null for unsupported date/time fields. Recommended statuses are `resolved`, `ambiguous`, `unresolved`, `needs_review`, `rejected`, and `superseded`. A correction links the current record to the superseded record while retaining both source expressions.

---

## 8. Feature Completion Criteria

- [ ] All ST01–ST04 requirements have an owner, test method, and linked deliverable.
- [ ] Feature 1 and Feature 2 contracts and deadline ownership boundary are agreed and documented.
- [ ] All records retain raw expression and source location; no unsupported exact date/time is emitted.
- [ ] Date/time results use the meeting date and explicit timezone context; missing context is represented, not fabricated.
- [ ] Gold-set evaluation reports metrics separately for Egyptian Arabic, MSA, English, and code-switching where sample sizes permit.
- [ ] Integration and QA documents define reproducible contract and deterministic date-resolution checks.
- [ ] Task tracker links resolve and no task ID is duplicated within Feature 03.

---

## 9. Open Architecture Decisions

1. Resolve overlap with Feature 02's Module 03 deadline extraction and date normalization: replace, delegate, or consume its candidates.
2. Select the authoritative meeting timezone source and fallback behavior when it is absent. No default timezone is assumed here.
3. Define calendar/week conventions for `آخر الأسبوع` / “end of the week,” and whether workspace locale can configure them.
4. Define weekday semantics for “next Monday” and Arabic equivalents near week boundaries.
5. Define whether “end of month/week” resolves to a date only or also a time; this plan does not invent an end-of-day time.
6. Identify the authoritative source for “before the next meeting” and what to do when no upcoming meeting is available.
7. Decide deadline-record persistence, review UI ownership, human reviewer role, and audit retention.
8. Approve corpus/privacy rules and model/evaluation gates after baseline measurement; numeric performance targets are not asserted without that baseline.
