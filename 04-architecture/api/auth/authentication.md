# Authentication API

Authentication verifies a user's identity. Meeting permissions are evaluated separately; see [Authorization & Roles](authorization.md). Existing architecture establishes `/api/auth`, bearer JWTs, rotating refresh tokens, and the register/login/refresh payload conventions. Routes and details not present in that contract are marked **Assumption** and should be confirmed before implementation.

## Conventions

All requests and responses are `application/json` unless stated. Protected means a valid, unexpired `Authorization: Bearer <accessToken>` is required. Errors use the common [API error envelope](../README.md).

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
| Resend verification code | `POST` | `/api/auth/resend-verification-code` | None or authenticated user | `202 Accepted` |
| Verify email | `POST` | `/api/auth/verify-email` | Verification proof | `200 OK` |
| Current user | `GET` | `/api/auth/me` | Bearer JWT | `200 OK` |
| Change password | `PUT` | `/api/auth/change-password` | Bearer JWT | `204 No Content` |
| Revoke all sessions | `POST` | `/api/auth/revoke-all-sessions` | Bearer JWT | `204 No Content` |
| List sessions | `GET` | `/api/auth/sessions` | Bearer JWT | `200 OK` |
| Revoke session | `DELETE` | `/api/auth/sessions/{sessionId}` | Bearer JWT | `204 No Content` |

### Register

- **POST** `/api/auth/register` — Anonymous. Creates an account and, on success, returns the user and tokens.
- **Request:** `firstName` and `lastName` (strings, 1–100 characters), `email` (valid address, unique after normalization), `password` (nonempty; enforce configured identity password policy). Name limits follow the user schema; the exact password policy is an assumption.
- **Response — 201 Created** (existing API doc shows 200; 201 is the REST-oriented proposed status):

```json
{
  "user": {"id":"3fa85f64-5717-4562-b3fc-2c963f66afa6","email":"john.doe@example.com","firstName":"John","lastName":"Doe","profilePictureUrl":null},
  "tokens": {"accessToken":"<jwt>","refreshToken":"<opaque-token>","expiresIn":900}
}
```

- **Statuses:** 201; 400 invalid input/password; 409 email already registered (assumption); 429 rate limited; 500 unexpected failure.
- Never return a password or password hash. Do not disclose account details in logs.

### Login

- **POST** `/api/auth/login` — Anonymous. Verifies credentials and issues an access/refresh-token pair.
- **Request:** `email`, `password` (both required strings).
- **Response — 200 OK:** same `user` and `tokens` structure as Register.
- **Statuses:** 200; 400 malformed request; 401 invalid credentials; 429 rate limited; 500 unexpected failure. Use the same 401 response for unknown email and incorrect password.
- Authentication: anonymous by design. Apply throttling and avoid logging credentials.

### Logout

- **POST** `/api/auth/logout` — **Protected**. Revokes the supplied refresh token; the access JWT remains usable until expiration unless a separately documented denylist is implemented.
- **Request:** `{ "refreshToken": "<opaque-token>" }`. Requiring the token body is an assumption; alternatively a server-managed session/cookie contract could be used.
- **Response — 204 No Content.** Repeated logout may return 204 (idempotent assumption).
- **Statuses:** 204; 400 missing/malformed token; 401 missing/invalid access JWT; 404 unknown refresh token (or 204 for idempotency, to be settled); 500 unexpected failure.
- Revoke only a token owned by the authenticated subject. The API contract does not define immediate access-token revocation.

### Refresh token

- **POST** `/api/auth/refresh-token` — Anonymous to the access-token middleware; possession of a valid refresh token is the credential. Rotates the refresh token, invalidating the old one. This task's route supersedes the earlier `/refresh` example; legacy references should be updated consistently.
- **Request:** `{ "refreshToken": "<opaque-token>" }`.
- **Response — 200 OK:**

```json
{"accessToken":"<jwt>","refreshToken":"<new-opaque-token>","expiresIn":900}
```

- **Statuses:** 200; 400 malformed request; 401 expired, revoked, unknown, or replayed token; 429 rate limited; 500 unexpected failure.
- Rotation duration is not specified. Existing schema says refresh expiry is typically seven days; treat actual expiry as server policy. On detected reuse, revoke the token family if supported (security recommendation; family model is not specified).

### Forgot password

- **POST** `/api/auth/forgot-password` — Anonymous. Starts password recovery and sends a time-limited code to the verified account channel.
- **Request:** `{ "email": "john.doe@example.com" }`.
- **Response — 202 Accepted:** `{ "message": "If the account exists, recovery instructions have been sent." }`. Use identical status/body for existing and nonexistent accounts.
- **Statuses:** 202; 400 invalid email syntax; 429 rate limited; 500 delivery/service failure (public response should not reveal account existence).
- **Assumptions:** code delivery channel, code lifetime, and attempt limits are unspecified. Codes must be random, single-use, short-lived, stored hashed where practical, and rate-limited.

### Verify code

- **POST** `/api/auth/verify-code` — Anonymous. Validates a one-time code for password recovery and returns a short-lived reset credential.
- **Request:** `{ "email": "john.doe@example.com", "code": "123456" }`.
- **Response — 200 OK:** `{ "resetToken": "<short-lived-single-use-token>", "expiresIn": 600 }`.
- **Statuses:** 200; 400 missing/malformed fields; 401 invalid, expired, or already-used code; 429 attempt limit; 500 unexpected failure.
- **Assumption:** The existing architecture mentions neither code verification nor a reset credential. The reset-token exchange avoids putting the code in the subsequent password-reset request.

### Reset password

- **POST** `/api/auth/reset-password` — Anonymous; requires a valid reset credential.
- **Request:** `{ "resetToken": "<reset-token>", "newPassword": "NewPassword123!" }`.
- **Response — 204 No Content.** Consumes the reset token and updates the password. Whether all existing refresh tokens are revoked is an assumption; recommended behavior is to revoke them.
- **Statuses:** 204; 400 password-policy failure or malformed body; 401 invalid/expired/used reset token; 429 rate limited; 500 unexpected failure.
- Do not accept a user ID as proof of authority. Apply the same configured password policy as registration.

## Authentication status summary

| Operation | Method and route | Caller credential | Success |
|---|---|---|---|
| Register | `POST /api/auth/register` | None | 201 + account/tokens |
| Login | `POST /api/auth/login` | None | 200 + account/tokens |
| Logout | `POST /api/auth/logout` | Bearer JWT + refresh token | 204 |
| Refresh | `POST /api/auth/refresh-token` | Refresh token | 200 + rotated tokens |
| Forgot password | `POST /api/auth/forgot-password` | None | 202 |
| Verify code | `POST /api/auth/verify-code` | Code and account email | 200 + reset token |
| Reset password | `POST /api/auth/reset-password` | Reset token | 204 |

## Email verification

`verify-code` validates a submitted one-time code and returns a narrowly scoped verification proof. `verify-email` consumes that proof to mark the account email verified. Thus code checking does not itself mutate account verification state; the second operation commits it. This separation supports one-time use and prevents a code check from being replayed as an account state change. **Assumption:** the verification flow is distinct from password reset; use purpose-bound tokens so one cannot authorize the other.

### Verify code — `POST /api/auth/verify-code`

Anonymous. Request: `{ "email":"john.doe@example.com", "code":"123456", "purpose":"email_verification" }`. `purpose` is proposed; an alternative is separate verification and recovery code namespaces. Success `200`: `{ "verificationToken":"<single-use-proof>", "expiresIn":600 }`. Errors: `400` malformed, `401` wrong/expired/used code, `429` attempts exceeded, `500`. Validate code format and bind proof to account and purpose.

### Resend verification code — `POST /api/auth/resend-verification-code`

Anonymous, request `{ "email":"john.doe@example.com" }`; `202` generic response `{ "message":"If verification is available, a code has been sent." }`. Do not reveal account existence or verified state. Rate-limit by account and source; invalidate superseded codes. `400`, `429`, `500` as applicable. Delivery channel, code length/lifetime, and attempt limits are deployment policy assumptions.

### Verify email — `POST /api/auth/verify-email`

Anonymous, request `{ "verificationToken":"<single-use-proof>" }`; `200` response `{ "email":"john.doe@example.com", "emailVerified":true }`. Consume proof atomically. Invalid/expired/reused proof `401`; malformed `400`; `429`; `500`. This endpoint does not accept a raw code, avoiding duplicate code validation responsibility.

## Current identity and password/session operations

### Current user — `GET /api/auth/me`

Bearer JWT required; no body. `200`:

```json
{"id":"3fa85f64-5717-4562-b3fc-2c963f66afa6","email":"john.doe@example.com","firstName":"John","lastName":"Doe","profilePictureUrl":null,"emailVerified":true}
```

The verification field is conditional on account model support. Return only caller's profile. `401` invalid token, `404` deleted account, `500` failure.

### Change password — `PUT /api/auth/change-password`

Bearer JWT required. Request `{ "currentPassword":"Password123!", "newPassword":"NewPassword123!" }`; success `204`. Verify current password, enforce shared password policy and reject same-as-current where feasible. Invalid current password `400` or `401` (choose one consistently; proposed `400`), invalid policy `422`, `401` unauthenticated, `429`, `500`. Recommended: revoke other refresh sessions after change, retaining current session only if explicitly supported.

### Revoke all sessions — `POST /api/auth/revoke-all-sessions`

Bearer JWT; empty body; `204`. Revoke every refresh session owned by caller. Existing access JWTs remain valid until expiry unless an access-token denylist is maintained; immediate global invalidation is not implied by refresh revocation. `401`, `500`.

### List sessions — `GET /api/auth/sessions`

Bearer JWT; `200`:

```json
{"items":[{"sessionId":"s-123","createdAtUtc":"2026-11-17T15:30:00Z","lastUsedAtUtc":"2026-11-17T16:00:00Z","expiresAtUtc":"2026-11-24T15:30:00Z","current":true}],"page":1,"pageSize":20,"totalItems":1,"totalPages":1}
```

Return only caller-owned sessions. Do not return refresh-token values, IP addresses, or detailed device fingerprints unless product explicitly requires them. Pagination uses shared conventions. `401`, `500`.

### Revoke specific session — `DELETE /api/auth/sessions/{sessionId}`

Bearer JWT; no body; `204`. Revoke only a session belonging to caller; unknown or foreign IDs return `404` to avoid account/session disclosure. Repeated deletion is idempotent (proposed). `401`, `404`, `500`.

## Token and session security

Access token is a signed JWT; current contract example uses `expiresIn: 900` seconds. Refresh tokens are opaque, cryptographically random, stored server-side (existing `RefreshTokens` schema), rotated atomically on refresh, and invalidated on logout/revocation/expiry. Schema indicates refresh expiry is typically seven days; exact lifetime is configuration. Store only a verifier/hash if compatible with Identity implementation (schema currently shows token text, an architecture hardening decision). Bind each token to its user/session; reject revoked, expired, replayed, or wrong-owner tokens. Use TLS, secure client storage, CSRF protections if cookie transport is selected, and never put tokens in URLs/logs. Session ID model and device metadata are not currently in the database schema and require team decision.

