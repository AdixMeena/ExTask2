# ExTask

**India's first open task-bidding marketplace.** Anyone can post any task; anyone can bid to do it.

Minor Project-I · B.Tech CSE & IT (V Sem) · Jawaharlal Institute of Technology, Borawan · July–Dec 2026

| Layer | Technology |
|---|---|
| Front end | React 18 (Vite), React Router, Framer Motion, Axios |
| Back end | Node.js + Express (REST API, `/api/*`) |
| Database | PostgreSQL on Supabase |
| Auth | Supabase Auth, called only through the Express server |

The React app talks **only** to Express. Express talks to Supabase using the secret service-role key, which never reaches the browser.

```
Browser (React)  ──HTTP/JSON──▶  Express API  ──HTTPS──▶  Supabase (Postgres + Auth)
```

## Documentation

| File | What it covers |
|---|---|
| [docs/RUN_LOCALLY.md](docs/RUN_LOCALLY.md) | Step-by-step: run the whole app on your computer |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) | Deploy to Supabase + Vercel (and the Render fallback) |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How the code is organised and how to add a feature |

## Quick start (details in docs/RUN_LOCALLY.md)

```bash
npm run setup                      # installs root, server and client dependencies
cp server/.env.example server/.env # then paste your Supabase keys into server/.env
# run server/db/schema.sql once in the Supabase SQL Editor
npm run seed                       # demo users, tasks, bids, reviews
npm run dev                        # API on :5000, site on :5173
```

Open http://localhost:5173. Demo password for every seeded user: `Demo@1234`.

## Scripts

| Command | Does |
|---|---|
| `npm run setup` | Install all dependencies |
| `npm run dev` | Server and client together, with auto-reload |
| `npm run dev:server` / `dev:client` | One side only |
| `npm run seed` | (Re)create demo data |
| `npm test` | Server unit tests |
| `npm run build` | Production build of the client |

## Features (version 1)

Register and log in with **username, email or phone** (no OTP) · post a task · browse and search (keyword, category, location, budget, status) · place or edit a bid · poster compares bids and hires one (atomic) · bid status tracking · mark completed · poster and doer rate each other · profile with Verified badge.

Not in this version: admin panel, payments, chat, maps, mobile app (see "Future scope" in the project synopsis).

## REST API

All routes are under `/api` and exchange JSON. Protected routes need `Authorization: Bearer <access token>`.
Errors always look like `{ "error": { "message": "...", "details": { "field": "..." } } }`.

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| POST | `/auth/register` | Create account (returns session) | No |
| POST | `/auth/login` | Log in with `{ identifier, password }` | No |
| POST | `/auth/refresh` | Exchange a refresh token for a new session | No |
| GET | `/auth/me` | Current user (with private fields) | Yes |
| GET | `/users/:id` | Public profile with rating | No |
| PUT | `/users/me` | Edit own profile and ID details | Yes |
| GET | `/users/:id/reviews` | Reviews received by a user | No |
| POST | `/tasks` | Post a task | Yes |
| GET | `/tasks` | List/search: `q, category, location, minBudget, maxBudget, status, page, limit` | No |
| GET | `/tasks/mine` | Tasks I posted | Yes |
| GET | `/tasks/:id` | Task detail (+ hired doer, my bid, reviews) | Optional |
| PUT | `/tasks/:id/cancel` | Cancel an open task (poster) | Yes |
| POST | `/tasks/:id/bids` | Place or update my bid | Yes |
| GET | `/tasks/:id/bids` | All bids on a task (poster) | Yes |
| GET | `/bids/mine` | My bids with status | Yes |
| PUT | `/tasks/:id/select/:bidId` | Hire a bidder (poster) | Yes |
| PUT | `/tasks/:id/complete` | Mark completed (poster) | Yes |
| POST | `/tasks/:id/reviews` | Rate the other party after completion | Yes |
| GET | `/health` | Liveness check | No |

### Business rules enforced on the server

* You cannot bid on your own task; one bid per user per task (bidding again while pending updates it).
* Bids are accepted only while the task is `open`.
* Only the poster can see all bids, hire, cancel or complete.
* Hiring runs in one Postgres function (`select_bid`): task → `assigned`, chosen bid → `accepted`, all others → `rejected`, all or nothing.
* Only an `assigned` task can be completed; reviews only on `completed` tasks, only between poster and hired doer, once each, rating 1–5. A trigger keeps `rating_avg` / `rating_count` current.
* The **Verified** badge is switched on by hand in the Supabase Table Editor (`profiles.id_verified`) after checking the user's submitted ID details.

## Five-step demo for the presentation

Run `npm run seed` first. Password for all demo users is `Demo@1234`.

1. **Browse (logged out).** Open the home page: word-by-word headline, the line drawing between three nodes, pinned task cards, count-up numbers. Open **Browse tasks** and search "tap" or filter by Indore.
2. **Login with a phone number.** Log in as `9876543210` (Kavita, a phone-only account). Open the task *"Paint one bedroom wall"* and place a bid with a price and availability. Open **My bids** to see it as *Pending*.
3. **Poster hires.** In a second browser window log in as `aarav`. Open **My tasks → Fix a leaking tap**. Bids appear cheapest first. Click **Hire** on one: the **HIRED** stamp lands and the other bids fade.
4. **Complete and rate.** Click **Mark as completed**: the checkmark draws itself. Rate the doer with the star control. Switch to the doer's window and rate the poster.
5. **Trust.** Open a profile (e.g. `imran`): rating, review list and the Verified badge. Edit your own profile and submit ID details; show setting `id_verified` in the Supabase Table Editor.

## Project structure

```
extask/
├─ server/                 Express API
│  ├─ config/              env validation, Supabase clients
│  ├─ controllers/         one file per resource (auth, task, bid, review, user)
│  ├─ routes/              URL → controller wiring
│  ├─ middleware/          auth, validation helpers, error handler
│  ├─ services/            queries shared by several controllers
│  ├─ utils/               validators (unit tested), errors, serializers
│  ├─ db/                  schema.sql, seed.js, migrations/
│  ├─ tests/               node:test unit tests
│  ├─ app.js               builds the Express app
│  └─ index.js             starts it (and exports it for Vercel)
├─ client/                 React app
│  └─ src/
│     ├─ api/              axios instance, endpoint helpers, error helpers
│     ├─ context/          AuthContext, ToastContext
│     ├─ hooks/            useApi, useScrollDirection, useDebounced
│     ├─ components/       Navbar, TaskCard, BidList, BidForm, RatingStars, motion/ ...
│     ├─ pages/            one file per route (+ home/ sections)
│     ├─ styles/           tokens.css, base.css, components.css, pages.css
│     └─ utils/            formatting and constants
├─ docs/                   run, deploy and architecture guides
└─ .github/workflows/      CI: tests + client build on every push
```

## Assumptions

* Registering logs you in straight away (the server returns a session).
* Added two small endpoints beyond the brief: `POST /auth/refresh` (silent token renewal, since Supabase tokens last about an hour) and `GET /tasks/mine` (powers the My Tasks page).
* The server starts listening unless the `VERCEL` environment variable is set (the brief suggested `NODE_ENV`; this also works when you run `npm start` in production on Render/Railway).
* Demo users in the seed script use generic names, not the team's names. Edit `server/db/seed.js` to change them.
* Market numbers on the home page come from your pitch deck; all other copy is original.
* Count-up and path-drawing animations are kept at or under 500 ms, as in the brief.
