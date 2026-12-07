Sequence 08 — AI Meeting Copilot and Evidence-Based Answers
Textual sequence specification
**Purpose:** Define the order and responsibility of messages for sequence 08 — ai meeting copilot and evidence-based answers. **Why needed:** It enables a team to draw lifelines and validate realistic cross-component behavior.

**Lifelines left to right and ordered interactions:**
1. Status planned post-MVP. Lifelines: Participant; Angular Frontend; .NET Core API/Authorization; Knowledge/Search Engine; AI/LLM Service.
2. 1. Participant → Frontend: submit question and selected scope. 2. Frontend → API: question with JWT. 3. API → Authorization: authenticate and resolve accessible meeting set. 4. API → Search Engine: semantic retrieval query restricted to permitted scope. 5. Search Engine → API: ranked passages with meeting/transcript segment citations. 6. API evaluates evidence sufficiency. [alt none/weak] API → Frontend: no sufficiently supported answer. [else] API → LLM: question plus retrieved evidence and instruction to answer only from evidence. 7. LLM → API: draft response. 8. API validates citations/evidence association. 9. API → Frontend: answer and citations. 10. Frontend → Participant: display answer; citation selection opens source meeting/transcript location.
3. Loop for follow-up question, redoing authorization and retrieval. Alt LLM/search timeout → return service unavailable; no unsupported answer. Use activation bars for API, search, and LLM calls.

**Drawing rules:** Draw one vertical lifeline per named participant in the stated order. Represent calls as solid arrows and returns as dashed arrows, with activation bars over synchronous work. Show bracketed alternatives as `alt` combined fragments with guards; show repeated items as `loop`; label failure branches. Avoid adding lifelines that do not participate. Mark planned scope in a note.

**Academic explanation:** This interaction model specifies how sequence 08 — ai meeting copilot and evidence-based answers is coordinated across users, client, backend, data, and relevant real-time or AI services.
