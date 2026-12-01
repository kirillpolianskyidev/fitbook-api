# FitBook API

Backend for **FitBook**, a mobile app for booking personal and group trainings with coaches.
Node.js 22 + Express 5 + TypeScript + MongoDB (Mongoose) + Socket.IO.

- Clients: find coaches (city/state, specialization), see profiles and prices, book individual trainings (single,
  recurring series, one free trial per email) or join group sessions, mock payment, cancellation by the coach's
  policy, shared notes before/after a training, chat, device calendar export.
- Coaches: profile, training types and prices (individual / group with capacity), weekly availability and days off,
  cancellation policy, group sessions (with weekly repeat), work calendar with participants, clients, chat.

Specification: [`docs/SPEC.md`](docs/SPEC.md). Contract for the mobile app: [`docs/API_CONTRACT.md`](docs/API_CONTRACT.md).
Interactive docs while the server runs: http://localhost:3000/docs.

## Requirements

- Node.js 22+ (`node -v`)
- MongoDB running locally on `127.0.0.1:27017` (`mongosh --quiet --eval "db.version()"`)
  - Homebrew: `brew services start mongodb-community`
- Optional: Docker for Mailpit (to see sign-in / sign-up codes and password-reset emails)

## Setup

```bash
npm install
cp .env.example .env
# put two long random secrets into .env:
sed -i '' "s/change-me-to-a-long-random-string/$(openssl rand -hex 32)/; s/change-me-to-another-long-random-string/$(openssl rand -hex 32)/" .env

npm run seed:reset     # creates the "fitbook" database with demo data
npm run dev            # http://localhost:3000  (docs: /docs)
```

Optional Mailpit (code emails appear at http://localhost:8025):

```bash
docker run -d --name mailpit -p 8025:8025 -p 1025:1025 axllent/mailpit
```

Without Mailpit the email (with the code) is printed in the server log. Outside production every email code is
also logged.

### Real email delivery (Brevo, free)

Set in `.env` (login and SMTP key from Brevo -> SMTP & API -> SMTP; `MAIL_FROM` must be a sender verified in Brevo):

```
SMTP_HOST=smtp-relay.brevo.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=xxxxxxx@smtp-brevo.com
SMTP_PASS=<SMTP key>
MAIL_FROM="FitBook <you@example.com>"
```

Without `SMTP_USER` emails go to the local Mailpit. Production refuses to start without a real SMTP service.

### Email codes (sign up and every password sign-in)

`POST /auth/register` and `POST /auth/login` return `{ verification }` and email a 6-digit code; tokens come from
`POST /auth/verify { verificationId, code }`. For demo / e2e runs set `AUTH_DEV_FIXED_CODE=000000` in `.env`: the code
`000000` is then accepted as well (ignored when `NODE_ENV=production`). Google / Apple sign-in, refresh, password
reset and password change do not ask for a code.

Existing users count as verified: the server runs an idempotent migration on start that sets `emailVerifiedAt`
for every user created before this feature (also available as `npm run migrate`).

## Demo accounts

Password for all: `Password123!`. Every password sign-in also asks for the emailed code (or `000000` with
`AUTH_DEV_FIXED_CODE=000000`).

| Email                   | Who                                                                                                    |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| `coach@fitbook.dev`     | Alex Carter, coach in Chicago: full schedule, group classes, clients, chats                            |
| `client@fitbook.dev`    | Jamie Lee, client in Chicago: trial used, Tue/Thu series, notes, chats, pending and cancelled bookings |
| `newclient@fitbook.dev` | Riley Chen, client with the free trial still available                                                 |
| `newcoach@fitbook.dev`  | Taylor Morgan, coach with an incomplete, unpublished profile                                           |

Seed data: 10 published coaches (8 in Chicago, 1 in New York, 1 in Miami), 20 clients, ~6 weeks of past and
~3 weeks of upcoming trainings, notes, chats. Dates are generated relative to "now", so reseed any time to get a
fresh-looking demo: `npm run seed:reset`.

## Scripts

| Script                                | What it does                                                                                 |
| ------------------------------------- | -------------------------------------------------------------------------------------------- |
| `npm run dev`                         | Start with reload (tsx watch)                                                                |
| `npm run build` / `npm start`         | Compile to `dist/` and run                                                                   |
| `npm test`                            | Integration tests (Vitest + supertest) on the `fitbook_test` database                        |
| `npm run validate`                    | typecheck + lint + format check + tests                                                      |
| `npm run seed` / `npm run seed:reset` | Seed an empty database / drop and recreate the demo data                                     |
| `npm run migrate`                     | Run data migrations (also run automatically on server start)                                 |
| `npm run smoke`                       | End-to-end checks against the seeded database (creates a few records - reseed afterwards)    |
| `npm run openapi`                     | Write `docs/openapi.json`                                                                    |
| `npm run contract`                    | Rebuild `docs/API_CONTRACT.md` (run `npm run smoke -- --examples` first to refresh examples) |

## Mobile app connection

| App runs on      | Base URL                                                     |
| ---------------- | ------------------------------------------------------------ |
| iOS Simulator    | `http://localhost:3000/api/v1`                               |
| Android Emulator | `http://10.0.2.2:3000/api/v1`                                |
| Real device      | `http://<mac-lan-ip>:3000/api/v1` (`ipconfig getifaddr en0`) |

Google / Apple sign-in need `GOOGLE_CLIENT_IDS` / `APPLE_BUNDLE_ID` in `.env`; everything else works without them.

## Running FitBook locally (my Mac)

Two repositories, both in `~/Documents/Projects`:

| What       | Folder                                         | GitHub                                                            |
| ---------- | ---------------------------------------------- | ----------------------------------------------------------------- |
| Backend    | `/Users/kirill/Documents/Projects/fitbook-api` | [fitbook-api](https://github.com/kirillpolianskyidev/fitbook-api) |
| Mobile app | `/Users/kirill/Documents/Projects/fitbook-app` | [fitbook-app](https://github.com/kirillpolianskyidev/fitbook-app) |

Start order: MongoDB → backend → Metro → app. Use a separate terminal tab for the backend and for Metro.

### 1. MongoDB (Homebrew service)

It normally starts with the Mac. Check and start if needed:

```bash
brew services list | grep mongodb
brew services start mongodb-community
```

### 2. Backend (terminal tab 1)

```bash
cd /Users/kirill/Documents/Projects/fitbook-api
npm install                # only after pulling new dependencies
npm run dev                # http://localhost:3000, API docs at http://localhost:3000/docs
```

Check: `curl http://localhost:3000/api/v1/health` returns `200`.

Fresh demo data (dates are generated relative to today, run it before a demo):

```bash
cd /Users/kirill/Documents/Projects/fitbook-api
npm run seed:reset
```

Sign-in codes: `.env` has `AUTH_DEV_FIXED_CODE`, so the email code is always `000000` locally. Demo password for all
accounts: `Password123!` (see [Demo accounts](#demo-accounts)).

If sign-in fails with `EMAIL_DELIVERY_FAILED` (Brevo SMTP is not reachable, for example with the work VPN on), run the
backend without SMTP for this run only; emails are then printed to the server log and `.env` stays unchanged:

```bash
cd /Users/kirill/Documents/Projects/fitbook-api
SMTP_USER= SMTP_PASS= SMTP_HOST=127.0.0.1 SMTP_PORT=1025 npm run dev
```

### 3. Metro (terminal tab 2)

```bash
cd /Users/kirill/Documents/Projects/fitbook-app
npm start
```

After a dependency change or strange bundling errors: `npm start -- --reset-cache`.

### 4. App on the iOS simulator

```bash
cd /Users/kirill/Documents/Projects/fitbook-app
npm run ios
```

Needed only once and after native dependency changes (new library, version bump):

```bash
cd /Users/kirill/Documents/Projects/fitbook-app/ios
LANG=en_US.UTF-8 bundle exec pod install
```

If the app is already installed on the simulator and only JS changed, Metro alone is enough: open the app on the
simulator.

### Stopping

`Ctrl+C` in the backend tab and in the Metro tab. If a port is still busy:

```bash
lsof -nP -iTCP:3000 -iTCP:8081 -sTCP:LISTEN
kill <PID>
```

MongoDB can keep running (`brew services stop mongodb-community` to stop it).

### Dependencies: npm only

Both repositories use **npm** (`package-lock.json`). Never run `yarn` here: it ignores the lock file and installs other
versions than the locked ones (in the app this breaks the native iOS build at start). If it happened in the app:

```bash
cd /Users/kirill/Documents/Projects/fitbook-app
rm -f yarn.lock
npm ci
npm start -- --reset-cache
```

## Project structure

```
src/
  app.ts, server.ts          Express app (used by tests) and HTTP + Socket.IO server with background jobs
  config/env.ts              zod-validated environment
  lib/                       route() helper (auth, validation, OpenAPI), errors, jwt, slots, time, mailer
  models/                    Mongoose models
  modules/<area>/            routes + service + schemas per area (auth, users, coaches, sessionTypes,
                             availability, sessions, bookings, notes, chat)
  realtime/socket.ts         Socket.IO auth, rooms and chat events
  jobs/                      release unpaid bookings (every minute), complete past sessions (every 10 minutes)
  seed/                      demo data and seed script
  scripts/                   smoke test, OpenAPI and contract generators
tests/                       integration tests
docs/                        SPEC.md, API_CONTRACT.md, openapi.json, examples.json
```

Every endpoint is declared once with `route()`: auth level and role, zod schemas for body/query/params/response,
and documented error codes. The same declaration validates requests, strips and checks responses, and generates
the OpenAPI document, so the docs cannot drift from the code.

## Implementation notes

- **No double booking without transactions.** Each scheduled session reserves its 30-minute blocks in `slotlocks`
  (unique `coachId + slotStart`), and each group seat is a document in `seatlocks` (unique `sessionId + seat` and
  `sessionId + clientId`). Works on a standalone local MongoDB, which has no multi-document transactions.
- **One free trial per email**: `trialclaims` has a unique canonical email (lowercase, `+tag` removed, Gmail dots
  removed), so aliases and other login methods cannot get a second trial.
- **Time zones**: availability is local to the coach (`homeArea.timezone`); slots are computed with Luxon and tested
  across the DST change in Chicago. All API dates are UTC.
- **Refresh tokens rotate**; reusing an old one revokes the whole session family.
- **Email codes**: 6 digits from a CSPRNG, stored as HMAC-SHA256 bound to the verification id, constant-time compare,
  single use (atomic), 5 attempts per code, 5 resends, 60 s resend cooldown, 10 min per code, 30 min per
  verification. Attempt counting is atomic, so parallel guesses cannot exceed the limit. An unverified password
  account is not "taken" and is discarded when the real owner signs in with Google / Apple.
- Deviations from SPEC.md: Vitest instead of Jest (same API, native ESM/TypeScript); `bcryptjs` (pure JS, no
  native build); MongoDB URL uses `127.0.0.1` instead of `localhost` (on macOS `localhost` may resolve to IPv6,
  which MongoDB does not listen on by default); unpaid (`pending_payment`) bookings can be cancelled any time before
  the start, the coach's free-cancellation window applies to confirmed bookings.
