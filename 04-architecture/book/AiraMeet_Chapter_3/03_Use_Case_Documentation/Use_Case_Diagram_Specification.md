# Use Case Diagram Specification

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Summarize who interacts with AiraMeet and the externally visible goals, separating MVP from planned capabilities |
| **System Boundary** | Rectangle labelled `"AiraMeet Web Meeting and Knowledge Platform"` (place all actors outside) |
| **Notation** | Standard UML Use Case notation (`«include»`, `«extend»`, solid actor associations) |
| **Phase Distinction** | Core MVP use cases vs. clearly annotated `"Planned post-MVP"` cluster |

---

## Actors

| Actor | Placement | Role / Scope Notes |
|---|---|---|
| **Host** | Outside boundary | Primary actor for meeting creation, lifecycle control, and participant management; also performs applicable Participant functions. Treat Host as a specialized Participant only if adopting the repository's `Admin`/`Member` mapping; otherwise use separate roles with shared associations and avoid asserting inheritance. |
| **Participant** | Outside boundary | Primary actor for identity, joining/leaving, media controls, transcript viewing, and planned search/copilot features. |
| **External AI Services** | Outside boundary (right) | Supporting system actor used **only** for external AI processing interactions. Source confirms a Python AI tier and planned LLM integration, not a named external vendor. |

> [!NOTE]
> Do **not** include reactions, hand raise, attendance export, or meeting timeline until the proposal confirms them. Attendance recording is internal system behavior and does not need to be a user-goal use case.

---

## Use Cases by Cluster & Actor

| Cluster | Use Case | Associated Actors | Phase / Status | Notes |
|---|---|---|---|---|
| **Identity** *(Left / Top)* | Register, Login, Logout, Manage Profile | Participant, Host | **MVP** | Core authentication & account management |
| **Meeting Control** *(Center)* | Create Meeting, Generate/Copy Meeting Link or Code | Host | **MVP** | Link generation is inherent to creation; confirm whether standalone UI exists |
| **Meeting Control** *(Center)* | Start Meeting, End Meeting, Cancel Scheduled Meeting, View/Manage Participants | Host | **MVP** | Host-authorized lifecycle & roster actions |
| **Meeting Control** *(Center)* | Join Meeting, Leave Meeting | Participant, Host | **MVP** | Requires authenticated session |
| **Live Media & Transcript** *(Lower Center)* | Control Microphone, Control Camera, Share Screen | Participant, Host | **MVP** | Real-time conferencing controls |
| **Live Media & Transcript** *(Lower Center)* | View Meeting History, View Transcript, View Live Transcript | Participant, Host | **MVP** | Exact history UX TBD |
| **Live Media & Transcript** *(Lower Center)* | Send/Receive Chat Messages | Participant, Host | **Proposed** | Documented in repository API; subject to proposal/schema confirmation |
| **Live Media & Transcript** *(Lower Center)* | Process Audio and Generate Transcript, Attribute Transcript Speaker | External AI Services | **MVP** | AI processing & server-side speaker attribution |
| **Post-Meeting Intelligence** *(Right)* | Extract Decisions/Tasks/Deadlines/Open Issues | External AI Services | **Planned post-MVP** | Post-transcript NLP extraction |
| **Post-Meeting Intelligence** *(Right)* | Review/Manage Tasks | Host, Participant | **Planned post-MVP** | Human review of extracted candidates |
| **Post-Meeting Intelligence** *(Right)* | Build Knowledge Graph | External AI Services | **Planned post-MVP** | Links meetings, participants, topics, decisions, tasks |
| **Post-Meeting Intelligence** *(Right)* | Search Previous Meetings, Ask AI Copilot, View Evidence-Based Answer | Participant, Host, External AI Services *(if external LLM)* | **Planned post-MVP** | Semantic search & grounded Q&A |

---

## Include & Extend Relationships

| Base Use Case | Relationship | Target / Extension Use Case | Rule / Condition |
|---|---|---|---|
| **Join Meeting** | `«include»` | Authenticate / Authorize | User must have an authenticated session in MVP |
| **Create Meeting** | `«include»` | Generate Unique Meeting Identifier/Code | Inherent step of meeting creation |
| **Process Audio and Generate Transcript** | `«include»` | Attribute Speaker to Authenticated Session | Speaker identity bound deterministically server-side |
| **View Evidence-Based Answer** | `«extend»` | Ask AI Copilot | Triggered only when answer results are available *(Planned)* |
| **Extract Decisions / Tasks** | `«extend»` *(optional)* | Transcript Finalization | Optional post-MVP extension, visibly labelled **Planned** |

> [!TIP]
> Do **not** use `«include»` for ordinary sequential steps, and avoid connecting every use case to every other use case.

---

## Layout & Drawing Guidelines

| Aspect | Guideline |
|---|---|
| **Boundary & Placement** | Draw a generous system boundary rectangle; keep all actors outside (External AI Services outside on the right) |
| **Clustering** | Identity left/top → Meeting control center → Live media & transcript lower center → Post-meeting intelligence right with `"Planned post-MVP"` note |
| **Arrows** | Solid lines for actor associations; dashed arrow `«include»` from base → included use case; dashed arrow `«extend»` from extension → base use case |
| **Expected Structure** | Compact role-to-goal map with visible phase annotations and no disconnected actors |

---

## Academic Explanation

The use case model identifies the AiraMeet actors and the goals they achieve through the platform. The boundary separates platform responsibilities from external AI processing and distinguishes the MVP conferencing and transcription functions from planned knowledge-intelligence extensions.
