# Feature 03 — Task Tracker

**Feature**: Natural Language Deadline Detection and Intelligent Date Resolution from Contextual Expressions  
**Total Tasks**: 20  
**Initial Baseline**: All tasks initialized as `Unassigned` and `Not Started`.

---

## Master Task Status Table

| Task ID | Task Name | Module | Assignee | Priority | Status |
|---|---|---|---|---|---|
| [`NLD-PD-T01`](01-planning-design/NLD-PD-T01-feature-requirements.md) | Feature Requirements | Planning & Design | Unassigned | Critical | Not Started |
| [`NLD-PD-T02`](01-planning-design/NLD-PD-T02-user-stories.md) | User Stories | Planning & Design | Unassigned | High | Not Started |
| [`NLD-PD-T03`](01-planning-design/NLD-PD-T03-use-cases.md) | Use Cases | Planning & Design | Unassigned | High | Not Started |
| [`NLD-PD-T04`](01-planning-design/NLD-PD-T04-system-workflow.md) | System Workflow & Integration Boundary | Planning & Design | Unassigned | Critical | Not Started |
| [`NLD-DE-T01`](02-data-engineering/NLD-DE-T01-temporal-corpus-curation.md) | Temporal Corpus Curation & Preprocessing | Data Engineering | Unassigned | High | Not Started |
| [`NLD-DE-T02`](02-data-engineering/NLD-DE-T02-annotation-schema-and-gold-dataset.md) | Temporal Annotation Schema & Gold Dataset | Data Engineering | Unassigned | Critical | Not Started |
| [`NLD-M01-T01`](03-model-development/NLD-M01-T01-temporal-expression-detection.md) | Temporal Expression Detection | Module 01: Detection | Unassigned | Critical | Not Started |
| [`NLD-M02-T01`](03-model-development/NLD-M02-T01-temporal-role-classification.md) | Temporal Role Classification | Module 02: Classification | Unassigned | Critical | Not Started |
| [`NLD-M03-T01`](03-model-development/NLD-M03-T01-contextual-date-time-resolution.md) | Contextual Date & Time Resolution | Module 03: Resolution | Unassigned | Critical | Not Started |
| [`NLD-M03-T02`](03-model-development/NLD-M03-T02-ambiguity-granularity-abstention.md) | Ambiguity, Granularity & Abstention | Module 03: Resolution | Unassigned | Critical | Not Started |
| [`NLD-M04-T01`](03-model-development/NLD-M04-T01-task-association-multi-milestones.md) | Task Association & Multi-Milestone Handling | Module 04: Association | Unassigned | Critical | Not Started |
| [`NLD-M04-T02`](03-model-development/NLD-M04-T02-correction-validation.md) | Deadline Correction & Validation | Module 04: Association | Unassigned | High | Not Started |
| [`NLD-ME-T01`](03-model-development/NLD-ME-T01-temporal-extraction-evaluation.md) | Temporal Extraction Evaluation | Model Evaluation | Unassigned | Critical | Not Started |
| [`NLD-ME-T02`](03-model-development/NLD-ME-T02-resolution-association-evaluation.md) | Resolution & Association Evaluation | Model Evaluation | Unassigned | High | Not Started |
| [`NLD-ME-T03`](03-model-development/NLD-ME-T03-confidence-calibration-error-analysis.md) | Confidence Calibration & Error Analysis | Model Evaluation | Unassigned | High | Not Started |
| [`NLD-SI-T01`](04-system-integration/NLD-SI-T01-deadline-record-contract.md) | Deadline Record Contract & Persistence | System Integration | Unassigned | Critical | Not Started |
| [`NLD-SI-T02`](04-system-integration/NLD-SI-T02-human-review-integration.md) | Human Review Integration | System Integration | Unassigned | Medium | Not Started |
| [`NLD-QD-T01`](05-quality-delivery/NLD-QD-T01-unit-testing.md) | Unit & Deterministic Resolution Testing | Quality & Delivery | Unassigned | High | Not Started |
| [`NLD-QD-T02`](05-quality-delivery/NLD-QD-T02-integration-testing.md) | Integration & Contract Testing | Quality & Delivery | Unassigned | High | Not Started |
| [`NLD-QD-T03`](05-quality-delivery/NLD-QD-T03-end-to-end-documentation.md) | End-to-End Testing & Documentation | Quality & Delivery | Unassigned | High | Not Started |

---

## Milestone Sequence

1. Agree requirements, timezone/ambiguity policy, and Feature 02 ownership boundary (`NLD-PD-T01`–`T04`).
2. Approve corpus and annotation approach (`NLD-DE-T01`–`T02`).
3. Specify and evaluate detection, classification, resolution, association, and correction (`NLD-M*`, `NLD-ME*`).
4. Freeze integration and review contracts (`NLD-SI-T01`–`T02`).
5. Complete verification and delivery artifacts (`NLD-QD-T01`–`T03`).

Model work can begin against versioned draft contracts after `NLD-PD-T04`; production integration remains dependent on the Feature 02 ownership decision.
