# IELTS A to Z — Hackathon Project Documentation

**Product name:** IELTS A to Z (IELTSatoz)  
**Tagline:** Complete computer-delivered IELTS practice — Listening, Reading, Writing & Speaking with AI examiner feedback  
**Live product:** [https://www.ieltsatoz.com](https://www.ieltsatoz.com)

---

## 1. Problem

Millions of IELTS candidates need realistic exam practice, but most platforms fall short:

| Gap | Impact on students |
|-----|--------------------|
| Fragmented practice apps | No full Listening → Reading → Writing → Speaking mock experience |
| Weak Writing / Speaking feedback | Generic tips instead of criterion-level IELTS bands |
| Expensive human tutoring | Limited access for students in emerging markets |
| Unreliable scoring UX | Scores stuck “Preparing…”, free vs paid confusion, no clear progress |

**IELTS A to Z** closes this gap with a production-grade practice platform: exam-like UI, deterministic L/R scoring, AI Writing & Speaking examiners, subscriptions + pay-as-you-go access, and admin tools to publish content at scale.

---

## 2. Solution (what we built)

A full-stack **IELTS practice & mock-exam platform** where students:

1. Take **module practice** or **full mock tests** under timed, exam-like conditions  
2. Receive **band estimates** for all four skills  
3. Get **AI examiner feedback** for Writing and Speaking (rubric criteria, annotations, model answers, audio pronunciation)  
4. Unlock access via **plans, practice packs, or time-boxed prep windows**  
5. Track history, progress, and results in a student dashboard  

Admins author tests, manage users/billing, and control AI access — without students ever talking directly to the database.

---

## 3. Core features

### 3.1 Four IELTS skills

| Skill | What the platform does |
|-------|-------------------------|
| **Listening** | Timed sections, audio playback locks, word-limit answers, order-independent groups, raw → band conversion |
| **Reading** | Academic & General Training papers, separate band conversion tables, alternatives / TFNG-style matching |
| **Writing** | Task 1 & Task 2, 4-criterion AI rubric (TA/TR, CC, LR, GRA), annotations, vocabulary upgrades, grammar issues, improved response + highlights |
| **Speaking** | Parts 1–3 interview flow, cloud audio storage, Whisper transcript, AI rubric + **audio-based pronunciation** |

### 3.2 Exam modes

- **Full mock** — sequential L → R → W → S with overall band (`mean` of skill bands, half-band rounding)  
- **Module practice** — standalone Listening / Reading / Writing / Speaking  
- **Writing Task 1 / Task 2** practice packs  
- Autosave, timers, session lock, submit → async AI evaluation  

### 3.3 AI examiner intelligence

- **Writing:** Official-descriptor-aligned scoring + Master Examiner Knowledge (MEK) principles selected by task type & paper type (Academic / GT)  
- **Writing module band:** Task 2 weighted **twice** Task 1 → `(T1 + 2×T2) / 3`  
- **Speaking:** Fluency & Coherence, Lexical Resource, Grammatical Range & Accuracy, Pronunciation (from real audio, not transcript-only)  
- **Listening / Reading enrichment:** optional “why wrong” feedback without changing deterministic keys  
- Background workers so the exam UI is not blocked on model latency  

### 3.4 Commerce & access

| Model | Description |
|-------|-------------|
| **Subscriptions** | Monthly / yearly plans with mock & AI quotas |
| **Practice packs (PAYG)** | Buy mocks / skill practices / Writing tasks |
| **Preparation windows** | 7 / 14 / 30-day full-access periods |
| **Free samples** | Free tests stay free; paid gates enforced on the server |

**Access order:** Prep window → plan quota → pack balance → otherwise blocked.

### 3.5 Student & admin experience

**Students**

- Auth (email/password, Google, OTP)  
- Onboarding, practice hub, mock library  
- Results pages with skill breakdown & examiner-style feedback  
- Profile, orders, privacy export / delete  

**Admins / staff**

- Test & question catalog CRUD, AI-assisted generation  
- Plans, packs, promos, users, CMS pages, site settings  
- AI cost visibility and health checks  

---

## 4. How it works (system overview)

```mermaid
flowchart LR
  Browser[Student / Admin Browser] --> Next[Next.js Frontend]
  Next -->|JWT / BFF| Nest[NestJS API]
  Nest --> PG[(Postgres)]
  Nest --> Redis[(Redis + BullMQ)]
  Nest --> R2[(Cloudflare R2)]
  Worker[Nest Worker] --> Redis
  Worker --> PG
  Worker --> OpenAI[OpenAI]
  Nest --> Eleven[ElevenLabs]
  Nest --> Stripe[Stripe]
  Nest --> Resend[Resend]
```

### Request → result flow (Writing example)

1. Student writes Task 1 / Task 2 and submits  
2. Nest verifies entitlement (plan / pack / prep)  
3. Job enqueued on BullMQ → worker scores with Writing examiner + MEK (when enabled)  
4. Four criterion scores → task overall → Writing module band (T2 × 2)  
5. Frontend result page shows bands, feedback, annotations, improved response  

### Scoring principles

| Area | Rule |
|------|------|
| Listening / Reading | Deterministic answer-key scoring (no AI band override) |
| Writing | AI rubric; Task 2 double-weighted in module band |
| Speaking | AI rubric + acoustic pronunciation when audio exists |
| Overall mock | Mean of available L / R / W / S → nearest half band |
| Fairness | Same examiner knowledge for all students when globally enabled |

---

## 5. Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind, NextAuth |
| Backend | NestJS, TypeScript, Zod env validation, Swagger (locked in prod) |
| Database | PostgreSQL (Supabase) + Prisma |
| Jobs | Redis + BullMQ worker process |
| AI | OpenAI (rubrics, Whisper, generation) |
| Speech TTS | ElevenLabs (examiner voice) |
| Payments | Stripe Checkout + webhooks |
| Media | Cloudflare R2 |
| Email | Resend |
| Observability | Sentry, structured logs, health probes |
| Deploy | Frontend (Vercel-style) · Backend API + Worker (Railway) |

### Repositories

| Repo | Role |
|------|------|
| `ielts-v2-frontend` | Student + admin UI, BFF API routes |
| `ielts-v2-backend` | Domain logic, scoring, billing, AI workers |

---

## 6. Architecture highlights (engineering)

- **Modular monolith** — Nest modules: `identity`, `catalog`, `attempts`, `evaluation`, `billing`, `ai`, `media`, …  
- **Layered flow** — Controller → Service → Repository → Prisma  
- **Security** — JWT + refresh cookies, role guards, rate limits, CORS allowlist, Helmet  
- **Async AI** — Writing / Speaking evaluation on workers; exam UX stays responsive  
- **Entitlements on server** — UI locks alone are never trusted  
- **Versioned scoring metadata** — prompt / rubric / knowledge versions stored per evaluation  

---

## 7. Innovation / differentiators

1. **Full four-skill computer-delivered IELTS loop** in one product (not Writing-only or quiz-only)  
2. **Criterion-level AI Writing feedback** with annotations, vocab upgrades, and model rewrite  
3. **Speaking with real audio pronunciation**, not transcript-only guessing  
4. **Official-style band math** — GT vs Academic Reading tables, Writing T2×2 weighting, half-band rounding  
5. **Master Examiner Knowledge** — compact, task-aware scoring principles shared by all students  
6. **Flexible monetization** — subscription + packs + prep windows for different markets  
7. **Production ops** — queues, media storage, Stripe webhooks, health checks, cost controls  

---

## 8. Impact

| Stakeholder | Benefit |
|-------------|---------|
| Students | Realistic mocks, clear bands, actionable feedback without private tutors |
| Teachers / academies | Assignable practice, consistent scoring standards |
| Product / ops | Publish content, control AI spend, scale access models |
| Emerging markets | PAYG packs and prep windows lower the cost of serious practice |

---

## 9. Demo script (hackathon)

Suggested 3–4 minute flow:

1. **Landing / pricing** — show plans & packs  
2. **Start a Writing practice** — submit Task 1 + Task 2  
3. **Results** — criterion bands, feedback highlights, improved response  
4. **Speaking clip** (optional) — record → transcript + pronunciation  
5. **Full mock overall** (optional) — L/R deterministic + W/S AI → overall band  
6. **Admin peek** — publish a test / view catalog  

---

## 10. Project structure (workspace)

```
ielts_project_v2/
├── ielts-v2-frontend/     # Next.js student + admin app
├── ielts-v2-backend/      # NestJS API + worker
│   ├── src/modules/
│   │   ├── attempts/      # Exam engine
│   │   ├── evaluation/    # Writing / Speaking AI + MEK
│   │   ├── catalog/       # Tests & questions
│   │   ├── billing/       # Stripe & quotas
│   │   ├── identity/      # Auth & roles
│   │   └── ...
│   └── docs/              # Architecture & ops docs
├── SYSTEM_DESIGN.md
├── PRODUCTION_GO_LIVE.md
└── HACKATHON_PROJECT_DOCS.md   ← this file
```

**Key examiner knowledge file:**  
`ielts-v2-backend/src/modules/evaluation/domain/examiner-knowledge.ts`

---

## 11. Team / build notes

- Built as a **production platform**, not a prototype-only demo  
- Separate frontend & backend git remotes; independent deploy pipelines  
- Focus: measurable practice quality + reliable scoring UX + sustainable access models  

---

## 12. One-line pitch

> **IELTS A to Z is a computer-delivered IELTS practice platform that combines full four-skill mocks with AI examiner feedback, fair band calculations, and flexible pay-as-you-go access — so every student can prepare like the real exam.**

---

*Document purpose: Hackathon / pitch / portfolio overview of the IELTS A to Z project.*  
*For deeper engineering detail, see `SYSTEM_DESIGN.md` and `ielts-v2-backend/docs/architecture.md`.*
