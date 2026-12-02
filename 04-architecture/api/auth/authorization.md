# Authorization & Meeting Roles

Authentication establishes the caller's user identity from a validated JWT. Authorization checks that identity against the requested meeting's participant relationship and role. A role is never a global account role.

## Relationship model

- `ApplicationUser` represents a global account.
- `Meeting` is created by an authenticated user and has one active Admin.
- `MeetingParticipant` links a user to a meeting and carries that meeting-specific role and attendance state.
- A creator is inserted as an active participant with role `Admin` atomically with meeting creation. Other users who join start as `Member`.
- A user may be Admin in one meeting and Member or absent in another. Membership in one meeting grants no access to another.
- Existing schema records `Meeting.HostId` and `MeetingParticipant.Role`, but its role enum is `Participant/CoHost/Host`; it does not match the requested `Admin/Member` model. Align the schema/enum and define how `HostId` relates to the active Admin before backend implementation. This document does not prescribe a migration.

## Access policy

Every protected request must validate the JWT signature, issuer/audience as configured, and expiration, then derive `UserId` from the verified subject claim. Never trust a user ID or role supplied in request JSON, query parameters, or client state.

| Action | Required permission |
|---|---|
| Create meeting | Authenticated user; the caller becomes Admin |
| Join meeting / request access | Authenticated user; membership policy is meeting-specific |
| Cancel meeting | Active Admin of that meeting |
| End meeting for everyone | Active Admin of that meeting |
| Leave meeting | Active participant (Admin departure requires the Admin continuity rule below) |
| Remove participant | Active Admin; target must be another active participant |
| Approve join request | Active Admin; request must be pending |
| Promote Member to Admin | Current active Admin; target must be another active Member |
| Read meeting/participant resources | Authenticated active participant unless an endpoint explicitly documents another visibility policy |

The final row's visibility and the join/request flow are not defined by the existing API contract; treat them as explicit policy assumptions pending product confirmation.

## Protected endpoint access matrix

| Operation | Method and endpoint | Required access |
|---|---|---|
| Create meeting | `POST /api/meetings` | Authenticated user |
| List meetings | `GET /api/meetings` | Authenticated; only caller's meeting memberships |
| Read meeting/settings/participants | Meeting resource `GET` routes | Active participant of that meeting |
| Update meeting/settings, lock/unlock | `PATCH` or settings action routes | Admin of `{meetingId}` |
| Cancel meeting | `DELETE /api/meetings/{meetingId}` | Admin; Scheduled state |
| Start meeting | `POST /api/meetings/{meetingId}/start` | Admin; Scheduled state |
| End meeting | `POST /api/meetings/{meetingId}/end` | Admin of `{meetingId}` |
| Leave meeting | `POST /api/meetings/{meetingId}/leave` | Active participant; Admin must first transfer role |
| Request to join | `POST /api/meetings/{meetingId}/join-requests` | Authenticated user |
| List/approve/reject join requests | Join-request routes | Admin of `{meetingId}` |
| Remove participant | `DELETE /api/meetings/{meetingId}/participants/{userId}` | Admin of `{meetingId}` |
| Change role | `PATCH /api/meetings/{meetingId}/participants/{userId}/role` | Current Admin of `{meetingId}` |
| Invite participant | `POST /api/meetings/{meetingId}/participants/invite` | Admin of `{meetingId}` |
| Mute/unmute participant | Participant moderation routes | Admin; media control must enforce command |
| Send/read chat | Message routes | Active participant |
| Delete chat message | `DELETE` message route | Author or Admin moderation policy |
| Read transcript/insights/knowledge | Module `GET` routes | Authorized meeting participant |

### Authorization example

For `POST /api/meetings/{meetingId}/end`, both callers present valid JWTs. The server looks up the caller's active role for that meeting:

```http
POST /api/meetings/8b512c98-e734-4bc3-9562-e6e2213e2f10/end
Authorization: Bearer <access-token>
Content-Type: application/json
```

- If the token subject is the active Admin, the operation is allowed and the meeting ends (`200 OK`).
- If the token subject is an active Member, the identity is valid but permission is insufficient (`403 Forbidden`).
- A role value included in a client request cannot override the server-side participant record.

## Administrative invariants

- A meeting has exactly one clearly identified active Admin at a time.
- Promotion is an atomic role transfer: the selected active Member becomes Admin and the former Admin becomes Member. Until the transaction commits, the old Admin remains authoritative; after commit, only the new Admin may perform administrative actions.
- Reject promotion of oneself, an inactive/non-member user, or promotion when the caller is not the current Admin. Concurrent role changes must not leave zero or multiple active Admins.
- An Admin cannot leave voluntarily while leaving the meeting without an active Admin. Require promotion/transfer first, or reject with `409 ADMIN_TRANSFER_REQUIRED` (assumption chosen to preserve the invariant). Cancellation/end may close the meeting instead.
- Removing a participant or ending/cancelling the meeting must update participant access so removed/closed participants cannot reconnect to protected meeting resources.

## Enforcement and failure responses

- Missing/invalid/expired bearer credential: `401 Unauthorized`.
- Valid identity without meeting membership or required role: `403 Forbidden` (use `404` instead for inaccessible meeting resources only if the API adopts a consistent non-disclosure policy).
- Unknown meeting or participant: `404 Not Found`.
- Stale lifecycle state, pending request mismatch, or last-Admin invariant violation: `409 Conflict`.
- Validate authorization server-side for every operation and relevant WebSocket/hub join; do not rely on frontend route guards.
- See [Meeting Management](../meeting/meeting-management.md) and [Participant Management](../meeting/meeting-participants.md) for endpoint-specific requirements.

