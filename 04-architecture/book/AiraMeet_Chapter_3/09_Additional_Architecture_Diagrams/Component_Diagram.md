# Component Diagram

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Specify software modules, provided/required interfaces, and dependencies |
| **Notation** | Standard UML Component Diagram (components with provided/required interfaces or labeled dependency arrows) |

---

## Software Components

| Component | Internal Modules / Sub-components | Phase / Status |
|---|---|---|
| **Angular Web Client** | UI views, auth/meeting services, WebRTC client, AudioWorklet capture | **MVP** |
| **ASP.NET Core API** | Composes: Identity/Auth module, Meeting Management module, Audio Streaming Gateway, Transcript Dispatcher, EF Core Persistence | **MVP** |
| **Python FastAPI Speech Service** | VAD, STT inference, text normalizer | **MVP** |
| **SQL Server** | Durable relational persistence *(component/store stereotype)* | **MVP** |
| **Redis** | Ephemeral cache & SignalR backplane *(component/store stereotype)* | **MVP** |
| **WebRTC SFU Adapter** | Media routing adapter *(provider `TBD`)* | **MVP** *(provider TBD)* |
| **NLP / LLM Analysis** | Post-meeting decision, task, deadline & issue extraction | **Planned post-MVP** *(dashed)* |
| **Knowledge / Search Engine** | Semantic retrieval & evidence-grounded copilot orchestration | **Planned post-MVP** *(dashed)* |
| **Graph / Vector Store** | Knowledge graph & vector index persistence | **Planned post-MVP** *(dashed)* |

---

## Interfaces & Dependencies

| Provider / Target | Consumer / Source | Interface / Protocol | Notes |
|---|---|---|---|
| **ASP.NET Core API** | Angular Web Client | `REST / HTTPS` | Auth, meeting lifecycle, history, transcripts |
| **SignalR / Audio Gateway** | Angular Web Client | `WSS / SignalR` | Live audio ingestion and real-time event dispatch |
| **WebRTC SFU Adapter** | Angular Web Client | `WebRTC` | Interactive audio, video, and screen sharing |
| **Python FastAPI Speech Service** | Audio Streaming Gateway | Internal `gRPC` or `WSS` | Protocol choice `TBD` |
| **EF Core Persistence** | API Modules & Transcript Dispatcher | `EF Core / SQL` | Reads/writes durable entities in SQL Server |
| **Redis** | Audio Gateway / SignalR | Redis cache / backplane | Ephemeral session & pub/sub state |
| **Transcript Dispatcher** | *(Depends on)* | EF Core Persistence & SignalR | Persists final segments and broadcasts updates |
| **Planned Intelligence** | *(Consumes / Writes)* | Final transcript → Planned Knowledge Store | Post-MVP only; do not represent as implemented |

---

## Drawing Guidelines

| Aspect | Guideline |
|---|---|
| **Notation** | Use UML component boxes with lollipop/socket interfaces or labeled `«use»` / dependency arrows |
| **Data Stores** | Represent SQL Server, Redis, and Graph/Vector Store consistently with UML stereotypes |
| **Planned Modules** | Draw NLP/LLM Analysis, Knowledge/Search Engine, and Graph/Vector Store with **dashed borders** and `"Planned post-MVP"` annotations |

---

## Academic Explanation

The component model details replaceable software responsibilities and their contracts without implying that post-MVP modules are already implemented.
