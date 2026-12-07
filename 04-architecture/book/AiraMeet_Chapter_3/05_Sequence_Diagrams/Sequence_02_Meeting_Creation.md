Sequence 02 — Create Meeting
Textual sequence specification
**Purpose:** Define the order and responsibility of messages for sequence 02 — create meeting. **Why needed:** It enables a team to draw lifelines and validate realistic cross-component behavior.

**Lifelines left to right and ordered interactions:**
1. Lifelines: Host; Angular Frontend; .NET Core API; SQL Server.
2. 1. Host → Angular: enter title, optional description/schedule; submit. 2. Angular → API: authenticated create request with JWT. 3. API → API: validate JWT, title, schedule and permissions. 4. API → SQL: transactionally insert Meeting and creator host/admin participant relation. 5. SQL → API: commit/result. 6. API generates unique code/ID (if generated in service); collision path retries within documented policy or returns error. 7. API → Angular: meeting ID/code/state. 8. Angular → Host: show success and shareable identifier/link.
3. Alternative fragment: invalid input → API returns field errors; persistence failure → rollback and return service error. Activation: Host while submitting; API throughout validation/transaction; SQL during query/transaction.

**Drawing rules:** Draw one vertical lifeline per named participant in the stated order. Represent calls as solid arrows and returns as dashed arrows, with activation bars over synchronous work. Show bracketed alternatives as `alt` combined fragments with guards; show repeated items as `loop`; label failure branches. Avoid adding lifelines that do not participate. Mark planned scope in a note.

**Academic explanation:** This interaction model specifies how sequence 02 — create meeting is coordinated across users, client, backend, data, and relevant real-time or AI services.
