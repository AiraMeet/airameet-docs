# System Architecture Diagram

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Show deployment-independent logical tiers and their communication |
| **Packaging** | Services are packaged with Docker / Docker Compose |
| **Resilience Constraint** | AI failure must **never** block or terminate the WebRTC media path |

---

## Logical Tiers & Components

| Tier | Component | Technology / Details | Status |
|---|---|---|---|
| **Client Tier** | Browser Clients & Angular SPA | TypeScript, RxJS/Signals, `AudioWorklet` | **MVP** |
| **Edge Tier** | Reverse Proxy / TLS | Nginx | **MVP** |
| **Media Tier** | WebRTC SFU / Media Gateway | Provider `TBD` | **MVP** *(provider TBD)* |
| **Core Backend Tier** | ASP.NET Core Web API | C#; Identity, meeting orchestration, SignalR/WebSocket audio gateway, transcript dispatcher, EF Core | **MVP** |
| **AI Tier** | Python FastAPI AI Service | VAD, speech inference, text normalization | **MVP** *(post-MVP NLP/LLM planned)* |
| **Data & Ephemeral Tier** | SQL Server | Confirmed persistent system of record | **MVP** |
| **Data & Ephemeral Tier** | Redis | Ephemeral session registry & SignalR backplane | **MVP** |

---

## Communication & Connections

| Source | Target | Protocol / Interface | Notes |
|---|---|---|---|
| **Browser** | **Nginx / ASP.NET Core API** | `HTTPS` (REST) & `WSS` (SignalR / audio ingress) | Authenticated with JWT |
| **Browser** | **WebRTC SFU** | `WebRTC / SRTP` | Direct media path, independent of AI service health |
| **ASP.NET Core API** | **SQL Server** | `EF Core` (SQL protocol) | Durable persistence |
| **ASP.NET Core API** | **Redis** | Redis protocol | Ephemeral session state / SignalR backplane |
| **API Audio Gateway** | **Python FastAPI AI Service** | `gRPC` or internal persistent `WebSocket` | Select one in implementation (`gRPC` recommended in stack; `TBD`) |
| **Python AI Result** | **Transcript Dispatcher → SQL & SignalR** | Internal response → EF Core & SignalR broadcast | Final segments persisted; live updates pushed to clients |

---

## Layout & Drawing Guidelines

| Aspect | Guideline |
|---|---|
| **Vertical Layering** | Client tier at top → Edge tier → Core backend → AI and Data tiers at bottom |
| **Path Separation** | Draw the **WebRTC media path** separately from the **AI audio/transcript path** to make failure isolation explicit |

---

## Academic Explanation

The architecture separates user interaction, business authorization, media transport, AI inference, and persistent storage. It reflects the repository-confirmed ASP.NET Core, Angular, Python/FastAPI, SQL Server, Redis, and container stack, while noting that SFU selection remains open.
