# AI First SDLC

AI is a reviewed collaborator, not the source of truth.

## Delivery loop

1. Extract the requirement and profile the real input data.
2. Search existing ADRs and RCAs before implementation.
3. Convert the outcome into an epic, scoped issues, and acceptance criteria.
4. Ask AI for the smallest design that satisfies those criteria.
5. Manually review trust boundaries: authentication, authorization, validation, database predicates, and secrets.
6. Run deterministic type, test, build, migration, API, and browser checks.
7. Record durable decisions in ADRs and significant failures in RCAs.

## Human correction recorded

An early exploratory aggregation filtered to completed enrollments and divided by the already-filtered set, falsely producing 100% completion in every region. Independent raw status counts exposed the error. The implementation calculates completed and total counts independently in PostgreSQL, and the README records known totals for regression review.

The persistence draft was also reduced from TypeORM boilerplate to Prisma: one readable schema, one final SQL migration, one injected client, and one repeatable seed. Parameterized SQL remains where grouped analytics and database constraints are clearer than ORM abstractions.

## Review evidence

Pull requests must link the planning issue and any ADR/RCA reviewed, state where AI helped, name a human correction or challenge, and include verification evidence.
