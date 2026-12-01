# NLD-DE-T02: Temporal Annotation Schema & Gold Dataset

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `NLD-DE-T02` |
| **2. Task Name** | Temporal Annotation Schema & Gold Dataset |
| **Module / Area** | Data Engineering |
| **9. Suggested Assignee Role** | NLP Annotation Lead / Data Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Critical` |

---

## 3. Description

Define annotation labels and produce an adjudicated gold set for temporal spans, roles, normalized values, ambiguity, corrections, and task links.

---

## 4. Objectives

- Standardize span, relation, resolution, and abstention labels.
- Measure annotator agreement per annotation dimension.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `NLD-DE-T02-ST01` | Annotation Taxonomy & Guidelines | Define labels and bilingual examples for raw span, role, granularity, anchor, status, and relation. | Annotation handbook and schema. | Guidelines cover all ST01–ST04 labels and negative examples. |
| `NLD-DE-T02-ST02` | Gold Corpus Annotation | Double-annotate representative held-out meetings and adjudicate. | Gold dataset and annotation manifest. | Each gold item has source provenance and adjudicated status. |
| `NLD-DE-T02-ST03` | Inter-Annotator Agreement Audit | Report span agreement, role agreement, and resolution agreement separately. | IAA scorecard and disagreement report. | Agreement values and adjudication procedure are reported; threshold is set only after pilot.  |

---

## 6. Acceptance Criteria

- [ ] [ ] Schema supports unassociated candidates and multiple milestones per task.
- [ ] [ ] Unresolvable cases are annotated without forced normalized dates.
- [ ] [ ] Agreement is reported by dimension and language stratum.

---

## 7. Expected Deliverables

- Annotation Handbook
- Gold Dataset
- IAA Scorecard.

---

## 8. Dependencies

- NLD-DE-T01
- NLD-PD-T01
