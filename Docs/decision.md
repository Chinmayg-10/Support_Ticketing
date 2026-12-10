# Decision

## Decision 1: Stateless JWTs paired with a live database lookup on every request

- **Chose:** Issuing an 8-hour signed JWT stored in `localStorage` and sent via `Authorization: Bearer <token>`, while `requireAuth` re-reads `{ id, name, email, role }` from PostgreSQL on every authenticated call.
- **Rejected:** Server-side session tables in Postgres/Redis with cookies, or blindly trusting the role encoded inside the JWT until expiry.
- **Why:** Keeping sessions stateless avoids session cleanup jobs and cross-site cookie/CSRF friction when hosting the frontend on Vercel and the API on Render, while querying the `users` table on each request ensures role changes or deactivated users take effect immediately.

## Decision 2: Hand-written parameterized SQL with `pg` instead of an ORM

- **Chose:** Writing parameterized SQL (`$1`, `$2`, ...) directly with `pg`, using whitelisted sort fields and shared SQL builders for visibility, SLA math, and ticket queries.
- **Rejected:** Prisma, Sequelize, TypeORM, or Knex.
- **Why:** The core behavior relies heavily on PostgreSQL features—`SELECT ... FOR UPDATE` row locks, `COUNT ... FILTER` dashboard rollups, `json_agg` collaborator lists, `generate_series` weekly buckets, `ON CONFLICT` alert acknowledgements, and `BEFORE UPDATE/DELETE` immutability triggers—which are cleaner and more transparent in direct SQL than wrapped in ORM abstractions.

## Decision 3: Storing SLA tracking columns on `tickets` rather than replaying `ticket_events`

- **Chose:** Tracking `pending_started_at`, `total_pending_ms`, `first_responded_at`, `closed_at`, and `reopen_breach_cycle` directly on the `tickets` row and updating them inside the same transaction as each `ticket_events` insert.
- **Rejected:** Recomputing paused durations and response times on every read by scanning and pairing historical `ticket_events` rows.
- **Why:** The queue list, dashboard breaching count, SLA alerts page, and navbar badge all evaluate SLA timers across many tickets at once. Storing pre-aggregated tracking columns lets PostgreSQL compute elapsed time and filter breached/nearing tickets with simple arithmetic instead of scanning history logs on every request.

## Decision 4: Per-ticket transactions for bulk actions instead of an all-or-nothing batch

- **Chose:** Validating the bulk request payload once, then running each ticket ID in its own transaction through the exact same `applyTicketUpdate` helper used by single-ticket edits and returning `{ ticketId, ok, status, reason }` per item.
- **Rejected:** Wrapping the entire bulk request in a single transaction that rolls back all tickets if one fails.
- **Why:** A bulk selection often includes a mix of valid tickets and tickets that fail a role or transition rule (for example, trying to close an `open` ticket or a ticket the user cannot access). Per-ticket transactions let valid updates succeed immediately while giving clear, item-level reasons for the ones that failed.

## Decision 5: Enforcing RBAC and lifecycle rules in Express, and append-only history in PostgreSQL

- **Chose:** Implementing role checks, status transition rules, and the 72-hour reopen check in Express (`lib/ticket-queries.js` and `routes/tickets.js`), while enforcing `ticket_events` immutability with PostgreSQL `BEFORE UPDATE` and `BEFORE DELETE` triggers.
- **Rejected:** Putting every business rule into database triggers, or leaving event immutability purely in application code.
- **Why:** Role and transition rules depend on the authenticated user's role and need human-readable HTTP 400/403 explanations, which belong cleanly in the API layer. By contrast, audit-log immutability has to hold even if someone connects directly to PostgreSQL outside the API, so database triggers are the right boundary there.

## Decision 6: Tailwind CSS setup for component utility classes

- **Chose:** Standardizing shared button, input, badge, and card classes using compatible Tailwind CSS directive syntax (`@layer components` with Tailwind v3 / PostCSS setup) across the frontend stylesheet.
- **Rejected:** Mixing Tailwind v4 `@utility` blocks with a PostCSS pipeline expecting v3 `@layer components` rules.
- **Later reversed:** The initial frontend setup used Tailwind v4 `@utility` directives, which caused PostCSS build errors in our setup; switching the stylesheet and Tailwind configuration back to v3-compatible `@layer components` resolved the build failure cleanly across local dev and Vercel builds.