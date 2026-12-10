# Support Ticketing System

A shared customer-support queue built with React (Vite) and Tailwind CSS on the frontend, Node.js and Express with parameterized `pg` queries on the backend, and PostgreSQL (hosted on Neon) for persistence. It supports role-based access control (`supervisor` and `agent`), strict ticket lifecycle transitions with a 72-hour reopen window, SLA response tracking with pause/resume logic, an append-only audit log, per-ticket bulk actions, and filtered CSV exports.

---

## Live Links & Demo Accounts

- **Live Frontend (Vercel):** https://support-ticketing-indol.vercel.app
- **API Health Check (Render):** https://support-ticket-espq.onrender.com/api/health
- **GitHub Repository:** https://github.com/Chinmayg-10/Support_Ticketing

All seeded accounts use the password **`Password123!`** (and are also available as one-click sign-in buttons on `/login`):

| Role | Name | Email | Password |
|---|---|---|---|
| `supervisor` | Maya Patel | `maya@supportqueue.local` | `Password123!` |
| `agent` | Liam Chen | `liam@supportqueue.local` | `Password123!` |
| `agent` | Sofia Rivera | `sofia@supportqueue.local` | `Password123!` |
| `agent` | Noah Kim | `noah@supportqueue.local` | `Password123!` |

> **Note on Render free-tier cold starts:** The backend web service spins down after ~15 minutes of inactivity and can take **50–60 seconds** to wake up on the first request. If `/login` briefly says it cannot reach the API, hit `/api/health` once or wait ~60 seconds and sign in again.

---

## Key Features

- **Role-Based Access Control (RBAC):** JWT authentication backed by a live `users` table lookup on every request (`requireAuth`). Supervisors see and manage all tickets, reassign primary owners, and close resolved tickets; agents see and work tickets where they are primary assignee or collaborator, add/remove collaborators, and resolve tickets without closing or reassigning away from themselves.
- **Ticket Lifecycle & 72-Hour Reopen Rule:** Enforces allowed transitions (`new -> open`, `open -> pending/resolved`, `pending -> open`, `resolved -> open/closed`, and `closed -> open` within 72 hours of `closed_at` on the database clock). Reopening increments `reopen_breach_cycle` so renewed SLA breaches surface fresh alerts.
- **SLA Response Clock & Alerts:** Priority first-response targets (`urgent: 1h`, `high: 4h`, `medium: 12h`, `low: 24h`), pause accumulation while `pending` (`pending_started_at` -> `total_pending_ms`), clock freeze on the first non-internal staff reply (`first_responded_at`), clock resume via simulated customer replies (`/customer-reply`), `nearing` (≥75%) and `breached` (≥100%) states, and per-cycle alert acknowledgements (`sla_alert_acks`).
- **Immutable Audit Timeline:** Every ticket edit, status transition, assignment, reply, collaborator change, or archive/restore writes to `ticket_events` in the same transaction (`withTransaction`), protected against `UPDATE` and `DELETE` by PostgreSQL triggers (`ticket_events_immutable()`).
- **Queue Filtering, Bulk Actions & CSV Export:** Server-side search, multi-filter narrowing (`status`, `priority`, `category`, `assignee_id`, `include_archived`), sorting, pagination, per-ticket transactional bulk results (`{ ticketId, ok, status, reason }`), and authenticated CSV export (`Content-Disposition` via `fetch` + `Blob`).
- **Supervisor & Team Dashboard:** Summary KPI cards, breakdown by status, workload by agent, and an 8-week resolved-tickets trend chart.

---

## Project Structure

```text
Support_Ticketing/
├── Backend/
│   ├── server.js               # Express setup, CORS, /api/health, 404 & central error handler
│   ├── db/
│   │   ├── pool.js             # pg Pool (SSL-ready) + withTransaction helper
│   │   ├── schema.sql          # 6 tables, CHECK/UNIQUE constraints, indexes, immutability triggers
│   │   ├── seed.sql            # 4 users, 18 tickets, replies, events, alert acks (relative to NOW())
│   │   └── run_seed.js         # Repeatable schema + seed runner
│   ├── middleware/
│   │   └── auth.js             # JWT verification + live user/role lookup + requireRole
│   ├── lib/
│   │   ├── errors.js           # HttpError helpers + ID parsing
│   │   ├── sla.js              # Priority targets, SQL elapsed/target expressions, slaFromRow()
│   │   └── ticket_queries.js   # Visibility filters, loadTicket (404/403), logEvent
│   └── routes/
│       ├── auth.js             # POST /login, GET /me, GET /users
│       ├── tickets.js          # List, export.csv, detail, create, patch, bulk, archive/restore, replies, customer-reply, collaborators
│       ├── dashboard.js        # Summary metrics, status breakdown, agent load, 8-week trend
│       └── alert.js            # Active SLA alerts + per-cycle acknowledge
├── Frontend/
│   └── src/
│       ├── main.jsx            # BrowserRouter + AuthProvider
│       ├── App.jsx             # Protected routes & layout
│       ├── api/
│       │   ├── client.js       # Fetch wrapper, Bearer token handling, Blob CSV download
│       │   └── useStaff.js     # Staff list hook for assignee/collaborator pickers
│       ├── context/
│       │   └── AuthContext.jsx # Session state, login, logout, /api/auth/me refresh
│       ├── components/
│       │   ├── Navbar.jsx      # Navigation, live SLA alert badge, user role pill
│       │   └── ui.jsx          # Status/priority/SLA badges, error banners, time formatters
│       └── pages/
│           ├── LoginPage.jsx
│           ├── DashboardPage.jsx
│           ├── QueuePage.jsx
│           ├── TicketDetailPage.jsx
│           └── AlertsPage.jsx
├── docs/
│   ├── architecture.md         # System overview, request lifecycle, scope boundaries
│   ├── schema.md               # Tables, constraints, triggers, denormalised fields, 100x scaling
│   ├── plan.md                 # Vertical slice plan, build order, estimates vs. actuals
│   ├── decisions.md            # Key architectural & implementation trade-offs
│   └── ai-prompts.md           # Prompt log, AI mistakes caught, and fixes
└── SUBMISSION.md               # Live URLs, reviewer notes, demo credentials, 10-goal checklist
