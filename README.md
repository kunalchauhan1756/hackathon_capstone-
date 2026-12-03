# HackHub: Online Competition & Hackathon Management System

React + Vite + Tailwind frontend, Node/Express backend, MySQL, **session-based auth (no JWT anywhere)**, RBAC for Admin / Judge / Participant.

## Status of this code
Written in one pass, **not yet run**. It has been syntax-checked (backend `node --check`), but the build environment had no network, so I could not run `npm install`, start MySQL, compile the frontend, or deploy. Follow "Verify" below; expect to fix a few small typos on first run.

## Structure
```
backend/   server.js · config/{db,session}.js · middleware/{authMiddleware,roleMiddleware,errorMiddleware,validate}.js
           routes/{auth,public,common,admin,judge,participant}.js · services/scoring.js · utils/ · validators/
           database/schema.sql · scripts/{setup-db,seed}.js
frontend/  src/{components,context,hooks,layouts,pages/{public,shared,admin,judge,participant},routes,services,utils}
```
(Handlers live inside `routes/*.js`; the scoring logic is isolated in `services/scoring.js`.)

## Local setup
```bash
# 1. MySQL 8 running locally, then:
cd backend
cp .env.example .env          # set DB_PASSWORD and SESSION_SECRET
npm install
npm run db:setup              # creates tables + demo data (WIPES app tables)
npm run dev                   # http://localhost:5000/api/health

# 2. new terminal
cd frontend
cp .env.example .env          # VITE_API_URL=http://localhost:5000
npm install
npm run dev                   # http://localhost:5173
```
Demo logins (the Sign-in page has click-to-fill buttons):

| Role | Email | Password |
|---|---|---|
| Admin | admin@hackhub.dev | Admin@123 |
| Judge | judge1@hackhub.dev (judge1–3) | Judge@123 |
| Participant | participant1@hackhub.dev (1–12) | Participant@123 |

Participants 1–9 are already in teams; **participant10–12 have no team** so you can demo create/join (invite codes: `BYTE2026`, `NEURAL26`, `QUOKKA26`, `PIXEL026`). Team D has one member, so use it to demo "join".

## Session authentication
1. `POST /api/auth/login` checks the bcrypt hash, then **regenerates the session ID** (anti-fixation) and stores `userId` server-side in the MySQL `sessions` table (`express-mysql-session`).
2. The browser only holds an opaque, HTTP-only cookie `hackhub.sid`. Nothing is in localStorage/sessionStorage (only the light/dark preference).
3. Cookie: `HttpOnly`; production = `Secure; SameSite=None` (needed for Vercel→Render), local = `Lax`. Sliding 2h expiry (`SESSION_MAX_AGE_HOURS`).
4. On refresh the SPA calls `GET /api/auth/me`. A 401 anywhere else clears state and sends the user to login.
5. Logout destroys the session row and clears the cookie.
6. **CSRF**: because cookies are sent automatically, every non-GET request must carry `X-CSRF-Token` (per-session random value, kept only in JS memory, fetched from `/auth/csrf` or `/auth/me`).

## RBAC
`requireAuth` loads the user **from MySQL on every request** (role and `is_active` are never read from the client or a stale session). `requireRole('admin'|'judge'|'participant')` guards each router. Judge routes additionally verify a row in `judge_assignments` for every submission touched; file downloads check admin / assigned judge / team member. React route guards are only for UX.

## Scoring & ranking (`services/scoring.js`)
Judge saves scores → validated against each criterion's max → `evaluations.total_score = SUM(scores)` → submission `final_score = AVG(total_score)` over **final** evaluations only → `RANK() OVER (ORDER BY final_score DESC)` (ties share a rank: 1, 2, 2, 4). This runs in the same transaction on every save/finalize/reopen/assign/criterion change. Participants only receive scores via `/participant/results`, which returns nothing until the admin publishes.

## API summary (all under `/api`)
- **Auth**: `GET /auth/csrf`, `POST /auth/register|login|logout`, `GET /auth/me`, `PUT /auth/profile|password`
- **Public**: `GET /public/overview`
- **Shared**: `GET /notifications`, `POST /notifications/read`, `GET /files/:id`
- **Admin** (`/admin/...`): `dashboard`; `users` CRUD + `PATCH users/:id/status`; `competitions` CRUD + `PATCH :id/status`, `POST :id/publish|unpublish`; `criteria` CRUD; `problems` CRUD; `teams`, `teams/:id/members`, `DELETE teams/:id`; `submissions`, `submissions/:id`; `assignments` (GET/POST/DELETE, `POST assignments/auto`); `evaluations`, `evaluations/:id`, `PATCH evaluations/:id/reopen`; `leaderboard`; `export/:participants|scores|results?format=csv|pdf&competitionId=`; `audit-logs`
- **Judge** (`/judge/...`): `dashboard`, `assignments`, `submissions/:id`, `PUT submissions/:id/evaluation`, `evaluations`
- **Participant** (`/participant/...`): `overview`, `problems`, `team` (GET/POST/PUT), `team/join`, `team/problem`, `team/leave`, `team/members/:userId`, `submission` (GET/PUT), `submission/files` (POST), `submission/files/:id` (DELETE), `results`

## ER diagram
```mermaid
erDiagram
  users ||--o{ teams : leads
  users ||--o{ team_members : joins
  competitions ||--o{ teams : has
  competitions ||--o{ problem_statements : has
  competitions ||--o{ evaluation_criteria : defines
  teams ||--o{ team_members : has
  teams ||--o| submissions : makes
  problem_statements ||--o{ teams : chosen_by
  submissions ||--o{ submission_files : has
  submissions ||--o{ judge_assignments : assigned
  users ||--o{ judge_assignments : judges
  submissions ||--o{ evaluations : receives
  users ||--o{ evaluations : writes
  evaluations ||--o{ evaluation_scores : contains
  evaluation_criteria ||--o{ evaluation_scores : scored_by
  users ||--o{ notifications : gets
  users ||--o{ audit_logs : performs
```
Integrity highlights: `UNIQUE(users.email)`, `UNIQUE(teams.invite_code)`, `UNIQUE(team_members.team_id,user_id)` and `UNIQUE(competition_id,user_id)` (one team per competition), `UNIQUE(evaluations.submission_id,judge_id)`, `UNIQUE(evaluation_scores.evaluation_id,criterion_id)`, `CHECK(score >= 0)`.

## Deployment

### 1. Cloud MySQL (Render has no managed MySQL)
Pick a hosted MySQL: **TiDB Cloud Serverless** (free, MySQL-compatible), **Aiven for MySQL**, or Railway. From the provider's "Connect" panel copy host, port, user, password and database name. These providers require TLS, so set `DB_SSL=true` (Aiven also gives a CA certificate: paste it into `DB_SSL_CA` with `\n` for newlines). Then run once from your laptop, with those values in `backend/.env`:
```bash
cd backend && npm run db:setup
```

### 2. Backend → Render
New **Web Service** from your GitHub repo: Root Directory `backend`, Build `npm install`, Start `npm start`. Environment variables:
`NODE_ENV=production`, `SESSION_SECRET=<long random>`, `CLIENT_URL=https://<your-app>.vercel.app` (exact origin, no trailing slash), `DB_HOST/DB_PORT/DB_USER/DB_PASSWORD/DB_NAME`, `DB_SSL=true`. Render sets `PORT`. Check `https://<service>.onrender.com/api/health` returns `{"db":"up"}`.
Notes: free instances sleep (first request is slow), and the disk is **ephemeral**, so uploaded files vanish on redeploy. Attach a Render Disk and set `UPLOAD_DIR` to its mount path, or tell teams to use GitHub/demo links.

### 3. Frontend → Vercel
Import the repo, Root Directory `frontend`, framework Vite (build `npm run build`, output `dist`; `vercel.json` adds the SPA rewrite). Env var: `VITE_API_URL=https://<service>.onrender.com`. Deploy, then put the final Vercel URL into Render's `CLIENT_URL` and redeploy the backend.

### Cross-site cookie caveat
Vercel and Render are different sites, so the session cookie is a third-party cookie. Chrome/Firefox accept it, but **Safari and some privacy settings block it, so login appears to succeed and then you are "logged out"**. If you see that, use a first-party setup: in `frontend/vercel.json` add a rewrite `{ "source": "/api/:path*", "destination": "https://<service>.onrender.com/api/:path*" }` (above the SPA rule), leave `VITE_API_URL` empty, and set `CLIENT_URL` to the Vercel origin. The code supports both modes.

## Verify (maps to your checklist)
1. `curl localhost:5000/api/health` → `db: up`.
2. Log in as each role; refresh the page (stays signed in via `/auth/me`); sign out; browser back → redirected to login.
3. RBAC: as participant, open DevTools and `fetch('/api/admin/users')` → 403; as judge, `GET /api/judge/submissions/<unassigned id>` → 403.
4. Participant10: create team → participant11 joins by code → pick problem → save draft → upload file → submit.
5. Admin: Judge assignments → Assign/Auto-distribute → judge1 evaluates & finalizes → Leaderboard updates → Publish → participants see Results.
6. Try a score above the max in the judge form (blocked client-side), and via API (400).
7. Exports: Leaderboard page → CSV/PDF.
8. Expired session: delete the row in `sessions` (or wait), then click anything → "session expired" toast.

## Known limitations
- Tables filter/sort/paginate client-side (backend list endpoints for users and audit logs do support `page`, `limit`, `search`).
- Uploads are stored on local disk (see Render note).
- No email delivery; "notifications" are in-app only.
