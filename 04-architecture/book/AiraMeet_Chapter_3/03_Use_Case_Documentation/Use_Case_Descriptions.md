# Use Case Descriptions

Textual use case specifications accompanying [`Use_Case_Diagram_Specification.md`](Use_Case_Diagram_Specification.md). Proposed or planned use cases are explicitly labelled.

---

## Use Case Index

| ID | Use Case | Primary Actor | Secondary Actors | Phase / Status |
|---|---|---|---|---|
| **UC-01** | Register | Visitor | None | MVP |
| **UC-02** | Login | Participant or Host | Identity service | MVP |
| **UC-03** | Create Meeting | Host | Database | MVP |
| **UC-04** | Join Meeting | Participant | Meeting API, media service | MVP |
| **UC-05** | Conduct Live Meeting | Host and Participant | WebRTC gateway/SFU, SignalR | MVP |
| **UC-06** | Generate Live Transcript | Participant | ASP.NET audio gateway, Python speech service, database | MVP |
| **UC-07** | View Transcript | Participant | Meeting/transcript API | MVP |
| **UC-08** | Manage Participants | Host | Meeting API / real-time hub | MVP |
| **UC-09** | Extract Decisions and Tasks | System | Python NLP/LLM service, database | **Planned post-MVP** |
| **UC-10** | Search Previous Meetings | Participant | Knowledge/search service, database/vector store | **Planned post-MVP** |
| **UC-11** | Ask AI Copilot | Participant | Knowledge engine, LLM service | **Planned post-MVP** |
| **UC-12** | Leave Meeting | Participant | Meeting API, SignalR/WebRTC | MVP |
| **UC-13** | End Meeting | Host | Meeting API, SignalR/WebRTC | MVP |

---

## Detailed Specifications

### UC-01 — Register

| Field | Specification |
|---|---|
| **Primary Actor** | Visitor |
| **Secondary Actors** | None |
| **Preconditions** | Registration form is available. |
| **Trigger** | Visitor submits valid registration fields. |
| **Main Success Scenario** | 1. Enter identity details.<br>2. Client submits to API.<br>3. API validates fields and email uniqueness.<br>4. Identity provider hashes password and persists account.<br>5. Confirmation is shown. |
| **Alternative Scenarios** | Invalid fields are returned for correction; duplicate email is rejected. |
| **Exception Scenarios** | Database unavailable: show retryable failure; do not create partial account. |
| **Postconditions** | Account exists; user may authenticate. |

---

### UC-02 — Login

| Field | Specification |
|---|---|
| **Primary Actor** | Participant or Host |
| **Secondary Actors** | Identity service |
| **Preconditions** | Account exists. |
| **Trigger** | User submits credentials. |
| **Main Success Scenario** | 1. Submit email/password.<br>2. API verifies credentials.<br>3. Issue JWT and rotating refresh token.<br>4. Client stores session according to security design and opens dashboard. |
| **Alternative Scenarios** | Invalid credentials: deny and show generic message. |
| **Exception Scenarios** | Identity store unavailable: show service error; no token issued. |
| **Postconditions** | Authenticated session established. |

---

### UC-03 — Create Meeting

| Field | Specification |
|---|---|
| **Primary Actor** | Host |
| **Secondary Actors** | Database |
| **Preconditions** | User authenticated. |
| **Trigger** | Host chooses create. |
| **Main Success Scenario** | 1. Enter title and optional description/schedule.<br>2. API validates input.<br>3. Create meeting and host membership.<br>4. Generate unique meeting code/ID.<br>5. Return meeting details. |
| **Alternative Scenarios** | Invalid title/time: return validation errors. |
| **Exception Scenarios** | Code collision or database error: retry or fail atomically. |
| **Postconditions** | Scheduled meeting and host relationship persist. |

---

### UC-04 — Join Meeting

| Field | Specification |
|---|---|
| **Primary Actor** | Participant |
| **Secondary Actors** | Meeting API, media service |
| **Preconditions** | Authenticated account; meeting exists and permits joining. |
| **Trigger** | User opens invitation/code. |
| **Main Success Scenario** | 1. Submit code/link.<br>2. API resolves meeting and checks state/access.<br>3. Record participant session.<br>4. Return room configuration.<br>5. Establish WebRTC and real-time connection. |
| **Alternative Scenarios** | Scheduled room waits for host/start; admission may be required if configured. |
| **Exception Scenarios** | Invalid/closed meeting or authorization failure is shown; no membership leaked. |
| **Postconditions** | Participant session and live connection established. |

---

### UC-05 — Conduct Live Meeting

| Field | Specification |
|---|---|
| **Primary Actor** | Host and Participant |
| **Secondary Actors** | WebRTC gateway/SFU, SignalR |
| **Preconditions** | Meeting Active; user joined. |
| **Trigger** | User enters active room. |
| **Main Success Scenario** | 1. Exchange audio/video.<br>2. Toggle microphone/camera or share screen.<br>3. Optional chat via API/SignalR if confirmed.<br>4. Leave or host ends. |
| **Alternative Scenarios** | Media unavailable: report device/connection issue; meeting state remains. |
| **Exception Scenarios** | AI failure does not stop core media. |
| **Postconditions** | Media session ends on leave/end; attendance updated. |

---

### UC-06 — Generate Live Transcript

| Field | Specification |
|---|---|
| **Primary Actor** | Participant |
| **Secondary Actors** | ASP.NET audio gateway, Python speech service, database |
| **Preconditions** | User has authorized active session; audio permission granted. |
| **Trigger** | Participant speaks. |
| **Main Success Scenario** | 1. Capture audio.<br>2. Send authenticated stream.<br>3. Backend binds user/session.<br>4. AI detects speech and transcribes.<br>5. Broadcast partial/final text.<br>6. Persist finalized segments. |
| **Alternative Scenarios** | No speech: no segment; partial revised by final; temporary AI delay can defer transcript. |
| **Exception Scenarios** | AI unavailable: conferencing continues and transcription status is degraded. |
| **Postconditions** | Final transcript segment stored with timing and speaker identity. |

---

### UC-07 — View Transcript

| Field | Specification |
|---|---|
| **Primary Actor** | Participant |
| **Secondary Actors** | Meeting/transcript API |
| **Preconditions** | User authorized for meeting transcript. |
| **Trigger** | User opens transcript. |
| **Main Success Scenario** | 1. Request meeting transcript.<br>2. API checks membership.<br>3. Retrieve final ordered segments.<br>4. Display speaker and timestamp. |
| **Alternative Scenarios** | Empty transcript: show empty state. |
| **Exception Scenarios** | Access denied/not found: do not expose content. |
| **Postconditions** | Transcript reviewed. |

---

### UC-08 — Manage Participants

| Field | Specification |
|---|---|
| **Primary Actor** | Host |
| **Secondary Actors** | Meeting API / real-time hub |
| **Preconditions** | Host authorized for meeting. |
| **Trigger** | Host opens roster or admission action. |
| **Main Success Scenario** | 1. Retrieve current participant roster.<br>2. View status.<br>3. Apply supported admission/management action.<br>4. Server validates role and updates session. |
| **Alternative Scenarios** | Participant awaiting admission remains pending if admission workflow is enabled. |
| **Exception Scenarios** | Unauthorized action rejected. |
| **Postconditions** | Roster/session state updated. |

---

### UC-09 — Extract Decisions and Tasks `[Planned]`

| Field | Specification |
|---|---|
| **Primary Actor** | System |
| **Secondary Actors** | Python NLP/LLM service, database |
| **Preconditions** | Final transcript exists; feature enabled. |
| **Trigger** | Post-processing job is scheduled or triggered. |
| **Main Success Scenario** | 1. Submit transcript with speaker/timing context.<br>2. NLP identifies candidate decisions, actions, deadlines, and issues.<br>3. Attach source evidence.<br>4. Persist candidates for review. |
| **Alternative Scenarios** | Ambiguous item is marked uncertain or omitted; human review policy TBD. |
| **Exception Scenarios** | Model/service error leaves transcript intact; retry policy TBD. |
| **Postconditions** | Candidate insights linked to meeting and transcript evidence. |

---

### UC-10 — Search Previous Meetings `[Planned]`

| Field | Specification |
|---|---|
| **Primary Actor** | Participant |
| **Secondary Actors** | Knowledge/search service, database/vector store |
| **Preconditions** | User authenticated; indexed authorized meeting content exists. |
| **Trigger** | User submits query. |
| **Main Success Scenario** | 1. Validate query.<br>2. Search authorized indexed content.<br>3. Rank matches.<br>4. Return meeting and evidence references. |
| **Alternative Scenarios** | No results: explain no evidence found. |
| **Exception Scenarios** | Search unavailable: show retryable error. |
| **Postconditions** | Relevant authorized results displayed. |

---

### UC-11 — Ask AI Copilot `[Planned]`

| Field | Specification |
|---|---|
| **Primary Actor** | Participant |
| **Secondary Actors** | Knowledge engine, LLM service |
| **Preconditions** | User authenticated; eligible meeting knowledge indexed. |
| **Trigger** | User asks a question. |
| **Main Success Scenario** | 1. Check access scope.<br>2. Retrieve relevant evidence.<br>3. Generate answer grounded in evidence.<br>4. Return answer and source citations. |
| **Alternative Scenarios** | Insufficient evidence returns abstention/limited answer. |
| **Exception Scenarios** | Provider failure returns unavailable status; no invented response. |
| **Postconditions** | Answer and evidence references displayed. |

---

### UC-12 — Leave Meeting

| Field | Specification |
|---|---|
| **Primary Actor** | Participant |
| **Secondary Actors** | Meeting API, SignalR/WebRTC |
| **Preconditions** | Participant has active session. |
| **Trigger** | User selects leave or disconnects. |
| **Main Success Scenario** | 1. Notify API.<br>2. Store departure timestamp.<br>3. Remove live connections.<br>4. Confirm departure. |
| **Alternative Scenarios** | Reconnect within policy may resume or create new session; exact policy TBD. |
| **Exception Scenarios** | Network loss is recorded when detected; exact timeout TBD. |
| **Postconditions** | Participant no longer active; meeting remains active unless host ends it. |

---

### UC-13 — End Meeting

| Field | Specification |
|---|---|
| **Primary Actor** | Host |
| **Secondary Actors** | Meeting API, SignalR/WebRTC |
| **Preconditions** | Host owns/administers active meeting. |
| **Trigger** | Host selects end for everyone. |
| **Main Success Scenario** | 1. API validates host and Active state.<br>2. Set end time and terminal status.<br>3. Notify/disconnect participants.<br>4. Finish transcript persistence. |
| **Alternative Scenarios** | Repeated request behavior follows idempotency policy; schema vocabulary `Ended`/`Completed` needs resolution. |
| **Exception Scenarios** | Concurrent state change returns conflict/current state. |
| **Postconditions** | Meeting is terminal and cannot be joined. |
