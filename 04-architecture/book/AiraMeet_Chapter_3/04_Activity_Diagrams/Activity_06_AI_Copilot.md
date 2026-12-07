Activity 06 — AI Meeting Copilot and Semantic Search
Diagram specification
**Purpose:** Describe activity 06 — ai meeting copilot and semantic search as a control-flow model. **Why needed:** It exposes normal, alternative, and failure paths for manual implementation and review.

**Elements and ordered drawing instructions:**
1. Status: planned post-MVP. Swimlanes: Participant | Angular Frontend | .NET API/Authorization | Knowledge/Search Engine | LLM Service.
2. Initial: authenticated user enters a query or copilot question.
3. 1. Submit question. API authenticates user and resolves permitted meeting scope.
4. Decision: authorized scope available? No → return access-safe error; Yes → search transcript/knowledge index (vector store technology TBD; pgvector is only “where applicable” in prompt, not repository-confirmed).
5. 2. Retrieve ranked evidence passages and their meeting/segment references. Decision: sufficient evidence? No → return “insufficient evidence” with no unsupported factual answer; Yes → send question plus retrieved evidence to LLM.
6. 3. LLM drafts answer constrained to evidence. API validates answer includes source references and applies output safeguards.
7. 4. Return answer and evidence references to frontend; display links to relevant meeting/transcript locations.
8. Loop allows a follow-up question, but each turn repeats authorization and retrieval. Final: answer shown or safe no-answer response.

**Connections:** Connect each ordered action with directed control-flow arrows. Decision outgoing arrows must have guard labels exactly as stated; rework/retry arrows return to the named earlier action. Merge only branches that rejoin the same workflow. Use one UML initial node, rounded action nodes, diamond decisions/merges, and activity final node(s). Use the listed swimlanes and place each action in its owning lane.

**Expected structure:** Read top-to-bottom; normal path central, exception/retry paths to the side; annotate MVP/planned status visibly.

**Academic explanation:** This activity specification models activity 06 — ai meeting copilot and semantic search, showing the responsible actors and services, the sequence of actions, and the decisions that determine alternative outcomes.
