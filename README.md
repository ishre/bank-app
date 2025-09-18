# Digital Bank - Monorepo

## Prerequisites
- Node 18+
- Docker + Docker Compose
- pnpm (recommended) or npm

## Quick Start (local)
1. Start backend stack:
```
docker compose -f infra/docker-compose.dev.yml up --build
```
This starts Postgres, `auth-service` on 4001, `account-service` on 4002, and `bff` on 4000 with CORS allowing http://localhost:5173.

2. Frontend:
```
cd frontend
npm i
npm run dev
```
Open http://localhost:5173. The dev server proxies `/api` to http://localhost:4000.

## Environment
- `infra/env/*.dev.env` contain example dev envs.
- Set `WEB_ORIGIN` to a comma-separated list of allowed origins for CORS (e.g. `http://localhost:5173,https://your-frontend.vercel.app`).
- BFF service urls:
  - `AUTH_SERVICE_URL` (default `http://localhost:4001`)
  - `ACCOUNT_SERVICE_URL` (default `http://localhost:4002`)

## Deploy
Frontend on Vercel:
- Project root: `frontend/`
- Build command: `npm run build`
- Output dir: `dist`
- Env: `VITE_API_BASE_URL` = public URL of your BFF (e.g. `https://api.yourdomain.com`)

Backend (BFF + services):
- Deploy to a Node host or container platform (Render, Railway, Fly, AWS, etc.).
- Expose BFF publicly (port 4000). Set `WEB_ORIGIN` to include your Vercel domain.
- Set `AUTH_SERVICE_URL` and `ACCOUNT_SERVICE_URL` to reachable URLs for internal services.

Health check:
- BFF: `GET /api/v1/healthz` should return `{ status: 'ok' }`.

