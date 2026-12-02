# Meeting API

Meeting resources use REST routes under `/api/meetings`, following the existing [API contract](../../api-documentation.md). Calls require a bearer JWT unless noted. The caller identity comes from the validated token; meeting permissions come from that user's meeting participant record.

## Documents

- [Meeting management](meeting-management.md): create, cancel, end, and leave a meeting.
- [Meeting participants](meeting-participants.md): remove participants, approve join requests, and transfer Admin.
- [Authorization model](../auth/authorization.md): meeting-scoped roles, policies, and the single-active-Admin invariant.

## Endpoint summary

| Operation | Method | Endpoint | Required permission | Success |
|---|---|---|---|---|
| Create meeting | `POST` | `/api/meetings` | Any authenticated user | `201 Created` |
| Cancel meeting | `POST` | `/api/meetings/{meetingId}/cancellation` | Meeting Admin | `200 OK` |
| End for everyone | `POST` | `/api/meetings/{meetingId}/end` | Meeting Admin | `200 OK` |
| Leave meeting | `POST` | `/api/meetings/{meetingId}/leave` | Active participant | `204 No Content` |
| Remove participant | `DELETE` | `/api/meetings/{meetingId}/participants/{userId}` | Meeting Admin | `204 No Content` |
| Approve join request | `POST` | `/api/meetings/{meetingId}/join-requests/{requestId}/approval` | Meeting Admin | `200 OK` |
| Transfer Admin | `POST` | `/api/meetings/{meetingId}/admin-transfer` | Current Meeting Admin | `200 OK` |

### Example: create a meeting

Request:

```http
POST /api/meetings
Authorization: Bearer <access-token>
Content-Type: application/json
```

```json
{
  "title": "AiraMeet Architecture Review",
  "description": "Weekly architectural alignment",
  "scheduledStartTime": "2026-11-25T10:00:00Z"
}
```

Response (`201 Created`):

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

## Shared resource conventions

Identifiers use the meeting UUID (`{meetingId}`). JSON is UTF-8. Successful state-changing operations return the updated resource or `204 No Content` as documented. Error responses use the proposed common shape `{"error":{"code":"...","message":"...","details":[]}}`; the existing API documentation does not define an error envelope.

The database schema has `Meeting.HostId`, `Meeting.Status`, and `MeetingParticipant` records. Its existing status values are Scheduled, Active, Completed, Cancelled; participant role values currently differ from the requested Admin/Member roles. See [authorization and roles](../auth/authorization.md) for this architecture mismatch.

