# Meeting Management API

Routes use `/api/meetings` as established by the existing API contract. Every endpoint below requires `Authorization: Bearer <JWT>`. The backend derives the caller from the token and checks meeting membership/role server-side. Role definitions are in [Authorization & Roles](../auth/authorization.md); participant operations are in [Meeting Participants](meeting-participants.md).

## Endpoint summary

| Operation | Method | Endpoint | Required permission | Success |
|---|---|---|---|---|
| Create meeting | `POST` | `/api/meetings` | Any authenticated user; creator becomes Admin | `201 Created` |
| Cancel meeting | `POST` | `/api/meetings/{meetingId}/cancellation` | Meeting Admin | `200 OK` |
| End for everyone | `POST` | `/api/meetings/{meetingId}/end` | Meeting Admin | `200 OK` |
| Leave meeting | `POST` | `/api/meetings/{meetingId}/leave` | Active participant; Admin transfer rule applies | `204 No Content` |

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

- **POST** `/api/meetings/{meetingId}/cancellation`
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

## Lifecycle note

Existing schema defines Scheduled, Active, Completed, and Cancelled states, but does not spell out all allowed transitions or whether an Active meeting can be cancelled. The endpoint rules above make the assumption explicit: cancel before start; end an active meeting. Confirm with product before implementation.

