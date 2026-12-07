# DFD Level 1 — Detailed Data Flow Diagram

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Decompose the system into supported information-processing responsibilities and persistent stores; ensure major data flows can be traced end to end |
| **Balancing Requirement** | Every external input/output shown at Level 0 must appear on the relevant Level 1 boundary with equivalent data meaning |

---

## External Entities

| ID | Entity | Notes |
|---|---|---|
| **E1** | Host / Participant | Single external entity representing role-specific user requests |
| **E2** | Python AI Services | External AI inference tier (STT, VAD, and planned NLP/LLM) |
| **E3** | WebRTC Media Service / SFU | Assumed evaluated media service; provider `TBD` |

---

## Processes

| Process ID | Name | Responsibilities | Phase / Status |
|---|---|---|---|
| **1.0** | Identity and User Management | Registration, login, profile management, JWT & rotating refresh token issuance/revocation | **MVP** |
| **2.0** | Meeting and Participant Management | Meeting creation, lifecycle transitions, join/leave, roster, and attendance session tracking | **MVP** |
| **3.0** | Real-Time Communication and Audio Ingestion | SignalR/WebSocket control & audio ingress; WebRTC media signaling coordination *(chat may be a subfunction as proposed)* | **MVP** *(chat proposed)* |
| **4.0** | Speech Processing and Transcript Management | VAD/STT orchestration, deterministic speaker binding, live transcript distribution & final persistence | **MVP** |
| **5.0** | Post-Meeting Intelligence and Knowledge Management | NLP extraction, knowledge graph construction, semantic search, and copilot Q&A | **Planned post-MVP** |

---

## Data Stores

| Store ID | Name | Storage Backing | Phase / Status |
|---|---|---|---|
| **D1** | Identity and Refresh Tokens | SQL Server *(confirmed system of record)* | **MVP** |
| **D2** | Meetings and Participant Sessions | SQL Server | **MVP** |
| **D3** | Transcript Segments | SQL Server | **MVP** |
| **D4** | Chat Messages | SQL Server *(schema not settled)* | **Proposed** |
| **D5** | Knowledge / Vector / Graph Store | Technology `TBD` | **Planned post-MVP** |
| **D6** | *(Optional)* Runtime State / SignalR Backplane | Redis *(ephemeral — include only if diagram depicts runtime state)* | **MVP architecture (optional)** |

---

## Data Flows & Exact Connections

| From | To | Data Flow | Phase / Status |
|---|---|---|---|
| **E1** | **1.0** | Registration, credentials, and profile changes | MVP |
| **1.0** ↔ **D1** | *(Read / Write)* | User and refresh-token records | MVP |
| **1.0** | **E1** | Account / authentication result | MVP |
| **E1** | **2.0** | Create, join, leave, start, and end requests | MVP |
| **2.0** ↔ **D2** | *(Read / Write)* | Meeting and attendance session records | MVP |
| **2.0** | **E1** | Meeting code, details, roster, and state | MVP |
| **E1** | **3.0** | Media controls, audio chunks, and chat request *(proposed)* | MVP *(chat proposed)* |
| **3.0** ↔ **E3** | *(Bidirectional)* | WebRTC session / media coordination | MVP |
| **3.0** | **E1** | Real-time room events | MVP |
| **3.0** | **D4 / D2** | Chat / participant events *(only if persistent)* | Proposed / MVP |
| **3.0** | **4.0** | Authenticated, session-correlated audio | MVP |
| **4.0** ↔ **E2** | *(Request / Response)* | Audio inference request and partial/final transcript response | MVP |
| **4.0** ↔ **D3** | *(Read / Write)* | Finalized transcript segments | MVP |
| **4.0** | **E1** | Authorized live transcript updates | MVP |
| **D3** | **5.0** | Finalized transcript and source evidence | **Planned post-MVP** |
| **5.0** ↔ **E2** | *(Request / Response)* | NLP / LLM analysis requests and candidate/answer results | **Planned post-MVP** |
| **5.0** ↔ **D5** | *(Read / Write)* | Candidates, graph/search index, and citations | **Planned post-MVP** |
| **E1** ↔ **5.0** | *(Query / Result)* | Task review, semantic search, AI copilot question, and results | **Planned post-MVP** |

---

## Balancing & Drawing Rules

| Rule | Guideline |
|---|---|
| **Symbols** | Numbered process bubbles (`1.0`–`5.0`), entity rectangles (`E1`–`E3`), open-ended store symbols (`D1`–`D5`/`D6`), and named directional arrows |
| **Forbidden Connections** | Avoid direct entity-to-store or store-to-store arrows; route **all** flows through numbered processes |
| **Balancing** | Match all external inputs/outputs with [`DFD_Level_0.md`](DFD_Level_0.md) |
| **Planned Processes** | Keep Process `5.0` and Store `D5` visually annotated as `"Planned post-MVP"`, not separated as if already deployed |

---

## Academic Explanation

The Level 1 DFD decomposes AiraMeet into identity, meeting, media, transcription, and planned knowledge processes. It separates SQL-backed persistent records from transient audio processing and external real-time/AI services.
