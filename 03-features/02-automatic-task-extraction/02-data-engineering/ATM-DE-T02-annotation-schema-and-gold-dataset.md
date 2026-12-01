# ATM-DE-T02: Extraction Annotation Schema & Gold Dataset

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-DE-T02` |
| **2. Task Name** | Extraction Annotation Schema & Gold Dataset |
| **Module / Area** | Data Engineering |
| **9. Suggested Assignee Role** | NLP Annotation Lead / Data Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Establish annotation guidelines and build a gold-standard annotated dataset labeling tasks, action items, task categories, responsible persons, speaker mentions, commitment levels, and explicit/relative deadlines in bilingual dialogues.

---

## 4. Objectives

- Standardize span and relation labels for Tasks, Responsibilities, and Commitments.
- Ensure high inter-annotator agreement (Cohen's Kappa >= 0.80) across bilingual transcripts.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-DE-T02-ST01` | Annotation Taxonomy & Guidelines | Define exact labeling rules for Task spans, Owner links (self-commitment vs delegation), Commitment strength, and Deadline expressions. | Bilingual Annotation Guideline Handbook with positive and negative examples. | Covers Egyptian Arabic idioms (e.g., 'هخلصها بكرة', 'عليك يا أحمد') and English equivalents. |
| `ATM-DE-T02-ST02` | Gold Evaluation Corpus Labeling | Curate and double-annotate held-out evaluation meetings covering technical standups, planning, and review dialogues. | Gold-standard evaluation dataset manifest with adjudicated labels. | Contains balanced samples across tasks, non-tasks, implicit owners, and relative dates. |
| `ATM-DE-T02-ST03` | Inter-Annotator Agreement (IAA) Audit | Compute Cohen's Kappa / span F1 across dual-annotated samples and adjudicate disagreements. | IAA audit scorecard and adjudicated dataset release. | IAA Cohen's Kappa >= 0.80 achieved prior to model benchmarking. |

---

## 6. Acceptance Criteria

- [ ] Annotation schema cleanly links Task -> Responsibility -> Commitment -> Source Timestamp.
- [ ] Gold test dataset validated with IAA >= 0.80.

---

## 7. Expected Deliverables

- Extraction Annotation Guideline Document.
- Adjudicated Gold Dataset & IAA Scorecard.

---

## 8. Dependencies

- `ATM-DE-T01` (Transcript Corpus Curation)
