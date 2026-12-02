# NLD-DE-T01: Temporal Corpus Curation & Preprocessing

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-DE-T01` |
| **2. Task Name** | Temporal Corpus Curation & Preprocessing |
| **Module / Area** | Data Engineering |
| **9. Suggested Assignee Role** | Data / NLP Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `High` |

---

## 3. Description

Curate consented, representative meeting material for multilingual temporal understanding while preserving transcript metadata and provenance.

---

## 4. Objectives

- Define inclusion, exclusion, privacy, and split policies.
- Stratify examples across Arabic varieties, English, code-switching, and temporal roles.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-DE-T01-ST01` | Corpus Source & Privacy Plan | Document permitted sources, consent, redaction, and retention constraints. | Corpus governance plan. | Each source has provenance and approved data-use basis. |
| `NLD-DE-T01-ST02` | Coverage & Stratification | Plan coverage of expression types, roles, ASR quality, and missing context. | Corpus coverage matrix. | Matrix includes Egyptian Arabic, MSA, English, and code-switch strata. |
| `NLD-DE-T01-ST03` | Preprocessing & Split Manifest | Define normalization that preserves raw text and split by meeting/speaker. | Versioned corpus manifest and split recipe. | No meeting or speaker leaks across train/validation/test splits. |

---

## 6. Acceptance Criteria

- [ ] [ ] Raw transcript wording and metadata provenance are retained.
- [ ] [ ] Dataset splits are reproducible and leakage-aware.

---

## 7. Expected Deliverables

- Corpus Curation Plan
- Versioned Dataset Manifest.

---

## 8. Dependencies

- NLD-PD-T01
- Feature 01 Transcript Contract
