# Krikbuzz Live

Krikbuzz Live is a mobile-first cricket match centre for following a ball-by-ball score feed and joining the fan conversation around a match. The app brings live match state, commentary, over predictions, match questions, and a points leaderboard together in one interface.

## What it does

- Streams ordered delivery and commentary updates to connected clients over WebSockets, with an HTTP history endpoint for reconnecting clients.
- Shows the score, innings progress, players, and recent deliveries.
- Supports fan accounts, sign-in, and match chat with rate limiting and configurable moderation.
- Lets signed-in fans predict the runs bucket for the next over. Predictions lock when an over starts; scoring awards 10 points for an exact bucket and 3 for an adjacent bucket.
- Answers supported match questions from recorded scorecard data, including current score, top scorer, and boundaries.
- Displays a leaderboard based on points earned through predictions.

## Technology

| Area | Stack |
| --- | --- |
| Client | React 18, Vite, CSS |
| API | Node.js, Express |
| Database | MongoDB with Mongoose |
| Live updates | WebSocket using `ws` |
| Authentication | JSON Web Tokens (`jsonwebtoken`) and `bcryptjs` password hashing |
| Optional AI integration | Google Gemini API for commentary generation and chat moderation |
| Development | `concurrently`, `nodemon` |

## Project structure

```text
src/
  main.jsx       React application and match-centre UI
  styles.css     Responsive application styles
server/
  index.js       Express API, MongoDB models, WebSocket server, and match processing
vite.config.js   Vite client configuration and local API/WebSocket proxies
.env.example    Local environment variable template
```

## Getting started

### Requirements

- Node.js 18 or newer
- MongoDB running locally, or a MongoDB connection string

### Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a local environment file from the template:

   ```bash
   cp .env.example .env
   ```

   On Windows PowerShell, use `Copy-Item .env.example .env` instead. Set a private `JWT_SECRET`. Set `MONGO_URI` if MongoDB is not available at the default local address. `GEMINI_API_KEY` is optional.

3. Start the API and Vite development server:

   ```bash
   npm run dev
   ```

4. Open [http://localhost:5173](http://localhost:5173). The Express API listens on port `4000` by default; Vite proxies `/api` and `/ws` to it.

## Configuration

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | Express server port | `4000` |
| `MONGO_URI` | MongoDB connection URI | `mongodb://127.0.0.1:27017/krikbuzz-live` |
| `JWT_SECRET` | Secret used to sign authentication tokens | Set this in `.env` |
| `GEMINI_API_KEY` | Enables Gemini-generated commentary and chat moderation | Not set (built-in fallback behavior is used) |
| `ADMIN_EMAILS` | Comma-separated email addresses that receive the admin role at signup | Not set |
| `BALL_INTERVAL_MS` | Interval between generated deliveries; values below 500 ms are clamped to 500 ms | `2500` |

Never commit `.env` or real credentials. `.env.example` contains placeholders for local setup.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the API and Vite development server together |
| `npm run dev:server` | Starts the API with automatic restart via Nodemon |
| `npm run dev:client` | Starts the Vite development server |
| `npm run build` | Builds the client into `dist/` |
| `npm start` | Starts the API server (serves `dist/` when a client build is present) |

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Health check |
| `POST` | `/api/auth/signup` | Create a fan account (or an admin account for an email in `ADMIN_EMAILS`) |
| `POST` | `/api/auth/login` | Sign in |
| `GET` | `/api/matches` | List match state |
| `GET` | `/api/matches/:id/balls?since=<seq>` | Fetch deliveries after a sequence number |
| `GET`, `POST` | `/api/matches/:id/chat` | Read recent chat or send a message (sending requires authentication) |
| `POST` | `/api/matches/:id/ask` | Ask a supported question about recorded match data |
| `POST` | `/api/matches/:id/predictions` | Submit an authenticated over-runs prediction |
| `GET` | `/api/matches/:id/leaderboard` | Get the points leaderboard |
| `POST` | `/api/matches/:id/simulate` | Add a delivery (admin only) |

Connect to `/ws?matchId=<id>&since=<seq>` for ordered `ball` events, asynchronous `commentary` updates, and `chat` messages. The `since` parameter allows the client to resume from its most recently received delivery.


