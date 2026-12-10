# Architecture

## What are the moving pieces, and how do they talk to each other?

The system has three main parts: a React frontend (`Frontend/`), an Express REST API (`Backend/`), and a PostgreSQL database.

- **Browser to API:** The frontend talks to the backend over HTTPS using `fetch` wrappers in `src/api/client.js`, reading the API base URL from `VITE_API_URL`. After signing in via `POST /api/auth/login`, the frontend saves the JWT in `localStorage` and sends `Authorization: Bearer <token>` on every request. For CSV exports (`GET /api/tickets/export.csv`), `client.js` fetches the response with the Bearer token, wraps it in a `Blob`, and triggers a download so `Content-Disposition` exposes the filename properly.

- **Authentication & Role Enforcement:** `requireAuth` checks the JWT signature and re-reads the user (`id`, `name`, `email`, `role`) from PostgreSQL on every request. That way, role changes or account updates take effect immediately instead of waiting for the token to expire. Every permission rule—like blocking agents from closing tickets or reassigning tickets away from themselves—is enforced on the server, not just hidden in the UI.

- **API to Database:** `Backend/db/pool.js` uses a `pg` connection pool and a `withTransaction` helper so multi-step changes (such as updating a ticket's status and inserting a row into `ticket_events`) either succeed together or roll back cleanly.
- **Errors:** The backend returns readable JSON errors (`{ "error": "..." }`) with appropriate status codes (400, 401, 403, 404, 409). The frontend catches those in `ApiError` and displays them as banners, or logs the user out if a 401 comes back.

## Where does each piece run?

- **Frontend (`Frontend/`):** Built with Vite into static files (`dist/`) and hosted on Vercel (`https://support-ticketing-indol.vercel.app`), running in the user's browser.
- **Backend (`Backend/`):** Runs as a Node.js + Express server on Render (`https://support-ticket-espq.onrender.com`), configured through environment variables (`PORT`, `DATABASE_URL`, `DATABASE_SSL`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `CORS_ORIGIN`). Because it is on Render's free tier, the instance sleeps when idle and can take around 50 seconds to wake up on a cold request.
- **Database:** Runs as a managed PostgreSQL database on Neon (`neondb`) over TLS.

## What is the request path for one representative user action, end to end?

A good example is an agent resolving a ticket, a supervisor closing it, and then reopening it after a customer replies:

1. **Agent clicks "Resolve" (`PATCH /api/tickets/:id`):** `TicketDetailPage` calls `api('/api/tickets/6', { method: 'PATCH', body: { status: 'resolved' } })` with the Bearer JWT. `requireAuth` validates the token and loads the agent's user record from PostgreSQL.
2. **Transaction & Row Lock:** The route opens a transaction with `withTransaction` and runs `loadTicket(..., { forUpdate: true })` (`SELECT ... FOR UPDATE`) to lock the ticket row so two people cannot update it at the same time. `loadTicket` checks that the ticket exists (`404`), that the agent is either the primary assignee or a collaborator (`403`), and that the ticket is not archived (`400`).
3. **Role, Lifecycle & SLA Side Effects:** Role checks run before transition checks—so an agent trying to set `closed` gets a `403`, while `open -> resolved` passes. If the ticket was in `pending`, `statusSideEffects` adds the elapsed `pending_started_at` time into `total_pending_ms` and clears `pending_started_at` so the response clock stays accurate.
4. **Atomic Update & Audit Log:** Inside the same transaction, the backend updates `tickets` and inserts a `status_changed` row into `ticket_events`. Once committed, `fetchTicketDetail` returns the updated ticket, SLA state, replies, and timeline. The UI updates immediately and fires `sla-alerts:changed` so the navbar refreshes the SLA alert count.
5. **Closing & Reopening Within 72 Hours:** A supervisor can later move the ticket from `resolved` to `closed`, which sets `closed_at = NOW()`. If the customer replies within 72 hours (`closed_at >= NOW() - INTERVAL '72 hours'` checked in PostgreSQL), reopening increments `reopen_breach_cycle` and clears `closed_at`—which also allows a renewed SLA breach to surface an alert again for that new cycle. After 72 hours, the server rejects reopen attempts with a `400` explaining that a new ticket is needed.

## What did you decide *not* to build, and why?

- **Real inbound/outbound email integration:** Using `/customer-reply` to simulate a customer response exercises the exact `pending -> open` lifecycle and SLA clock resume rules without needing an email provider, webhooks, or spam handling.
- **WebSockets or Server-Sent Events:** For a single support team, polling on navigation, mutation events, a 60-second timer, and a manual Refresh button keeps the dashboard and alert badge fresh without socket state complexity.
- **Optional stretch items (canned responses, CSAT ratings, public status page, tags, knowledge base, auto-routing, ticket merging, email digests):** None of these were required by the 10 core goals, so I skipped them to make sure permissions, SLA math, bulk error reporting, and the append-only timeline were solid.
- **Password resets, user admin screens, and login rate limiting:** Pre-seeded supervisor and agent accounts and per-request database lookups cover the brief cleanly within the 12-hour budget.