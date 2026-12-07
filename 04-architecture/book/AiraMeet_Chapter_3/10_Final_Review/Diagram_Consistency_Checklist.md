# Diagram Consistency Checklist

Final cross-diagram consistency review and manual drawing quality gate for Chapter 3 deliverables.

---

## Consistency Review Results

| Area | Consistency Rule / Finding | Required Handling |
|---|---|---|
| **Actors** | `Host` and `Participant` are primary actors. `External AI Services` appears only as a supporting system actor where inference is external to the application boundary. No super-administrator role is introduced. | Map repository role terms (`Admin`/`Member`) consistently to `Host`/`Participant` in the final report. |
| **Phase Boundary** | **MVP:** Identity, meeting management, WebRTC conferencing, screen sharing, live STT, authenticated-session speaker attribution, transcript display/persistence, and attendance session data.<br>**Planned:** Decisions/tasks/deadlines/open issues, knowledge graph, semantic search, and copilot. | Clearly mark planned features with dashed borders and `"Planned post-MVP"` labels. Confirm chat persistence/schema and proposal scope before treating as MVP. |
| **Unsupported Requested Items** | Reactions, hand raise, meeting timeline UX, attendance report export, and unconfirmed analytics are not confirmed in sources. | Exclude from the core requirement set until confirmed by the proposal. |
| **Sequence Consistency** | WebRTC carries audio/video; WSS/SignalR carries audio ingestion, control events, and live transcript events. Speaker identity is derived from authenticated backend session. | Ensure AI failure degrades transcription without interrupting WebRTC conferencing. |
| **DFD Consistency** | Data passes through numbered processes (never direct entity-to-store or store-to-store arrows). Persistent SQL records are distinct from transient audio and Redis runtime state. | Keep Level 0 and Level 1 input/output flow labels balanced when drawn manually. |
| **ERD Consistency** | Confirmed entities match repository schema (`ApplicationUser`, `RefreshToken`, `Meeting`, `MeetingParticipant`, `TranscriptSegment`). User-to-Meeting is `M:N` via `MeetingParticipant`. | Do not silently add proposed graph/task/chat entities as established facts; annotate proposed additions as TBD. |
| **Architecture Consistency** | Confirmed stack: Angular/TypeScript, ASP.NET Core/C#, EF Core, FastAPI/Python, SQL Server, Redis, SignalR/WebSockets, WebRTC, Docker/Compose, Nginx. | Mark SFU provider and backend-to-AI protocol (`gRPC` recommended vs WSS) as TBD. Do not claim PostgreSQL/`pgvector` as confirmed; SQL Server is the documented database. |
| **Lifecycle Vocabulary Conflict** | Meeting API documentation uses `Ended`, whereas database schema uses `Completed`. | Resolve mapping before implementation or note `"Ended maps to persisted Completed — mapping TBD"`. Do not add `Waiting` as a persisted state without confirmation. |
| **Privacy** | Raw audio is processed in transient memory buffers unless explicit participant consent authorizes recording. | Enforce permission-scoped access on all meeting and transcript endpoints. |

---

## Drawing Quality Checklist

| # | Quality Check | Verification Criteria |
|---|---|---|
| 1 | **Metadata & Legend** | Every diagram has a title, `Figure 3.x` number in final chapter order, phase/status note, and legend for dashed planned elements |
| 2 | **Naming Consistency** | Actor, process, store, and component names match across all diagrams |
| 3 | **Notation Purity** | Single notation family per diagram: UML for Use Case / Activity / Sequence / State / Component / Deployment; standard DFD notation (Yourdon/DeMarco or Gane-Sarson) for DFDs |
| 4 | **Labels & Guards** | All arrows have meaningful action/data noun labels; all decision branches have explicit guard labels |
| 5 | **Scope Honesty** | Unsupported details are excluded and open design choices are visibly marked `TBD` |
| 6 | **Legibility & Explanation** | Diagram is legible at report page size and paired with its academic explanation |
