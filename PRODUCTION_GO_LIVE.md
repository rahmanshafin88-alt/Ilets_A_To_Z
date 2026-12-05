# Production Go-Live — Paid Services, Env & Checklist

**Audience:** founders / ops / eng shipping IELTS A to Z (Nest API + Next frontend).  
**Scope:** what you must buy, what you already have in `.env`, what upgrades improve results quality, and the concrete steps before production traffic.  
**Related:** `ielts-v2-backend/docs/environment.md`, `ielts-v2-backend/docs/deployment.md`, `ielts-v2-backend/docs/ai-cost.md`.

> Never commit real secrets. This document names **variables only**, not values.

---

## 1. Executive summary

| Area | Do you need a paid plan? | Production-ready today? |
| --- | --- | --- |
| Postgres (Supabase) | Yes (paid tier recommended for prod) | You already use it via `DATABASE_URL` / `DIRECT_URL` |
| Redis (queues + rate limit) | Yes (managed Redis) | Required — `REDIS_URL` |
| OpenAI | Yes (usage-based) | **Required** for Writing / Speaking / Whisper / L–R “why” / generation |
| ElevenLabs | Yes (usage-based) | Strongly recommended for live speaking examiner TTS |
| Cloudflare R2 | Pay-as-you-go (usually cheap) | **Required** for speaking audio + eval |
| Stripe | Yes (fees on charges) | **Required** for checkout / webhooks |
| Resend (email) | Yes (free tier then paid) | **Required** in Nest production boot |
| Google OAuth | Free (GCP project) | Recommended for Sign-In |
| Sentry | Optional paid | Recommended for production errors |
| Domain + TLS + host (Vercel / Render / Fly / etc.) | Yes | Required |

**You do not need** a separate “IELTS scoring SaaS” or a new result UI product. Quality comes from **OpenAI model tier + catalog content + worker uptime**, not from buying another result platform.

---

## 2. Paid APIs & subscriptions (what to buy)

### 2.1 Must-have for production (blockers if missing)

| Service | Why the product needs it | Env keys (Nest unless noted) | Suggested plan / note |
| --- | --- | --- | --- |
| **Supabase Postgres** | Attempts, catalog, billing, AI ledger | `DATABASE_URL`, `DIRECT_URL` | Paid project; keep pooler URL on `DATABASE_URL` (`6543` + `pgbouncer=true`) and direct URL on `DIRECT_URL` for migrations |
| **Managed Redis** | BullMQ workers (writing / speaking / objective feedback), shared rate limits | `REDIS_URL` (optional alias `BULLMQ_REDIS_URL` if you split) | Upstash / Redis Cloud / host Redis with TLS (`rediss://`). **Prod Nest refuses to boot without Redis** |
| **OpenAI** | Writing rubric, speaking rubric, Whisper transcript, listening TTS, catalog generation, L/R wrong-answer “why” | `OPENAI_API_KEY`, `OPENAI_EVAL_MODEL`, optional `OPENAI_TEST_GENERATION_MODEL`, TTS vars | Pay-as-you-go. Set a monthly budget alert in OpenAI + optional `AI_DAILY_BUDGET_USD` in Nest |
| **Cloudflare R2** | Speaking recordings, media; eval downloads via public URL | `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL` | Enable public/CDN access for `R2_PUBLIC_URL` — speaking AI fails on relative keys without it |
| **Stripe** | Plans / packs / prep checkout + webhooks | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`; FE publishable key | Live mode keys + webhook endpoint on Nest (skip throttle already wired) |
| **Resend** | Password reset / OTP / transactional mail | `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Verify sending domain for your production hostname |

### 2.2 Strongly recommended (product quality / UX)

| Service | Why | Env keys | Suggested plan / note |
| --- | --- | --- | --- |
| **ElevenLabs** | Live speaking examiner voice (Flash) + quality bank (v3) | `ELEVENLABS_API_KEY`, voice/model IDs | Creator/Pro as usage grows; keep Flash for live, v3 for bank |
| **Google Cloud OAuth** | Google Sign-In | `GOOGLE_CLIENT_ID` (+ FE client secret for NextAuth) | Free; add production redirect URIs |
| **Sentry** | Crash / API error visibility | `SENTRY_DSN` (Nest); FE DSN if used | Team plan when traffic grows |
| **Domain + DNS** | Cookie / CORS / email SPF-DKIM | `APP_BASE_URL`, `CORS_ORIGIN`, FE `NEXTAUTH_URL`, `NEXT_PUBLIC_APP_URL` | Prefer `www.` + `api.` under one parent for `AUTH_COOKIE_DOMAIN` |

### 2.3 Optional / later upgrades (better results, not launch blockers)

| Upgrade | Benefit | When to buy |
| --- | --- | --- |
| **Stronger OpenAI eval model** (`gpt-4o` / newer flagship via `OPENAI_EVAL_MODEL`) | Better Writing/Speaking rubric fidelity, richer annotations | After launch when cost OK; keep mini for objective “why” / cheap paths |
| **Separate generation model** (`OPENAI_TEST_GENERATION_MODEL`) | Better catalog generation without overpaying every score | When admins generate many mocks |
| **Higher ElevenLabs quota / Pro voice** | Fewer TTS failures under concurrent speaking sessions | When concurrent live interviews climb |
| **Supabase closer to users / larger compute** | Lower Canada/pooler latency on submit | If students feel “slow save/submit” |
| **Extra worker replicas** | Faster AI queue drain after peak exam hours | When `writingPending` / `speakingPending` stay high |
| **Deepgram (or similar) STT** | Faster/cheaper speech-to-text than Whisper (code change required) | Only if Whisper latency/cost becomes the bottleneck |
| **Upstash Redis REST** | Some FE/legacy paths | You may already have `UPSTASH_*`; Nest jobs need a real Redis URL (`REDIS_URL`), not REST-only |

### 2.4 What you should **not** buy for “better IELTS results”

- Separate IELTS band-scoring SaaS (your Nest evaluation + catalog already own this).
- New result-page design tools (UI is already professional).
- Extra Mongo hosting long-term (Postgres is the system of record; finish Mongo import/cleanup).

---

## 3. How each skill uses paid APIs (result quality)

| Skill | Score source | Paid AI / media | What improves “IELTS-like” output |
| --- | --- | --- | --- |
| **Listening** | Objective keys → band table | Optional OpenAI “why” for wrong answers; OpenAI TTS for audio bank | Complete `correctAnswer` + `explanation` in catalog; worker running for objective feedback |
| **Reading** | Same as listening | Same | Same + good passage text for evidence mapping |
| **Writing** | OpenAI rubric JSON → criteria / annotations / improved essay | **OpenAI (heavy)** | Higher `OPENAI_EVAL_MODEL`, healthy Redis worker, quota entitlements |
| **Speaking** | Whisper + OpenAI rubric; audio on R2; TTS via ElevenLabs | **OpenAI + R2 + ElevenLabs** | `R2_PUBLIC_URL` correct, worker up, ElevenLabs live Flash keyed |
| **Full mock** | Aggregate of above | Mix | All of the above + overall half-band already in Nest scoring |

---

## 4. Env matrix — what you have vs what production requires

### 4.1 Nest (`ielts-v2-backend`) — production hard requirements

Nest `env.schema.ts` **fails boot in `NODE_ENV=production`** unless these are set:

| Variable | Role |
| --- | --- |
| `DATABASE_URL`, `DIRECT_URL` | Postgres |
| `JWT_ACCESS_SECRET` (≥32 chars) | Auth |
| `REDIS_URL` | Rate limit + BullMQ |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Email |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Billing |
| `OPENAI_API_KEY` | Evaluation |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL` | Media + speaking eval |

Also set for a real deploy (not always schema-hard but operationally required):

| Variable | Role |
| --- | --- |
| `NODE_ENV=production` | Enables the checks above |
| `PORT` | Host binding (e.g. 4000) |
| `APP_BASE_URL` | Frontend public URL (email links) |
| `CORS_ORIGIN` | Comma-separated **https** frontend origins |
| `TRUST_PROXY` | `1` (or hop count) behind Render/Fly/Nginx |
| `AUTH_COOKIE_DOMAIN` / `AUTH_COOKIE_SAMESITE` | Cross-subdomain cookies if API ≠ www host |
| `AUTH_RETURN_REFRESH_IN_BODY=false` | Once FE uses httpOnly cookie only |
| `GOOGLE_CLIENT_ID` | Google id_token audience |
| `SERVICE_API_TOKEN` | BFF machine auth (≥32 chars); must match FE `IELTS_API_TOKEN` — **not** a super-admin password |
| `AUTH_RETURN_REFRESH_IN_BODY` | Keep `false` — refresh stays HttpOnly; BFF reads `Set-Cookie` |
| `OPENAI_EVAL_MODEL` | Default `gpt-4o-mini` — raise for quality |
| `OPENAI_TEST_GENERATION_MODEL` | Optional stronger generation model |
| `AI_DAILY_BUDGET_USD` | Optional spend cap |
| `ELEVENLABS_API_KEY` + model/voice IDs | Speaking TTS |
| `SENTRY_DSN` | Errors |
| `SWAGGER_ENABLED=false` (or basic auth user/pass) | Do not leave open Swagger in prod |

### 4.2 Next frontend (`.env.local` / Vercel)

| Variable | Role |
| --- | --- |
| `NEXTAUTH_URL` | Canonical site URL (https) |
| `NEXTAUTH_SECRET` | Session encryption |
| `NEXT_PUBLIC_APP_URL` | Public site URL |
| `IELTS_API_URL` | Nest base URL (e.g. `https://api.yourdomain.com`) |
| `IELTS_API_EMAIL` / `IELTS_API_PASSWORD` **or** service token pattern you use for server→Nest | Server-side BFF calls |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | NextAuth Google |
| Stripe publishable key (if referenced on FE) | Checkout UI |
| `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` | Next.js rate limits (production fail-closed) |
| `IELTS_API_TOKEN` | Must match Nest `SERVICE_API_TOKEN` (machine TTS hops) |

### 4.3 Present in your repo env but clarify for prod

| Variable | Guidance |
| --- | --- |
| `MONGO_URI` | Legacy import only — not required for Nest runtime after cutover |
| `UPSTASH_REDIS_REST_*` | Do **not** replace `REDIS_URL` for BullMQ; keep a TCP Redis URL for Nest |
| `HEALTH_CHECK_SECRET` | Optional for locking admin health |
| `LISTENING_AUTO_TTS` / `SPEAKING_TTS_INLINE` | Feature flags — set deliberately in prod |
| `DEV_GEO_COUNTRY` | Dev only — remove / unset in production |

---

## 5. Recommended “better production results” package

If the goal is **best student-facing AI results for cost**, configure:

1. **`OPENAI_EVAL_MODEL`** → a strong chat model for Writing/Speaking (e.g. `gpt-4o` or current flagship you standardize on).  
2. Keep **cheap model** for objective feedback / bulk backfill (gateway already can use generation/eval fallback).  
3. **`OPENAI_TEST_GENERATION_MODEL`** → strong model only for admin catalog generation.  
4. **ElevenLabs**: Flash for live examiner; v3 for cached intros (already the intended split).  
5. **Always run 1+ `node dist/worker`** next to the API — without it, results stay thin / pending.  
6. **Catalog quality**: explanations + correct answers (publish gate + backfill scripts already exist).  
7. **`AI_DAILY_BUDGET_USD`** + OpenAI dashboard alerts so a traffic spike cannot burn the account overnight.

---

## 6. Production go-live checklist (specific)

### A. Infrastructure

- [ ] Supabase prod project; migrations via `npx prisma migrate deploy` on `DIRECT_URL`
- [ ] Managed Redis with persistence + TLS; set `REDIS_URL`
- [ ] API host + **separate worker process** (`node dist/worker`)
- [ ] Frontend on Vercel (or equivalent) with https
- [ ] DNS: `www` + `api` (recommended); TLS certificates green
- [ ] R2 bucket + public base URL verified (upload → public GET works)

### B. Secrets & config

- [ ] Rotate any secrets that ever lived in chat/logs; generate new `JWT_ACCESS_SECRET`
- [ ] Stripe **live** keys + webhook pointing at Nest webhook route; verify signature
- [ ] Resend domain verified (SPF/DKIM); test reset-password email
- [ ] Google OAuth production redirect URIs
- [ ] Nest `CORS_ORIGIN` / cookie domain match real frontend
- [ ] `NODE_ENV=production` on API + worker
- [ ] Swagger off or password-protected

### C. Data & content

- [ ] Finish Mongo → Postgres import if legacy content still needed (`docs/mongo-migration.md`)
- [ ] Run `bun run backfill:explanations --apply` until missing objective explanations = 0
- [ ] Spot-check published tests: listening / reading / writing / speaking
- [ ] Confirm entitlements (free vs paid packs) on a real Stripe test→live purchase

### D. AI / results

- [ ] Worker consumes queues: writing, speaking, objective-feedback
- [ ] Smoke: one Listening attempt with intentional wrong answers → result shows explanation / AI why
- [ ] Smoke: one Writing + one Speaking attempt → criteria populate (not permanently empty)
- [ ] `bun run check:result-deps` against production env (from a secure admin machine)
- [ ] `bun run qa:live-result` after real attempts exist

### E. Ops / hardening

- [ ] Sentry connected; alert on 5xx
- [ ] OpenAI + ElevenLabs + Stripe billing alerts
- [ ] Delete unused FE Mongo workers/libs (roadmap follow-up)
- [ ] Set `AUTH_RETURN_REFRESH_IN_BODY=false` when FE is cookie-only
- [ ] Load-test submit path (Canada DB latency) — keep AI enqueue deferred (already done)
- [ ] Backup / point-in-time recovery confirmed on Supabase

### F. Legal / product

- [ ] Privacy policy + terms reflect AI scoring / audio storage
- [ ] Clear student messaging: practice scores ≠ official IELTS TRF
- [ ] Support path for failed uploads / stuck AI scoring

---

## 7. Suggested monthly cost posture (order-of-magnitude)

Exact numbers change with traffic; treat this as planning, not a quote.

| Item | Typical posture |
| --- | --- |
| Supabase | Pro-class project |
| Redis | Small managed instance |
| Hosting (API + worker + FE) | Two backend processes + Vercel |
| OpenAI | Dominated by Writing/Speaking volume |
| ElevenLabs | Dominated by concurrent speaking TTS |
| R2 | Usually low vs AI |
| Stripe | % of successful charges |
| Resend / Sentry / Domain | Low relative to AI |

**Cost control levers already in product:** entitlements (who gets AI), `AI_DAILY_BUDGET_USD`, content-hash skip rebill, deferred enqueue, cheaper models for objective feedback.

---

## 8. Commands (ops)

```bash
# From ielts-v2-backend/
bun run check:result-deps          # DB / Redis / OpenAI health (no secret print)
bun run backfill:explanations      # dry-run missing catalog explanations
bun run backfill:explanations --apply --limit=100
bun run qa:live-result             # recent attempts structural QA
npx prisma migrate deploy          # production release step (DIRECT_URL)
```

API process: `node dist/main`  
Worker process: `node dist/worker`  
Health: `GET /api/v1/health/live`, `GET /api/v1/health/ready`

---

## 9. Production readiness score (2026-11-14 audit)

**Headline: ~90% production-ready** (env + migrate + content verified locally against connected DB).

| Pillar | Weight | Score | Notes |
| --- | ---: | ---: | --- |
| Product completeness | 25% | 94% | Exam → AI result, free teaser AI, upgrade-ai, Nest chat/media |
| Security & entitlements | 25% | 92% | Auth P0–P2, maintenanceMode gate, Nest AI budget path |
| Reliability & deployability | 20% | 86% | Docker/API+worker, migrate up to date; **always-on worker + Stripe live webhook still human ops** |
| Performance | 15% | 78% | Deferred AI enqueue; Canada DB latency / load test open |
| Observability & QA | 10% | 80% | `check:go-live`, `qa:live-result`; FE unit tests still thin |
| Content / data cutover | 5% | 92% | Explanations backfill dry-run: **0 missing**; band columns migrated |

**Weighted total ≈ 90%.**

### Verified on 2026-11-14 (`bun run check:go-live`)

- DB / Redis / OpenAI / R2 / Stripe keys / Resend / CORS / token parity: **OK**
- `attempts.writing_band` + `speaking_band`: **present** (`prisma migrate status` up to date)
- Catalog objective explanations: **0 missing** (no `--apply` needed)

### Remaining gaps (human ops — not automatable here)

| Priority | Gap |
| --- | --- |
| Ops P0 | **Always-on `node dist/worker`** next to API (local API was down; L/R `objectiveFeedback.why` still pending on some attempts) |
| Ops P0 | Stripe Dashboard **live** webhook → Nest billing webhook URL + delivery smoke |
| Ops P0 | Resend domain SPF/DKIM confirm for production From address |
| Ops P0 | Four-skill manual smoke: L / R / W / S + free blur + paid full / upgrade-ai |
| Code P1 | Done — Nest chat + admin complete-json, speaking Nest media, maintenanceMode, free→paid upgrade-ai |
| Perf | Canada DB latency; optional worker scale |
| Nice-to-have | Per-device session revoke; FE unit tests; receipt polish |

### Commands

```bash
cd ielts-v2-backend
bun run check:go-live          # full env + migrate + Redis/OpenAI
bun run check:result-deps      # result pipeline subset
bun run backfill:explanations  # dry-run
bun run qa:live-result         # recent attempts structural QA
npx prisma migrate deploy      # release step (DIRECT_URL)
# Always-on worker (prod):
node dist/worker
```

---

## 10. Bottom line

1. **Buy/keep:** Supabase, Redis, OpenAI, R2, Stripe, Resend (+ ElevenLabs for speaking UX).  
2. **Env + migrate + explanations are ready** on the connected database (2026-11-14 check).  
3. **Do not open paid traffic** until: always-on worker, live Stripe webhook smoke, Resend domain OK, four-skill manual smoke green.  
4. **Code P1 (chat/media/maintenance/upgrade-ai/free teaser) landed** — remaining risk is ops process uptime, not missing Nest modules.

---

*Last updated: 2026-11-14 — go-live check script, migrate/band columns verified, Code P1 closed, ops worker/webhook/smoke still open.*
