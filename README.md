# Subscribe Block

A daily reminder app built around "blocks". A block is a topic you want a little of every day: a Thirukkural couplet, a Japanese word, a stoic quote, a coding tip. Each day the block gets a new "card" written by an AI, and everyone subscribed to the block sees it in the mobile app.

> **Status: work in progress.** The backend API and the mobile app screens are built, but the pieces aren't connected end to end yet. See [Current status](#current-status) before you try to run it.

## How it's meant to work

1. You create a block by describing it in plain words, for example "one Japanese N5 word a day with its reading and an example sentence".
2. The backend asks an LLM (Groq, `llama-3.3-70b-versatile`) to turn that description into a reusable prompt template and a JSON shape for the cards.
3. Every day an **n8n** workflow calls the backend's internal API: it asks which blocks need a card for tomorrow, then asks the backend to generate one card per block. The last 30 cards are sent along so the AI doesn't repeat itself.
4. People subscribe to public blocks and open the app to see today's card, mark it as seen, and look back through their history.

```
Mobile app (Expo)  ──►  Express API  ──►  MongoDB
                            ▲   │
          n8n (daily) ──────┘   └──►  Groq API (generates prompt templates and cards)
```

## Current status

**Working**

- **Backend API** (Express 5 + MongoDB), with Helmet, rate limiting and request validation
  - Register and log in with JWT
  - Create, edit and delete blocks; AI blocks get their prompt template from Groq
  - Public / private blocks, subscribe and unsubscribe
  - Today's card for a block, mark a card as viewed, card history
  - Add cards by hand (for non-AI blocks)
  - Internal API for the daily job, protected by an `x-api-key` header
- **Mobile app** (Expo Router + NativeWind): log in, sign up, Home (your blocks), Explore (public blocks), History, and a block page with today's card

**Not connected yet / not finished**

- **The hosted backend is offline.** The app points at `https://subscribe-block-n8n.onrender.com/api` (hardcoded in `frontend-app/constants/api.js`), which no longer responds. To run it you need your own backend and to change that address.
- **The n8n workflow isn't in this repo.** Without it, no cards are generated automatically. You can recreate it from the steps below, or call the internal endpoint yourself.
- **Push notifications are planned but not built.** The API can store a device's push token (`PATCH /api/auth/push-token`), but nothing sends a notification yet and the app doesn't ask for one.
- No automated tests yet.

## Running it yourself

You need Node.js 20+, MongoDB (local or Atlas), a free [Groq](https://console.groq.com) API key, and the **Expo Go** app on your phone (or an Android/iOS emulator).

### 1. Backend

```bash
git clone https://github.com/balankdharan/subscribe-block-n8n.git
cd subscribe-block-n8n/backend
npm install
cp .env.example .env
```

Fill in `backend/.env`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/subscribe-block
JWT_SECRET=change-me-to-a-long-random-string
JWT_EXPIRES_IN=7d
GROQ_API_KEY=your-groq-api-key
INTERNAL_API_KEY=any-long-random-string-shared-with-n8n
NODE_ENV=development
```

Then start it:

```bash
npm run dev
```

The API runs on `http://localhost:5000/api`.

### 2. Mobile app

Point the app at your backend. Edit `frontend-app/constants/api.js`:

```js
// Use your computer's local IP (not localhost) so the phone can reach it
export const API_URL = "http://192.168.1.10:5000/api";
```

Then:

```bash
cd ../frontend-app
npm install
npx expo start
```

Scan the QR code with Expo Go. Your phone and computer need to be on the same Wi-Fi.

### 3. Daily cards (n8n)

Create a workflow in [n8n](https://n8n.io) (self-hosted or cloud) with these nodes:

1. **Schedule Trigger**: once a day, for example 23:00.
2. **HTTP Request**: `GET {API_URL}/internal/blocks/active` with header `x-api-key: {INTERNAL_API_KEY}`. Returns the AI blocks that don't have a card for tomorrow yet.
3. **Split Out**: one item per block.
4. **HTTP Request**: `POST {API_URL}/internal/cards/generate` with the same header and JSON body `{ "blockId": "{{ $json._id }}" }`.

To test without n8n, generate tomorrow's card for one block by hand:

```bash
curl -X POST http://localhost:5000/api/internal/cards/generate \
  -H "x-api-key: YOUR_INTERNAL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"blockId": "BLOCK_ID"}'
```

## API

| Area | Routes |
|---|---|
| Auth | `POST /api/auth/register`, `POST /api/auth/login`, `PATCH /api/auth/push-token` |
| Blocks | `GET /api/blocks` (public), `GET /api/blocks/mine`, `GET /api/blocks/subscribed`, `GET /api/blocks/:id`, `POST /api/blocks`, `PATCH /api/blocks/:id`, `DELETE /api/blocks/:id`, `POST/DELETE /api/blocks/:id/subscribe` |
| Cards | `POST /api/cards`, `GET /api/cards/history`, `GET /api/cards/today/:blockId`, `POST /api/cards/:cardId/view` |
| Internal (n8n) | `GET /api/internal/blocks/active`, `GET /api/internal/cards/recent/:blockId`, `POST /api/internal/cards/generate` |

## Tech

- **Backend:** Node.js, Express 5, MongoDB with Mongoose, JWT, express-validator, Helmet, express-rate-limit
- **AI:** Groq API (Llama 3.3 70B)
- **Automation:** n8n
- **Mobile:** Expo (React Native), Expo Router, NativeWind, Zustand, Axios

## Project structure

```
backend/
  server.js        Express app
  config/          MongoDB connection and the Groq client (prompt + card generation)
  controllers/     Auth, blocks and cards
  models/          User, Block, Card, UserCardView
  routes/          Public API and the internal API used by n8n
  middleware/      JWT auth, internal API key, error handler
frontend-app/
  app/(auth)/      Login and sign-up screens
  app/(tabs)/      Home, Explore and History tabs
  app/block/[id]   Block page with today's card
  constants/api.js Backend address
  store/           Auth state (Zustand)
```

## What's next

- Rebuild and commit the n8n workflow (or add a built-in daily scheduler)
- Read the API address from an environment variable instead of a hardcoded URL
- Send daily push notifications with Expo
- Redeploy the backend
