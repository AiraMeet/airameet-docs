# AI Processing Pipeline Diagram

## Diagram Overview

| Property | Specification |
|---|---|
| **Purpose / Need** | Explain transformations from microphone audio to live/persisted transcript and planned derived knowledge |
| **Privacy Policy** | Raw audio is processed in transient memory buffers by default; recording occurs only with explicit participant consent |
| **Failure Isolation** | AI service outage degrades transcription only and **never** interrupts WebRTC conferencing |

---

## MVP Pipeline Stages (In Order)

| Stage | Component | Processing Step | Input | Output |
|---|---|---|---|---|
| **1** | Angular `AudioWorklet` | Capture individual participant microphone stream | Browser `MediaStream` | Raw audio frames |
| **2** | Angular Client | Encode and resample audio | Audio frames | `16 kHz` mono PCM chunks *(per architecture)* |
| **3** | ASP.NET Core Audio Gateway | Authenticated WSS ingress; validate JWT & meeting membership; bind stream | PCM chunks + JWT | Authenticated, user/participant-bound audio stream |
| **4** | Python FastAPI Service | Transient buffering and audio normalization | Bound audio stream | Normalized transient audio buffer |
| **5** | Python VAD | Voice Activity Detection; discard non-speech frames | Normalized audio buffer | Speech-only chunks |
| **6** | Python STT Engine | Streaming windowed speech inference *(model candidate/version TBD)* | Speech chunks | Partial hypotheses & final segments |
| **7** | Python Text Normalizer | Text normalization, deduplication, punctuation, and timestamping | Raw hypotheses | Normalized `partial`/`final` text + timing + confidence |
| **8** | ASP.NET Core Backend | Receive transcript payload with correlation ID; add trusted speaker attribution | Transcript payload + correlation ID | Speaker-attributed transcript event |
| **9** | SignalR & SQL Server | Broadcast live transcript via SignalR; persist finalized segments in SQL Server | Attributed transcript event | Live UI captions & durable `TranscriptSegment` rows |

---

## Planned Post-MVP Branch

| Stage | Processing Step | Description | Status |
|---|---|---|---|
| **P1** | NLP Candidate Detection | Analyze finalized transcript for decisions, actions, responsibility, deadlines, and open issues | **Planned post-MVP** |
| **P2** | Provenance & Review | Attach confidence scores and evidence segment references; expose reviewable records | **Planned post-MVP** |
| **P3** | Knowledge & Vector Indexing | Populate knowledge graph and semantic search index | **Planned post-MVP** |
| **P4** | Semantic Retrieval & LLM Copilot | Retrieve authorized evidence and generate answers with cited sources | **Planned post-MVP** |

---

## Drawing Guidelines

| Aspect | Guideline |
|---|---|
| **Arrow Styles** | Draw the main MVP pipeline (Stages 1–9) with **solid arrows**; draw the planned branch (P1–P4) with **dashed arrows** and a `"Planned post-MVP"` label |
| **Data Annotations** | Label inputs/outputs (`16 kHz PCM`, `correlation ID`, `partial/final transcript`, `cited evidence`) along stage transitions |

---

## Academic Explanation

The pipeline separates audio transport, deterministic identity association, speech inference, transcript delivery/storage, and planned downstream analysis.
