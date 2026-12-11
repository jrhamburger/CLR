# Architecture

Last updated: 2026-12-10

AuxShare is a React single-page app. Most of what it does goes straight from
the browser to Supabase. A small Express API covers the few jobs that need a
server key or an outside API. This page describes the code as it is on the
date above.

## Repository layout

```text
CLR/
  package.json, package-lock.json    Shared dev tools only (Prettier, ESLint 9)
  .prettierrc                        Formatting rules for both packages
  .github/workflows/ci-testing.yml   CI: install, lint, unit tests, frontend build
  packages/
    React-frontend/                  npm package "react-frontend"
    Express-backend/                 npm package "express-backend"
  docs/                              This documentation
  TESTING.md                         How to run the tests
  CONTRIBUTING.md                    Branching and code style
```

This is not an npm workspace. The root `package.json` has no `workspaces`
field, and the root, the frontend and the backend each have their own
lockfile. Each one gets installed on its own. The root install matters
because both lint scripts call the root's Prettier, and the backend lint also
uses the root's ESLint.

## Frontend: `packages/React-frontend`

Entry: `index.html` loads `src/main.jsx`, which renders `src/App.jsx`.

Main libraries: React 19, Vite 8, `@supabase/supabase-js`, `music-metadata`
(reads tags and cover art from uploaded files in the browser),
`framer-motion` and `@phosphor-icons/react`. Tests use Vitest and Playwright.

There is no router. `App.jsx` keeps the current screen in state and renders
the matching component. Screen names live in `src/constants/screens.js`, and
`assertValidScreen` throws if code asks for a screen that isn't listed.
Playback state (queue, order, shuffle, repeat) also lives in `App.jsx` and
gets passed down as props.

| Folder | What goes in it |
| --- | --- |
| `src/components/` | One React component per `.jsx` file, PascalCase, default export. Screens like `Home` and `Socials`, and smaller pieces like `MiniPlayer` and `QueueList` |
| `src/lib/` | Data access. `supabase.js` creates the browser's Supabase client and `api.js` exports the backend base URL. `libraryApi.js` and `listeningHistoryApi.js` call the backend. `fileuploading.js`, `recordHistory.js` and `socials.js` query Supabase directly |
| `src/utils/` | Plain functions with their unit tests beside them (`playback.js`, `playback.test.js`) |
| `src/constants/` | Fixed values, currently `SCREENS` |
| `src/styles/` | One CSS file per feature, imported by the component that uses it. `src/index.css` and `styles/fonts.css` apply everywhere |
| `tests/` | Playwright tests and helpers. They sit outside `src/` so Vitest skips them |

`Search.jsx` and `Collections.jsx` call the backend with `fetch` inline
instead of going through `lib/`.

Songs play in `MiniPlayer`, the bar at the bottom of the screen. The Player
screen (`MusicPlayer.jsx`) only shows the upload button right now. Its
playback branch needs a `signedIn` prop that `App.jsx` never passes, so that
branch never renders. The Now Playing panel has a Lyrics section, but it only
shows placeholder text. Nothing fetches lyrics.

## Backend: `packages/Express-backend`

Entry: `src/server.js`, started with `npm start` or `npm run dev`. It uses
Express 5, `cors`, `dotenv` and `@supabase/supabase-js`, written as ES
modules.

| Path | What it does |
| --- | --- |
| `src/server.js` | Creates the app, sets up CORS and JSON parsing, mounts the routers, adds `/api/health` |
| `src/routes/` | One router per feature |
| `src/middleware/requireAuth.js` | Checks the caller's Supabase access token |
| `src/services/` | Query and business logic for each route |
| `src/lib/supabase.js` | The backend's Supabase client |

## How the pieces connect

```mermaid
flowchart LR
  Browser["React app<br/>packages/React-frontend"]
  API["Express API<br/>packages/Express-backend"]
  subgraph Supabase
    Auth["Auth"]
    DB["Postgres with RLS<br/>(PostgREST)"]
    Storage["Storage<br/>audio-files, cover-art"]
    RT["Realtime"]
  end
  MB["MusicBrainz API"]
  CAA["Cover Art Archive"]

  Browser -- "publishable key + user JWT" --> Auth
  Browser -- "publishable key + user JWT" --> DB
  Browser -- "file uploads" --> Storage
  Browser -- "new messages" --> RT
  Browser -- "Bearer user JWT" --> API
  API -- "check JWT" --> Auth
  API -- "secret key" --> DB
  API -- "signed URLs" --> Storage
  API -- "recording search" --> MB
  Browser -- "audio via signed URL" --> Storage
  Browser -- "cover images" --> CAA
```

## Path 1: browser straight to Supabase

`src/lib/supabase.js` creates the client with the publishable key, which is
public. Once a user signs in, supabase-js sends their access token with every
request, so the database knows who is asking.

| Feature | What it calls | Where |
| --- | --- | --- |
| Sign up, sign in, sign out | `auth.signUp` (saves `user_name` in user metadata), `auth.signInWithPassword`, `auth.signOut`, `auth.getSession`, `auth.onAuthStateChange`. Signing in with a username first calls the RPC `email_for_username` | `components/SignUp.jsx`, `components/SignIn.jsx`, `App.jsx` |
| Uploading songs | Uploads to the `audio-files` and `cover-art` buckets, then inserts into `tracks` and `user_tracks`. If a later step fails, earlier steps are undone | `lib/fileuploading.js` |
| Recording a play | Inserts into `listening_hist` | `lib/recordHistory.js`, called from `components/MiniPlayer.jsx` |
| Playlists | Select, insert and delete on `playlists`. Playlists have a name and a public flag. There is no way to add songs to one yet | `components/Playlists.jsx`, `components/PlaylistDetail.jsx` |
| Friends and blocking | `friend`, `blocked` and `users` tables, plus the RPCs `accept_friend_request`, `deny_friend_request`, `remove_friend` and `block_user` | `lib/socials.js`, `components/Socials.jsx` |
| Sharing a track | Insert, select and delete on `shared_tracks`. Saving a shared track inserts into `user_tracks` | `lib/socials.js`, `components/ShareTrackDialog.jsx` |
| Messages | Select and insert on `messages`, plus a Realtime subscription to new rows sent to the current user | `lib/socials.js`, `components/Chats.jsx`, `components/ChatConversation.jsx` |
| Home greeting | Reads `user_name` from `users` | `components/Home.jsx` |

## Path 2: browser through the Express API

The frontend sends the user's access token as `Authorization: Bearer <token>`.
`requireAuth` passes it to `supabase.auth.getUser`. A missing or bad token
gets a 401. Otherwise the user goes on `req.user` and the route runs.

| Route | Auth | What it does | Called from |
| --- | --- | --- | --- |
| `GET /api/catalog/search?q=` | yes | Searches the user's own uploads and the cached MusicBrainz rows in `tracks`. If the cache has nothing, it asks MusicBrainz and saves the results. Uploads come back with signed URLs. MusicBrainz results have no audio | `components/Search.jsx` |
| `GET /api/library/tracks` | yes | Tracks the user uploaded (`tracks.owner_id`), with signed audio and cover URLs. Tracks saved from a share are in `user_tracks` and don't show up here | `components/Home.jsx` via `lib/libraryApi.js` |
| `GET /api/listening-history/tracks` | yes | The user's 50 most recent plays, uploaded tracks only, with signed URLs | `components/ListeningHistory.jsx` via `lib/listeningHistoryApi.js` |
| `GET /api/collections` | yes | Builds up to five collections from the last 100 plays: On Repeat, an artist deep dive, a favorite genre, Explore Your Sound and Rediscovered Tracks. Explore Your Sound runs a catalog search, so it can call MusicBrainz. Collections are computed on each request and never saved | `components/Collections.jsx` |
| `GET /api/health`, `GET /` | no | Returns a status message | nothing in the app |

The backend's Supabase client uses `SUPABASE_SECRET_KEY` and doesn't pass the
user's token along. Signed Storage URLs last an hour.
`services/signedTrackUrlService.js` caches them in memory for 55 minutes, per
server process.

## Access control

Supabase Auth handles passwords and issues the JWT on both paths.

On the direct path, Row Level Security policies in Postgres decide what each
user can read and write. The browser only ever has the publishable key, so
every query is checked against the signed-in user. The Access Control (TE6)
section of the main README covers this with sequence diagrams.

The Express path works differently. `requireAuth` confirms the caller is
signed in. Each query then limits itself to that user with filters like
`.eq("owner_id", req.user.id)`. Supabase secret keys skip RLS, so on this
path those filters are what keep one user from seeing another user's data.

The RLS policies, Storage policies and RPC functions are set up in the
Supabase project. They are not in this repository.

## Outside services

| Service | What for | Called from |
| --- | --- | --- |
| Supabase | Auth, Postgres (through PostgREST), Storage, Realtime | The browser with the publishable key, and the backend with the secret key |
| MusicBrainz API | Song metadata when catalog search misses the cache | Backend only, `services/musicCatalogService.js` |
| Cover Art Archive | Album covers for MusicBrainz tracks | The backend builds the URLs and the browser loads the images |

## Development vs. production

| Setting | Development | Production |
| --- | --- | --- |
| Backend URL used by the frontend | `VITE_API_URL=http://localhost:5000` in `packages/React-frontend/.env` | `VITE_API_URL` set to the deployed backend when building. Vite bakes `VITE_` values into the bundle |
| Vite dev proxy | `vite.config.js` forwards relative `/api` requests to `http://localhost:5000`. Every backend URL in the app starts with `VITE_API_URL`, so the proxy only kicks in if that variable is empty | Not used. The proxy is part of the dev server |
| CORS | `http://localhost:5173` is always allowed | `FRONTEND_URL` is allowed too |
| Backend port | 5000 unless `PORT` is set | Whatever `PORT` the host sets |
| Supabase settings | Each package's `.env` file | The hosting provider's environment settings |

The repository has no deployment files (no Dockerfile or host config).

## Known gaps

- `packages/React-frontend/.github/workflows/playwright.yml` never runs.
  GitHub only reads workflows from the `.github/` folder at the repo root.
- The database schema, migrations, policies and RPC functions are not
  version-controlled here.
