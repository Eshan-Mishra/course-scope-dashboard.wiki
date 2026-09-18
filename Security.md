# Security

## Primary invariant

A North Manager must never retrieve South or East data. A South Manager must never retrieve North or East data. The invariant applies to direct API calls, not only visible filter options.

## Controls

- 15-minute signed access JWT and seven-day opaque rotating refresh token in HTTP-only cookies.
- Server-side session lookup and current role/region reload on every protected request.
- Logout revocation, refresh-token replay detection, and session revocation after password reset.
- Database-backed login throttling, account lockout, and uniform invalid-credential responses.
- Single-use hashed password-reset tokens and authentication audit events.
- Exact trusted-origin check for unsafe requests.
- Runtime validation of issuer, audience, algorithm, token type, identity, role, region, and role/region consistency.
- One `ScopeService` used before every dashboard query.
- Validated region names; unknown values return `400`.
- Cross-region manager requests return `403`.
- Database constraints require a region for managers and no region for admins.

## Verified cases

- Unauthenticated dashboard request returns `401`.
- Admin all-region total is ₹734,800 across 119 enrollments.
- North Manager total is ₹353,250 across 55 enrollments.
- South Manager total is ₹259,750 across 42 enrollments.
- North Manager requesting `region=South` returns `403`.

## Remaining production boundary

This is a hardened local identity implementation, not a managed identity provider. Production still needs HTTPS and independently rotated secrets, a configured password-reset delivery webhook, trusted-proxy configuration, audit retention/export/alerting, browser security headers and XSS review, and operational monitoring. PostgreSQL row-level security can add defense in depth if the tenancy risk justifies it.
