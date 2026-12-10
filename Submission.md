# Submission

## Links

- **GitHub repository:** https://github.com/Chinmayg-10/Support_Ticketing
- **Live application:** https://support-ticketing-indol.vercel.app
- **API health check:** https://support-ticket-espq.onrender.com/api/health

## Notes for the reviewer

- **Cold starts on Render free tier:** The backend API is hosted on Render's free tier and spins down after ~15 minutes of inactivity. The first request after an idle period can take **50–60 seconds** while the server wakes up. If the login screen briefly reports that it cannot reach the API, open `https://support-ticket-espq.onrender.com/api/health` once or wait ~60 seconds and sign in again.
- **Database:** PostgreSQL is hosted on Neon (`neondb` over TLS) and pre-seeded with 4 demo accounts and 18 tickets covering breached, nearing, paused, archived, and reopened SLA states.

## Demo credentials

All accounts use the password **`Password123!`**. The login page also provides one-click sign-in buttons for each role.

| Role | Name | Email | Password |
|------|------|-------|----------|
| `supervisor` | Maya Patel | `maya@supportqueue.local` | `Password123!` |
| `agent` | Liam Chen | `liam@supportqueue.local` | `Password123!` |
| `agent` | Sofia Rivera | `sofia@supportqueue.local` | `Password123!` |
| `agent` | Noah Kim | `noah@supportqueue.local` | `Password123!` |

## Stack

| Layer | What you used | Why |
|-------|---------------|-----|
| Frontend | React (Vite) + Tailwind CSS | Fast SPA build, URL-synced filter state, and clean internal dashboard UI without heavy chart libraries. |
| Backend | Node.js + Express (`pg` parameterized SQL) | Stateless REST API with explicit RBAC middleware, row-level `FOR UPDATE` locking, and atomic transactions. |
| Database | PostgreSQL (Neon) | Strong relational constraints, `CHECK` rules, SQL-computed SLA timers, and `BEFORE UPDATE/DELETE` triggers for an immutable audit log. |
| Hosting | Vercel (Frontend), Render (Backend), Neon (Database) | Clean separation of static SPA hosting, Node web service, and managed TLS PostgreSQL on free tiers. |

## Goal checklist

| # | Goal | Status | Notes |
|---|------|--------|-------|
| 1 | Accounts, login, and role enforcement | Done | JWT login + `/api/auth/me` with live DB role lookup; server enforces 403s for agents on unassigned tickets, reassign/unassign, and close. |
| 2 | Ticket creation, editing, and archive/restore | Done | Role-aware assignment on create, inline field edits, and soft archive/restore (blocked from edits while archived). |
| 3 | Ticket lifecycle & 72-hour reopen rule | Done | Enforces `new -> open -> pending/resolved -> closed` and allows reopening within 72h (incrementing `reopen_breach_cycle`); rejects invalid transitions with HTTP 400. |
| 4 | Response clock & SLA targets | Done | Priority targets (`1h / 4h / 12h / 24h`), `pending` pause tracking (`pending_started_at` -> `total_pending_ms`), first public staff reply freeze, and nearing (75%) / breached (100%) states. |
| 5 | Public replies, internal notes & customer reply simulation | Done | Public replies stop the first-response clock; internal notes stay staff-only; `/customer-reply` moves `pending` tickets back to `open` and resumes the clock. |
| 6 | Assignment & collaborators | Done | Supervisors reassign primary owners; agents can add/remove collaborators on tickets they work, granting collaborators read/work access. |
| 7 | Immutable audit timeline | Done | Every state/field/reply/collaborator change writes to `ticket_events` in the same transaction; PostgreSQL triggers block any `UPDATE` or `DELETE`. |
| 8 | Server-side queue search, filters, sorting & pagination | Done | Query-string filters (`q`, `status`, `priority`, `category`, `assignee_id`, `include_archived`), sorting, pagination totals, and agent visibility scoping. |
| 9 | Bulk actions & filtered CSV export | Done | Per-ticket transactions on `POST /api/tickets/bulk` returning `{ ticketId, ok, status, reason }`; CSV export shares the same filter/scoping query and downloads via `fetch` + `Blob`. |
| 10 | Dashboard & SLA alerts | Done | Summary KPIs, status breakdown, agent load table, 8-week resolved trend, per-cycle SLA alert acknowledgements, and live navbar badge. |

## How much time did you actually spend?

About **11–12 hours** across schema/backend implementation, automated + browser verification, frontend UI wiring, deployment across Neon/Render/Vercel, and documentation.

## What would you do next, with another 12 hours?

- Add automated integration tests (Supertest against a test PostgreSQL database) directly into the repository and CI workflow so every PR verifies RBAC, SLA pause math, and reopen cycles automatically.
- Add `pg_trgm` GIN indexes for fast substring search at high ticket volume and `express-rate-limit` on `/api/auth/login`.
- Move auth tokens from `localStorage` to `HttpOnly` `SameSite` cookies with refresh-token rotation for stronger XSS protection in production.

## What are you least happy with in this codebase, and why?

- **Post-response pending subtraction in the SLA formula:** `total_pending_ms` accumulates every `pending` stretch on a ticket, including pauses that happen *after* `first_responded_at` is already stamped. Splitting out a dedicated `pending_before_response_ms` column would make elapsed first-response calculations strictly isolated from post-response pauses.
- **Drop-and-recreate schema script:** `Backend/db/schema.sql` drops and recreates tables for clean demo seeding, which is convenient for evaluation but would need numbered incremental migrations (`node-pg-migrate` or SQL migration files) before running against long-lived production data.