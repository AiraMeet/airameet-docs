# ATM-M06-T04: User Activity Reports

| Attribute | Specification |
| :--- | :--- |
| **1. Task ID** | `ATM-M06-T04` |
| **2. Task Name** | User Activity Reports |
| **Module / Area** | Module 06: Notifications & Reporting |
| **9. Suggested Assignee Role** | Backend Engineer (.NET) |
| **Status** | `Not Started` |
| **10. Priority** | `Medium` |

---

## 3. Description

Provide analytical activity reports tracking individual and team commitment fulfillment (assigned count, on-time completion rate, average turnaround time, overdue count, and weekly productivity trends) with privacy-aware RBAC visibility.

---

## 4. Objectives

- Compute actionable KPIs for personal productivity and team/host oversight.
- Enforce strict privacy boundaries between personal metrics and host/team reports.

---

## 5. Subtasks

| Subtask ID | Subtask Name | Description | Expected Output | Completion Criteria |
| :--- | :--- | :--- | :--- | :--- |
| `ATM-M06-T04-ST01` | Activity KPI Definitions & Formulas | Define exact formulas for On-Time Completion Rate, Commitment Fulfillment Ratio, Overdue Rate, and Average Resolution Lead Time. | KPI calculation specification document. | Division-by-zero and date-range boundary behaviors formally defined. |
| `ATM-M06-T04-ST02` | Indexed Analytics Query Endpoints | Specify `GET /api/reports/my-activity?from=&to=` and `GET /api/meetings/{id}/activity-report` backed by indexed SQL aggregations. | Activity reporting REST API contract. | Queries return structured time-series and summary metrics in < 200ms. |
| `ATM-M06-T04-ST03` | Privacy & Role Visibility Guardrails | Restrict individual cross-meeting user activity reports to the user themselves or authorized workspace admins; scope host reports to their own meetings. | Reporting privacy & authorization matrix. | Prevents horizontal privilege escalation between peers. |

---

## 6. Acceptance Criteria

- [ ] Metrics match underlying `ExtractedTask` and `TaskHistory` records with 100% accuracy.
- [ ] Strict RBAC privacy rules prevent unauthorized viewing of peer performance data.

---

## 7. Expected Deliverables

- User Activity Reporting & Analytics API Specification.

---

## 8. Dependencies

- `ATM-M05-T02` (Progress Tracking)
- `ATM-M05-T04` (Task History)
