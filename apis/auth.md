# Auth API Documentation

This folder contains API documentation only.

Base URL examples:
- `https://api.example.com`
- `http://localhost:3000`

## Authentication Endpoints

### 1. Login

Method and path:
- `POST /api/auth/login`

Purpose:
- Authenticate a user with email and password.
- Return an access token (JWT) and refresh token.

Request headers:
- `Content-Type: application/json`

Request body:

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

Success response (`200`):

```json
{
  "accessToken": "<jwt-access-token>",
  "refreshToken": "<jwt-refresh-token>",
  "tokenType": "Bearer",
  "expiresIn": 900
}
```

Error responses:
- `400 Bad Request`

```json
{
  "code": "BAD_REQUEST",
  "message": "email and password are required"
}
```

- `401 Unauthorized`

```json
{
  "code": "UNAUTHORIZED",
  "message": "invalid email or password"
}
```

### 2. Refresh Token

Method and path:
- `POST /api/auth/refresh-token`

Purpose:
- Exchange a valid refresh token for a new access token.
- Optionally rotate and return a new refresh token.

Request headers:
- `Content-Type: application/json`

Request body:

```json
{
  "refreshToken": "<jwt-refresh-token>"
}
```

Success response (`200`):

```json
{
  "accessToken": "<jwt-access-token>",
  "refreshToken": "<jwt-refresh-token>",
  "tokenType": "Bearer",
  "expiresIn": 900
}
```

Error responses:
- `400 Bad Request`

```json
{
  "code": "BAD_REQUEST",
  "message": "refreshToken is required"
}
```

- `401 Unauthorized`

```json
{
  "code": "UNAUTHORIZED",
  "message": "invalid or expired refresh token"
}
```

## Token Notes

- `accessToken` is a JWT used in `Authorization: Bearer <token>` for protected APIs.
- `refreshToken` is used only to request new tokens from the refresh endpoint.
- Recommended token strategy:
  - Access token TTL: 15 minutes.
  - Refresh token TTL: 7 to 30 days.
  - Rotate refresh tokens after each successful refresh.

## OpenAPI Spec

Machine-readable API contract is provided in:
- `openapi.yaml`
