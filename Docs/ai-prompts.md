# AI prompts

I architected the 6-table PostgreSQL schema, designed the RBAC visibility and lifecycle rules, and built the core application step by step. I used AI tools selectively as a pair-programming and debugging aid for targeted SQL expressions, repetitive UI boilerplate, and deployment troubleshooting. Below are the specific prompts I used, in order, along with what AI returned and what I had to fix.

---

## 1. Generating the PostgreSQL immutability trigger and relative seed intervals

### Prompt

> "Write a PostgreSQL `BEFORE UPDATE` and `BEFORE DELETE` trigger function `ticket_events_immutable()` that raises an exception blocking modifications or deletions on `ticket_events`, and help structure `INTERVAL` offsets relative to `NOW()` for 18 seed tickets across `new`, `open`, `pending`, `resolved`, and `closed` states."

### What you got

A PL/pgSQL trigger definition (`ticket_events_immutable()`) attached to `BEFORE UPDATE` and `BEFORE DELETE` on `ticket_events`, plus sample `NOW() - INTERVAL '...'` timestamps for the seed rows.

### What you corrected

- **Seed SLA math mismatch:** When I verified every seeded ticket's expected SLA status against my elapsed-time formula (`created_at`, `total_pending_ms`, `pending_started_at`, `first_responded_at`), seed ticket `#4` had a historical `pending -> open` transition in its event log while `total_pending_ms` was `0`. I removed the inconsistent pause stretch from `#4` and documented each ticket's expected SLA state directly in `seed.sql` comments so the seed data matched the clock rules.

---

## 2. Writing the SQL SLA elapsed-time expression and alert ordering

### Prompt

> "Given `created_at`, `first_responded_at`, `pending_started_at`, and `total_pending_ms` on `tickets`, write a PostgreSQL expression that calculates active elapsed response milliseconds (excluding completed and currently active pending stretches, floored at 0) and orders SLA alerts by urgency/breach ratio."

### What you got

A `GREATEST(0, ROUND(...))::bigint` SQL expression for `Backend/lib/sla.js` and an alert query in `Backend/routes/alert.js` sorting alerts by elapsed-to-target ratio.

### What you corrected

- **PostgreSQL `ORDER BY` alias error:** The suggested alert query referenced output column aliases (`sla_elapsed_ms / sla_target_ms`) directly inside an `ORDER BY` expression, which PostgreSQL does not allow. I replaced the aliases in `ORDER BY` with the underlying SQL expressions from `lib/sla.js`.
- **Auth timing fallback hash:** While reviewing my auth helper, I noticed a placeholder dummy bcrypt hash string suggested for unknown-email timing parity wasn't a valid bcrypt hash format, so I replaced it with a real hash generated via `bcryptjs`.

---

## 3. Scaffolding repetitive form layouts and CSV `Blob` download helper

### Prompt

> "Write a small `downloadFile()` helper in `Frontend/src/api/client.js` that fetches a CSV endpoint with an `Authorization: Bearer` header and triggers a browser file download using `Blob` and `Content-Disposition`, plus a clean Tailwind form layout for the queue filter bar."

### What you got

A `fetch` + `Blob` download utility that parses the filename from `Content-Disposition` and clicks a temporary object URL, along with markup for the filter controls on `QueuePage`.

### What you corrected

- **Tailwind CSS / PostCSS compatibility:** Some generated utility classes used Tailwind v4 `@utility` syntax that conflicted with my PostCSS setup, causing build errors. I standardized the shared component classes in `index.css` to Tailwind v3 `@layer components` syntax so `npm run build` compiled cleanly.
- **Post-logout redirect bug:** During manual browser testing across supervisor and agent accounts, logging out as Maya Patel on a ticket detail page and signing in as Liam Chen redirected Liam straight to that ticket and immediately showed a `403` banner. I updated `AuthContext` and `ProtectedLayout` so only expired sessions preserve the previous route, while an intentional logout sends the next user to `/dashboard`.

---

## 4. Troubleshooting Render CORS and Neon SSL during deployment

### Prompt

> "My Vite frontend is live on Vercel (`https://support-ticketing-indol.vercel.app`) and my Express API is live on Render (`https://support-ticket-espq.onrender.com`) connected to Neon PostgreSQL, but `/login` shows a network error reaching the API. What should I check in `server.js`, Neon SSL settings, and Render environment variables?"

### What you got

A checklist covering Render free-tier cold starts (~50+ seconds), Neon `sslmode=require` pool settings, and exact `CORS_ORIGIN` matching.

### What you corrected

- **Trailing slash in Render `CORS_ORIGIN`:** Checking Render's environment variables revealed `CORS_ORIGIN` had been saved with a trailing slash (`https://support-ticketing-indol.vercel.app/`), which failed exact-origin comparison against the browser's `Origin` header. Removing the trailing slash and triggering a manual deploy on Render fixed cross-origin login and API requests.