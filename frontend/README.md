# Frontend (Vite + React)

## Local development

- Install deps: `npm i` (or `pnpm i`)
- Start backend stack (from repo root): `docker compose -f infra/docker-compose.dev.yml up --build`
- Start Vite dev server:
  - In `frontend/`, run: `npm run dev`
  - The app runs on http://localhost:5173 and proxies `/api` to http://localhost:4000

No env is required locally thanks to the dev proxy.

## Environment variables

- `VITE_API_BASE_URL` (optional): base URL for API calls. Leave empty for local dev with proxy. For Vercel, set it to your BFF public URL, e.g. `https://bank-bff.example.com`.

## Build

- `npm run build` creates static assets in `dist/`.

## Deploy on Vercel

- This folder contains `vercel.json` configured for a static build.
- Set `VITE_API_BASE_URL` in Vercel Project Settings → Environment Variables.
- Framework preset: Other; Build Command: `npm run build`; Output dir: `dist`.
- Ensure your backend (BFF) is reachable from the Vercel domain and includes that domain in `WEB_ORIGIN` (comma-separated) env.
