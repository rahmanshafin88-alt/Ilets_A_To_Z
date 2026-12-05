# IELTSatoz — Project Status Report for Client

**Prepared:** 11 November 2026  
**Agreed target:** Production go-live — **Friday, 13 November 2026**  
**Product:** Computer-delivered IELTS practice platform (mocks, module practice, Master-AI scoring, pay-as-you-go access)

---

## 1. Executive summary

The platform has been rebuilt as a modern **NestJS API + Next.js frontend** architecture, with Postgres as the system of record, Redis-backed background workers for AI scoring, and Stripe for commerce.

| Dimension | Status |
| --- | --- |
| **Backend (API + workers)** | **~92% complete** — core modules shipped; remaining work is ops cutover and a few non-blocking polish items |
| **Frontend (student + admin)** | **~90% complete** — exam UX, catalogs, pricing, dashboards, admin CMS live against Nest |
| **Overall product (code)** | **~90% complete** |
| **Production readiness (code + ops)** | **~85%** — code is go-live capable; Friday launch depends on live infrastructure, secrets, worker uptime, and four-skill smoke tests |

**Bottom line for Friday:** We are in the **cutover and verification** phase, not the “still building the product” phase. Opening paid traffic on Friday is realistic **if** production environment checklist items below are completed and signed off (live Stripe webhook, always-on AI worker, email domain, storage public URL, content smoke).

---

## 2. How we are building the product

### 2.1 Architecture (high level)

```
Students / Admins
       │
       ▼
 Next.js (Vercel)          ← UI, NextAuth session, BFF routes
       │  HTTPS + JWT
       ▼
 NestJS API                 ← Auth, catalog, attempts, billing, media, CMS
       │
       ├── Supabase Postgres (Prisma)
       ├── Redis (BullMQ queues + rate limits)
       ├── Cloudflare R2 (speaking audio / media)
       ├── Stripe (checkout + webhooks)
       ├── OpenAI (Writing / Speaking rubrics, Whisper, feedback)
       ├── ElevenLabs (speaking examiner TTS)
       └── Resend (OTP / transactional email)

 NestJS Worker (separate process)
       └── Consumes writing / speaking / objective-feedback queues
```

- **Frontend** is not the system of record. It talks to Nest through authenticated BFF routes.
- **Backend** owns entitlements, scoring, billing fulfillment, and AI spend controls.
- **AI scoring runs asynchronously** after submit so the exam UI is not blocked on model latency.

### 2.2 Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16, React 19, NextAuth, TypeScript, Sentry |
| Backend API | NestJS 12, TypeScript, Zod env validation, Helmet, Swagger (locked in prod) |
| Data | PostgreSQL (Supabase) via Prisma |
| Jobs | Redis + BullMQ (dedicated `node dist/worker` process) |
| Auth | JWT access + HttpOnly refresh cookie; Google Sign-In; email OTP (Resend) |
| Payments | Stripe Checkout (plans, practice packs, Prepare access windows, promos) |
| AI | OpenAI (evaluation models + Whisper); ElevenLabs (live speaking TTS) |
| Media | Cloudflare R2 |
| Observability | Sentry (API + frontend), structured logging, `/health/live` + `/health/ready` |
| Deploy model | API and worker as separate processes (Docker / Render / Railway / Fly patterns documented) |

### 2.3 What students and admins get today

| Area | Capability |
| --- | --- |
| Catalog | Full mocks + Listening / Reading / Writing / Speaking practice |
| Exam engine | Timed attempts, session lock, sequential full-mock modules, submit + results |
| Master-AI | Writing rubric feedback; Speaking transcript + rubric; L/R “why wrong” enrichment |
| Commerce | Prepare day-windows, mock/practice packs, promos, Stripe confirm + webhook fulfill |
| Access control | Free vs paid gates on Nest (UI lock alone is never trusted) |
| Admin | Tests, users, plans/packs, Site Settings (including AI access toggles), CMS pages |
| Free vs paid AI | Site Settings control whether free/pack/prep attempts include Writing/Speaking AI |

---

## 3. Completion percentages

These figures reflect **feature and engineering completeness** as of this report (not marketing copy).

### 3.1 Backend — **~92%**

| Module | Status |
| --- | --- |
| Identity / auth / roles | Done |
| Catalog + publish gates | Done |
| Attempts / scoring / results | Done |
| Billing / Stripe / promos / entitlements | Done |
| Evaluation queues + AI gateway | Done |
| Media / TTS / settings / CMS / prepare | Done |
| Security hardening (service token, cookie refresh, Swagger, throttling) | Done |
| Remaining | Live env cutover, optional polish (session device revoke, a few BFF AI paths still to consolidate onto Nest) |

### 3.2 Frontend — **~90%**

| Area | Status |
| --- | --- |
| Public marketing + pricing | Done |
| Student exam / practice / mocks / results | Done |
| Dashboards + premium / orders | Done |
| Admin CMS + test authoring | Done |
| BFF → Nest switch-over (Mongo runtime removed from FE) | Done |
| Remaining | Prefer Nest-only media for speaking upload; remove leftover legacy queue helpers; strengthen automated FE tests |

### 3.3 Combined product — **~90%**

The student journey **browse → purchase/access → sit exam → Master-AI result** is implemented end-to-end in code. What remains before a confident Friday launch is primarily **production configuration, content verification, and smoke testing**, not greenfield feature work.

---

## 4. Production readiness — **~85%**

| Pillar | Score | Comment |
| --- | ---: | --- |
| Product completeness | 92% | Exam → result pipeline complete |
| Security & entitlements | 90% | Free/paid enforcement, AI policy, Stripe/promo hardening |
| Reliability & deployability | 82% | Docker/API+worker + health checks; **live deploy must be executed** |
| Performance | 78% | Deferred AI enqueue + DB indexes; monitor DB latency under load |
| Observability & QA | 75% | Sentry + Nest tests/scripts; expand FE automated coverage |
| Content / data cutover | 70% | Import/backfill tooling ready; **prod content must be verified** |

**Weighted production readiness ≈ 85%.**

### What 85% means in practice

| Question | Answer |
| --- | --- |
| Is the codebase ready to deploy? | **Yes** |
| Can we open paid production traffic *without* finishing the ops checklist? | **No** — that would be premature |
| Is Friday go-live achievable? | **Yes**, if the checklist in §5 is completed and smoke tests pass |
| What gets us to ~95%? | Green live smoke (all four skills) + explanation backfill + alerts + worker proven under real load |

---

## 5. Friday go-live — what must be true

These are **launch gates**, not optional nice-to-haves.

### Infrastructure & secrets
- [ ] Production Postgres migrations applied (`prisma migrate deploy`)
- [ ] Managed Redis (`REDIS_URL`) online with TLS
- [ ] API process **and** separate **worker** process always running
- [ ] Cloudflare R2 configured; **public URL** verified for speaking evaluation
- [ ] Stripe **live** keys + webhook delivering to Nest (signature verified)
- [ ] Resend domain verified (SPF/DKIM); OTP / reset email tested
- [ ] CORS, cookie domain, and app URLs aligned (`www` + `api` recommended)
- [ ] `SERVICE_API_TOKEN` (Nest) matches `IELTS_API_TOKEN` (frontend BFF)
- [ ] Swagger disabled or password-protected in production
- [ ] Sentry DSNs set; basic error alerting on

### Product / content verification
- [ ] Published catalog spot-check (Listening, Reading, Writing, Speaking, full mock)
- [ ] Objective explanations backfilled where missing
- [ ] Real purchase path: Prepare **or** pack → entitlement visible on dashboard
- [ ] Free user **cannot** start paid content or consume unpaid Master-AI against policy
- [ ] Smoke: one Writing + one Speaking attempt produce rubric results (not stuck pending)
- [ ] Smoke: Listening/Reading wrong answers show explanations / AI “why” where enabled

### Commercial / legal posture
- [ ] Privacy & terms reflect AI scoring and audio storage
- [ ] Student-facing copy: practice scores are **not** official IELTS results

---

## 6. Issues and residual risks (honest view)

Nothing here blocks completing the product architecture. These items affect **launch confidence** or **post-launch hardening**.

### Must handle before or at Friday launch (ops / content)

| Item | Impact |
| --- | --- |
| Always-on Nest worker + Redis | Without this, Master-AI results stay pending |
| Live Stripe webhook + confirm smoke | Without this, paid entitlements may not apply reliably |
| R2 public URL + Resend domain | Speaking AI and email auth break in production |
| Catalog explanation completeness | L/R results feel thin or incomplete |

### Should address soon after launch (engineering polish)

| Item | Impact |
| --- | --- |
| Some frontend AI helper routes still call OpenAI directly | Prefer Nest gateway for budget/entitlement consistency |
| Speaking upload still has a Next.js R2 path | Prefer Nest media for a single secret surface |
| Maintenance mode flag not fully enforced on exam routes | Admin toggle is incomplete as a hard kill-switch |
| Documentation drift (legacy Mongo mentions in older READMEs) | Confusing for new engineers; runtime is Postgres/Nest |
| FE automated test coverage thinner than Nest | Higher regression risk on UI-only changes |

### Not launch blockers

- Per-device session revoke UI  
- Receipt / invoice polish  
- Stronger Google token verification (JWKS) as a future hardening step  
- Optional DB region optimization if submit latency feels high for target geography  

**Security note (already addressed in recent hardening):** free vs paid catalog access, Master-AI Site Settings enforcement, mock-pack vs practice unlock alignment, and promo redemption only after Stripe fulfillment.

---

## 7. How quality and cost are controlled

| Control | Purpose |
| --- | --- |
| Entitlements on Nest | Free users cannot start paid mocks/practice without purchase or grant |
| Site Settings AI Access | Toggle bundled Writing/Speaking AI for free / pack / prep attempts |
| `AI_DAILY_BUDGET_USD` | Hard stop on runaway OpenAI spend |
| Content-hash skip | Avoid re-billing identical AI evaluations |
| Deferred queue enqueue | Keep exam submit responsive under AI load |
| Separate worker process | Scale scoring independently from the HTTP API |

---

## 8. Timeline stance for Friday, 13 November 2026

| Phase | State |
| --- | --- |
| Architecture & module port (Mongo → Nest/Postgres) | Complete |
| Security & billing entitlement hardening | Complete (recent pass) |
| Production go-live preparation | **In progress — critical path for Friday** |
| Post-launch polish (P1 consolidations above) | Planned immediately after stable traffic |

**Recommendation:** Treat Friday as a **controlled production launch** (real keys, real worker, monitored smoke), not a soft staging demo. If any launch gate in §5 fails late Thursday, delay paid advertising traffic until that gate is green—the codebase will still be ready.

---

## 9. One-page scorecard

| Metric | Score |
| --- | ---: |
| Backend complete | **~92%** |
| Frontend complete | **~90%** |
| Overall product complete | **~90%** |
| Production readiness | **~85%** |
| Friday go-live confidence (given §5 done) | **High** |
| Friday go-live confidence (if §5 incomplete) | **Low — do not open paid traffic** |

---

## 10. Closing

We have moved from a legacy monolithic Next/Mongo style runtime to a **production-oriented modular stack**: Nest API, dedicated AI workers, Postgres, Redis, Stripe, and a Next.js BFF. Feature work for the core IELTS practice product is substantially complete. The remaining work for Friday is the same work every serious SaaS launch requires: **live credentials, always-on workers, content verification, and end-to-end smoke across all four skills.**

We are happy to walk through the architecture diagram, the Friday checklist, or a live demo of free vs paid + Master-AI entitlements on request.

---


