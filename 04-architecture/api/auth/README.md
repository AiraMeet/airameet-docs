# Authentication & Authorization API

This section defines identity verification and meeting-scoped access control. Authentication answers **who is calling**; authorization answers **what that caller may do in a specific meeting**. REST payloads use UTF-8 JSON and protected routes require `Authorization: Bearer <JWT>`, consistent with the [API contract](../../api-documentation.md).

## Documents

- [Authentication endpoints](authentication.md): registration, login, logout, token refresh, password recovery, and code verification.
- [Authorization and roles](authorization.md): meeting-level Admin and Member permissions and enforcement rules.

## Endpoint summary

| Operation | Method | Endpoint | Authentication | Success |
|---|---|---|---|---|
| Register | `POST` | `/api/auth/register` | None | `201 Created` |
| Login | `POST` | `/api/auth/login` | None | `200 OK` |
| Logout | `POST` | `/api/auth/logout` | Bearer JWT + refresh token | `204 No Content` |
| Refresh token | `POST` | `/api/auth/refresh` | Refresh token | `200 OK` |
| Forgot password | `POST` | `/api/auth/forgot-password` | None | `202 Accepted` |
| Verify code | `POST` | `/api/auth/verify-code` | Verification code | `200 OK` |
| Reset password | `POST` | `/api/auth/reset-password` | Reset token | `204 No Content` |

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
- JSON errors use the proposed shape `{"error":{"code":"...","message":"...","details":[]}}`. This shape is an assumption because the existing contract does not define a standard error envelope.
- Access tokens are JWTs. Refresh tokens are opaque, rotated, and persisted/revoked as described by the existing schema.
- Passwords, tokens, verification codes, and reset secrets must never be logged. Apply TLS, rate limiting, generic account recovery responses, and secure password hashing.

