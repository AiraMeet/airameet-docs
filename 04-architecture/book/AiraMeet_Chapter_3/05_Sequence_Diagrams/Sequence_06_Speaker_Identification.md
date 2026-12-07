Sequence 06 — Speaker Identification
Textual sequence specification
**Purpose:** Define the order and responsibility of messages for sequence 06 — speaker identification. **Why needed:** It enables a team to draw lifelines and validate realistic cross-component behavior.

**Lifelines left to right and ordered interactions:**
1. Lifelines: Participant Browser; ASP.NET Core Audio Gateway/Auth; Meeting Session Registry (Redis, if deployed per architecture); Python FastAPI Speech Service; Transcript Dispatcher.
2. 1. Browser → Gateway: WSS audio handshake with JWT and meeting ID. 2. Gateway → Auth: validate JWT signature/expiry and meeting authorization. [alt invalid] reject handshake. 3. Gateway → Session Registry: bind socket/session ID to authenticated UserId, MeetingId, ParticipantId. 4. Gateway → Browser: stream accepted. 5. Browser → Gateway: PCM frame without user ID. 6. Gateway → AI service: audio plus trusted server-side correlation/session metadata. 7. AI service → Dispatcher: recognized text and correlation ID (not client identity). 8. Dispatcher → Registry/Gateway: resolve correlation to authenticated participant. 9. Dispatcher creates transcript segment with UserId/ParticipantId and timestamp; publishes it.
3. Do not depict acoustic diarization as required: repository explicitly uses deterministic authenticated-session attribution instead of acoustic speaker recognition. Optional Redis registry is architectural; SQL is source for durable entities.

**Drawing rules:** Draw one vertical lifeline per named participant in the stated order. Represent calls as solid arrows and returns as dashed arrows, with activation bars over synchronous work. Show bracketed alternatives as `alt` combined fragments with guards; show repeated items as `loop`; label failure branches. Avoid adding lifelines that do not participate. Mark planned scope in a note.

**Academic explanation:** This interaction model specifies how sequence 06 — speaker identification is coordinated across users, client, backend, data, and relevant real-time or AI services.
