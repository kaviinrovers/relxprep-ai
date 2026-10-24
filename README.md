# RelxPrep AI

Exam preparation platform: React (Vite) frontend, Express backend, Supabase (Postgres + Auth) database, Groq for AI features.

## Project layout

- `client/` React + Vite + Tailwind frontend (deploy to Vercel)
- `server/` Express API (deploy to Render, see `render.yaml`)
- `supabase/schema.sql` database tables, RLS policies, signup trigger

## 1. Database (Supabase)

1. Create a Supabase project.
2. Open SQL Editor, paste `supabase/schema.sql`, and run it once.
3. From Project Settings -> API copy the Project URL, anon key, and service_role key.

## 2. Backend

```bash
cd server
cp .env.example .env
npm install
npm start
```

Check the API:

- `GET /api/health` confirms the server is up.
- `GET /api/health/db` checks the Supabase connection.

Deploy by creating a Render Blueprint from this repository using `render.yaml`, then set the variables from `server/.env.example`. Set `NODE_ENV=production` and `CORS_ORIGIN` to your Vercel URL.

## 3. Frontend

```bash
cd client
cp .env.example .env
npm install
npm run dev
```

Deploy on Vercel. In Project Settings -> Environment Variables, set:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `VITE_API_URL` to your Render backend URL, without a trailing slash.

Redeploy after changing these values because Vite embeds them at build time.

## Database availability

- Keep the `service_role` key on the backend only; the frontend should use the anon key.
- Monitor `GET /api/health/db` with an uptime checker.
- Supabase free projects can pause after inactivity; resume the project from its dashboard if the health check reports it as unreachable.