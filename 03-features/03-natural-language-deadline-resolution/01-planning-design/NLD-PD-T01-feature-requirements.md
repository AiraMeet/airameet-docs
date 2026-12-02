# NLD-PD-T01: Feature Requirements

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-PD-T01` |
| **2. Task Name** | Feature Requirements |
| **Module / Area** | Planning & Design |
| **9. Suggested Assignee Role** | Product Analyst / Systems Architect |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Define traceable functional and non-functional requirements for temporal expression detection, contextual date resolution, deadline association, validation, confidence, and human review. Explicitly separate Feature 03 temporal understanding from Feature 02 task extraction.

---

## 4. Objectives

- Formalize ST01–ST04 requirements using EARS/MoSCoW.
- Record measurable evaluation criteria and mark proposed gates separately from approved targets.
- Document ambiguity, timezone, provenance, and abstention rules.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-PD-T01-ST01` | Functional Requirements Specification | Map ST01–ST04 into uniquely identified, testable requirements. | FR matrix covering detection, resolution, association, correction, and review. | Every requirement has input/evidence, expected behavior, and verification method. |
| `NLD-PD-T01-ST02` | Non-Functional Requirements & Baselines | Define evaluation, latency, traceability, privacy, and reliability measures; baseline before setting release thresholds. | NFR matrix with metric, measurement procedure, baseline, proposed target, and approval state. | No target is presented as approved without baseline and stakeholder rationale. |
| `NLD-PD-T01-ST03` | Edge-Case & Ambiguity Catalogue | Specify multilingual and contextual edge cases with safe fallback behavior. | Bilingual/cross-lingual handling matrix. | At least 15 cases span the four language groups and missing-context conditions. |

---

## 6. Acceptance Criteria

- [ ] [ ] FRs cover ST01–ST04 and prohibit fabricated exact dates/times.
- [ ] [ ] Every NFR has a measurable method and distinguishes baseline from target.
- [ ] [ ] Feature 1/2 responsibilities and unresolved policies are explicit.

---

## 7. Expected Deliverables

- Feature Requirements Specification
- Edge-Case Handling Matrix.

---

## 8. Dependencies

- Feature 01 Transcript Contract
- Feature 02 Task/Responsibility Contract

---

## 9. Functional Requirements

The following requirements are the Feature 03 baseline. They are written as verifiable system behaviors; implementation thresholds remain subject to baseline measurement and approval.

| Requirement ID | Priority | Requirement | Verification |
|---|---|---|---|
| `NLD-FR-01` | Must | The system shall detect temporal expression spans in Egyptian Arabic, MSA, English, and Arabic-English code-switching transcript segments. | Stratified annotated corpus evaluation. |
| `NLD-FR-02` | Must | For each candidate, the system shall preserve the exact raw expression and all available source segment, speaker, timestamp, and offset references. | Schema and provenance tests. |
| `NLD-FR-03` | Must | The system shall distinguish task deadlines from review/milestone dates, meeting schedules, historical references, and unknown temporal mentions. | Role-classification gold set. |
| `NLD-FR-04` | Must | The system shall resolve relative expressions against the meeting date supplied by Feature 1, never the service execution date. | Deterministic reference-date tests. |
| `NLD-FR-05` | Must | The system shall use an explicit timezone supplied by the agreed integration contract and shall not substitute a host-local or invented timezone. | Missing-timezone and offset tests. |
| `NLD-FR-06` | Must | The system shall resolve only expressions for which required date, timezone, and contextual anchor evidence is available. | Ambiguity/abstention tests. |
| `NLD-FR-07` | Must | The system shall associate records only to task IDs provided by Feature 2 and shall not create, split, or rewrite tasks. | Contract and foreign-key validation. |
| `NLD-FR-08` | Must | The system shall allow multiple distinct milestone records for one task when the transcript supports them. | Multi-milestone fixtures. |
| `NLD-FR-09` | Must | The system shall preserve explicit deadline corrections, link the corrected record to the superseded record, and retain both source expressions. | Correction sequence tests. |
| `NLD-FR-10` | Must | The system shall report confidence and status independently and support at least `resolved`, `ambiguous`, and `unresolved`. | Schema and status transition tests. |
| `NLD-FR-11` | Must | The system shall leave a task without a deadline when no deadline evidence is present. | Negative examples in evaluation corpus. |
| `NLD-FR-12` | Should | The system shall make records with unreliable resolution or association available for authorized human confirmation. | Review workflow test. |
| `NLD-FR-13` | Must | The system shall represent date-only and partial expressions at their supported granularity without adding an unstated time. | Date-only and partial-date tests. |

## 10. Non-Functional Requirements and Measurement Plan

Feature 03 does not set unsupported numeric release targets. The following metrics must be baselined on the adjudicated dataset; release thresholds are proposed only after a representative pilot and product risk review.

| NFR ID | Measure | Required reporting | Threshold status |
|---|---|---|---|
| `NLD-NFR-01` | Detection precision, recall, and F1 | Exact-span and documented relaxed-span scores, by language and expression type. | Baseline first; release gate TBD. |
| `NLD-NFR-02` | Role classification quality | Per-class precision/recall/F1 and confusion matrix for deadline, milestone, schedule, historical, unknown. | Baseline first; release gate TBD. |
| `NLD-NFR-03` | Resolution accuracy | Exact date accuracy on resolvable cases; date-time and timezone correctness reported separately. | Baseline first; release gate TBD. |
| `NLD-NFR-04` | Task association quality | Correct-task rate, unassociated precision, and multi-milestone relation accuracy. | Baseline first; release gate TBD. |
| `NLD-NFR-05` | False precision | Rate of exact date/time output on adjudicated ambiguous or unresolvable cases. | Must be measured; acceptable ceiling requires product approval. |
| `NLD-NFR-06` | Confidence calibration | Calibration error and reliability plots by confidence dimension and language stratum. | Baseline first; release gate TBD. |
| `NLD-NFR-07` | Processing latency | p50/p95 processing time by transcript duration and batch size under specified deployment conditions. | Establish operational baseline; SLA owner to approve target. |
| `NLD-NFR-08` | Traceability | Share of records retaining raw expression and available source references. | Contract invariant: 100% of returned records preserve raw text and available references. |
| `NLD-NFR-09` | Privacy and access | Dataset consent/provenance compliance and authorization coverage for transcript/task data. | Must follow platform policy; data owner to confirm retention requirements. |

## 11. Edge-Case & Ambiguity Catalogue

| Expression / Scenario | Expected behavior |
|---|---|
| `بكرة` / “tomorrow” | Resolve from meeting date only; retain date-only granularity if no time is spoken. |
| `بعد يومين` / “in two days” | Resolve using the meeting date as anchor; do not anchor to processing time. |
| `آخر الأسبوع` / “end of the week” | Apply an approved workspace/calendar convention or return ambiguous/unresolved. |
| “next Monday” / `الخميس الجاي` | Apply an approved weekday policy; return ambiguous when multiple interpretations remain plausible. |
| “end of the month” / `آخر الشهر` | Do not add a time-of-day; resolve only if month boundary semantics are approved. |
| `قبل الميتينج الجاي` / “before the next meeting” | Require an upstream next-meeting timestamp; otherwise unresolved. |
| “before 5” / `قبل الساعة ٥` | Do not invent a date; require an explicit contextual date anchor. |
| “03/04” | Use an explicitly agreed locale convention or return ambiguous. |
| “we delivered it last Tuesday” | Classify as historical/reference unless context explicitly establishes a new commitment. |
| “Review meeting is Friday” | Classify as meeting schedule unless task evidence establishes a review milestone. |
| “Thursday, no, Friday” / `الخميس، لا قصدي الجمعة` | Retain both spans; link Friday as correction and Thursday as superseded. |
| “Draft Tuesday, final Friday” | Emit two milestone records for the same existing task when supported by context. |
| “هبعته by end of week” | Detect code-switched expression and follow the same end-of-week policy. |
| ASR-uncertain or missing expression span | Preserve available transcript reference and abstain from unsupported exact resolution. |
| Task discussed with no temporal expression | Return no deadline record; do not infer one from task type. |
| One date following multiple tasks | Associate only with a supported task; otherwise return an unassociated candidate for review. |
