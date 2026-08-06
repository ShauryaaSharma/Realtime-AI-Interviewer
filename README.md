# Realtime AI Interviewer

A voice-driven AI technical interviewer. A candidate drops in their GitHub profile,
talks through a live, realtime-audio interview tailored to their work, and gets
scored feedback at the end.

## How it works

1. **Kick off** — the candidate submits a GitHub URL. The backend scrapes their
   public repos (name, description, star count) and creates an `Interview` record
   with that data as context.
2. **Interview** — the backend dynamically composes the interviewer's persona:
   a `session.update` instruction telling the model to act as a technical
   interviewer, ask ~2-3 questions, and ground them in that specific
   candidate's GitHub metadata (their repo names, descriptions, star counts).
   The frontend then opens a direct WebRTC connection to OpenAI's realtime
   API (`gpt-realtime`, `marin` voice) — the backend only brokers the SDP
   handshake, so audio streams peer-to-peer between the browser and OpenAI
   for minimal latency, not through the backend. In parallel, the candidate's
   mic audio is streamed to Deepgram for live transcription, and each
   transcript chunk is POSTed to the backend and saved as a `Message`. The
   AI's spoken responses never touch the browser's outbound requests — they're
   captured independently, server-side, over a sideband WebSocket the backend
   opens to the same OpenAI call ID, and saved as `Message`s too.
3. **Result** — once the candidate ends the interview, the backend feeds the
   full transcript to Gemini, which returns a score out of 10 and written
   feedback, persisted back onto the `Interview` record.

## Project structure

This is a [Turborepo](https://turbo.build/repo) monorepo managed with
[Bun](https://bun.sh) workspaces.

```
apps/
  backend/    Express API — GitHub scraping, realtime session brokering,
              transcript storage, and Gemini-based scoring (Prisma + Postgres)
  frontend/   React (Bun-bundled) SPA — GitHub form, live interview UI with
              voice-level orbs, and the results page
packages/
  eslint-config/      Shared ESLint configs
  typescript-config/  Shared tsconfig bases
  ui/                 Shared React UI primitives
```

### Backend (`apps/backend`)

| Route | Purpose |
| --- | --- |
| `POST /api/v1/pre-interview` | Scrapes the candidate's GitHub repos and creates an `Interview` |
| `POST /api/v1/session/:interviewId` | Exchanges a WebRTC SDP offer for an OpenAI realtime session, and opens a sideband socket to capture the AI's transcript |
| `POST /api/v1/session/user/response/:interviewId` | Saves a live transcript chunk from the candidate |
| `GET /api/v1/result/:interviewId` | Returns transcript/score/feedback, computing the score via Gemini on first read |

Data is persisted with Prisma against Postgres — see
[`apps/backend/prisma/schema.prisma`](apps/backend/prisma/schema.prisma) for the
`Interview` / `Message` models.

### Frontend (`apps/frontend`)

A three-route SPA (`react-router`):

- `/` — GitHub URL form that kicks off an interview
- `/interview/:interviewId` — live interview screen with animated voice-level
  orbs for both the interviewer and the candidate, backed by WebRTC + Deepgram
- `/result/:interviewId` — final score and feedback

## Getting started

### Prerequisites

- [Bun](https://bun.sh) `>= 1.3`
- A Postgres database
- API keys: `OPENAI_KEY` (realtime API), `GEMINI_API_KEY` (scoring), a Deepgram
  token (live transcription), and a `PROXY_URL` for the GitHub scraper

### Install

```bash
bun install
```

### Configure environment variables

Create a `.env` in `apps/backend`:

```
DATABASE_URL=postgresql://...
OPENAI_KEY=...
GEMINI_API_KEY=...
PROXY_URL=...
```

Create a `.env` in `apps/frontend` (see
[`apps/frontend/src/lib/config.ts`](apps/frontend/src/lib/config.ts) for the
expected variable):

```
BACKEND_URL=http://localhost:3001
```

### Set up the database

```bash
cd apps/backend
bunx prisma migrate deploy
```

### Run in development

From the repo root, runs both apps in parallel via Turborepo:

```bash
bun run dev
```

Or run an individual app:

```bash
cd apps/backend && bun --hot index.ts   # API on :3001
cd apps/frontend && bun run dev         # SPA
```

## Other scripts

Run from the repo root, fanned out to every workspace via Turborepo:

```bash
bun run build         # build all apps
bun run lint           # lint all apps
bun run check-types    # typecheck all apps
bun run format          # prettier
```

## Technical highlights

- **Persona grounded in the candidate, not generic** — the interviewer's
  `session.update` instructions are built per-interview
  ([`sideband.ts`](apps/backend/sideband.ts)), interpolating the candidate's
  scraped GitHub metadata straight into the system prompt so questions are
  anchored to their actual repos rather than a canned question bank.
- **Client audio bypasses the backend entirely** — the backend's only job in
  the realtime path is exchanging SDP once
  ([`index.ts`](apps/backend/index.ts)); the actual audio `RTCPeerConnection`
  is negotiated directly between the browser and OpenAI, keeping voice
  latency off the server's critical path.
- **Two independent transcript sources, reconciled server-side** — the
  candidate's speech is transcribed client-side via a live Deepgram
  WebSocket and pushed to the backend, while the AI's speech is captured
  independently by a sideband WebSocket the backend opens to the same
  realtime call ID and parsed out of `response.done` events. Both land in
  the same `Message` table, ordered by `createdAt`, so the transcript UI
  doesn't care which path a message came from.
- **Real audio metering, not a fake waveform** — the "who's speaking" orbs
  ([`VoiceOrb.tsx`](apps/frontend/src/components/VoiceOrb.tsx)) are driven by
  an actual Web Audio `AnalyserNode` computing RMS volume per animation
  frame for both the AI and the mic streams
  ([`Interview.tsx`](apps/frontend/src/components/Interview.tsx)), so orb
  size, glow, and the equalizer bars all reflect true signal level.
- **Structured, schema-enforced scoring** — feedback generation constrains
  Gemini's output to a Zod schema (via `zod-to-json-schema`) requesting
  strict `{ feedback, score }` JSON, then re-validates the response with the
  same Zod schema before persisting it ([`result.ts`](apps/backend/result.ts)).
- **Lazy, cached scoring** — `GET /api/v1/result/:interviewId` returns
  immediately, and only kicks off the (slower) Gemini scoring call the first
  time a result is fetched, flipping status to `Done` so the frontend's
  5-second poll loop ([`Result.tsx`](apps/frontend/src/components/Result.tsx))
  knows to stop.
- **Proxied scraping** — GitHub repo lookups route through an
  `HttpsProxyAgent` ([`github.ts`](apps/backend/scrapers/github.ts)) rather
  than hitting the GitHub API directly from the server's own IP.

## Known gaps

- The GitHub URL parsing on `pre-interview` is naive about malformed input.
- The Deepgram token used by the frontend is currently a placeholder — this
  should be swapped for a short-lived, per-session token rather than a
  long-lived key shipped to the client.
- `GET /api/v1/result/:interviewId` computes scoring as a side effect of a
  `GET` and has no locking, so concurrent requests can race.
