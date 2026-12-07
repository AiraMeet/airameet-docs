# DFD Level 0 — Context Diagram

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Show AiraMeet as a single process exchanging information with external entities, without exposing internal subprocesses |
| **Notation** | Standard DFD notation (Yourdon/DeMarco or Gane-Sarson, used consistently with Level 1) |
| **Data Store Note** | `D1` (User/Meeting/Transcript SQL database) is internal storage and is normally omitted in strict context diagrams; if department convention shows data stores at Level 0, show it consistently and explain |

---

## Elements (Process & External Entities)

| ID | Element | Type | Placement & Notes |
|---|---|---|---|
| **P0** | AiraMeet Platform | Single Process | Placed centrally |
| **E1** | User (Host / Participant) | External Entity | Placed on the left |
| **E2** | AI Inference Service (Python FastAPI) | External Entity | Placed right/top; external to application boundary though deployed as a service |
| **E3** | WebRTC Media Service / SFU | External Entity | Placed below; product `TBD` |

---

## Data Flows

| From | To | Data Flow Label | Phase / Notes |
|---|---|---|---|
| **E1 (User)** | **P0 (AiraMeet Platform)** | Registration/login/profile data; meeting create/join/leave/control requests; audio stream; transcript/history requests; optional chat *(proposed)* | MVP *(chat proposed)* |
| **P0 (AiraMeet Platform)** | **E1 (User)** | Auth/session result; meeting details/link/code; roster/status; live media/control events; transcript/history | MVP |
| **P0 (AiraMeet Platform)** | **E2 (AI Inference Service)** | Authenticated audio chunks *(MVP)*; transcript content for NLP *(Planned post-MVP)* | MVP + Planned |
| **E2 (AI Inference Service)** | **P0 (AiraMeet Platform)** | Partial/final transcript *(MVP)*; extracted candidates & answer material *(Planned post-MVP)* | MVP + Planned |
| **E1 (User)** ↔ **E3 (WebRTC SFU)** | *(Bidirectional)* | WebRTC audio/video media and session negotiation/control | MVP *(Present `E3` exchange through `P0` only if signaling architecture routes via backend; media itself is direct client-to-SFU)* |

---

## Drawing & Scope Rules

| Rule | Guideline |
|---|---|
| **Arrow Labeling** | Label every directional flow with concrete data nouns; avoid a single unlabeled two-way arrow where inputs and outputs differ |
| **Phase Annotation** | Do **not** show task/knowledge flows as MVP; mark post-MVP flows clearly as planned |
| **Balancing** | All external inputs/outputs here must match the boundary flows in [`DFD_Level_1.md`](DFD_Level_1.md) |

---

## Academic Explanation

The context model treats AiraMeet as a single system and identifies the information exchanged with users and supporting services. It establishes the system scope for the decomposed Level 1 DFD.
