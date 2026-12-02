# Meeting Participant Management API

These operations manage meeting-specific participation. All routes require a valid bearer JWT, and authorization is based on the caller's active participant record for that meeting. See [Authorization & Roles](../auth/authorization.md) for shared enforcement and invariants and [Meeting Management](meeting-management.md) for lifecycle operations.

## Endpoint summary

| Operation | Method | Endpoint | Required permission | Success |
|---|---|---|---|---|
| Remove participant | `DELETE` | `/api/meetings/{meetingId}/participants/{userId}` | Meeting Admin | `204 No Content` |
| Approve join request | `POST` | `/api/meetings/{meetingId}/join-requests/{requestId}/approval` | Meeting Admin | `200 OK` |
| Transfer Admin | `POST` | `/api/meetings/{meetingId}/admin-transfer` | Current meeting Admin | `200 OK` |

## Remove participant

- **DELETE** `/api/meetings/{meetingId}/participants/{userId}`
- **Permission:** Active meeting Admin only.
- **Request:** No body required.
- **Response — 204 No Content.**
- **Rules:** Target must be another active participant. Mark the participation as removed/left and revoke its live connections and future access. Removing the Admin is prohibited; use Admin promotion to transfer authority. Whether a removed user may re-request access is a product policy assumption.
- **Errors:** 401 unauthenticated; 403 caller is not Admin; 404 meeting or target participant not found; 409 target is inactive, is the Admin, or meeting is closed; 500 unexpected failure.

## Approve join request

- **POST** `/api/meetings/{meetingId}/join-requests/{requestId}/approval`
- **Permission:** Active meeting Admin only.
- **Request:**

```json
{"decision":"approve"}
```

- **Response — 200 OK:**

```json
{
  "requestId": "f45b...",
  "status": "Approved",
  "participant": {
    "userId": "a23d...",
    "role": "Member",
    "joinedAtUtc": "2026-11-17T15:32:10Z"
  }
}
```

- **Rules:** The route and request-resource model are assumptions; existing docs do not define join requests. Only a pending request belonging to this meeting can be approved. Approval creates/activates a participant as `Member`; it cannot grant Admin. Process approval and membership creation atomically. If AiraMeet uses direct invite/join without requests, this endpoint contract needs replacement.
- **Validation:** `{requestId}` must identify a request for `{meetingId}`; decision must be `approve`; reject missing, already-decided, expired, or cross-meeting requests.
- **Errors:** 400 invalid decision/body; 401 unauthenticated; 403 caller is not Admin; 404 meeting/request not found; 409 request is no longer pending or meeting is closed; 500 unexpected failure.

## Promote Member to Admin

- **POST** `/api/meetings/{meetingId}/admin-transfer`
- **Permission:** Current active Admin only.
- **Request:**

```json
{"newAdminUserId":"a23d..."}
```

- **Response — 200 OK:**

```json
{
  "meetingId": "8b512c98-e734-4bc3-9562-e6e2213e2f10",
  "admin": {"userId":"a23d...","role":"Admin"},
  "previousAdmin": {"userId":"3fa85f64-5717-4562-b3fc-2c963f66afa6","role":"Member"}
}
```

- **Rules:** Target must be a different, active Member of this meeting. In one transaction, promote the target to Admin and demote the caller to Member. The previous Admin retains ordinary participant access; they immediately lose administrative authority. Exactly one Admin must exist before and after the transaction. The endpoint is a role transfer, not a grant of a second Admin role.
- **Validation:** `newAdminUserId` is required and a valid user identifier; reject self-promotion, nonparticipant/inactive target, closed meeting, and stale caller role. Concurrent transfers must serialize or use concurrency control so the invariant cannot be violated.
- **Errors:** 400 malformed identifier/body; 401 unauthenticated; 403 caller is not the current Admin; 404 meeting or target not found; 409 target is not an active Member, meeting is closed, or concurrent role change invalidated the request; 500 unexpected failure.

## Join-request contract gap

The current data architecture describes meeting participant attendance but no join-request entity or direct join/approval flow. The approval route above is therefore a proposed interface, not an established system decision. Define request creation, expiry, duplicate requests, and notification behavior before implementation.

