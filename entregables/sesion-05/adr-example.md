# 1. Authentication Strategy: Opaque DB-Stored Access Tokens

Date: 2026-07-06

## Status

Accepted

## Context

The backend is a stateless JSON API consumed by a React SPA. We need a mechanism to authenticate requests after a user logs in. The main candidates in the AdonisJS 7 ecosystem are:

- **Session guard** — server-side sessions stored in a cookie (requires `@adonisjs/session`, full-page navigation model).
- **JWT** — stateless bearer tokens signed with a secret; no DB lookup per request, but revocation requires a denylist or short expiry.
- **DB Access Tokens (opaque)** — random tokens stored hashed in the database; revocable instantly; one DB lookup per authenticated request.

The application is taught as a course starter kit, so simplicity and observability matter as much as performance.

## Decision

We use `@adonisjs/auth` with the `tokensGuard` and `DbAccessTokensProvider`, storing opaque tokens hashed in the `auth_access_tokens` table.

Tokens are:
- 40 random bytes, prefixed `oat_`, valid for 30 days.
- Sent to the client **only once** on creation (`token.value!.release()`).
- Stored as a **hash** (not plaintext) in the database.
- Revocable immediately by deleting the row (used on logout).

## Consequences

**Good:**
- Revocation is instant and trivial — delete the row.
- The DB is the single source of truth; no need to manage signing keys or a token denylist.
- Straightforward to audit: query `auth_access_tokens` to see active sessions.
- AdonisJS ships first-class support via `DbAccessTokensProvider`; minimal boilerplate.

**Bad:**
- Every authenticated request hits the database for token lookup (`SELECT` on `auth_access_tokens`).
- Horizontal scaling requires a shared database (not an issue for SQLite in dev, but relevant for production).
- Tokens do not carry claims; client must call `/api/v1/account/profile` to get user data after login.

## Alternatives Considered

| Option | Reason rejected |
|---|---|
| Session guard | Requires cookies and `@adonisjs/session`; does not fit a decoupled SPA+API architecture |
| JWT (stateless) | Revocation requires either short expiry (poor UX) or a denylist (adds DB dependency anyway); harder to explain in a teaching context |
| Third-party (Auth0, Clerk) | Adds external service dependency; inappropriate for a self-contained course starter |
