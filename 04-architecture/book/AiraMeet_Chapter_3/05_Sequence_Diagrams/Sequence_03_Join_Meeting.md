Sequence 03 — Join Meeting and Establish WebRTC Connection
Textual sequence specification
**Purpose:** Define the order and responsibility of messages for sequence 03 — join meeting and establish webrtc connection. **Why needed:** It enables a team to draw lifelines and validate realistic cross-component behavior.

**Lifelines left to right and ordered interactions:**
1. Lifelines: Participant; Angular Frontend; .NET Core Web API; SQL Server; SignalR Hub; WebRTC Gateway/SFU. SFU product is TBD; label generic media service.
2. 1. Participant → Angular: open code/link. 2. Angular → API: request join with JWT and code/ID. 3. API → SQL: load meeting and participant/access state. 4. SQL → API: meeting status/access data. 5. API checks authenticated identity and whether scheduled/active/admission permitted. [alt reject] API → Angular: rejection; Angular → Participant: explain. [else] API → SQL: create/update participant session with join time; SQL → API: persisted session. 6. Angular → SignalR Hub: connect using authenticated token. 7. Hub → API/auth service: validate token and meeting membership. 8. Hub → Angular: connection accepted; join meeting group. 9. Angular ↔ WebRTC Gateway: ICE/SDP negotiation and DTLS-SRTP media setup. 10. Gateway ↔ Angular: connection established/media flows.
3. Activation bars: API from join request to response; SQL only during reads/writes; Hub during connection authorization; WebRTC Gateway during negotiation. Alt media failure: retain participant record or compensate according to session policy TBD; show connection failure.

**Drawing rules:** Draw one vertical lifeline per named participant in the stated order. Represent calls as solid arrows and returns as dashed arrows, with activation bars over synchronous work. Show bracketed alternatives as `alt` combined fragments with guards; show repeated items as `loop`; label failure branches. Avoid adding lifelines that do not participate. Mark planned scope in a note.

**Academic explanation:** This interaction model specifies how sequence 03 — join meeting and establish webrtc connection is coordinated across users, client, backend, data, and relevant real-time or AI services.
