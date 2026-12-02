# Meeting Participant Management API

These operations manage meeting-specific participation. All routes require a valid bearer JWT, and authorization is based on the caller's active participant record for that meeting. See [Authorization & Roles](../auth/authorization.md) for shared enforcement and invariants and [Meeting Management](meeting-management.md) for lifecycle operations.

## Endpoint summary

| Operation | Method | Endpoint | Required permission | Success |
|---|---|---|---|---|
| List participants | `GET` | `/api/meetings/{meetingId}/participants` | Active participant | `200 OK` |
| Get participant | `GET` | `/api/meetings/{meetingId}/participants/{userId}` | Active participant | `200 OK` |
| Request to join | `POST` | `/api/meetings/{meetingId}/join-requests` | Authenticated user | `201 Created` |
| List join requests | `GET` | `/api/meetings/{meetingId}/join-requests` | Admin | `200 OK` |
| Approve request | `POST` | `/api/meetings/{meetingId}/join-requests/{requestId}/approve` | Admin | `200 OK` |
| Reject request | `POST` | `/api/meetings/{meetingId}/join-requests/{requestId}/reject` | Admin | `200 OK` |
| Remove participant | `DELETE` | `/api/meetings/{meetingId}/participants/{userId}` | Meeting Admin | `204 No Content` |
| Change role / transfer Admin | `PATCH` | `/api/meetings/{meetingId}/participants/{userId}/role` | Current Admin | `200 OK` |
| Invite participant | `POST` | `/api/meetings/{meetingId}/participants/invite` | Admin | `202 Accepted` |
| Mute participant | `POST` | `/api/meetings/{meetingId}/participants/{userId}/mute` | Admin; media authority | `202 Accepted` |
| Unmute participant | `POST` | `/api/meetings/{meetingId}/participants/{userId}/unmute` | Admin; media authority | `202 Accepted` |

Role promotion is handled by `PATCH .../{userId}/role`; approval/rejection use the explicit `/approve` and `/reject` routes.

## Remove participant

- **DELETE** `/api/meetings/{meetingId}/participants/{userId}`
- **Permission:** Active meeting Admin only.
- **Request:** No body required.
- **Response — 204 No Content.**
- **Rules:** Target must be another active participant. Mark the participation as removed/left and revoke its live connections and future access. Removing the Admin is prohibited; use Admin promotion to transfer authority. Whether a removed user may re-request access is a product policy assumption.
- **Errors:** 401 unauthenticated; 403 caller is not Admin; 404 meeting or target participant not found; 409 target is inactive, is the Admin, or meeting is closed; 500 unexpected failure.

## Change role / promote Member — `PATCH /api/meetings/{meetingId}/participants/{userId}/role`

Current active Admin only. Example request body: `{ "role":"Admin" }`. `userId` identifies the target; target must be a different active Member. `200` response:

```json
{"meetingId":"8b512c98-e734-4bc3-9562-e6e2213e2f10","admin":{"userId":"a23d...","role":"Admin"},"previousAdmin":{"userId":"3fa85f64-5717-4562-b3fc-2c963f66afa6","role":"Member"}}
```

In one atomic role transfer, the target becomes Admin and the caller becomes Member. The former Admin retains ordinary participation. Exactly one active Admin must remain before and after. Reject self-promotion, invalid role, nonmember/inactive target, closed meeting, stale caller role, and concurrent transition conflict. Errors: `400`, `401`, `403`, `404`, `409`, `500`. The earlier `POST /admin-transfer` route is superseded; do not implement both.

## Participant reads

`GET /api/meetings/{meetingId}/participants` lists active participants for any active participant. Query supports shared `page`, `pageSize`, and optional `state` filter; `200` returns `{ "items":[{"userId":"...","displayName":"John Doe","role":"Member","state":"Active","joinedAtUtc":"2026-11-17T15:32:10Z"}],"page":1,"pageSize":20,"totalItems":1,"totalPages":1 }`. `GET /participants/{userId}` returns one participant representation. Validate meeting membership; `401`, `403` (or concealed `404`), `404`, `400` invalid pagination, `500`. Avoid exposing email/private profile fields without a separate policy.

## Join request creation and review

### Request to join — `POST /api/meetings/{meetingId}/join-requests`

Any authenticated user. Request `{ "message":"Please admit me" }` (optional message assumption). `201`: `{ "requestId":"jr-123","meetingId":"...","status":"Pending","createdAtUtc":"2026-11-17T15:30:00Z" }`. If `RequireApproval=true`, create Pending request; if false, directly create Active Member and respond `201` with an active participant result. Existing membership/another pending request must not create a duplicate (`409` or return existing request idempotently; proposed `409 DUPLICATE_JOIN_REQUEST`). Locked/Cancelled/Ended meeting cannot be joined (`409`). Validate message length and meeting access (`400`, `401`, `404`, `409`, `429`, `500`).

### List join requests — `GET /api/meetings/{meetingId}/join-requests`

Admin only. Query `status=Pending&page=1&pageSize=20`; `200` paginated request objects with requester ID/display name, state, createdAt. Only requests for this meeting; filters allow-listed. `401`, `403`, `404`, `400`, `500`.

### Approve — `POST /api/meetings/{meetingId}/join-requests/{requestId}/approve`; reject — `POST .../{requestId}/reject`

Admin only. Approve body `{}`; reject body `{ "reason":"Meeting is full" }` (reason optional). `200` returns request state and, for approval, participant with role Member and state Active. Only Pending can transition; approval atomically creates one active membership. Reject produces Rejected without active membership. Repeated decisions `409`; wrong meeting/request `404`; invalid body `400`; no admin permission `403`; closed meeting `409`; `500`. SignalR may notify requester of decision; do not treat SignalR delivery as the persisted decision.

## Invitation — `POST /api/meetings/{meetingId}/participants/invite`

Admin only. Request `{ "email":"person@example.com","expiresInMinutes":60 }`; bounded expiration is proposed (default 60 minutes, maximum 7 days requires team confirmation). `202`: `{ "invitationId":"inv-123","status":"Pending","expiresAtUtc":"2026-11-17T16:30:00Z" }`. Invitees must authenticate and accept through a future join flow; no acceptance endpoint is specified in this task. Repeated unexpired invite to same email/meeting should return existing invite or `409 DUPLICATE_INVITATION`; choose consistent behavior. Never make a participant active merely by sending invite. Validate email/expiry; statuses `400`, `401`, `403`, `404`, `409`, `429`, `500`. Invitation storage, delivery, and acceptance route remain open.

## Mute and unmute

`POST /api/meetings/{meetingId}/participants/{userId}/mute` and `/unmute` are Admin-issued moderation commands, with empty JSON body and `202 Accepted` response `{ "commandId":"cmd-123","status":"Pending" }`. The backend authorizes caller and target, then sends a SignalR moderation event to the target and publishes an acknowledged command to the WebRTC/SFU media control plane. REST alone cannot guarantee microphone hardware state: mute must be enforced server-side at media relay where available; unmute may require the user to explicitly re-enable their local microphone and consent. SignalR emits `ParticipantMuteChanged` with requested/effective state. Timeout/failure is reported asynchronously; `404` target not active, `409` meeting/media unavailable, `403`, `401`, `429`, `500`. Transport command/ack details are deployment-specific and not defined in current architecture.

## Participant lifecycle

States: Pending (approval/request awaiting decision), Active (currently admitted), Rejected (request denied), Removed (Admin removed access), Left (participant voluntarily departed). Transitions:

```mermaid
stateDiagram-v2
  [*] --> Pending
  Pending --> Active: approve or direct join when approval off
  Pending --> Rejected: Admin rejects
  Active --> Removed: Admin removes
  Active --> Left: participant leaves
  Rejected --> Pending: new request, if policy allows
  Removed --> Pending: new request, if policy allows
  Left --> Pending: rejoin request, if meeting permits
```

Invalid transitions include Removed/Left/Rejected directly to Active without a new authorized admission; terminal meeting states prohibit new Active participation. One active membership per `(meeting,user)` is allowed: reconnect resumes the existing Active participant/session rather than adding a duplicate. Whether Removed users may request again and whether rejected/left users may re-request are policy decisions; the diagram labels re-request as conditional. A removed user must immediately lose REST, SignalR, and media access; disconnect/revoke active connection credentials.

## Join-request contract gap

The current data architecture describes meeting participant attendance but no join-request/invitation entities or flow. Routes above follow the task, but persistence model, invite acceptance, expiry, duplicate behavior, and notification behavior require product/backend agreement.

