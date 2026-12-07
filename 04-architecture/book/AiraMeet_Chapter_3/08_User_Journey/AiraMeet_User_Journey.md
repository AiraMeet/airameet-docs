AiraMeet User Journey
Journey specification
**Purpose / need:** Explain the user-visible path through AiraMeet and show where automated system activity supports the user's work. Use a horizontal journey/swimlane table with columns Stage, User action, System response, Information displayed, Next step. Keep stages 1–7 MVP and 8–13 planned unless source confirms otherwise.

| Stage | User action | System response | Information displayed | Next step |
|---|---|---|---|---|
| 1 Authentication (MVP) | Register or sign in | Identity validates and issues session tokens | Confirmation/error or authenticated state | Dashboard |
| 2 Dashboard (MVP capability; exact UX TBD) | Review or create/join option | Retrieve authorized meetings | Meeting list/status | Create or join |
| 3 Create or join (MVP) | Create meeting or open code/link | Validate request, create meeting/session, provide room details | Meeting code/link, status, roster as available | Enter room |
| 4 Live meeting (MVP) | Communicate, control mic/camera, share screen | WebRTC transmits media; backend handles room state | Participant/media state | Continue or leave/end |
| 5 AI processing (MVP) | Speak | Authenticated audio is streamed to speech service | Processing/connection status if available | Transcript |
| 6 Transcript (MVP) | Follow live captions | Speech service returns partial/final text, stored final segments | Text, timestamps, speaker label | Review/continue |
| 7 Speaker identification (MVP) | Speak in own authenticated stream | Backend binds session to identity | Speaker attribution on transcript | Continue |
| 8 Decision/task extraction (planned) | No direct action or review candidates | NLP proposes decisions/tasks/deadlines/issues with evidence | Candidate items and source references | Review |
| 9 Attendance (MVP data model) | Join/leave meeting | Store join/leave timestamps | Attendance/participant session; report UI TBD | Meeting close |
| 10 Knowledge graph (planned) | No direct action | Link meeting knowledge and evidence | Graph view TBD | Search |
| 11 Review results (MVP transcript; richer insights planned) | Open prior meeting transcript | Retrieve authorized stored transcript | Ordered transcript segments | Search or follow up |
| 12 Search meetings (planned) | Submit query | Semantic retrieval over authorized indexed content | Ranked evidence and source meeting | Ask question |
| 13 AI Copilot (planned) | Ask question | Retrieve evidence, generate grounded answer | Answer with citations or insufficient-evidence response | Open evidence/follow up |

**Drawing instructions:** Use stages as sequential columns and distinguish user vs system touchpoints by colored rows. Show loop-back from meeting participation to continued speaking/transcription. Put post-MVP stages in a clearly marked planned band.

**Academic explanation:** The journey describes how a user moves from authentication through a live AiraMeet meeting and transcript review, then identifies planned intelligence services that extend the experience after the MVP.
