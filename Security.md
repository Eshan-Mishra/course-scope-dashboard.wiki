# Security

## Primary invariant

A North Manager must never retrieve South or East data. A South Manager must never retrieve North or East data. The invariant applies to direct API calls, not only visible filter options.

## Controls

- Signed HTTP-only session cookie.
- Authentication guard on the shared analytics controller.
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

Production would also require HTTPS-only cookies, managed identities, login rate limiting, CSRF protection for state changes, secret rotation, and potentially PostgreSQL row-level security.

