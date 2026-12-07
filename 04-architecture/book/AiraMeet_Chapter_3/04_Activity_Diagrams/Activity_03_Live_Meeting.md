Activity 03 — Live Meeting Workflow
Diagram specification
**Purpose:** Describe activity 03 — live meeting workflow as a control-flow model. **Why needed:** It exposes normal, alternative, and failure paths for manual implementation and review.

**Elements and ordered drawing instructions:**
1. Swimlanes: Host/Participant | Angular Client | ASP.NET Core/SignalR | WebRTC media service | SQL Server.
2. Initial: participant has joined an Active meeting.
3. 1. Client obtains local microphone/camera permissions. Decision: permission granted? No → show device error and allow retry/continue without unavailable media; Yes → establish WebRTC media.
4. 2. Participants publish/receive media; user may toggle microphone, camera, or screen share. Loop while meeting remains Active.
5. 3. Optional chat path (repository API; proposed scope): send text → API validates active membership → persist → SignalR broadcasts event.
6. 4. Backend records join/leave events and updates participant session state.
7. Decision: participant leaves or host ends for everyone? Participant leaves → record LeftAt, close that participant connection, other participants continue (loop); Host ends → validate host, set terminal meeting state/time, notify room and close sessions.
8. Final: participant session closed / meeting ended. AI processing failure is a separate condition and must not terminate the media loop.

**Connections:** Connect each ordered action with directed control-flow arrows. Decision outgoing arrows must have guard labels exactly as stated; rework/retry arrows return to the named earlier action. Merge only branches that rejoin the same workflow. Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s). Use the listed swimlanes and place each action in its owning lane.

**Expected structure:** Read top-to-bottom; normal path central, exception/retry paths to the side; annotate MVP/planned status visibly.

**Academic explanation:** This activity specification models activity 03 — live meeting workflow, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
