Diagram Consistency Checklist
Final consistency review

Review results
• **Actors:** Host and Participant are primary. External AI Services appears only as a supporting system actor where inference is external to the application boundary. No super-administrator role is introduced. The repository's role terms Admin/Member require consistent mapping to Host/Participant in final report.
• **Phase boundary:** Identity, meeting management, WebRTC conferencing, screen sharing, live STT, authenticated-session speaker attribution, transcript display/persistence, and attendance session data are MVP. Decisions/tasks/deadlines/open issues, knowledge graph, semantic search, and copilot are planned. Chat is described in repository API docs but persistence/schema and proposal scope require confirmation.
• **Unsupported requested items:** Reactions, hand raise, timeline, attendance report export, and some analytics are not confirmed; excluded from core requirement set.
• **Sequence consistency:** WebRTC carries audio/video; WSS/SignalR carries audio ingestion/control/transcript events as architecture specifies. Speaker is derived from authenticated backend session. AI can fail without interrupting conferencing.
• **DFD consistency:** Data passes through numbered processes, not directly entity-to-store; persistent SQL records distinguish from transient audio and Redis runtime state. Level 0 and Level 1 labels must be kept balanced when manually drawn.
• **ERD consistency:** Confirmed entities match available schema. Proposed graph/task/chat stores and entities are not silently added as established facts. User-to-meeting is M:N via participant sessions.
• **Architecture consistency:** Angular/TypeScript, ASP.NET Core/C#, EF Core, FastAPI/Python, SQL Server, Redis, SignalR/WebSockets, WebRTC, Docker/Compose, Nginx are reflected. SFU provider and backend-to-AI protocol choice remain TBD; gRPC is recommended but not final. PostgreSQL/pgvector mentioned in user brief are not repository-confirmed; SQL Server is the documented selected database.
• **Lifecycle vocabulary conflict:** API uses Ended while schema uses Completed. Resolve mapping before implementation. Do not add a Waiting persisted state without confirmation.
• **Privacy:** Raw audio transient unless explicit participant consent authorizes recording. Transcript and meeting access are permission-scoped.

Drawing quality checklist
1. Every diagram has a title, figure number assigned by final chapter order, phase/status note, and legend for dashed planned elements.
2. Use consistent actor/component names across all drawings.
3. Use a single notation family consistently; UML for use cases/activity/sequence/state/component/deployment, standard DFD notation for data flow.
4. Label arrows with meaningful action/data names; label decision guards.
5. Avoid unsupported details and mark TBDs visibly.
6. Ensure each manual diagram is legible at report page size and has the corresponding academic explanation.
