Sequence 05 — Audio Capture and Speech-to-Text Processing
Textual sequence specification
**Purpose:** Define the order and responsibility of messages for sequence 05 — audio capture and speech-to-text processing. **Why needed:** It enables a team to draw lifelines and validate realistic cross-component behavior.

**Lifelines left to right and ordered interactions:**
1. Lifelines: Participant; Angular Frontend/AudioWorklet; ASP.NET Core Audio Gateway; Python FastAPI Speech Service (VAD + STT); Transcript Dispatcher/SignalR; SQL Server; other authorized participants.
2. 1. Participant speaks; Angular captures microphone through AudioWorklet. 2. Angular → Gateway: binary PCM audio chunk over authenticated WSS (no client-supplied speaker ID). 3. Gateway validates JWT/meeting membership and binds connection to user/participant session. 4. Gateway → AI service: forward audio chunk via internal gRPC or persistent WebSocket (choice TBD; do not imply both simultaneously). 5. AI service buffers transiently, normalizes, runs VAD. [loop each chunk] VAD → inference engine: speech chunk; inference → normalizer: partial/final text plus timing/confidence. 6. AI service → Gateway: transcript payload. 7. Gateway associates server-derived participant; Dispatcher → SQL: persist only finalized segment. 8. Dispatcher → SignalR Hub → joined clients: broadcast live partial/final update. 9. Clients render segment.
3. Alt no speech: no transcript event, wait next chunk. AI unavailable: gateway reports degraded transcription while WebRTC conferencing continues. Finalization loop ends on stream closure. Activation bars for gateway/service/dispatcher during processing; AI service activation repeats per chunk.

**Drawing rules:** Draw one vertical lifeline per named participant in the stated order. Represent calls as solid arrows and returns as dashed arrows, with activation bars over synchronous work. Show bracketed alternatives as `alt` combined fragments with guards; show repeated items as `loop`; label failure branches. Avoid adding lifelines that do not participate. Mark planned scope in a note.

**Academic explanation:** This interaction model specifies how sequence 05 — audio capture and speech-to-text processing is coordinated across users, client, backend, data, and relevant real-time or AI services.
