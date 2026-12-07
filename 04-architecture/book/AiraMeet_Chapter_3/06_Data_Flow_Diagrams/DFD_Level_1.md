DFD Level 1 — Detailed Data Flow Diagram
Diagram specification
**Purpose / need:** Decompose the system into supported information-processing responsibilities and persistent stores; ensure major data flows can be traced end to end.

**Entities:** E1 Host/Participant (one external entity with role-specific requests); E2 Python AI services; E3 WebRTC media service/SFU (assumed evaluated, provider TBD).

**Processes:** 1.0 Identity and User Management (registration, login, profile, JWT/refresh token); 2.0 Meeting and Participant Management (create, lifecycle, join/leave, roster and attendance session); 3.0 Real-Time Communication and Audio Ingestion (SignalR/WebSocket control/audio ingress; WebRTC media signaling coordination); 4.0 Speech Processing and Transcript Management (VAD/STT orchestration, speaker binding, transcript distribution/persistence); 5.0 Post-Meeting Intelligence and Knowledge Management (planned NLP extraction, graph, semantic search, copilot). Label 5.0 “planned post-MVP”. Chat may be a subfunction of 3.0 only as proposed.

**Stores:** D1 Identity and Refresh Tokens; D2 Meetings and Participant Sessions; D3 Transcript Segments; D4 Chat Messages (proposed, schema not settled); D5 Knowledge/Vector/Graph Store (planned, technology TBD). SQL Server is confirmed as system of record; Redis is ephemeral session/SignalR backplane and should be shown as D6 only if diagram includes runtime state.

**Flows and exact connections:** E1 → 1.0: registration/credentials/profile changes; 1.0 ↔ D1: user and refresh-token records; 1.0 → E1: account/auth result. E1 → 2.0: create/join/leave/start/end requests; 2.0 ↔ D2: meeting and attendance sessions; 2.0 → E1: code/details/roster/state. E1 → 3.0: media controls/audio chunks/chat request; 3.0 ↔ E3: WebRTC session/media; 3.0 → E1: real-time room events; 3.0 → D4 / D2: chat/participant events only if persistent. 3.0 → 4.0: authenticated, session-correlated audio; 4.0 ↔ E2: audio inference request and partial/final transcript response; 4.0 ↔ D3: finalized segments; 4.0 → E1: authorized live transcript. D3 → 5.0: finalized transcript/evidence (planned); 5.0 ↔ E2: NLP/LLM requests/results (planned); 5.0 ↔ D5: candidates, graph/search index and citations (planned); E1 ↔ 5.0: task review/search/question and results (planned).

**Balancing and drawing:** Every external input/output shown at Level 0 must appear on the relevant Level 1 boundary with equivalent data meaning. Number process bubbles, use entity rectangles, open-ended store symbols, named arrows. Avoid direct entity-to-store or store-to-store arrows; route all through processes. Keep planned processes visually annotated, not separated as if already deployed.

**Academic explanation:** The Level 1 DFD decomposes AiraMeet into identity, meeting, media, transcription, and planned knowledge processes. It shows SQL-backed persistent records separately from transient audio processing and external real-time/AI services.
