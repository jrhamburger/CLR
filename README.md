# CLR
Team project for CSC3100
Team Members: Andy Cai, Jonathan Resendiz

## Project Description

AuxShare (repository name CLR) is a music web app for sharing songs with
friends. Users upload their own audio files, and the app reads each file's
title, artist and cover art. Songs play in a player bar at the bottom of the
screen with a queue, shuffle, repeat and seeking. Search looks through the
user's uploads and through song information from MusicBrainz, though
MusicBrainz results are metadata only and can't be played. Users can also
create named playlists (adding songs to them isn't built yet), see their
listening history, and open collections like "On Repeat" that are built from
what they have played. For the social side, users add and block friends, send
a friend a track with a note, and message each other in real time. The
frontend is React with Vite. A small Express API handles search, collections
and history, and Supabase provides login, the Postgres database and file
storage.

## UI Prototype (TE3)

Canva prototype: https://canva.link/di9vvoy4wss8hv0

Last updated: 2026-10-19

## Documentation

Architecture notes and the class diagram are in [docs/](docs/):

- [Architecture](docs/architecture.md): repository layout, the two packages,
  how data moves, access control, configuration
- [UML class diagram](docs/class-diagram.md)

## TE7: Testing

See [TESTING.md](./TESTING.md) for test setup, commands, and the TDD workflow.

## Access Control (TE6)
These diagrams show how CLR handles authentication and authorization. Supabase
Auth hashes passwords with bcrypt and issues a JWT on sign in; the frontend
stores that token and sends it with every API request. Authorization is enforced
by PostgreSQL Row Level Security rather than backend middleware. The database
checks `auth.uid()` against row ownership on each query, so a client calling the
API directly is filtered the same as one using our UI.

<img width="5985" height="1222" alt="Sequence diagrams for sign up, sign in, and protected endpoint access" src="https://github.com/user-attachments/assets/20fd050d-c0f5-4491-8819-611037dc720a" />

## Development Environment Setup

These steps take a fresh machine to a running frontend and backend.

### 1. What you need first

- Git.
- Node.js 24. That's what CI uses, and the lockfiles need at least 22.13.
  Check with `node -v`. npm comes with Node.
- Access to our Supabase project. The tables, Row Level Security policies,
  SQL functions and storage buckets all live in Supabase, not in this repo,
  so a brand new Supabase project won't work. Ask one of us for the project
  URL, the publishable key and the secret key.
- For the Playwright tests only: a confirmed user account in that project.

### 2. Clone the repo

```bash
git clone https://github.com/jrhamburger/CLR.git
cd CLR
```

### 3. Install dependencies

This repo is not an npm workspace. There are three separate `package.json`
and lockfile pairs, and installing at the root does not install the packages.
Run all three from the repo root:

```bash
npm ci
npm ci --prefix packages/React-frontend
npm ci --prefix packages/Express-backend
```

The first one installs Prettier and ESLint, which the lint scripts need.
`npm ci` installs exactly what each lockfile pins, same as CI.

### 4. Create the environment files

Each package reads its own `.env` file. Both are gitignored. Don't commit
them, since this repo is public.

`packages/Express-backend/.env` (copy `packages/Express-backend/.env.example`,
which has the names):

| Variable | Required | What it is |
| --- | --- | --- |
| `SUPABASE_URL` | yes | The Supabase project URL |
| `SUPABASE_SECRET_KEY` | yes | The Supabase secret key. Server side only, never put it in the frontend |
| `PORT` | no | Port for the API. Defaults to `5000` |
| `FRONTEND_URL` | no | The deployed frontend's address, for CORS. `http://localhost:5173` is always allowed |

`packages/React-frontend/.env` (there's no example file, so create it):

| Variable | Required | What it is |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | yes | The same Supabase project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | yes | The Supabase publishable key (safe to expose) |
| `VITE_API_URL` | yes | Where the backend is. Use `http://localhost:5000` locally. Without it, every backend request fails |

Vite exposes any variable starting with `VITE_` to the browser. Only public
values go in the frontend file.

### 5. Run the app

Open two terminals at the repo root.

```bash
npm --prefix packages/Express-backend run dev
```

```bash
npm --prefix packages/React-frontend run dev
```

The backend runs on http://localhost:5000 and restarts when you save a file.
The frontend runs on http://localhost:5173. Open that and sign up. To check
the backend by itself, go to http://localhost:5000/api/health.

Use `localhost`, not `127.0.0.1`. The backend's CORS setting only allows
`http://localhost:5173`. `vite.config.js` also has a proxy for `/api`, but
the app builds every backend URL from `VITE_API_URL`, so with the setting
above the browser calls the backend directly.

### 6. Lint, test and build

From the repo root:

| Task | Command |
| --- | --- |
| Lint the frontend (ESLint and Prettier) | `npm --prefix packages/React-frontend run lint` |
| Lint the backend (ESLint and Prettier) | `npm --prefix packages/Express-backend run lint` |
| Unit tests (Vitest) | `npm --prefix packages/React-frontend test` |
| Production build | `npm --prefix packages/React-frontend run build` (output goes to `packages/React-frontend/dist/`) |
| Serve the build locally | `npm --prefix packages/React-frontend run preview` |
| Run the backend without auto-restart | `npm --prefix packages/Express-backend start` |

CI (`.github/workflows/ci-testing.yml`) runs both lints, the unit tests and
the frontend build on every push and pull request to `main` or `development`. The backend has
no build step and no tests of its own yet. Code style and branching rules are
in [CONTRIBUTING.md](./CONTRIBUTING.md).

### 7. Playwright tests (optional)

These need both servers running, the test account, and a
`packages/React-frontend/tests/.env.test` file with the variables listed in
[TESTING.md](./TESTING.md). Then:

```bash
cd packages/React-frontend
npx playwright install chromium
npx playwright test --project=chromium --workers=1
```

`playwright.config.js` also sets up Firefox and WebKit. If you leave off
`--project=chromium`, those run too, and you'll need `npx playwright install`
first.
