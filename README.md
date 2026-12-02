# SWAD AI — Text AI Chatting Platform

SWAD AI (ছোয়াদ এআই) is a text-based AI chatting platform tailored for Bengali and English users, built around the original SWAD AI single-file frontend (`public/index.html`) and a lightweight, secure Express + TypeScript backend (`server.ts`) powered by the Google Gemini API (`@google/genai`).

- **Founder:** Saiyed Muhammad Swad
- **Tagline:** Your Intelligence. Your Creativity. One Platform.

## Project Structure

- `public/index.html` — The preserved SWAD AI UI with minimal integration edits connecting chat send and regenerate to `POST /api/chat`.
- `server.ts` — Stateless Express backend serving `public/index.html`, enforcing validation, rate limits, security headers (Helmet CSP), same-origin CORS, and server-side Gemini API calls.
- `.env.example` — Template of environment variables (placeholders only).
- `.gitignore` — Excludes `.env*`, `node_modules/`, `dist/`, etc.
- `package.json` — Scripts and dependencies (`Node.js >= 22`).

## Prerequisites

- **Node.js 22 or newer** (supports running `node server.ts` directly).
- A valid **Gemini API key** belonging to your existing Google AI project:
  - Project Name: `projects/170455371620`
  - Project Number: `170455371620`
  - Project ID: `gen-lang-client-0498515814`

> Note: Project Name, Number, and ID are identifiers—not API keys. Create or manage your Gemini API key in Google AI Studio (`https://aistudio.google.com`) under **Dashboard > API Keys** for that project, restricted to the Gemini API.

## Local Installation & Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a local `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```

3. Edit `.env` and set your real server-side credentials:
   - `GEMINI_API_KEY` — Your Gemini API key from the existing project above.
   - `GEMINI_MODEL` — Defaults to `gemini-4-hydrogen` (or another valid model name supported by your key).
   - Optional: adjust `CHAT_RATE_LIMIT_PER_MINUTE`, `CHAT_RATE_LIMIT_PER_DAY`, `MAX_MESSAGES_PER_REQUEST`, `MAX_CHARS_PER_MESSAGE`, `GEMINI_MAX_OUTPUT_TOKENS`, `GEMINI_THINKING_LEVEL`, or `ALLOWED_ORIGINS`.

## Running Locally

- **Development mode:**
  ```bash
  npm run dev
  ```
- **Production mode:**
  ```bash
  npm start
  ```

Open `http://localhost:3000` in your browser.

## API Endpoints

- `GET /api/health` — Returns `{ "status": "ok" }` without exposing keys, model names, or configuration.
- `POST /api/chat` — Accepts `application/json` `{ "messages": [{ "sender": "user" | "ai", "text": "..." }], "lang": "bn" | "en" }`. Streams SSE chunks when `Accept: text/event-stream` is sent, or returns `{ "reply": "..." }` JSON otherwise.

## Deployment

1. Deploy the repository to your chosen Node.js hosting platform (e.g., Google Cloud Run, Render, Railway, Fly.io, or a VPS running Node 22+).
2. Configure environment variables in your hosting platform's **Secrets / Environment Variables** settings (or Google Cloud Secret Manager):
   - `GEMINI_API_KEY` (required)
   - `GEMINI_MODEL` (optional, defaults to `gemini-4-hydrogen`)
   - `PORT` (provided by most platforms, defaults to `3000`)
   - `APP_URL` / `ALLOWED_ORIGINS` (set to your production domain)
3. Start command: `npm start` (`node server.ts`).
4. Never commit `.env` or place API keys in client-side files.
