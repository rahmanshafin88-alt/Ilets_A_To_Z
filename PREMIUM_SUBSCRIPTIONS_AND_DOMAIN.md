# IELTS A to Z — Premium Subscriptions & Live Domain

**Live domain:** `ieltsatoz.com` / `www.ieltsatoz.com` / `api.ieltsatoz.com`  
**Related:** `PRODUCTION_PAID_INFRA.md`, `PRODUCTION_GO_LIVE.md`

> এই ফাইলে **কোনো password / API key নেই**।

---

## Already paid (কিনতে হবে না)

এগুলো **ইতিমধ্যে paid / active** — নতুন করে কেনার দরকার নেই:

- OpenAI  
- Cloudflare R2  
- Resend  
- Stripe  
- ElevenLabs  

Env keys production-এ আছে; শুধু Render cutover / domain URL update করতে হতে পারে।

---

## 1. এখন কী কিনতে / আপগ্রেড করতে হবে

| # | Service | Plan | Action |
| --- | --- | --- | --- |
| 1 | **Supabase** | **Pro** | Project upgrade |
| 2 | **Redis Cloud** (`redis.io`) | Paid TCP | Production instance / plan |
| 3 | **Upstash Redis** | Paid REST | Production DB / token |
| 4 | **Render** | **Pro** workspace + paid compute | FE Web + API Web + Worker |
| 5 | **Domain** | `ieltsatoz.com` (already owned) | Render-এ custom domain connect |

**Note:** Upstash REST ≠ Redis Cloud TCP — দুটো আলাদা; দুটোই লাগবে।

---

## 2. Supabase Pro

| Free risk | Pro |
| --- | --- |
| Pause / soft limits | Production uptime |
| Limited backup | Backup / PITR |
| Compute pressure | Stable pooler + scale |

| Env (Nest) | Use |
| --- | --- |
| `DATABASE_URL` (pooler `6543` + `pgbouncer=true`) | API + Worker runtime |
| `DIRECT_URL` (direct `5432`) | `prisma migrate deploy` |

- [ ] Supabase → **Pro**
- [ ] Region ≈ Render API/Worker
- [ ] Pooler + direct URLs set
- [ ] Migrations deployed
- [ ] Backup / PITR on

---

## 3. Redis Cloud (TCP) — Nest `REDIS_URL`

BullMQ + Nest rate limit। Provider: **Redis Cloud** (`*.db.redis.io`).

| Item | Recommendation |
| --- | --- |
| Access | `redis://…` বা `rediss://…` (TLS prefer) |
| Region | Render API + Worker-এর কাছাকাছি |
| Memory | ~256MB–1GB start; queue depth দেখে scale |

- [ ] Paid Redis Cloud
- [ ] `REDIS_URL` on **API** + **Worker**
- [ ] `EMBED_EVAL_WORKERS=false`
- [ ] Worker always-on (Render Background Worker)

---

## 4. Upstash Redis (REST) — Frontend

| | Redis Cloud (TCP) | Upstash (REST) |
| --- | --- | --- |
| Env | `REDIS_URL` | `UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN` |
| App | Nest API + Worker | Next.js FE |
| BullMQ | ✅ | ❌ |

- [ ] Upstash paid / non-expiring for prod
- [ ] Token-এ `EVAL` / script permission OK
- [ ] FE Render-এ `UPSTASH_*` set
- [ ] Nest `REDIS_URL`-এর সাথে গুলিয়ে ফেলবেন না

---

## 5. Render Pro + compute

| Plan | Use |
| --- | --- |
| **Hobby** | Prototype only |
| **Pro (~$25/mo workspace)** | **Recommended** for live |

| Service | Type | Example command |
| --- | --- | --- |
| Frontend | Web | Next `npm start` / Docker |
| API | Web | `node dist/main` |
| Worker | Background Worker | `node dist/worker` |

> Free / spin-down instance নয় — তিনটাই **paid always-on**।

- [ ] Workspace → **Pro**
- [ ] FE + API + Worker
- [ ] Same region as Supabase + Redis
- [ ] Env paste from `.env.production`
- [ ] Auto-deploy from `tanim` (বা main)

---

## 6. Live domain → Render

| Role | Domain |
| --- | --- |
| App (Next) | `https://www.ieltsatoz.com` (+ apex → www) |
| API | `https://api.ieltsatoz.com` |
| Cookies | `AUTH_COOKIE_DOMAIN=.ieltsatoz.com` |

### Frontend custom domain

1. Render → FE Web Service → **Custom Domains**
2. Add `www.ieltsatoz.com` (+ optional apex)
3. DNS-এ Render-এর CNAME / ALIAS বসান
4. TLS automatic → green পর্যন্ত অপেক্ষা

### API custom domain

1. API Web Service → Custom Domains → `api.ieltsatoz.com`
2. DNS CNAME → Render target
3. Certificate active

### DNS (উদাহরণ)

| Type | Name | Target |
| --- | --- | --- |
| CNAME | `www` | `<fe>.onrender.com` |
| CNAME / ALIAS | `@` | Render apex **বা** www forward |
| CNAME | `api` | `<api>.onrender.com` |

> Exact target Render UI থেকে copy করুন।

### Domain-এর পর env

**Frontend:**

```text
NEXTAUTH_URL=https://www.ieltsatoz.com
NEXT_PUBLIC_APP_URL=https://www.ieltsatoz.com
IELTS_API_URL=https://api.ieltsatoz.com
```

**API + Worker:**

```text
APP_BASE_URL=https://www.ieltsatoz.com
CORS_ORIGIN=https://www.ieltsatoz.com,https://ieltsatoz.com
AUTH_COOKIE_DOMAIN=.ieltsatoz.com
TRUST_PROXY=1
```

### Domain checklist

- [ ] FE + API custom domains DNS green
- [ ] HTTPS on `www` এবং `api`
- [ ] `IELTS_API_URL` → `https://api.ieltsatoz.com` (পুরনো Railway URL সরিয়ে)
- [ ] CORS + cookie domain match
- [ ] Google OAuth redirect → `https://www.ieltsatoz.com/api/auth/callback/google`
- [ ] Stripe webhook → `https://api.ieltsatoz.com/api/v1/billing/webhook` (keys already paid)
- [ ] Login test from real domain

---

## 7. Buy / do order

```text
1. Supabase Pro
2. Redis Cloud (TCP) paid
3. Upstash Redis (REST) paid
4. Render Pro + always-on FE + API + Worker
5. Custom domains on Render (www + api)
6. Env URL cutover + smoke test
```

---

## 8. Done

- [ ] `https://www.ieltsatoz.com` on Render custom domain
- [ ] `https://api.ieltsatoz.com` healthy
- [ ] Writing submit → Worker → score (Redis Cloud + Worker)
- [ ] FE rate-limit OK (Upstash)
- [ ] কোনো free-tier sleep নেই

---

**Bottom line:** এখন কেনা/আপগ্রেড = **Supabase Pro** + **Redis Cloud** + **Upstash** + **Render Pro (FE/API/Worker)** + **`ieltsatoz.com` custom domain**। OpenAI / R2 / Resend / Stripe / ElevenLabs already paid।
