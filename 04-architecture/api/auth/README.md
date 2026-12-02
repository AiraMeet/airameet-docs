# Authentication & Authorization API

This section defines identity verification and meeting-scoped access control. Authentication answers **who is calling**; authorization answers **what that caller may do in a specific meeting**. REST payloads use UTF-8 JSON and protected routes require `Authorization: Bearer <JWT>`. Shared conventions are in the [API standards](../README.md).

## Documents

- [Authentication endpoints](authentication.md): registration, login, logout, token refresh, password recovery, and code verification.
- [Authorization and roles](authorization.md): meeting-level Admin and Member permissions and enforcement rules.

## Endpoint summary

| Operation | Method | Endpoint | Authentication | Success |
|---|---|---|---|---|
| Register | `POST` | `/api/auth/register` | None | `201 Created` |
| Login | `POST` | `/api/auth/login` | None | `200 OK` |
| Logout | `POST` | `/api/auth/logout` | Bearer JWT + refresh token | `204 No Content` |
| Refresh token | `POST` | `/api/auth/refresh-token` | Refresh token | `200 OK` |
| Forgot password | `POST` | `/api/auth/forgot-password` | None | `202 Accepted` |
| Reset password | `POST` | `/api/auth/reset-password` | Reset token | `204 No Content` |
| Verify code | `POST` | `/api/auth/verify-code` | Verification code | `200 OK` |
| Resend verification code | `POST` | `/api/auth/resend-verification-code` | None | `202 Accepted` |
| Verify email | `POST` | `/api/auth/verify-email` | Verification proof | `200 OK` |
| Current user | `GET` | `/api/auth/me` | Bearer JWT | `200 OK` |
| Change password | `PUT` | `/api/auth/change-password` | Bearer JWT | `204 No Content` |
| Revoke all sessions | `POST` | `/api/auth/revoke-all-sessions` | Bearer JWT | `204 No Content` |
| List sessions | `GET` | `/api/auth/sessions` | Bearer JWT | `200 OK` |
| Revoke session | `DELETE` | `/api/auth/sessions/{sessionId}` | Bearer JWT | `204 No Content` |

Detailed endpoint requests, responses, validation, statuses, and security requirements are in [authentication.md](authentication.md). Meeting-level access rules are in [authorization.md](authorization.md).

### Example: login

Request:

```http
POST /api/auth/login
Content-Type: application/json
```

```json
{
  "email": "john.doe@example.com",
  "password": "Password123!"
}
```

Response (`200 OK`):

```json
{
  "user": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "email": "john.doe@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "profilePictureUrl": null
  },
  "tokens": {
    "accessToken": "<jwt>",
    "refreshToken": "<opaque-token>",
    "expiresIn": 900
  }
}
```

## Shared contract

- API base prefix: `/api`; authentication routes use `/api/auth`.
- Errors use the common envelope defined in the [API standards](../README.md).
- Access tokens are JWTs. Refresh tokens are opaque, rotated, and persisted/revoked as described by the existing schema.
- Passwords, tokens, verification codes, and reset secrets must never be logged. Apply TLS, rate limiting, generic account recovery responses, and secure password hashing.

