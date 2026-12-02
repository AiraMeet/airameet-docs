# Meeting Chat API

Chat is a persistent meeting resource over REST; SignalR delivers new/deleted message events. WebRTC carries only audio/video. The current schema does not define chat messages or retention; persistence details are assumptions. See [global API standards](../README.md) and [meeting authorization](../auth/authorization.md).

## Endpoint summary

| Method | Endpoint | Permission | Success |
|---|---|---|---|
| GET | `/api/meetings/{meetingId}/messages` | Active participant | 200 |
| POST | `/api/meetings/{meetingId}/messages` | Active participant | 201 |
| GET | `/api/meetings/{meetingId}/messages/{messageId}` | Active participant | 200 |
| DELETE | `/api/meetings/{meetingId}/messages/{messageId}` | Author; Admin moderation policy | 204 |

All require bearer JWT. All endpoints validate active meeting membership; nonmember resources return `404` (proposed concealment policy). Common errors: 400, 401, 403, 404, 409, 413, 429, 500.

## List messages — GET

Query `page`, `pageSize`, optional `before`/`after` RFC3339 timestamps and `sort=createdAtUtc`; default chronological ascending for chat history. Example `GET /api/meetings/{meetingId}/messages?page=1&pageSize=50`. `200`:

```json
{"items":[{"id":"msg-123","meetingId":"meet-123","sender":{"userId":"user-123","displayName":"John Doe"},"text":"Hello everyone","createdAtUtc":"2026-11-17T15:32:10Z","updatedAtUtc":null,"deletedAtUtc":null}],"page":1,"pageSize":50,"totalItems":1,"totalPages":1}
```

Validate bounds and date ordering (`400`). Message visibility is limited to meeting participants; whether history remains readable after leaving is unresolved, proposed no access after inactive status.

## Send message — POST

Active participant. Request:

```json
{"text":"Hello everyone","clientMessageId":"01J..."}
```

`text` required, trimmed, nonempty, proposed maximum 5,000 Unicode characters; reject markup/control payload abuse. Optional idempotency key `clientMessageId` avoids duplicates on retries. `201` returns persisted message representation. Sender identity comes from JWT, never body. Persist before broadcasting SignalR `MessageCreated` to the meeting group; delivery is at-least-once from client perspective, dedupe by message ID. `400`, `401`, `403`, `404`, `413`, `429`, `500`.

## Get message — GET

Active participant request `GET /api/meetings/{meetingId}/messages/{messageId}`; no body; `200` returns same representation. Ensure message belongs to path meeting. `401`, `404` unknown/cross-meeting/nonvisible, `500`.

## Delete message — DELETE

Author may delete own message; Admin may moderate any message (proposed policy). No body; `204`. Proposed soft delete preserves audit and replaces text with null/redacted marker in future reads; retention/legal erasure policy unresolved. Author/admin check server-side. Emit SignalR `MessageDeleted` after persistence, containing message ID and deletion time, not original text. `401`, `403`, `404`, `409` already deleted if not idempotent (prefer 204 repeated), `500`.

## SignalR delivery

Authenticated active participants join a meeting-scoped SignalR group only after server-side membership validation. Events: `MessageCreated` and `MessageDeleted`; clients use REST pagination as source of truth and recover missed events on reconnect. Hub transport is WSS; do not accept a client-supplied sender ID or permit arbitrary group names.

