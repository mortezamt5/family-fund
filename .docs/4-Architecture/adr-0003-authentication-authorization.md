# ADR 0003 — Authentication and Authorization

**Status:** Proposed

## Decision

Use admin-provisioned accounts, username and password sign-in, and Argon2id password hashing. Keep member profiles separate from user accounts. Initial roles are ADMIN and USER. A manager with an associated member profile can access their own member view.

Use short-lived JWT access tokens in memory and send them as Bearer tokens. Renew the session with a rotating refresh token in a Secure, HttpOnly, SameSite cookie. Store only refresh token hashes, rotate them atomically, and revoke the session on logout or detected reuse. A previously issued access token expires within its short lifetime. Rate-limit sign-in and refresh. Require trusted Origin checks for cookie-based refresh and logout.

Enforce access through NestJS guards and service-level ownership checks, including access to records after a share transfer according to the final business rules. Keep tokens and passwords out of logs.
