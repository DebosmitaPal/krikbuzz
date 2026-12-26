# Krikbuzz Live

A mobile-first MERN match centre with an Express/Mongoose API, MongoDB persistence, and a native WebSocket live feed.

## Run locally

1. Install Node.js 18+ and MongoDB Community (or use a MongoDB connection string).
2. Copy `.env.example` to `.env`; set `JWT_SECRET`, and optionally `MONGO_URI`, `GEMINI_API_KEY`, and `ADMIN_EMAILS` (comma-separated admin email addresses).
3. Run `npm install`, then `npm run dev`.
4. Open `http://localhost:5173`. The API is on port 4000 and Vite proxies `/api` and `/ws`.

The `demo` match is explicitly fictional (Mumbai Meteors vs Delhi Dynamos) and begins simulating deliveries automatically every 2.5 seconds. Its scores, players, and commentary are generated demo data, not real fixtures or results. Set `BALL_INTERVAL_MS` to adjust the interval (minimum 500 ms). Without a Gemini key the app uses deterministic, ball-data-only commentary and a conservative local chat abuse filter. Gemini powers commentary and chat moderation when configured.

## API

- `GET /api/health`
- `POST /api/auth/signup`, `POST /api/auth/login`
- `GET /api/matches`, `GET /api/matches/:id/balls?since=<seq>`
- WebSocket `/ws?matchId=demo&since=<seq>`; receives ordered `{type:"ball",seq,...}` events and async commentary updates.
- `POST /api/matches/:id/predictions`, `GET /api/matches/:id/leaderboard`
- `GET /api/matches/:id/chat`, `POST /api/matches/:id/chat`, `POST /api/matches/:id/ask`
- `POST /api/matches/:id/simulate` (admin role only)

Set `ADMIN_EMAILS` before creating an account to grant admin role to those email addresses. All other accounts are fans. Predictions are locked as soon as an over begins and score 10 points for the exact runs bucket or 3 for an adjacent bucket when the over ends.
