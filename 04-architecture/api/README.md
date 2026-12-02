# AiraMeet API Architecture

This folder is the API contract index for AiraMeet. The application core is ASP.NET Core, REST uses JSON over HTTPS, authenticated calls use bearer JWTs, SQL Server stores durable domain records, Redis supports ephemeral state/pub-sub, SignalR delivers application events, WebRTC carries interactive audio/video, and the private FastAPI tier performs speech/AI processing. See [System Architecture](../../01-project-overview/system-architecture.md), [Database Schema](../database-schema.md), and [Audio Streaming](../audio-streaming.md). The earlier standalone API contract document is absent in this checkout; existing REST examples are present in architecture docs and were used as references.

## Modules

- [Authentication and authorization](auth/README.md)
- [Meetings](meeting/README.md)
- [Chat](chat/chat-api.md)
- [Transcription](transcription/transcription-api.md)
- [AI insights](ai-insights/ai-insights-api.md)
- [Knowledge](knowledge/knowledge-api.md)

## Global HTTP contract

### URL and versioning

Routes use lowercase plural resource nouns, stable resource IDs, and nested paths where a child belongs to a meeting: `/api/meetings/{meetingId}/participants`. Actions that trigger a domain transition use a named subresource/action where an HTTP method alone would be ambiguous (for example `/start`, `/end`, `/lock`). JSON uses `application/json; charset=utf-8`; timestamps are UTC RFC 3339 strings. This API has no version prefix today. **Proposed versioning policy:** keep `/api` unversioned while backward compatible; introduce `/api/v1` only when a breaking contract requires parallel support. Confirm before adopting.

### Status codes

Use `200` for successful reads/updates with a representation, `201` for created resources (with `Location` when applicable), `202` for accepted asynchronous work, and `204` for successful operations with no body. Errors use `400` invalid input, `401` missing/invalid authentication, `403` authenticated but unauthorized, `404` unavailable resource, `409` state/concurrency conflict, `413` payload too large, `415` unsupported content type, `422` semantically invalid input where distinguished from 400, `429` rate limited, and `5xx` server failure. Resource concealment may consistently return 404 instead of 403; each module must state its choice.

### Error representation

All new contracts use this proposed common envelope (the former API contract does not establish a shared envelope):

```json
{
  "success": false,
  "message": "You do not have permission to perform this action.",
  "errorCode": "FORBIDDEN",
  "details": null
}
```

Validation `details` may contain field names and safe messages, never secrets. Do not expose stack traces, SQL details, internal AI prompts, or whether an account exists in recovery flows.

### Pagination, filtering, and sorting

Collection endpoints use `page` (1-based, default 1) and `pageSize` (default 20, proposed maximum 100). Responses use `{ "items": [], "page": 1, "pageSize": 20, "totalItems": 0, "totalPages": 0 }`. Invalid values return 400. Use documented allow-listed filters and sort keys only; default stable ordering is newest-first for messages/meetings and chronological for transcript segments. Cursor pagination may be adopted for high-volume transcript/message feeds but is not an existing system decision.

### Security baseline

- Validate JWT signature, issuer, audience, expiry, and subject on protected routes; derive identity only from claims.
- Hash passwords with the configured ASP.NET Core Identity password hasher; never store/log plaintext credentials.
- Access-token lifetime is 900 seconds in the existing auth example. Refresh-token lifetime is typically seven days in the schema; both remain server policy. Rotate refresh tokens on use, persist revocation, and reject reuse.
- Enforce authorization and resource ownership on every request, including SignalR hub join/invocation and WebSocket handshake. Client-side checks are not authorization.
- Rate-limit login, account recovery, code verification, invitations, search, and expensive AI requests. Validate size, type, length, and allowed fields; parameterize storage/search operations.
- Protect sensitive meeting content with TLS in transit and access checks at rest. Do not expose internal AI service endpoints publicly.

### Transport boundaries

| Transport | Responsibility | Examples |
|---|---|---|
| REST/HTTPS | Persistent resource operations, queries, lifecycle commands | Meetings, settings, messages, transcript retrieval |
| SignalR/WSS | Low-latency application events and live updates | Transcript segments, chat delivery, participant state, moderation events |
| WebRTC/SRTP | Interactive audio/video media | Participant media tracks; not ordinary REST payloads |
| Private backend-to-AI stream | Audio and inference contract | Existing architecture specifies internal gRPC or persistent WSS; exact deployment choice remains open |

## Cross-module decisions and conflicts

- Roles are meeting-scoped `Admin` and `Member`; one active Admin exists, and promotion transfers the role while demoting the former Admin.
- Requested meeting lifecycle is `Scheduled`, `Active`, `Ended`, `Cancelled`; existing SQL schema calls the terminal success state `Completed`. Preserve existing schema terminology until the team decides whether the API should map `Completed` to `Ended` or revise the domain contract.
- Meeting creation atomically makes creator an active Admin. Join approval behavior depends on meeting `RequireApproval`.
- Existing `MeetingParticipant.Role` values are `Participant/CoHost/Host`, conflicting with the required `Member/Admin`; schema and API need a coordinated mapping/decision.
- New endpoint contracts and data concepts not found in existing architecture are marked **Assumption / proposed contract** in their module files.

