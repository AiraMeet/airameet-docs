# Sequence 08 — AI Meeting Copilot and Evidence-Based Answers

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose** | Define the order and responsibility of messages for AI Meeting Copilot and Evidence-Based Answers |
| **Why Needed** | Enables the team to draw lifelines and validate realistic cross-component behavior |
| **Phase / Status** | **Planned post-MVP** *(Mark planned scope visibly in a note)* |

---

## Lifelines (Left to Right)

| Order | Lifeline | Activation / Responsibility |
|---|---|---|
| 1 | **Participant** | Submits natural-language question and navigates to cited evidence |
| 2 | **Angular Frontend** | Sends question + JWT, renders grounded answer and interactive source citations |
| 3 | **.NET Core API / Authorization** | Authenticates user, resolves permitted meeting set, validates evidence sufficiency & citations |
| 4 | **Knowledge / Search Engine** | Performs semantic retrieval strictly within permitted meeting scope |
| 5 | **AI / LLM Service** | Generates draft answer constrained exclusively to retrieved evidence |

---

## Message Sequence

| # | From | To | Message / Interaction | Arrow / Fragment |
|---|---|---|---|---|
| 1 | Participant | Angular Frontend | Submit question and selected scope | `loop [follow-up question]` Sync call |
| 2 | Angular Frontend | .NET Core API / Authorization | Send question with JWT | Sync call (solid) |
| 3 | .NET Core API / Authorization | .NET Core API / Authorization | Authenticate and resolve accessible meeting set | Self-call (solid) |
| 4 | .NET Core API / Authorization | Knowledge / Search Engine | Semantic retrieval query restricted to permitted scope | Sync call (solid) |
| 5 | Knowledge / Search Engine | .NET Core API / Authorization | Return ranked passages with meeting/transcript segment citations | Return (dashed) |
| 6 | .NET Core API / Authorization | .NET Core API / Authorization | Evaluate evidence sufficiency | Self-call (solid) |
| 7a | .NET Core API / Authorization | Angular Frontend | Return `"no sufficiently supported answer"` *(abstention)* | `alt [none / weak evidence]` Return (dashed) |
| 7b | .NET Core API / Authorization | AI / LLM Service | Send question + retrieved evidence + instruction to answer only from evidence | `alt [else]` Sync call (solid) |
| 8 | AI / LLM Service | .NET Core API / Authorization | Return draft response | `alt [else]` Return (dashed) |
| 9 | .NET Core API / Authorization | .NET Core API / Authorization | Validate citations and evidence association | `alt [else]` Self-call (solid) |
| 10 | .NET Core API / Authorization | Angular Frontend | Return answer and citations | `alt [else]` Return (dashed) |
| 11 | Angular Frontend | Participant | Display answer; selecting a citation opens source meeting/transcript location | Return (dashed) |

---

## Combined Fragments & Edge Cases

| Fragment | Guard / Condition | Behavior |
|---|---|---|
| `loop` | `[for follow-up question]` | Repeats full authorization and retrieval on every turn |
| `alt` | `[none / weak evidence]` | Abstains safely rather than fabricating an answer |
| `alt` | `[LLM / search timeout]` | Returns `"service unavailable"`; never invents an unsupported answer |

---

## Drawing Rules

| Element | Rule |
|---|---|
| **Activations** | Show activation bars over API, Knowledge/Search Engine, and AI/LLM Service calls |
| **Planned Scope** | Add a visible `"Planned post-MVP"` note |
| **Fragments** | Represent evidence-sufficiency check and timeout handling with labeled `alt` blocks; wrap multi-turn flow in `loop` |

---

## Academic Explanation

This interaction model specifies how **Sequence 08 — AI Meeting Copilot and Evidence-Based Answers** is coordinated across the participant, Angular frontend, .NET Core authorization API, knowledge/search engine, and LLM service.
