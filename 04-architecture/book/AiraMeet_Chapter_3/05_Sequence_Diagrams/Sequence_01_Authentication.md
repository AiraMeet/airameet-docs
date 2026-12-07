Sequence 01 — User Registration and Login
Textual sequence specification
**Purpose:** Define the order and responsibility of messages for sequence 01 — user registration and login. **Why needed:** It enables a team to draw lifelines and validate realistic cross-component behavior.

**Lifelines left to right and ordered interactions:**
1. Lifelines left-to-right: User; Angular Frontend; .NET Core Web API / Identity; SQL Server.
2. Registration: User → Angular: submit registration fields. Angular → API: POST registration over HTTPS. API → SQL: check normalized email uniqueness. SQL → API: available/duplicate. [alt duplicate] API → Angular: validation/conflict response; Angular → User: display error. [else] API → API: hash password/create identity record. API → SQL: insert account. SQL → API: persisted account. API → Angular: registration success. Angular → User: show confirmation.
3. Login: User → Angular: submit credentials. Angular → API: POST login. API → SQL/Identity: verify credentials and load user. SQL → API: verification result. [alt invalid] API → Angular: generic unauthorized result. [else] API → SQL: persist rotating refresh token. SQL → API: token stored. API → Angular: JWT + refresh response. Angular → User: dashboard.
4. Activation: API active from request through identity/database work; SQL active for each query/write. Return messages are dashed in UML. Registration may not auto-authenticate unless confirmed.

**Drawing rules:** Draw one vertical lifeline per named participant in the stated order. Represent calls as solid arrows and returns as dashed arrows, with activation bars over synchronous work. Show bracketed alternatives as `alt` combined fragments with guards; show repeated items as `loop`; label failure branches. Avoid adding lifelines that do not participate. Mark planned scope in a note.

**Academic explanation:** This interaction model specifies how sequence 01 — user registration and login is coordinated across users, client, backend, data, and relevant real-time or AI services.
