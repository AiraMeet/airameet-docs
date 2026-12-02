# Meeting Settings API

Settings apply to one meeting and require a valid JWT plus active meeting Admin authorization for changes. Active participants may read settings (proposed policy). REST persists configuration; SignalR distributes setting/lock/recording state changes. WebRTC/media infrastructure must enforce media permissions; REST does not itself mute or record media. See [global API standards](../README.md), [roles](../auth/authorization.md), and [participant controls](meeting-participants.md).

## Endpoint summary

| Operation | Method | Endpoint | Permission | Success |
|---|---|---|---|---|
| Get settings | GET | `/api/meetings/{meetingId}/settings` | Active participant | 200 |
| Update settings | PATCH | `/api/meetings/{meetingId}/settings` | Admin | 200 |
| Lock meeting | POST | `/api/meetings/{meetingId}/lock` | Admin | 200 |
| Unlock meeting | POST | `/api/meetings/{meetingId}/unlock` | Admin | 200 |
| Start recording | POST | `/api/meetings/{meetingId}/recording/start` | Admin; consent/policy checks | 202 |
| Stop recording | POST | `/api/meetings/{meetingId}/recording/stop` | Admin | 200 |

All routes: bearer JWT; errors use the [shared error format](../README.md). Unknown meeting `404`, unauthenticated `401`, insufficient role `403`, invalid state `409`, validation `400`, rate limit `429`, unexpected failure `500`.

## Settings representation

Proposed fields (not all exist in the current schema):

```json
{
  "requireApproval": true,
  "allowScreenSharing": true,
  "allowParticipantRecording": false,
  "participantPermissions": {"canShareScreen": true, "canSendChat": true},
  "privacy": "Private",
  "access": {"joinCodeEnabled": true},
  "locked": false
}
```

`RequireApproval` is required by this task. Other properties and their storage/semantics require product agreement. Never treat client-supplied permission values as authority; effective capabilities are calculated server-side.

## Get settings — `GET /api/meetings/{meetingId}/settings`

Active participant request; no body. Example:

```http
GET /api/meetings/8b512c98-e734-4bc3-9562-e6e2213e2f10/settings
Authorization: Bearer <access-token>
```

`200` returns the settings object above. Validate membership and scope. `401`, `403`, `404`, `500` as described above.

## Update settings — `PATCH /api/meetings/{meetingId}/settings`

Admin only; partial update. Example body:

```json
{"requireApproval":true,"allowScreenSharing":false,"allowParticipantRecording":false}
```

`200` returns the complete updated settings and `updatedAtUtc`. Reject unknown properties, invalid types/enums, and policy combinations (`400`). A settings change applies to future operations and should emit `MeetingSettingsChanged` over SignalR. Existing active shares may need termination when sharing is disabled (proposed behavior).

## Lock and unlock — `POST .../lock` / `POST .../unlock`

Admin only, empty request. `200` example: `{"meetingId":"8b512c98-e734-4bc3-9562-e6e2213e2f10","locked":true}`. Lock blocks new join attempts, not current participants; unlock permits joining under `RequireApproval`. Repeated calls are idempotent. Closed meeting gives `409`. Emit `MeetingLocked` / `MeetingUnlocked` via SignalR. Whether Admin can lock before start is unspecified.

## Start recording — `POST /api/meetings/{meetingId}/recording/start`

Admin only; empty body. `202` example: `{"recordingId":"rec-123","status":"Starting","startedAtUtc":null}`. Require Active meeting, configured recording availability, and required consent from all affected participants before capture. Consent mechanism, storage, retention, jurisdictional policy, and recording format are unresolved; fail closed if consent/policy is unmet (`409 RECORDING_CONSENT_REQUIRED`). SignalR communicates request, status, and visible recording indicator. Recording must not be inferred to be enabled merely from this REST response.

## Stop recording — `POST /api/meetings/{meetingId}/recording/stop`

Admin only; optional `{ "recordingId":"rec-123" }` if multiple sessions are supported (assumption). `200`: `{"recordingId":"rec-123","status":"Stopped","stoppedAtUtc":"2026-11-17T16:30:00Z"}`. Stop idempotently; reject unknown recording `404`, wrong meeting `404`, or invalid state `409`. Notify participants over SignalR. Protect recording artifacts with meeting authorization and an explicit retention/deletion policy.

