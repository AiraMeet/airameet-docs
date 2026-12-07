Activity 05 — Task Extraction and Management
Diagram specification
**Purpose:** Describe activity 05 — task extraction and management as a control-flow model. **Why needed:** It exposes normal, alternative, and failure paths for manual implementation and review.

**Elements and ordered drawing instructions:**
1. Status: planned post-MVP; draw with a clear “Planned Extension” note. Swimlanes: Transcript Store | Python NLP Service | Knowledge/Data Store | Host/Assigned Participant.
2. Initial: finalized transcript is available and analysis is enabled.
3. 1. Submit transcript and speaker/timing metadata for analysis.
4. 2. NLP detects candidate action, task description, responsible person, commitment/deadline, and possible issue.
5. Decision: candidate has sufficient evidence? No → retain as unresolved/omit according to review policy (TBD); Yes → associate supporting transcript segment/timestamp.
6. 3. Persist candidate task with extraction status and meeting relationship.
7. 4. Notify/display candidate for authorized review. Decision: reviewer accepts, edits, or rejects? Accept → confirm task; Edit → validate corrected fields then save; Reject → mark rejected/omit from active list.
8. 5. Authorized user updates task status/assignee/deadline if supported.
9. Decision: task changed? Yes → validate permission and persist audit/update; No → return to task list.
10. Final: reviewed task state saved. Do not add reminders, external issue tracker sync, or notifications unless proposal explicitly includes them.

**Connections:** Connect each ordered action with directed control-flow arrows. Decision outgoing arrows must have guard labels exactly as stated; rework/retry arrows return to the named earlier action. Merge only branches that rejoin the same workflow. Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s). Use the listed swimlanes and place each action in its owning lane.

**Expected structure:** Read top-to-bottom; normal path central, exception/retry paths to the side; annotate MVP/planned status visibly.

**Academic explanation:** This activity specification models activity 05 — task extraction and management, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
