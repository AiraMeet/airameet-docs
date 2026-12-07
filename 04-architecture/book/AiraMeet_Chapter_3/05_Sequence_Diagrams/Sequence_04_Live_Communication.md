Sequence 04 — Live Meeting Communication
Textual sequence specification
**Purpose:** Define the order and responsibility of messages for sequence 04 — live meeting communication. **Why needed:** It enables a team to draw lifelines and validate realistic cross-component behavior.

**Lifelines left to right and ordered interactions:**
1. Lifelines: Participant A Angular Client; ASP.NET Core API/SignalR Hub; WebRTC Gateway/SFU; Participant B Angular Client; SQL Server (only for attendance/chat persistence).
2. 1. Both clients have authenticated active sessions and joined room. 2. Client A ↔ WebRTC Gateway: publish audio/video; Gateway → Client B: forward media. 3. Client A → Gateway: change microphone/camera/screen-share track state; Gateway → Client B: reflect available track state. 4. If optional chat is in scope: Client A → API: send text with JWT; API validates room membership; API → SQL: persist message; SQL → API: commit; API/SignalR → Client A and B: MessageCreated event. 5. Participant leaves: client → API: leave; API → SQL: update LeftAt; API/Hub/Gateway: remove participant from room/media.
3. Loop while meeting active. Alt network interruption: connection re-established where possible; attendance reconnect policy TBD. Host end: API records terminal state and signals all clients to disconnect. Media transport is WebRTC; SignalR carries control/events, not media.

**Drawing rules:** Draw one vertical lifeline per named participant in the stated order. Represent calls as solid arrows and returns as dashed arrows, with activation bars over synchronous work. Show bracketed alternatives as `alt` combined fragments with guards; show repeated items as `loop`; label failure branches. Avoid adding lifelines that do not participate. Mark planned scope in a note.

**Academic explanation:** This interaction model specifies how sequence 04 — live meeting communication is coordinated across users, client, backend, data, and relevant real-time or AI services.
