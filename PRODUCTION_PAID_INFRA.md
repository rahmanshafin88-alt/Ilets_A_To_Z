# Production paid infra — what to buy, Postgres vs Redis

**Audience:** founders / ops deciding what to pay for so submit → results stays fast in production.  
**Related:** `PRODUCTION_GO_LIVE.md`, `ielts-v2-backend/docs/database.md`, `ielts-v2-backend/docs/deployment.md`.

> Never put real passwords/API keys in this file. Names of services and env vars only.

---

## 1. Short answer

| Goal | Buy / configure |
| --- | --- |
| Fast save + submit (L/R/W) | **Postgres (Supabase) in the same region as Nest API** + pooler URL |
| Writing / speaking AI after submit | **Managed Redis (TCP)** + **separate worker process** + **OpenAI** |
| Speaking audio | **Cloudflare R2** (+ ElevenLabs for examiner TTS) |
| Login OTP email | **Resend** |
| Payments | **Stripe** |

**Do not buy** a bigger Vercel plan or CDN hoping submit will get faster — submit waits on **Postgres + Nest**, and writing scores wait on **Redis worker + OpenAI**.

Code already batches answer flush, uses one SQL for L/R grades, and does **not** block writing submit on OpenAI. Paid infra must match that design.

---

## 2. Postgres (Supabase) — what you need

### Why you pay for it

Holds catalog, attempts, answers, billing, OTP skip timestamp, AI ledger. Every exam save/submit hits Postgres.

### What to buy / upgrade

| Item | Recommendation | Why |
| --- | --- | --- |
| **Supabase project** | **Pro** (or higher) for production | PITR/backups, stable compute, not free-tier pauses |
| **Region** | **Same region as Nest API + worker** | Today DB is often `ca-central-1` (Canada). If students are in BD and API is elsewhere, every save costs multi‑second RTT. Either put API in Canada **or** move DB+API together closer to students (e.g. Singapore / Mumbai) |
| **Compute size** | Start small Pro compute; scale if CPU/IO waits | Helps under concurrent exams; region mismatch hurts more than tiny compute |
| **Connection pooling** | Use **pooler** for the app | Required for serverless/many Nest connections |

### Exact URL setup (Nest)

| Env | Port / form | Use for |
| --- | --- | --- |
| `DATABASE_URL` | Pooler **`6543`** + `?pgbouncer=true` (and usually `connection_limit=1`) | Runtime Nest API + worker |
| `DIRECT_URL` | Direct **`5432`** | `prisma migrate` only |

Example shape (fake host):

```text
DATABASE_URL=postgresql://USER:PASS@aws-0-XX-XXXX-X.pooler.supabase.com:6543/postgres?pgbouncer=true&connection_limit=1
DIRECT_URL=postgresql://USER:PASS@db.XXXX.supabase.co:5432/postgres
```

### Postgres checklist (ops)

- [ ] Pro project, not hobby pause
- [ ] Region = Nest API region
- [ ] `DATABASE_URL` = pooler; `DIRECT_URL` = direct
- [ ] Migrations applied (`npx prisma migrate deploy`)
- [ ] Daily backup / PITR enabled
- [ ] Load-test one listening + one writing submit from target student geography

### What Postgres does **not** do

- Does **not** run BullMQ jobs (that is Redis + worker)
- Does **not** call OpenAI
- Upgrading Postgres alone will **not** score writing essays

---

## 3. Redis — what you need

### Why you pay for it

| Use | Product impact if missing |
| --- | --- |
| **BullMQ** writing-evaluation queue | Writing submit succeeds, but result page stays “AI scoring…” forever |
| **BullMQ** speaking-evaluation queue | Same for speaking |
| **BullMQ** objective-feedback queue | L/R “why wrong” AI tips stall |
| Nest shared **rate limits** | Prod Nest **refuses to boot** without `REDIS_URL` |

### What to buy

| Item | Recommendation | Why |
| --- | --- | --- |
| **Managed Redis with TCP** | Redis Cloud, Upstash **Redis** (TCP), AWS ElastiCache, or host Redis | Need `rediss://…` or `redis://…` URL Nest/`ioredis`/BullMQ can dial |
| **TLS** | Prefer `rediss://` in production | Required by many managed providers |
| **Region** | **Same region as Nest API + worker** | Queue latency + fewer flaky jobs |
| **Persistence** | AOF/RDB as provider default | Survive worker restarts without losing queued evals |
| **Memory** | Start ~256MB–1GB; watch queue depth | Eval payloads are small; growth is job backlog under peak |

### Exact env (Nest)

| Env | Required? | Notes |
| --- | --- | --- |
| `REDIS_URL` | **Yes in production** | Primary URL for rate limit + BullMQ |
| `BULLMQ_REDIS_URL` | Optional | Only if you split rate-limit Redis from job Redis |

### Critical: Redis REST is not enough for Nest jobs

| Product | OK for Nest BullMQ? |
| --- | --- |
| Upstash / Redis Cloud **TCP** URL (`rediss://`) | Yes → put in `REDIS_URL` |
| Upstash **REST** (`UPSTASH_REDIS_REST_URL` + token) | **No** for BullMQ. FE may use REST for Next rate limits only |

Frontend may keep:

```text
UPSTASH_REDIS_REST_URL=…
UPSTASH_REDIS_REST_TOKEN=…
```

That does **not** replace Nest `REDIS_URL`.

### Worker process (not a “Redis plan”, but required)

Redis alone does nothing without a consumer:

```bash
# Nest API (HTTP)
node dist/main   # or npm run start:prod

# Separate process on same Redis + same DATABASE_URL
node dist/worker # or npm run start:worker
```

- [ ] Deploy **API** and **worker** as two services
- [ ] Both share `DATABASE_URL`, `REDIS_URL`, `OPENAI_API_KEY`, R2 keys
- [ ] Scale **worker replicas** if `writingPending` / `speakingPending` stay high after peak hours
- [ ] Do **not** rely on embedding workers inside the API process for production (`EMBED_EVAL_WORKERS` is for local/dev convenience)

### Redis checklist (ops)

- [ ] Paid/managed Redis with TCP + TLS
- [ ] `REDIS_URL` set on API + worker
- [ ] Worker service always on
- [ ] Alert if BullMQ failed/waiting depth grows
- [ ] FE `UPSTASH_*` REST is optional and separate

---

## 4. Other paid tools (by feature)

| Feature | Paid service | Env (high level) |
| --- | --- | --- |
| Writing / speaking band + feedback | **OpenAI** (usage) | `OPENAI_API_KEY`, `OPENAI_EVAL_MODEL` (default `gpt-4o-mini`) |
| Speaking recordings for AI | **Cloudflare R2** | `R2_*`, especially `R2_PUBLIC_URL` |
| Live speaking examiner voice | **ElevenLabs** | `ELEVENLABS_API_KEY` |
| OTP / password email | **Resend** | `RESEND_API_KEY`, `RESEND_FROM_EMAIL` |
| Checkout | **Stripe** | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` + FE publishable key |
| Hosting FE | Vercel / similar | `NEXTAUTH_*`, `IELTS_API_URL` |
| Hosting API + worker | Render / Fly / Railway / VPS | Must be **same region as Postgres + Redis** |
| Errors | Sentry (optional) | `SENTRY_DSN` |

### OpenAI note

- Keep **`gpt-4o-mini`** for launch (cost + latency).
- Stronger model = better rubric, **slower and more expensive** — buy only after workers + region are correct.
- Set provider budget alerts + optional Nest `AI_DAILY_BUDGET_USD`.

---

## 5. “Buy this for that problem” map

| Symptom | Likely cause | Buy / fix |
| --- | --- | --- |
| Submit takes many seconds (all modules) | DB far from API / chatty writes | Co-locate **Postgres + Nest**; Pro Supabase; code already batches saves |
| Writing submit OK but blank/slow scores | No worker or wrong Redis | **TCP Redis** + **worker process** + OpenAI on worker |
| Speaking upload OK, no AI | R2 public URL / worker / OpenAI | Fix `R2_PUBLIC_URL`; worker; OpenAI |
| Nest won’t start in production | Missing `REDIS_URL` (or other hard envs) | Set managed Redis URL |
| OTP email fails | Resend / domain | Resend + verified domain |
| FE fast, API slow | FE in one region, DB/API in Canada | Move **API+worker+Redis** next to DB (or move all) |

---

## 6. Minimum production shopping list

1. **Supabase Pro** (Postgres) — pooler + direct URLs, region chosen with API  
2. **Managed Redis TCP** (`REDIS_URL`) — same region  
3. **API host + Worker host** (two processes) — same region as DB/Redis  
4. **OpenAI** account with billing + alerts  
5. **Cloudflare R2** bucket + public URL  
6. **Resend** + domain  
7. **Stripe** live keys + webhook  
8. **ElevenLabs** if live speaking TTS is on  
9. Domain + TLS for `www` / `api`

---

## 7. What not to waste money on (for this latency path)

| Spend | Why it won’t fix submit → results |
| --- | --- |
| Only Vercel Pro / bigger frontend | Submit bottleneck is Nest → Postgres / AI worker |
| Only CDN / more R2 bandwidth | Media path, not grade path |
| Bigger Redis without a worker | Nothing consumes the queue |
| `gpt-4o` before region + worker are fixed | Pays more for a still-slow pipeline |
| Second “IELTS scoring SaaS” | Nest + OpenAI already own scoring |

---

## 8. Code already done (so paid infra can work)

As of the latency pass:

- Submit flushes dirty answers in **one batch** to Nest  
- L/R grades apply in **one SQL** update  
- Writing submit **enqueues** AI (does not wait on OpenAI HTTP)  
- Result page **polls** until writing/speaking scores appear  

Therefore production success = **region-aligned Postgres + Redis + always-on worker + OpenAI/R2**, not more frontend spend.
