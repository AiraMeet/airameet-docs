# Deployment Diagram

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Show runtime infrastructure nodes, hosted artifacts, and network communication paths |
| **Orchestration** | Docker Compose hosts containers for local/staging; production orchestration (e.g., Kubernetes) is `TBD` |
| **Topology Scope** | Avoid pinning cloud vendor, region, or unspecified production topology |

---

## Runtime Nodes & Hosted Artifacts

| Node | Hosted Artifacts | Runtime / Container Notes | Status |
|---|---|---|---|
| **User Device / Browser** | Angular SPA build, `AudioWorklet` | Client browser runtime | **MVP** |
| **Edge Reverse Proxy** | Nginx | Reverse proxy & TLS termination | **MVP** |
| **Application Host / Container** | ASP.NET Core API & SignalR | Docker container | **MVP** |
| **AI Host / Container** | Python FastAPI & speech inference runtime | Docker container; optional GPU *(GPU requirement is assumed/proposed)* | **MVP** |
| **SQL Server Host / Container** | SQL Server instance | Persistent relational store | **MVP** |
| **Redis Instance** | Redis server | Ephemeral session cache & SignalR backplane | **MVP** |
| **WebRTC SFU / Media Node** | Media gateway / SFU service | Provider/node topology `TBD` | **MVP** *(provider TBD)* |

---

## Communication Paths

| Source Node | Target Node | Protocol | Notes |
|---|---|---|---|
| **User Device / Browser** | **Edge Nginx / API** | `HTTPS` / `WSS` | Encrypted client-to-edge traffic |
| **User Device / Browser** | **WebRTC SFU Node** | `WebRTC` (`SRTP / DTLS`) | Low-latency peer/SFU media path |
| **Application Container** | **AI Container** | Internal `gRPC` or persistent `WSS` | Protocol choice `TBD` |
| **Application Container** | **SQL Server Node** | `SQL` protocol (TCP) | Durable data reads/writes |
| **Application Container** | **Redis Instance** | `Redis` protocol | Cache and SignalR backplane when scaled |

---

## Drawing Guidelines

| Aspect | Guideline |
|---|---|
| **Nesting** | Use UML deployment `«device»` / `«executionEnvironment»` boxes with nested `«artifact»` nodes (Angular build, API container, AI container) |
| **Trust Zones & Ports** | Trust zones and ports may be labeled where approved; keep unspecified cloud vendor/region details omitted |
| **Separation** | Visually separate the WebRTC media node from the backend/AI processing nodes |

---

## Academic Explanation

The deployment specification maps AiraMeet software artifacts onto runtime infrastructure and separates low-latency media transport from backend and AI workloads.
