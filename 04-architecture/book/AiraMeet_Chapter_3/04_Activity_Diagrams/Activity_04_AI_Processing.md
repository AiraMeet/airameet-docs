Activity 04 — AI Meeting Processing Workflow
Diagram specification
**Purpose:** Describe activity 04 — ai meeting processing workflow as a control-flow model. **Why needed:** It exposes normal, alternative, and failure paths for manual implementation and review.

**Elements and ordered drawing instructions:**
1. Swimlanes: Participant Browser | ASP.NET Core Audio Gateway | Python FastAPI Speech Service | Transcript Dispatcher/Database.
2. Initial: authenticated participant is speaking in Active meeting.
3. 1. AudioWorklet captures participant audio and encodes 16 kHz mono PCM chunks (source architecture).
4. 2. Send chunk over authenticated WSS; gateway validates token and meeting membership. Decision: authorization valid? No → reject stream; Yes → bind stream to server-derived user and participant session.
5. 3. Forward audio internally to AI service; transient buffer and normalize/resample as needed.
6. 4. VAD classifies speech. Decision: speech present? No → discard/no transcript output → await next chunk; Yes → inference engine transcribes.
7. 5. Normalize/deduplicate text and set partial/final status with timestamps.
8. 6. Return transcript payload to backend. Backend associates authenticated speaker; broadcast to authorized room clients. Decision: final segment? No → update live UI and continue audio loop; Yes → persist SQL segment and broadcast final update.
9. Decision: AI service unavailable? Yes → mark/defer transcription path and continue conferencing; no raw audio persistence by default.
10. Final when meeting stream closes and final segments are committed; post-MVP analysis is a separate optional downstream workflow, not an MVP stage.

**Connections:** Connect each ordered action with directed control-flow arrows. Decision outgoing arrows must have guard labels exactly as stated; rework/retry arrows return to the named earlier action. Merge only branches that rejoin the same workflow. Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s). Use the listed swimlanes and place each action in its owning lane.

**Expected structure:** Read top-to-bottom; normal path central, exception/retry paths to the side; annotate MVP/planned status visibly.

**Academic explanation:** This activity specification models activity 04 — ai meeting processing workflow, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
