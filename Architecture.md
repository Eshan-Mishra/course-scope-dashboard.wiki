# Architecture

## System flow

1. The Next.js client sends credentials to `POST /auth/login`.
2. NestJS validates the seeded user and writes a signed HTTP-only session cookie.
3. The shared `JwtAuthGuard` verifies the cookie on analytics requests.
4. `ScopeService` derives the effective region from the authenticated role.
5. The shared analytics query adds the region predicate before aggregating PostgreSQL rows.
6. A manager requesting another region receives `403` before a query runs.

The browser filter is only presentation. It never grants access.

## Relational model

- `students` owns learner identity and region.
- `courses` owns course facts and category.
- `enrollments` is the many-to-many relationship and stores fee, status, grade, rating, and enrollment date.
- `users` owns login identity, role, and optional manager region.

The composite enrollment key is `(student_id, course_id)` because the supplied data contains at most one enrollment per learner and course. Database checks enforce rating, fee, grade/status, and user-role invariants.

## Decision record

[ADR 0001](https://github.com/Eshan-Mishra/course-scope-dashboard/blob/main/docs/architecture/0001-server-enforced-region-scope.md) records the server-enforced region-scope decision and the production-scale upgrade path.

