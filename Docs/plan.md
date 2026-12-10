# Plan

## How did you break the work into sessions?

I treated the ~12-hour assignment budget as six ~2-hour vertical slices so every step produced a working piece rather than leaving the entire frontend or entire backend until the end.

- **Session 1 (Database, seed, auth & roles — ~2h):** Set up PostgreSQL schema constraints, append-only `ticket_events` triggers, a repeatable seed script with relative timestamps, JWT auth, `requireAuth`, agent visibility rules, and `loadTicket` 404/403 checks.
- **Session 2 (Lifecycle, replies & immutable timeline — ~2h):** Built status transition rules, role checks ahead of lifecycle checks, pending pause/resume tracking, the 72-hour reopen window and `reopen_breach_cycle`, replies/internal notes, `first_responded_at`, customer replies, collaborators, archive/restore, and atomic event logging.
- **Session 3 (Queue, bulk, CSV, dashboard & SLA alerts — ~2h):** Implemented server-side search, filters, sorting, and pagination with a shared query builder, per-ticket bulk action reporting, filtered CSV export, SQL-based SLA calculations, alert listing and per-cycle acknowledgements, and dashboard metrics.
- **Session 4 (Frontend shell & queue — ~2h):** Set up Vite + React + Tailwind, API client, auth context, protected routes, navbar with alert badge, login with demo accounts, dashboard, queue view, ticket creation, bulk actions, and authenticated CSV downloads.
- **Session 5 (Ticket detail, alerts & browser testing — ~2h):** Built ticket editing, lifecycle actions, customer reply triggers, SLA display, assignment and collaborator controls, replies, read-only timeline, SLA alerts acknowledgement, error banners, and role walkthroughs.
- **Session 6 (Documentation, free-tier deployment & buffer — ~2h):** Drafted the `docs/` files and `SUBMISSION.md`, deployed PostgreSQL on Neon, the API on Render, and the frontend on Vercel, and smoke-tested the live app.

## What order did you build in, and why that order?

I built bottom-up by dependency and risk:

- **Schema and seed first:** Later rules like pending durations, reopen cycles, and alert acknowledgements depend directly on database columns and constraints, and getting a clean, re-runnable seed early made testing every subsequent feature faster.
- **Auth and `loadTicket` before individual routes:** Putting visibility and 404/403 checks into `loadTicket` and route filters early prevented accidentally leaving an endpoint unguarded.
- **Lifecycle and SLA logic before queue, dashboard, and alerts:** The read views aggregate state written by lifecycle and reply mutations, so getting the state transitions and timestamps right first avoided chasing bugs across both writers and readers at once.
- **Backend verified before frontend wiring:** Having the REST endpoints working and tested made the React pages straightforward UI wiring rather than debugging API contracts at the same time.
- **Deployment at the end with buffer:** Hosting across separate services brings environment variable wiring, CORS, SSL, cold starts, and SPA routing details, so keeping a dedicated buffer at the end made sense.

## What did you estimate versus what it actually took?

I estimated about 2 hours per slice (~12 hours total), though in practice work came in bursts across development, CSS/tooling fixes, and deployment rather than six neat 2-hour boxes.

- **Core backend & verification:** The backend slices came together in a focused build and passed end-to-end checks before moving to the UI, though getting relative timestamps and pending intervals consistent in the seed data took extra care.
- **Frontend & styling tweaks:** Building out the React views worked smoothly once wired to the API, while sorting out Tailwind v3 vs. v4 syntax differences and catching browser-only UI edge cases (like session/state behavior on logout and login) added extra debugging time.
- **Deployment & docs:** Wiring Neon, Render, and Vercel—including environment variables, CORS without a trailing slash, Render free-tier spin-up delays, and writing the documentation—took a separate push at the end.

## What did you cut when you ran short?

I kept all 10 required goals intact and skipped optional stretch features (canned responses, CSAT ratings, a public status page, free-form tags, an internal knowledge base, auto-routing, ticket merging, and scheduled email digests). If time had gotten tighter on the core app, I would have trimmed visual polish and secondary conveniences first—such as extra chart/breakdown widgets, page-size/sort controls, or non-essential UI shortcuts—while never cutting server-side RBAC, lifecycle validation and the 72-hour reopen check, SLA pause/response tracking, immutable `ticket_events`, server-side queue filtering/pagination, per-ticket bulk results, SLA alerts, or seeded demo data.