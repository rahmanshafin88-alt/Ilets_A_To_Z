# IELTS A to Z — Complete System Design

**Audience:** Client / product / technical stakeholders  
**Scope:** Full frontend + backend platform (how it is built, how it runs, how users relate in the data model)  
**Repos:**  
- Frontend: `ielts-v2-frontend` (Next.js) — [github.com/ieltsatoz/ielts-v2-frontend](https://github.com/ieltsatoz/ielts-v2-frontend)  
- Backend: `ielts-v2-backend` (NestJS) — [github.com/ieltsatoz/ielts-v2-backend](https://github.com/ieltsatoz/ielts-v2-backend)  
**Related:** `PRODUCTION_GO_LIVE.md`, `CLIENT_PROJECT_STATUS.md`

---

## 1. Product overview

IELTS A to Z is an end-to-end IELTS practice and mock-exam platform:

| Capability | What the student gets |
| --- | --- |
| **Listening / Reading** | Timed practice & mocks, answer-key scoring, band estimate, interactive review |
| **Writing** | Task 1 / Task 2 essays, AI rubric (4 criteria), annotations, vocab upgrades, model rewrite, PDF export |
| **Speaking** | Part 1–3 interview flow, recordings on cloud storage, Whisper transcript + AI rubric |
| **Full mock** | Sequential L → R → W → S, one overall band, skill breakdown + examiner summary |
| **Commerce** | Plans, credit packs, prep (time-based) access via Stripe |
| **Admin / CMS** | Catalog authoring, publish tests, AI cost visibility, site settings |

**Design principle:** The browser never talks to the database. All domain rules (scoring, entitlements, Stripe webhooks, AI jobs) live in Nest. Next.js is the student/admin UI plus a thin BFF (Backend-for-Frontend) that attaches the user’s session token to Nest calls.

---

## 2. High-level system architecture

```mermaid
flowchart LR
  subgraph Client
    Browser[Student / Admin Browser]
  end

  subgraph Frontend["Frontend — Next.js 16"]
    UI[App Router UI]
    NextAuth[NextAuth Session]
    BFF["API routes / BFF proxies"]
  end

  subgraph Backend["Backend — NestJS 12"]
    API["REST API /api/v1"]
    Worker["BullMQ Worker"]
  end

  subgraph Data
    PG[(Supabase Postgres)]
    Redis[(Managed Redis)]
    R2[(Cloudflare R2)]
  end

  subgraph External
    OpenAI[OpenAI]
    Eleven[ElevenLabs]
    Stripe[Stripe]
    Resend[Resend Email]
  end

  Browser --> UI
  Browser --> NextAuth
  UI --> BFF
  NextAuth --> API
  BFF --> API
  API --> PG
  API --> Redis
  Worker --> Redis
  Worker --> PG
  API --> R2
  Worker --> R2
  Worker --> OpenAI
  API --> OpenAI
  API --> Eleven
  API --> Stripe
  API --> Resend
```

### Runtime roles

| Process | Responsibility |
| --- | --- |
| **Next.js (e.g. Vercel)** | Pages, dashboards, exam UI, NextAuth cookies, BFF proxies to Nest |
| **Nest API** | Auth, catalog, attempts, billing, live results, Stripe webhooks |
| **Nest Worker** | Async AI: writing evaluation, speaking evaluation, objective “why” feedback |
| **Postgres** | System of record (users, catalog, attempts, billing, AI ledger) |
| **Redis** | Job queues + rate limiting (required in production) |
| **R2** | Speaking audio (and related media) |

> Scoring and entitlement logic must **not** run as Vercel serverless long-lived workers. AI queues run on the Nest worker process.

---

## 3. Repository & module map

### 3.1 Frontend (`ielts-v2-frontend`)

| Area | Location | Role |
| --- | --- | --- |
| Public / marketing | `src/app/(main)/` | Home, pricing, practice hubs, legal |
| Auth UI | `src/components/auth/`, NextAuth route | Login, OTP, Google |
| Student dashboard | `src/app/dashboard/students/` | Progress, results, profile |
| Admin | `src/app/dashboard/admin/` | Tests, content, AI cost, settings |
| Live exam | `src/app/exam/`, `src/components/exam/` | CD-IELTS style take flow |
| Results UX | `src/components/results/**` | Listening / Reading / Writing / Speaking / Full mock |
| Result adapters | `src/lib/results/adapters/mapLiveResult.ts` | Nest live payload → UI models |
| Nest bridge | `src/lib/nestApi.ts`, `nestAuth.ts`, `exam/nestAttemptBridge.ts` | Authenticated calls to API |

### 3.2 Backend (`ielts-v2-backend`)

| Module | Responsibility |
| --- | --- |
| `identity` | Register, login, OTP, Google, JWT + refresh rotation |
| `catalog` | Tests, sections, groups, questions, publish, compose |
| `attempts` | Start / save / submit / live result / eval status |
| `evaluation` | Rubric prompts, persist eval JSON, band helpers |
| `jobs` | BullMQ processors (writing / speaking / objective feedback) |
| `billing` | Stripe, plans, packs, prep, entitlements, quotas |
| `ai` | Gateway, usage ledger, pricing |
| `media` | R2 storage, ElevenLabs TTS |
| `settings` / `cms` / `content` | Site settings, pages, guides |
| `analytics` / `notifications` / `health` | Ops & observability |

Layering: **Controller → Service → Repository → Prisma**.

---

## 4. How the system works (end-to-end flows)

### 4.1 Authentication

```mermaid
sequenceDiagram
  participant U as User
  participant FE as Next.js + NextAuth
  participant API as Nest Identity
  participant DB as Postgres

  U->>FE: Email/password or Google
  FE->>API: POST /api/v1/auth/login (or /google, /otp/*)
  API->>DB: Verify user / OTP / create session
  API-->>FE: Access JWT + refresh (HttpOnly cookie)
  FE->>FE: NextAuth session stores accessToken
  FE->>API: Bearer accessToken on protected calls
  Note over FE,API: On 401, refresh via /auth/refresh then retry
```

- **Roles:** `student` | `staff` | `admin` | `super_admin`
- **OTP:** Signup / login OTP (toggleable in site settings). After a verified login OTP, password-only login can skip OTP for a short window.
- **Refresh tokens** are hashed in `refresh_tokens` and rotated safely under concurrent BFF calls.

### 4.2 Taking an exam (attempt lifecycle)

```mermaid
stateDiagram-v2
  [*] --> in_progress: Start attempt\n(charge entitlement)
  in_progress --> in_progress: Save answers (batch)
  in_progress --> evaluated: Submit L/R only\n(objective grade)
  in_progress --> submitted: Submit W/S or full mock\n(AI enqueue)
  submitted --> evaluated: AI jobs finish\n(bands updated)
  evaluated --> [*]
```

| Step | What happens |
| --- | --- |
| **Start** | Check entitlement → charge pack/plan/prep if paid → snapshot catalog into `questionSnapshot` → status `in_progress` |
| **Save** | Upsert `Answer` rows; session lock via `activeSessionId` |
| **Submit (L/R)** | Grade against answer key → set bands → status `evaluated` → optional AI “why” jobs |
| **Submit (W/S / full)** | Status `submitted` → enqueue BullMQ writing/speaking jobs (no long OpenAI wait in HTTP) |
| **Poll results** | Client calls live result + eval status; UI shows pending → scored as workers finish |

### 4.3 Scoring by skill

| Skill | Score source | AI / media |
| --- | --- | --- |
| **Listening** | Objective `correctAnswer` → band table | Optional OpenAI explanation for wrong answers; catalog audio / TTS bank |
| **Reading** | Same as listening | Same + passage evidence mapping in result UI |
| **Writing** | OpenAI rubric JSON → 4 criteria, annotations, improved response | OpenAI (heavy); Task 2 weighted 2× in overall writing band |
| **Speaking** | Audio on R2 → Whisper → OpenAI rubric | OpenAI + R2; examiner TTS via ElevenLabs |
| **Full mock** | Aggregate half-bands across skills | Mix of the above |

### 4.4 Result pages (student-facing)

After submit, the student opens skill or full-mock result routes. The BFF loads Nest `liveResult`, then `mapLiveResult` builds UI models:

- Interactive transcript / passage review  
- Vocabulary, corrections, band analysis  
- Real **PDF download** (not only print)  
- Free preview mode (`?free=1`) limits AI depth with consistent teasers  

### 4.5 Billing & entitlements

| Product type | Model | Grants |
| --- | --- | --- |
| **Plan** | Subscription (+ Stripe) | Feature JSON: modules, limits, AI quotas |
| **Credit pack** | One-time credits | Mock / listening / reading / writing / speaking counters |
| **Prep access** | Time window (`endsAt`) | All-skill access until expiry |

On **start attempt**, Nest decides `canStart` then **charges** from prep → plan → pack (recorded on `Attempt.accessQuotaSource`). Stripe webhooks fulfill purchases into credits, prep, or subscription rows. AI evaluation access can also be controlled by admin **AI access policy** (bundle with free/paid attempts).

---

## 5. User relational model

### 5.1 User at the centre

```mermaid
erDiagram
  USER ||--o{ REFRESH_TOKEN : has
  USER ||--o{ ATTEMPT : takes
  USER ||--o{ SUBSCRIPTION : holds
  USER ||--o| USER_CREDIT_BALANCE : owns
  USER ||--o| USER_PREP_ACCESS : owns
  USER ||--o{ CREDIT_LEDGER : audited_by
  USER ||--o{ PREP_ACCESS_LEDGER : audited_by
  USER ||--o{ COMMERCE_ORDER : purchases
  USER ||--o{ AI_USAGE_ENTRY : incurs
  USER ||--o{ TEST : creates_as_admin

  PLAN ||--o{ SUBSCRIPTION : offered_as

  TEST ||--o{ SECTION : contains
  SECTION ||--o{ QUESTION_GROUP : contains
  QUESTION_GROUP ||--o{ QUESTION : contains
  TEST ||--o{ ATTEMPT : sat_as

  ATTEMPT ||--o{ ANSWER : has
  ATTEMPT ||--o{ AI_USAGE_ENTRY : tracked_on
  ANSWER ||--o{ AI_USAGE_ENTRY : tracked_on
```

### 5.2 User profile fields (business meaning)

| Group | Fields (examples) |
| --- | --- |
| Identity | `id`, `email`, `name`, `role`, `passwordHash`, `image` |
| Goals | `targetScore`, `targetListening/Reading/Writing/Speaking`, `nextExamDate`, `preferredExamType` |
| Background | nationality, first language, prior IELTS self-report scores |
| Commerce | `stripeCustomerId`, `currency`, `country` |
| Auth ops | email verified, OTP hash/expiry/purpose, login OTP grace, password reset |
| Onboarding | `onboardingCompletedAt`, `acceptedTerms`, `practiceReason` |

### 5.3 Core relations (cardinality)

| From | To | Type | Meaning |
| --- | --- | --- | --- |
| User | RefreshToken | 1:N | Logged-in sessions |
| User | Attempt | 1:N | Every practice/mock sitting |
| Attempt | Answer | 1:N | One row per question answered |
| User | Subscription | 1:N | Plan memberships over time |
| User | UserCreditBalance | 1:1 | Remaining pack credits |
| User | UserPrepAccess | 1:1 | Prep expiry timestamp |
| User | CreditLedger / PrepAccessLedger | 1:N | Immutable purchase/consume audit |
| User | CommerceOrder | 1:N | Stripe checkout fulfillments |
| User | AiUsageEntry | 1:N | AI cost ledger (optional FKs to attempt/answer/test) |
| User | Test | 1:N | Admin-authored catalog |

### 5.4 Attempt & Answer (exam graph)

**Attempt** stores:

- Who (`userId`) and which catalog test (`testId`)  
- Status: `in_progress` → `submitted` → `evaluated`  
- Timing: `startedAt`, `submittedAt`, `durationSeconds`, `expiresAt`  
- Full-mock progress: `moduleProgress` JSON  
- Frozen content: `questionSnapshot` (answers always score against the snapshot)  
- Bands: `listeningBand`, `readingBand`, `overallBand`, etc.  
- Entitlement used: `accessQuotaSource` (`free` | `prep` | `plan` | `pack`)

**Answer** stores:

- Student response (`selectedOption`, `textAnswer`, `matchedAnswer`, `booleanAnswer`)  
- Objective grade (`isCorrect`, `marksAwarded`)  
- AI payloads: `writingEvaluation`, `speakingEvaluation`, `objectiveFeedback` (JSON)  
- Speaking media: `audioUrl` (R2)

### 5.5 Catalog hierarchy

```
Test
 └─ Section (listening_part | reading_passage | writing_task | speaking_part)
     └─ QuestionGroup (question type + instruction block)
         └─ Question (prompt, options, correctAnswer, speakingPrompt, …)
```

Published tests are what students sit. Attempts never mutate live catalog mid-exam because of `questionSnapshot`.

### 5.6 Roles & access

| Role | Typical access |
| --- | --- |
| `student` | Practice, mocks, results, billing |
| `staff` | Limited ops / support surfaces |
| `admin` / `super_admin` | Catalog, AI cost, settings, CMS |

`RolePageAccess` rows can override which dashboard pages each role may open.

---

## 6. Data stores & external services

| Service | Used for |
| --- | --- |
| **Supabase Postgres** | All durable domain data |
| **Redis** | BullMQ queues + Nest throttling |
| **Cloudflare R2** | Speaking recordings (eval downloads via public URL) |
| **OpenAI** | Writing/speaking rubrics, Whisper, optional L/R “why”, TTS/generation |
| **ElevenLabs** | Live speaking examiner voice |
| **Stripe** | Checkout + webhooks |
| **Resend** | OTP / password reset / transactional email |
| **Sentry** (optional) | Error monitoring |
| **Google OAuth** (optional) | Sign-in |

Detailed buy/ops checklist: see `PRODUCTION_GO_LIVE.md`.

---

## 7. API surface (conceptual)

Base path: **`/api/v1`**

| Domain | Examples |
| --- | --- |
| Auth | `/auth/register`, `/auth/login`, `/auth/otp/*`, `/auth/refresh`, `/auth/google` |
| Catalog | Published tests for students; admin CRUD under `/admin/catalog/*` |
| Attempts | Start, save answers, submit, `/:id/live`, `/:id/eval-status` |
| Billing | Packs, plans, prep, Stripe checkout + webhook |
| Media / AI | Speaking TTS, internal AI gateway (worker-driven scoring) |
| Health | `/health/live`, `/health/ready` |

Frontend BFF routes under `src/app/api/**` forward the session Bearer token to these Nest endpoints.

---

## 8. Security model (summary)

- Passwords hashed; JWT access tokens short-lived; refresh tokens hashed at rest  
- HttpOnly refresh cookie scoped to auth paths  
- Global JWT + roles + throttling guards on Nest  
- Stripe webhook signature verification  
- Entitlements and AI quotas enforced **server-side** (not only UI)  
- CORS / cookie domain aligned for `www` + `api` production hosts  

---

## 9. Deployment topology

```mermaid
flowchart TB
  Users[Users] --> CDN[Frontend host\ne.g. Vercel]
  CDN --> API[Nest API\ne.g. Render/Fly/Railway]
  API --> Worker[Nest Worker\nsame image, entry worker]
  API --> PG[(Supabase)]
  Worker --> PG
  API --> Redis[(Redis)]
  Worker --> Redis
  Worker --> OpenAI
  API --> Stripe
  API --> R2
```

**Release notes:**

- Run `prisma migrate deploy` once per release (API side).  
- Keep API + worker + DB in the **same region** for latency.  
- Frontend Redis (Upstash REST) ≠ BullMQ Redis — Nest needs a TCP `REDIS_URL`.

---

## 10. Result & quality pipeline (what “production-ready results” means)

| Layer | Responsibility |
| --- | --- |
| Nest evaluation | Persist truthful bands + AI JSON on answers |
| Live result API | Assemble attempt + catalog + eval status |
| FE adapters | Map to skill UIs; weighted writing; speaking clips/timestamps; PDF export |
| Workers | Drain writing/speaking/objective queues after submit |

Listening/Reading bands come from the **answer key**. Writing/Speaking bands are **AI estimates** (clearly labelled in the UI). Full-mock overview combines all four skills.

---

## 11. Glossary

| Term | Meaning |
| --- | --- |
| **BFF** | Next.js API route that calls Nest with the user’s token |
| **Attempt** | One sitting of a test by a user |
| **Snapshot** | Frozen question set copied onto the attempt at start |
| **Entitlement** | Right to start a test (free / prep / plan / pack) |
| **Live result** | Pollable Nest payload while AI may still be pending |
| **Half-band** | IELTS-style 0.5 increments (e.g. 6.0, 6.5) |

---

## 12. Document ownership

| Document | Purpose |
| --- | --- |
| **This file (`SYSTEM_DESIGN.md`)** | Complete system design + user relational model for client |
| `CLIENT_PROJECT_STATUS.md` | Status / readiness narrative |
| `PRODUCTION_GO_LIVE.md` | Paid services, env vars, go-live checklist |

---

*Generated from the live IELTS A to Z frontend and backend codebases (Nest modular monolith + Next.js BFF on Postgres).*
