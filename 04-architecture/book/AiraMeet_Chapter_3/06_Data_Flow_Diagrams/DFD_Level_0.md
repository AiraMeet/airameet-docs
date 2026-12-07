DFD Level 0 — Context Diagram
Diagram specification
**Purpose / need:** Show AiraMeet as one process exchanging information with external entities, without exposing internal subprocesses.

**Elements:** Process P0 “AiraMeet Platform”; external entity E1 User (Host/Participant); external entity E2 AI Inference Service (Python FastAPI; external to application boundary though deployed as a service); external entity E3 WebRTC Media Service/SFU (product TBD). D1 User/Meeting/Transcript SQL database is internal storage and is normally omitted in strict context diagrams; if department convention shows data stores at Level 0, show it consistently and explain.

**Flows:** User → P0: registration/login/profile data, meeting create/join/leave/control requests, audio stream, transcript/history requests, optional chat (proposed). P0 → User: auth/session result, meeting details/link/code, roster/status, live media/control events, transcript/history. P0 → E2: authenticated audio chunks and (planned) transcript content for NLP; E2 → P0: partial/final transcript and (planned) extracted candidates/answer material. User ↔ E3: WebRTC audio/video media and session negotiation/control; present E3 exchange through P0 only if actual signaling architecture routes it via backend—media itself is direct client-to-SFU.

**Drawing:** Place P0 central, User left, AI service right/top, media service below. Label every directional flow with data nouns. Avoid a single unlabeled two-way arrow where inputs and outputs differ. Do not show task/knowledge flows as MVP; mark post-MVP.

**Expected structure / academic explanation:** The context model treats AiraMeet as a single system and identifies information exchanged with users and supporting services. It establishes system scope for the decomposed Level 1 DFD.
