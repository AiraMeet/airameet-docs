Activity 01 — User Registration and Authentication
Diagram specification
**Purpose:** Describe activity 01 — user registration and authentication as a control-flow model. **Why needed:** It exposes normal, alternative, and failure paths for manual implementation and review.

**Elements and ordered drawing instructions:**
1. Swimlanes: Visitor/User | Angular Frontend | .NET Core API / Identity | SQL Server.
2. Initial node in User lane: “Open AiraMeet”.
3. 1. User selects Register or Login.
4. 2. Frontend displays selected form and validates required fields. Decision: form valid? No → show validation errors → return to form; Yes → submit over HTTPS.
5. 3. API validates request and applies account/credential rules. For registration, query unique email; decision duplicate? Yes → return conflict/error → form; No → hash password and create account. For login, verify password; decision valid? No → generic authentication failure → form; Yes → issue JWT and rotating refresh token.
6. 4. SQL Server persists account and refresh-token record as applicable; return success to API.
7. 5. API returns result/token response to frontend. Decision: operation registration? Registration → confirmation then user may proceed to login; Login → establish client session and route to dashboard.
8. Merge successful branches at “Authenticated dashboard available” only if registration auto-login is actually confirmed; otherwise keep registration ending at confirmation.
9. Final nodes: Registration complete (account created) and Authentication complete (session established).

**Connections:** Connect each ordered action with directed control-flow arrows. Decision outgoing arrows must have guard labels exactly as stated; rework/retry arrows return to the named earlier action. Merge only branches that rejoin the same workflow. Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s). Use the listed swimlanes and place each action in its owning lane.

**Expected structure:** Read top-to-bottom; normal path central, exception/retry paths to the side; annotate MVP/planned status visibly.

**Academic explanation:** This activity specification models activity 01 — user registration and authentication, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
