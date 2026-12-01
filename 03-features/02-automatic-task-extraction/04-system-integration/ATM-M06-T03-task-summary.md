# ATM-M06-T03: Task Summary

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M06-T03` |
| **2. Task Name** | Task Summary |
| **Module / Area** | Module 06: Notifications & Reporting |
| **9. Suggested Assignee Role** | Backend / AI Integration Engineer |
| **Status** | `Not Started` |
| **10. Priority** | `Medium` |

---

## 3. Description

Generate structured post-meeting task summaries and periodic digest summaries grouping extracted action items, commitments, owners, deadlines, and open blockers for export or email distribution to meeting participants.

---

## 4. Objectives

- Provide an executive post-meeting summary of all decisions/tasks/commitments.
- Support structured JSON, Markdown, and PDF/CSV export formats.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M06-T03-ST01` | Post-Meeting Task Summary Aggregator | Design summary builder grouping meeting tasks by Assignee, Priority, and Commitment Certainty alongside summary statistics. | `MeetingTaskSummaryDto` schema and aggregation service spec. | Accurately summarizes all confirmed and suggested tasks for any completed meeting. |
| `ATM-M06-T03-ST02` | Summary Digest Email & Export Formats | Specify `GET /api/meetings/{id}/task-summary?format=json|csv|markdown` and optional post-meeting digest email dispatch. | Summary export API contract and digest email template spec. | UTF-8 CSV/Markdown exports preserve Arabic and English text without encoding corruption. |
| `ATM-M06-T03-ST03` | Confidentiality & Participant Filtering | Enforce Meeting Attendee / Host authorization on summary retrieval and export endpoints. | Summary access control policy. | Non-participants blocked with HTTP 403 Forbidden. |

---

## 6. Acceptance Criteria

- [ ] Post-meeting summary generated in < 500ms for meetings up to 100 extracted tasks.
- [ ] Bilingual Arabic/English exports render cleanly across JSON, Markdown, and CSV.

---

## 7. Expected Deliverables

- Post-Meeting Task Summary & Export Specification.

---

## 8. Dependencies

- `ATM-SI-T01` (Task Management API)
- `ATM-M05-T02` (Progress Tracking)
