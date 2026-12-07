Use Case Descriptions
Use Case Descriptions
Use the following textual use case set to accompany the diagram. Any proposed or future use case is explicitly labelled.

UC-01 — Register
• **Primary actor:** Visitor
• **Secondary actors:** None
• **Preconditions:** Registration form is available.
• **Trigger:** Visitor submits valid registration fields.
• **Main success scenario:** 1. Enter identity details. 2. Client submits to API. 3. API validates fields/email uniqueness. 4. Identity provider hashes password and persists account. 5. Confirmation is shown.
• **Alternative scenarios:** Invalid fields are returned for correction; duplicate email is rejected.
• **Exception scenarios:** Database unavailable: show retryable failure; do not create partial account.
• **Postconditions:** Account exists; user may authenticate.

UC-02 — Login
• **Primary actor:** Participant or Host
• **Secondary actors:** Identity service
• **Preconditions:** Account exists.
• **Trigger:** User submits credentials.
• **Main success scenario:** 1. Submit email/password. 2. API verifies credentials. 3. Issue JWT and rotating refresh token. 4. Client stores session according to security design and opens dashboard.
• **Alternative scenarios:** Invalid credentials: deny and show generic message.
• **Exception scenarios:** Identity store unavailable: show service error; no token issued.
• **Postconditions:** Authenticated session established.

UC-03 — Create Meeting
• **Primary actor:** Host
• **Secondary actors:** Database
• **Preconditions:** User authenticated.
• **Trigger:** Host chooses create.
• **Main success scenario:** 1. Enter title and optional description/schedule. 2. API validates. 3. Create meeting and host membership. 4. Generate unique meeting code/ID. 5. Return meeting details.
• **Alternative scenarios:** Invalid title/time: return validation errors.
• **Exception scenarios:** Code collision/database error: retry or fail atomically.
• **Postconditions:** Scheduled meeting and host relationship persist.

UC-04 — Join Meeting
• **Primary actor:** Participant
• **Secondary actors:** Meeting API, media service
• **Preconditions:** Authenticated account; meeting exists and permits joining.
• **Trigger:** User opens invitation/code.
• **Main success scenario:** 1. Submit code/link. 2. API resolves meeting and checks state/access. 3. Record participant session. 4. Return room configuration. 5. Establish WebRTC and real-time connection.
• **Alternative scenarios:** Scheduled room waits for host/start; admission may be required if configured.
• **Exception scenarios:** Invalid/closed meeting or authorization failure is shown; no membership leaked.
• **Postconditions:** Participant session and live connection established.

UC-05 — Conduct Live Meeting
• **Primary actor:** Host and Participant
• **Secondary actors:** WebRTC gateway/SFU; SignalR
• **Preconditions:** Meeting Active; user joined.
• **Trigger:** User enters active room.
• **Main success scenario:** 1. Exchange audio/video. 2. Toggle microphone/camera or share screen. 3. Optional chat via API/SignalR if confirmed. 4. Leave or host ends.
• **Alternative scenarios:** Media unavailable: report device/connection issue; meeting state remains.
• **Exception scenarios:** AI failure does not stop core media.
• **Postconditions:** Media session ends on leave/end; attendance updated.

UC-06 — Generate Live Transcript
• **Primary actor:** Participant
• **Secondary actors:** ASP.NET audio gateway, Python speech service, database
• **Preconditions:** User has authorized active session; audio permission granted.
• **Trigger:** Participant speaks.
• **Main success scenario:** 1. Capture audio. 2. Send authenticated stream. 3. Backend binds user/session. 4. AI detects speech and transcribes. 5. Broadcast partial/final text. 6. Persist finalized segments.
• **Alternative scenarios:** No speech: no segment; partial revised by final; temporary AI delay can defer transcript.
• **Exception scenarios:** AI unavailable: conferencing continues and transcription status is degraded.
• **Postconditions:** Final transcript segment stored with timing and speaker identity.

UC-07 — View Transcript
• **Primary actor:** Participant
• **Secondary actors:** Meeting/transcript API
• **Preconditions:** User authorized for meeting transcript.
• **Trigger:** User opens transcript.
• **Main success scenario:** 1. Request meeting transcript. 2. API checks membership. 3. Retrieve final ordered segments. 4. Display speaker and timestamp.
• **Alternative scenarios:** Empty transcript: show empty state.
• **Exception scenarios:** Access denied/not found: do not expose content.
• **Postconditions:** Transcript reviewed.

UC-08 — Manage Participants
• **Primary actor:** Host
• **Secondary actors:** Meeting API / real-time hub
• **Preconditions:** Host authorized for meeting.
• **Trigger:** Host opens roster or admission action.
• **Main success scenario:** 1. Retrieve current participant roster. 2. View status. 3. Apply supported admission/management action. 4. Server validates role and updates session.
• **Alternative scenarios:** Participant awaiting admission remains pending if admission workflow is enabled.
• **Exception scenarios:** Unauthorized action rejected.
• **Postconditions:** Roster/session state updated.

UC-09 — Extract Decisions and Tasks [Planned]
• **Primary actor:** System
• **Secondary actors:** Python NLP/LLM service, database
• **Preconditions:** Final transcript exists; feature enabled.
• **Trigger:** Post-processing job is scheduled or triggered.
• **Main success scenario:** 1. Submit transcript with speaker/timing context. 2. NLP identifies candidate decisions/actions/deadlines/issues. 3. Attach source evidence. 4. Persist candidates for review.
• **Alternative scenarios:** Ambiguous item is marked uncertain or omitted; human review policy TBD.
• **Exception scenarios:** Model/service error leaves transcript intact; retry policy TBD.
• **Postconditions:** Candidate insights linked to meeting and transcript evidence.

UC-10 — Search Previous Meetings [Planned]
• **Primary actor:** Participant
• **Secondary actors:** Knowledge/search service, database/vector store
• **Preconditions:** User authenticated; indexed authorized meeting content exists.
• **Trigger:** User submits query.
• **Main success scenario:** 1. Validate query. 2. Search authorized indexed content. 3. Rank matches. 4. Return meeting and evidence references.
• **Alternative scenarios:** No results: explain no evidence found.
• **Exception scenarios:** Search unavailable: show retryable error.
• **Postconditions:** Relevant authorized results displayed.

UC-11 — Ask AI Copilot [Planned]
• **Primary actor:** Participant
• **Secondary actors:** Knowledge engine, LLM service
• **Preconditions:** User authenticated; eligible meeting knowledge indexed.
• **Trigger:** User asks a question.
• **Main success scenario:** 1. Check access scope. 2. Retrieve relevant evidence. 3. Generate answer grounded in evidence. 4. Return answer and source citations.
• **Alternative scenarios:** Insufficient evidence returns abstention/limited answer.
• **Exception scenarios:** Provider failure returns unavailable status; no invented response.
• **Postconditions:** Answer and evidence references displayed.

UC-12 — Leave Meeting
• **Primary actor:** Participant
• **Secondary actors:** Meeting API, SignalR/WebRTC
• **Preconditions:** Participant has active session.
• **Trigger:** User selects leave or disconnects.
• **Main success scenario:** 1. Notify API. 2. Store departure timestamp. 3. Remove live connections. 4. Confirm departure.
• **Alternative scenarios:** Reconnect within policy may resume or create new session; exact policy TBD.
• **Exception scenarios:** Network loss is recorded when detected; exact timeout TBD.
• **Postconditions:** Participant no longer active; meeting remains active unless host ends it.

UC-13 — End Meeting
• **Primary actor:** Host
• **Secondary actors:** Meeting API, SignalR/WebRTC
• **Preconditions:** Host owns/administers active meeting.
• **Trigger:** Host selects end for everyone.
• **Main success scenario:** 1. API validates host and Active state. 2. Set end time and terminal status. 3. Notify/disconnect participants. 4. Finish transcript persistence.
• **Alternative scenarios:** Repeated request behavior follows idempotency policy; schema vocabulary Ended/Completed needs resolution.
• **Exception scenarios:** Concurrent state change returns conflict/current state.
• **Postconditions:** Meeting is terminal and cannot be joined.
