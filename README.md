# Mailflow Scheduler

A production-shaped email scheduling service built with TypeScript, Express, BullMQ, Redis, PostgreSQL, Prisma, React, and Ethereal SMTP.

## Run locally

1. Copy `backend/.env.example` to `backend/.env`.
2. Start infrastructure: `docker compose up -d`.
3. Install packages: `npm install`.
4. Create Prisma tables: `npm run db:push`.
5. Start both apps: `npm run dev`.
6. Open `http://localhost:5173`.

Set `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_CALLBACK_URL` for Google OAuth. Without credentials, the dashboard uses a clearly marked demo identity so the scheduling UI can be exercised locally. Set `ETHEREAL_USER` and `ETHEREAL_PASS` from an Ethereal account; otherwise the backend creates a test account automatically and logs can be inspected with Ethereal's preview URL during development.

## Deploy the frontend to Vercel

Import the repository into Vercel with the project Root Directory set to the repository root. The included `vercel.json` runs the frontend-only root build and serves `frontend/dist`. Set `VITE_API_URL` to the deployed backend URL.

The root `build` and `vercel-build` commands intentionally build only the frontend. Use `npm run build:backend` separately for the API and worker deployment.

Deploy the backend separately to a service that supports a long-running Node worker and provides PostgreSQL and Redis. Set its `FRONTEND_URL` to the Vercel URL and configure the OAuth, SMTP, database, and Redis environment variables there.

## Architecture

The API stores one campaign and one durable email row per recipient in PostgreSQL. Each email receives a deterministic BullMQ `jobId` (`campaignId:index`) and a delayed job whose delay is calculated from its requested send time. Redis persists delayed jobs, so restarting the API or worker does not rebuild the schedule. The worker atomically claims a `SCHEDULED` database row before SMTP delivery and skips `SENT` rows, preventing duplicate sends on retries.

Workers use configurable `WORKER_CONCURRENCY`. A Redis Lua script atomically enforces a shared hourly counter and `MIN_SEND_DELAY_MS` across workers and instances. If quota is exhausted, the job is moved to the next hour; if the spacing gate is busy, it is delayed briefly and retried. No cron process is used. A 1000-recipient campaign becomes 1000 durable delayed jobs and naturally drains according to the configured quota and spacing.

## API

- `POST /api/schedule`: `{ subject, body, recipients: string[], startAt, delayMs, hourlyLimit }`
- `GET /api/emails?status=scheduled|sent`
- `GET /api/me`, `GET /auth/google`, `POST /auth/logout`
- `GET /health`

## Trade-offs

The sample uses one shared SMTP identity for Ethereal because Ethereal is a test provider; production sender routing can be added to the campaign/email model. OAuth callback wiring is intentionally kept minimal for this take-home slice and should be replaced with Passport's full Google strategy plus verified session persistence before production use.
