# Meeting Management API

Routes use `/api/meetings`. Every endpoint below requires `Authorization: Bearer <JWT>`. The backend derives the caller from the token and checks meeting membership/role server-side. Role definitions are in [Authorization & Roles](../auth/authorization.md); participant operations are in [Meeting Participants](meeting-participants.md).

## Endpoint summary

| Operation | Method | Endpoint | Required permission | Success |
|---|---|---|---|---|
| Create meeting | `POST` | `/api/meetings` | Any authenticated user; creator becomes Admin | `201 Created` |
| List meetings | `GET` | `/api/meetings` | Authenticated user; own memberships only | `200 OK` |
| Get details | `GET` | `/api/meetings/{meetingId}` | Active participant | `200 OK` |
| Update meeting | `PATCH` | `/api/meetings/{meetingId}` | Meeting Admin | `200 OK` |
| Cancel meeting | `DELETE` | `/api/meetings/{meetingId}` | Meeting Admin; Scheduled only | `204 No Content` |
| Start meeting | `POST` | `/api/meetings/{meetingId}/start` | Meeting Admin | `200 OK` |
| End for everyone | `POST` | `/api/meetings/{meetingId}/end` | Meeting Admin | `200 OK` |
| Leave meeting | `POST` | `/api/meetings/{meetingId}/leave` | Active participant; Admin transfer rule applies | `204 No Content` |

Cancellation uses the required `DELETE /{meetingId}` route.

## Create meeting

- **POST** `/api/meetings`
- **Permission:** Any authenticated user.
- **Request:**

```json
{
  "title": "AiraMeet Architecture Review",
  "description": "Weekly architectural alignment",
  "scheduledStartTime": "2026-11-25T10:00:00Z"
}
```

`title` is required and 1–200 characters (schema limit); `description` is optional; `scheduledStartTime` is optional RFC 3339 UTC timestamp. The field limits/format are proposed validation rules based on the schema.

- **Response — 201 Created:**

```json
{
  "id": "8b512c98-e734-4bc3-9562-e6e2213e2f10",
  "meetingCode": "air-482-kmv",
  "title": "AiraMeet Architecture Review",
  "description": "Weekly architectural alignment",
  "status": "Scheduled",
  "adminId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdAtUtc": "2026-11-17T15:30:00Z"
}
```

- **Rules:** Create the meeting and creator's active `Admin` participant relationship atomically. The caller becomes Admin automatically. `adminId` is a proposed response field; current API example uses `hostId`.
- **Errors:** 400 invalid/missing title or invalid timestamp; 401 unauthenticated; 409 if a generated meeting code collides after retry policy; 500 unexpected failure.

## Cancel meeting

- **DELETE** `/api/meetings/{meetingId}`
- **Permission:** Active Admin of this meeting only.
- **Request:** `{ "reason": "Rescheduled" }` (optional body; reason storage is an assumption).
- **Response — 200 OK:**

```json
{
  "id": "8b512c98-e734-4bc3-9562-e6e2213e2f10",
  "status": "Cancelled",
  "cancelledAtUtc": "2026-11-17T15:35:00Z"
}
```

- **Rules:** Cancellation is for a meeting that has not started (assumption). If already Active, use End Meeting; if already Cancelled/Completed, return conflict or make the operation idempotent consistently. Revoke participant access and close active sessions.
- **Errors:** 400 malformed body; 401 no valid JWT; 403 caller is not Admin; 404 meeting not found; 409 meeting is Active/Completed or transition is no longer valid; 500 unexpected failure.

## End meeting for everyone

- **POST** `/api/meetings/{meetingId}/end`
- **Permission:** Active Admin only.
- **Request:** `{ "reason": "Meeting complete" }` (optional; reason is an assumption).
- **Response — 200 OK:**

```json
{
  "id": "8b512c98-e734-4bc3-9562-e6e2213e2f10",
  "status": "Completed",
  "actualEndTimeUtc": "2026-11-17T16:30:00Z"
}
```

- **Rules:** Transition the meeting to Completed, set end time once, and disconnect all participants / deny further meeting joins. This is distinct from a participant voluntarily leaving. Repeated end requests may return the completed representation (idempotent assumption).
- **Errors:** 400 malformed body; 401 unauthenticated; 403 not Admin; 404 unknown meeting; 409 meeting already Cancelled or invalid lifecycle transition; 500 unexpected failure.

## Leave meeting

- **POST** `/api/meetings/{meetingId}/leave`
- **Permission:** Any active participant (Admin subject to the active-Admin continuity invariant).
- **Request:** No body required.
- **Response — 204 No Content.**
- **Rules:** Mark the caller's participant session as left (`LeftAtUtc`) and revoke that session's live access. A Member leaving does not change meeting status. An Admin must transfer Admin first; otherwise return `409 ADMIN_TRANSFER_REQUIRED`. If the meeting ends concurrently, treat already-ended membership as successfully left where possible.
- **Errors:** 401 unauthenticated; 403 caller is not an active participant; 404 meeting not found; 409 meeting closed or Admin transfer required; 500 unexpected failure.

## List meetings — `GET /api/meetings`

Authenticated user; returns only meetings where caller has participant relationship. Query: `page`, `pageSize`, optional `status`, `sort` allow-list. Example request: `GET /api/meetings?page=1&pageSize=20&status=Active`. `200`:

```json
{"items":[{"id":"8b512c98-e734-4bc3-9562-e6e2213e2f10","title":"Architecture Review","status":"Active","role":"Admin","scheduledStartTimeUtc":null}],"page":1,"pageSize":20,"totalItems":1,"totalPages":1}
```

Invalid filters/page return `400`; `401` unauthenticated; `500` failure. Total counts must be scoped to caller.

## Get meeting details — `GET /api/meetings/{meetingId}`

Active participant only. Example: `GET /api/meetings/8b512c98-e734-4bc3-9562-e6e2213e2f10` with bearer token. `200` returns ID, code if caller is permitted to see it, title, description, lifecycle state, schedule, caller role, and timestamps. No body. `401`, `403` or conceal as `404`, `404` unknown meeting, `500`. Do not allow guessed IDs to expose meeting data.

## Update meeting — `PATCH /api/meetings/{meetingId}`

Admin only. Request example `{ "title":"Updated review", "description":"Agenda revised", "scheduledStartTime":"2026-11-25T11:00:00Z" }`; only supplied mutable fields change. `200` returns updated meeting. Validate title 1–200 chars, description nullable, timestamp valid and lifecycle-compatible. Reject unknown fields `400`; `401`, `403`, `404`, `409` state conflict, `500`. Settings have their own endpoint; role/status cannot be changed through this patch.

## Start meeting — `POST /api/meetings/{meetingId}/start`

Admin only; empty body. `200`: `{ "id":"8b512c98-e734-4bc3-9562-e6e2213e2f10", "status":"Active", "actualStartTimeUtc":"2026-11-17T15:32:10Z" }`. Only Scheduled can start; set start timestamp once and publish `MeetingStarted` over SignalR. `401`, `403`, `404`, `409` invalid transition, `500`.

## Lifecycle states and transitions

Canonical API states requested here: `Scheduled`, `Active`, `Ended`, `Cancelled`. Allowed transitions: Scheduled→Active (start), Scheduled→Cancelled (cancel), Active→Ended (end); terminal states cannot transition. Ended meetings cannot restart; Cancelled meetings cannot be joined. Participant leaving does not change meeting state. Existing SQL schema instead defines `Completed` for successful termination. **Conflict requiring decision:** map API `Ended` to persisted `Completed` or revise schema vocabulary before implementation. Until resolved, the API presents `Ended` and the persistence mapping is explicitly undecided.

```mermaid
stateDiagram-v2
  [*] --> Scheduled
  Scheduled --> Active: Admin starts
  Scheduled --> Cancelled: Admin cancels
  Active --> Ended: Admin ends for everyone
  Ended --> [*]
  Cancelled --> [*]
```

## Lifecycle note

Cancellation applies before start; ending applies to an Active meeting. This distinction is part of the requested API contract.

