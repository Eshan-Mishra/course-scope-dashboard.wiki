# Architecture

## System flow

1. The Next.js client sends credentials to `POST /auth/login`.
2. NestJS applies login throttling/lockout, verifies the bcrypt hash, creates an `auth_sessions` row, and writes a 15-minute access JWT plus a rotating seven-day refresh token to HTTP-only cookies.
3. The unsafe-route middleware checks the exact trusted `Origin`; the frontend can use `POST /auth/refresh` once when an access token expires.
4. `JwtAuthGuard` verifies and runtime-validates the access claims, checks that the server-side session is active, and reloads the current role and region from PostgreSQL.
5. `ScopeService` derives the effective region. A manager requesting another region receives `403` before analytics queries run.
6. `AnalyticsService` passes the same scope into three parameterized PostgreSQL aggregates: category health, overall summary, and regional financial performance.
7. The shared response contract renders summary cards, category revenue/health, the lowest-completion insight, and the regional financial pulse in Next.js.

The browser filter is only presentation. It never grants access.

## Relational model

- `students` owns learner identity and region.
- `courses` owns course facts and category.
- `enrollments` is the many-to-many relationship and stores fee, status, grade, rating, and enrollment date.
- `users` owns login identity, role, and optional manager region.
- `auth_sessions` stores the hashed rotating refresh credential and revocation state.
- `password_reset_tokens` stores hashed, expiring, single-use recovery tokens.
- `auth_audit_logs` records authentication security events used for review and rate limiting.

The composite enrollment key is `(student_id, course_id)` because the supplied data contains at most one enrollment per learner and course. Database checks enforce rating, fee, grade/status, and user-role invariants.

`schema.prisma` describes the current model. The single final SQL migration creates the complete schema, constraints, and indexes. On startup, `prisma migrate deploy` applies only pending migrations, then the repeatable seed upserts the supplied sample data and demo users.

## Decision record

[ADR 0001](https://github.com/Eshan-Mishra/course-scope-dashboard/blob/main/docs/architecture/0001-server-enforced-region-scope.md) records the server-enforced region-scope decision and the production-scale upgrade path.
