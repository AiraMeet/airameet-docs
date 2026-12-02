# Transcription API

REST provides persisted transcript retrieval/export. Live interim/final segments are broadcast over SignalR. Audio capture is delivered through the existing secure WSS audio ingestion path; WebRTC remains the human media track. The private FastAPI AI Engine communicates with ASP.NET Core over internal gRPC or persistent WebSocket as described in [Audio Streaming](../../audio-streaming.md); exact transport selection is unresolved. See [global API standards](../README.md).

## Endpoint summary

| Method | Endpoint | Permission | Success |
|---|---|---|---|
| GET | `/api/meetings/{meetingId}/transcript` | Active participant | 200 |
| GET | `/api/meetings/{meetingId}/transcript/segments` | Active participant | 200 |
| GET | `/api/meetings/{meetingId}/transcript/export` | Active participant | 200 (file) |

All require bearer JWT and meeting membership. Apply transcript-specific visibility/retention policy; role alone does not bypass membership. Errors: 400 invalid filters, 401, 403/404 concealed resource, 404 meeting, 406 unsupported export format, 429, 500.

## Complete transcript — GET `/transcript`

No body; query `language` optional. `200`:

```json
{"meetingId":"meet-123","status":"Completed","language":"ar-EG","segments":[{"id":"seg-1","speaker":{"userId":"user-1","displayName":"Mona"},"startOffsetMs":1200,"endOffsetMs":3900,"text":"صباح الخير, let's begin.","isFinal":true,"confidence":0.94}]}
```

The complete endpoint is intended for bounded transcripts. For large transcripts use paginated segments. `language` values should support Arabic (`ar`), Egyptian Arabic (`ar-EG`), English (`en`), and mixed/code-switched content; model language detection/label granularity requires validation against supported model behavior.

## Segments — GET `/transcript/segments`

Query: `page`, `pageSize`, `speakerUserId`, `fromOffsetMs`, `toOffsetMs`, `isFinal`, `q` (text search, optional proposed). Validate nonnegative offsets and `from < to`; `pageSize` capped per global rules. `200` uses shared pagination envelope; each segment carries speaker identity, start/end offsets, text, finality, and confidence. Stable sort by `sequenceNumber` ascending; filtering permitted only for authorized meeting participants. Include interim segments only when explicitly `isFinal=false`; persisted history normally contains finalized content.

## Export — GET `/transcript/export`

Query `format=json|txt|vtt` (proposed supported set), optional language/speaker filters. `200` returns file with safe `Content-Disposition`; `406` unknown format, `413` export limit exceeded, `401`, `404`, `429`, `500`. Prevent spreadsheet formula injection in text exports and avoid public/shared URLs without expiry/access checks.

## Live updates and AI Engine contract

SignalR event `ReceiveTranscriptSegment` carries `segmentId`, `meetingId`, verified speaker user ID/name, monotonic sequence number, `startOffsetMs`, `endOffsetMs`, text, `isFinal`, confidence, and optional language. Interim events may be revised; finalized segments are durable and ordered. Client treats final segment ID/sequence as authoritative and deduplicates repeats.

```mermaid
sequenceDiagram
  participant Client
  participant API as ASP.NET Core
  participant AI as Private FastAPI AI Engine
  participant DB as SQL Server
  Client->>API: WSS PCM frames (JWT-bound participant)
  API->>AI: Internal stream with verified meeting/user/session IDs
  AI-->>API: Partial/final text, offsets, confidence, sequence
  API->>DB: Persist final transcript segment
  API-->>Client: SignalR ReceiveTranscriptSegment
```

Backend validates AI payload meeting/session/user binding against the authenticated stream, bounds text and offsets, rejects out-of-order/duplicate final IDs, persists final results, then broadcasts. AI service is private; credentials/service identity and message schema versioning need a deployment contract. Existing docs describe gRPC or persistent WSS, and both JSON/protobuf-like examples; settle the wire format before implementation. Failures are retried internally with bounded backoff and idempotency by segment/session sequence; do not re-broadcast unpersisted final content as durable. Retry policy/dead-letter behavior remains unspecified.

Language support requirements include Modern Standard Arabic, Egyptian colloquial Arabic, English, and Arabic-English code switching. Speaker attribution binds output to verified participant stream; diarization must not override authenticated speaker identity without an explicit model contract. Confidence is in [0,1]. Timestamps are offsets from meeting start in milliseconds, with `startOffsetMs <= endOffsetMs`.

