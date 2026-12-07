Sequence 07 — AI Decision and Task Extraction
Textual sequence specification
**Purpose:** Define the order and responsibility of messages for sequence 07 — ai decision and task extraction. **Why needed:** It enables a team to draw lifelines and validate realistic cross-component behavior.

**Lifelines left to right and ordered interactions:**
1. Status planned post-MVP. Lifelines: Transcript Store; .NET Core Analysis Coordinator; Python NLP Service; Knowledge/Relational Store; Host/Participant Frontend.
2. 1. Final transcript becomes eligible for analysis. 2. Coordinator → Transcript Store: retrieve finalized transcript segments with speaker/timing. 3. Coordinator → NLP Service: submit content/context. 4. NLP → NLP: detect candidate decision, action, task description, assignee, deadline, open issue. 5. NLP → Coordinator: candidates plus confidence/evidence segment references. 6. Coordinator validates fields/provenance. [loop each candidate] Coordinator → Store: persist candidate linked to meeting/evidence. 7. Frontend → API: authorized user requests results. API → Store: retrieve authorized candidates. Store → API → Frontend: display reviewable candidates. 8. User → Frontend: accept/edit/reject. Frontend → API: update; API validates authorization and saves state.
3. Alt low confidence/ambiguous extraction: mark unresolved or request review (exact policy TBD). Alt AI failure: transcript remains stored and analysis can be retried (retry policy TBD). Do not portray automatic assignment/reminders as confirmed.

**Drawing rules:** Draw one vertical lifeline per named participant in the stated order. Represent calls as solid arrows and returns as dashed arrows, with activation bars over synchronous work. Show bracketed alternatives as `alt` combined fragments with guards; show repeated items as `loop`; label failure branches. Avoid adding lifelines that do not participate. Mark planned scope in a note.

**Academic explanation:** This interaction model specifies how sequence 07 — ai decision and task extraction is coordinated across users, client, backend, data, and relevant real-time or AI services.
