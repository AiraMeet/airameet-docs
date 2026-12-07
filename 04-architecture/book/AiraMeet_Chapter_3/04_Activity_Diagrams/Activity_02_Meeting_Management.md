Activity 02 — Meeting Creation and Joining
Diagram specification
**Purpose:** Describe activity 02 — meeting creation and joining as a control-flow model. **Why needed:** It exposes normal, alternative, and failure paths for manual implementation and review.

**Elements and ordered drawing instructions:**
1. Swimlanes: Host/Participant | Angular Frontend | .NET Core API | SQL Server | WebRTC Gateway (join branch).
2. Initial: authenticated user opens meeting dashboard. Decision: Create or Join?
3. Create branch: enter title and optional description/schedule → submit → API validates identity/fields → decision valid? No: return errors to form; Yes: generate unique meeting code/ID → persist Meeting and host participant relationship → return confirmation/link/code → host chooses Start now or schedule/wait.
4. Join branch: enter/open code/link → API resolves meeting → decision exists and join permitted? No: display rejection; Yes: verify lifecycle and admission rules → record participant session → return room details → negotiate WebRTC connection.
5. Merge successful branches at “Room ready”. Decision: host starts meeting? Yes → API changes Scheduled to Active and records start time; No → remain Waiting/Scheduled.
6. Final: user is in room or sees a handled rejection. Do not assume guest access or lobby semantics unless proposal confirms them.

**Connections:** Connect each ordered action with directed control-flow arrows. Decision outgoing arrows must have guard labels exactly as stated; rework/retry arrows return to the named earlier action. Merge only branches that rejoin the same workflow. Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s). Use the listed swimlanes and place each action in its owning lane.

**Expected structure:** Read top-to-bottom; normal path central, exception/retry paths to the side; annotate MVP/planned status visibly.

**Academic explanation:** This activity specification models activity 02 — meeting creation and joining, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
