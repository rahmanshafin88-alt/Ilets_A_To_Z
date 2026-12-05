# IELTSatoz

**Your complete IELTS guide** — mock tests, module practice, AI speaking & writing feedback, and flexible pay-as-you-go access.

[![Next.js 16](https://img.shields.io/badge/Next.js-16-black)](https://nextjs.org)
[![React 19](https://img.shields.io/badge/React-19-61DAFB)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6)](https://www.typescriptlang.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248)](https://www.mongodb.com)
[![Stripe](https://img.shields.io/badge/Payments-Stripe-635BFF)](https://stripe.com)
[![Node](https://img.shields.io/badge/Node-%3E%3D20-339933)](https://nodejs.org)

**Live:** [https://www.ieltsatoz.com](https://www.ieltsatoz.com)  
**Repository:** [github.com/ieltsatoz/ielts-v1](https://github.com/ieltsatoz/ielts-v1)

---

## Overview

IELTSatoz is a full-stack IELTS preparation platform. Students practise Listening, Reading, Writing, and Speaking under exam-like conditions; admins author and publish content; payments support **subscriptions**, **practice packs**, and **time-boxed preparation access**.

### What this product delivers

| Area | Capability |
|------|------------|
| **Mock tests** | Full exam-style mocks (Listening → Reading → Writing → Speaking) with timers, autosave, and results |
| **Module practice** | Standalone Listening / Reading / Writing / Speaking practice tests |
| **AI Speaking** | Examiner-style turns, Whisper transcription, rubric band scores, ElevenLabs TTS |
| **AI Writing** | Task evaluation against IELTS criteria; optional manual review request |
| **Commerce** | Subscriptions + PAYG practice packs + 7/14/30-day preparation windows — all on `/pricing` |
| **Access control** | Prep window → plan quota → pack balance; free samples stay free |
| **Admin CMS** | Tests, questions, plans, packs, users, orders, site settings |
| **Ops** | Redis cache & rate limits, BullMQ workers, R2 media, Resend email, Sentry |

---

## Product features

### Student experience

- **Practice hub** — browse and start Listening, Reading, Writing, Speaking tests with plan/pack unlocks
- **Mock test library** — full mocks with sequential modules, session lock, and autosubmit
- **Exam UI** — timers, CD-style listening audio locks, writing tasks, speaking recorder
- **Results & progress** — band scores, section breakdowns, attempt history, analytics charts
- **Vocabulary** — word lookup with definitions and pronunciation helpers
- **Account** — profile, orders, subscription status, data export / delete (privacy)
- **Auth** — email/password, Google OAuth, optional email OTP (Resend)

### Pricing & access models

Everything checkout-related lives on **`/pricing`** (`/store` redirects here).

1. **Subscriptions** — monthly / yearly plans (Free Trial, Pro, Ultimate, etc.) with mock quotas, module limits, and AI evaluation limits  
2. **Practice packs (PAYG)** — buy quantity of:
   - Full Mock Tests  
   - Listening / Reading / Speaking practices  
   - Full Writing, Writing Task 1, Writing Task 2  
   - Bundle discounts (e.g. every 5 units)  
   - Country price overrides (e.g. BD / CA / USD)  
3. **Preparation (duration) packs** — 7 / 14 / 30-day windows of full access (stackable); packs are not consumed while prep is active  

**Quota order when starting a paid test**

1. Active preparation window → unlimited for the period  
2. Plan quota (numeric or unlimited)  
3. Practice pack balance (−1 per start)  
4. Otherwise → `402` (blocked)

Free-access sample tests do not consume plan or packs. When pack balance hits **0**, further paid starts are denied until the student buys more or upgrades.

### Admin & content ops

Roles: `student` · `staff` · `admin` · `super-admin`

- Mock & practice test CRUD, AI-assisted generation, derive/compose from practice  
- Speaking question builder (Parts 1–3), cue cards, parity checks, TTS tooling  
- Listening audio / R2 uploads  
- Plans, practice packs, duration packs, geo pricing  
- Users, subscriptions, orders, writing reviews, feedback  
- Success stories, site pages & settings, API health  

---

## Tech stack

| Layer | Technology |
|-------|------------|
| App | **Next.js 16** (App Router), **React 19**, **TypeScript**, **Tailwind CSS v4** |
| Auth | **NextAuth v4** (credentials + Google), bcrypt |
| Database | **MongoDB** + **Mongoose 9** |
| Payments | **Stripe** Checkout + webhooks |
| AI | **OpenAI** (evaluation, chat, Whisper, listening TTS, generation) |
| Speaking TTS | **ElevenLabs** (primary for examiner audio) |
| Queue | **BullMQ** + Redis (`npm run worker`) |
| Cache / rate limit | **Upstash Redis REST** (required in production; fail-closed) |
| Storage | **Cloudflare R2** (S3-compatible) |
| Email | **Resend** |
| Monitoring | **Sentry** |
| Hosting | **Vercel** (web); optional **Render** worker (`render.yaml`) |
| Tests | **Vitest** + **Playwright** |

---

## Repository layout

```
src/
├── app/
│   ├── (main)/              # Marketing, practice, mock-tests, pricing, auth
│   ├── dashboard/           # Student + admin dashboards
│   ├── exam/                # Live exam experience
│   └── api/                 # REST route handlers
├── components/              # UI (Home, exam, dashboard, pricing/PaygCatalog)
├── lib/
│   ├── packs.ts             # Practice pack balances & consume
│   ├── durationPacks.ts     # Preparation time windows
│   ├── accessControl.ts     # Quota: prep → plan → pack
│   ├── entitlements.ts      # Slug / module unlocks
│   ├── pricing/             # Geo currency, pack/plan price resolve
│   ├── payments/            # Stripe apply / activate helpers
│   └── speaking* / writing* # AI evaluation & TTS
├── models/                  # User, Plan, Pack*, Duration*, Attempt, …
├── workers/                 # AI eval, TTS, autosubmit, subscription sync
tests/                       # Vitest unit / integration
e2e/                         # Playwright
```

---

## Getting started

### Prerequisites

- **Node.js 20+**
- MongoDB Atlas (or local MongoDB)
- Stripe account (test keys for local)
- OpenAI API key
- ElevenLabs API key (speaking TTS)
- Upstash Redis (required for production-like rate limiting / cache)
- Optional: BullMQ Redis + worker process for background jobs

### Install

```bash
git clone https://github.com/ieltsatoz/ielts-v1.git
cd ielts-v1
npm install
```

### Environment

Create a `.env` (or `.env.local`) in the project root. Critical variables:

```bash
# App
NEXTAUTH_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXTAUTH_SECRET=generate-a-long-random-string

# Database
MONGO_URI=mongodb+srv://...

# Auth (optional Google)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
AUTH_OTP_ENABLED=false

# OpenAI
OPENAI_API_KEY=
OPENAI_TTS_MODEL=tts-1-hd
OPENAI_TTS_VOICE=alloy
LISTENING_AUTO_TTS=true

ELEVENLABS_API_KEY=
ELEVENLABS_VOICE_ID=
# Live examiner replies (low latency). Defaults to eleven_flash_v2_5 if unset.
# Do NOT set this to eleven_v3 unless you accept 5–8s first-byte latency.
ELEVENLABS_LIVE_MODEL_ID=eleven_flash_v2_5
# Cached intros / quality bake (R2). Defaults to eleven_v3.
ELEVENLABS_QUALITY_MODEL_ID=eleven_v3
ELEVENLABS_INTRO_MODEL_ID=eleven_v3
ELEVENLABS_OUTPUT_FORMAT=mp3_44100_128

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=

# Redis
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
BULLMQ_REDIS_URL=redis://localhost:6379

# Cloudflare R2
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=
R2_PUBLIC_URL=

# Email (Resend)
RESEND_API_KEY=
RESEND_FROM_EMAIL=IELTSATOZ <noreply@ieltsatoz.com>

# Ops (optional)
NEXT_PUBLIC_SENTRY_DSN=
CRON_SECRET=
HEALTH_CHECK_SECRET=
```

Production must set **`NEXT_PUBLIC_APP_URL`** and **`NEXTAUTH_URL`** to the public site (e.g. `https://www.ieltsatoz.com`). On Vercel, `NEXT_PUBLIC_*` values belong in **Environment Variables** (not encrypted secrets-only flows that strip public exposure).

### Run locally

```bash
# Web app
npm run dev

# Background workers (separate terminal; needs BULLMQ_REDIS_URL)
npm run worker
```

Open [http://localhost:3000](http://localhost:3000).

### Scripts

| Command | Purpose |
|---------|---------|
| `npm run dev` | Next.js development server |
| `npm run build` / `npm start` | Production build & serve |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript (`tsc --noEmit`) |
| `npm test` | Vitest unit / integration |
| `npm run test:payment` | Payment-related tests |
| `npm run test:e2e` | Playwright E2E |
| `npm run worker` | BullMQ worker process |

---

## Access control (packs & plans)

| Source | Behaviour |
|--------|-----------|
| **Free sample** (`accessLevel: free`) | Always startable; no debit |
| **Preparation pack** | Unlimited paid content until `endsAt` |
| **Subscription** | Uses plan `mockTests` / `moduleLimits` / AI quotas |
| **Practice pack** | −1 balance on each **new** paid attempt start; resume does not re-debit |
| **Exhausted** | API returns **402** with a buy/upgrade message |

Admin UI: **Dashboard → Practice Packs** (`/dashboard/admin/packs`).  
Student balances: `/api/user/packs`, prep status: `/api/user/prep-access`.

Stripe metadata for pack purchases uses `kind: credit_pack` (legacy-compatible); duration uses `duration_pack`. Confirm + webhook paths apply balances idempotently.

---

## API surface (high level)

### Auth & users

```
POST /api/register
POST /api/auth/[...nextauth]
POST /api/auth/forgot-password | reset-password
GET  /api/user/profile | packs | prep-access
```

### Content & attempts

```
GET  /api/tests
POST /api/attempts                 # consumes plan/pack when paid
POST /api/answers
GET  /api/results/[attemptId]
```

### Commerce

```
GET  /api/plans
GET  /api/packs | /api/duration-packs
POST /api/stripe/checkout                  # subscriptions
POST /api/stripe/checkout-packs | confirm-packs
POST /api/stripe/checkout-duration | confirm-duration
POST /api/stripe/webhook
POST /api/subscriptions
```

### AI

```
POST /api/ai/speaking-* | /api/speaking/*
POST /api/writing/* | /api/ai/writing
POST /api/chat
```

### Admin

```
/api/admin/users | tests | plans | packs | subscriptions | …
```

---

## Deployment

### Vercel (web)

1. Connect the **`ieltsatoz/ielts-v1`** GitHub repository.  
2. Set all production env vars (including `NEXT_PUBLIC_APP_URL`, Stripe live keys, Upstash, MongoDB).  
3. Deploy from `main`.  
4. Point the domain to **www.ieltsatoz.com**.  

**Commit author tip:** use the GitHub account that owns the Vercel project (`ieltsatoz`) and a commit email Vercel recognises (e.g. `ieltsatoz.main@gmail.com`) so deploys are not blocked by author mismatch.

### Worker

Run `npm run worker` on a long-lived host (e.g. Render service in `render.yaml`) with `BULLMQ_REDIS_URL` and the same Mongo/OpenAI/R2 secrets as the web app.

### Production checklist

- [ ] Upstash Redis configured (cache + rate limit)  
- [ ] BullMQ Redis + worker process  
- [ ] MongoDB indexes / backups  
- [ ] Stripe webhook endpoint → `/api/stripe/webhook`  
- [ ] R2 CORS and public URL  
- [ ] Resend domain verified (`AUTH_OTP_ENABLED` if using OTP)  
- [ ] ElevenLabs + OpenAI quotas  
- [ ] Sentry DSN  
- [ ] CI green on `main` (typecheck, unit tests, build, E2E)  

---

## Testing & CI

```bash
npm run typecheck
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

CI: [`.github/workflows/ci.yml`](.github/workflows/ci.yml) on PRs and pushes to `main` / `develop`.  
Staging E2E: see [`e2e/README.md`](e2e/README.md).

---

## Security & privacy

- Password hashing with bcrypt; session via NextAuth  
- Role-based admin APIs  
- Stripe handles card data (PCI scope reduced)  
- Upstash-backed rate limiting on sensitive routes  
- Student self-service **export / delete**; admin cascade delete  
- Retention purge hooks (`PRIVACY_GUEST_RETENTION_DAYS`, `PRIVACY_IN_PROGRESS_STALE_DAYS`, …)  

---

## Design notes

- Brand-first marketing surfaces; exam UI prioritises clarity and timing fidelity  
- Responsive from mobile (~320px) through large desktop  
- Motion used sparingly for hierarchy (Framer Motion)  

---

## License

Private project — all rights reserved unless otherwise stated by the repository owner.

---

## Support

- Product site: [www.ieltsatoz.com](https://www.ieltsatoz.com)  
- Issues / deploy: GitHub repo **ieltsatoz/ielts-v1** under the **ieltsatoz** organisation  
