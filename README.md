# RelxPrep AI

Exam preparation platform: React (Vite) frontend, Express backend, Supabase (Postgres + Auth) database, and Google Gemini for AI features.

## Project layout

- `client/` — React + Vite + Tailwind frontend (deploy to Vercel).
- `server/` — Express API (deploy to Render using `render.yaml`).
- `supabase/schema.sql` — database tables, RLS policies, and signup trigger.

## 1. Database (Supabase)

1. Create a Supabase project.
2. Open SQL Editor, paste `supabase/schema.sql`, and run it once.
3. From Project Settings → API, copy the Project URL, anon key, and service role key.

## 2. Backend

```bash
cd server
cp .env.example .env
npm install
npm start
```

Fill in the required values in `server/.env`.
Set `GEMINI_API_KEY` from Google AI Studio; `GEMINI_MODEL` is optional and defaults to `gemini-3.5-flash-lite`.

Check the API:

- `GET /api/health` — confirms the server is running.
- `GET /api/health/db` — checks the Supabase connection and reports its status.

Deploy by creating a Render Blueprint from this repository using `render.yaml`. Set the environment variables listed in `server/.env.example`. Set `NODE_ENV=production` and `CORS_ORIGIN` to your Vercel frontend URL.

## 3. Frontend

```bash
cd client
cp .env.example .env
npm install
npm run dev
```

Configure these environment variables in `client/.env`:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `VITE_API_URL` — your Render backend URL, without a trailing slash.

Deploy on Vercel. The root `vercel.json` configures the frontend build from `client/`. In Vercel → Project Settings → Environment Variables, set the same three variables and redeploy, because Vite embeds them at build time.

## Database connection health

- Keep the `service_role` key on the backend only; the frontend must use the anon key.
- Monitor `GET /api/health/db` with an uptime checker.
- Supabase free projects may pause after inactivity. If the health check reports that the database is unreachable, check the project status in the Supabase dashboard and resume it if needed.