# AiraMeet User Journey

## Journey Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Explain the user-visible path through AiraMeet and show where automated system activity supports the user's work |
| **Scope Split** | Stages **1–7** and **9** represent **MVP** scope (with UI details TBD where noted); Stages **8, 10, 12, 13** (and richer Stage **11** insights) are **Planned post-MVP** |

---

## End-to-End User Journey Map

| Stage | Status | User Action | System Response | Information Displayed | Next Step |
|---|---|---|---|---|---|
| **1. Authentication** | MVP | Register or sign in | Identity validates credentials and issues session tokens | Confirmation/error or authenticated state | Dashboard |
| **2. Dashboard** | MVP *(UX TBD)* | Review or choose create/join option | Retrieve authorized meetings | Meeting list and status | Create or join |
| **3. Create or Join** | MVP | Create meeting or open code/link | Validate request, create meeting/session, provide room details | Meeting code/link, status, roster as available | Enter room |
| **4. Live Meeting** | MVP | Communicate, control mic/camera, share screen | WebRTC transmits media; backend handles room state | Participant and media state | Continue or leave/end |
| **5. AI Processing** | MVP | Speak | Authenticated audio is streamed to speech service | Processing/connection status if available | Transcript |
| **6. Transcript** | MVP | Follow live captions | Speech service returns partial/final text; final segments stored | Text, timestamps, speaker label | Review / continue |
| **7. Speaker Identification** | MVP | Speak in own authenticated stream | Backend binds session to authenticated identity | Speaker attribution on transcript | Continue |
| **8. Decision / Task Extraction** | **Planned post-MVP** | No direct action, or review candidates | NLP proposes decisions/tasks/deadlines/issues with evidence | Candidate items and source references | Review |
| **9. Attendance** | MVP *(data model)* | Join/leave meeting | Store join/leave timestamps in participant session | Attendance/participant session *(report UI TBD)* | Meeting close |
| **10. Knowledge Graph** | **Planned post-MVP** | No direct action | Link meeting knowledge and provenance evidence | Graph view `TBD` | Search |
| **11. Review Results** | MVP *(transcript)* / **Planned** *(insights)* | Open prior meeting transcript | Retrieve authorized stored transcript | Ordered transcript segments | Search or follow up |
| **12. Search Meetings** | **Planned post-MVP** | Submit semantic query | Semantic retrieval over authorized indexed content | Ranked evidence and source meeting | Ask question |
| **13. AI Copilot** | **Planned post-MVP** | Ask question | Retrieve evidence, generate grounded answer | Answer with citations or insufficient-evidence response | Open evidence / follow up |

---

## Drawing Instructions

| Aspect | Guideline |
|---|---|
| **Columns & Rows** | Use stages as sequential horizontal columns and distinguish user vs. system touchpoints with colored swimlane rows |
| **Loops** | Show a loop-back arrow from live meeting participation (`Stage 4`) to continued speaking and transcription (`Stages 5–7`) |
| **Phase Banding** | Place post-MVP stages (`8, 10, 12, 13` and richer `11` insights) inside a clearly marked `"Planned post-MVP"` band |

---

## Academic Explanation

The journey describes how a user moves from authentication through a live AiraMeet meeting and transcript review, then identifies planned intelligence services that extend the experience after the MVP.
