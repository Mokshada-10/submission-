# Northstar — Student Career Guidance & Opportunity Platform

Northstar is a full-stack **Student Career Guidance & Opportunity Platform** built with **Next.js (App Router), React, TypeScript, Tailwind CSS, Supabase, and PostgreSQL**. It guides students step by step from early career confusion to their first job:

**Career Discovery → Learning Roadmap → Skill Development → Projects → Hackathons → Internships → First Job**

---

## Key Features

- **Career Discovery (`/discover`)**: Interactive stage & interest assessment, Class 10→12 Stream Recommender (PCM, PCB, Commerce + Math, Humanities/Arts), career match scoring, and Day-in-the-Life guides across 8 modern tracks.
- **Learning Roadmaps (`/roadmaps`)**: Structured Foundation → Core → Advanced milestones with curated resources, estimated durations, and persisted skill completion tracking.
- **Project Hub & Build Studio (`/projects`)**: Guided beginner (`Level 0`) to capstone (`Level 2`) project blueprints with step-by-step checklists, stuck tips, and GitHub/live demo link persistence.
- **Hackathon Finder (`/hackathons`)**: Searchable student hackathons filtered by mode, eligibility, and active career track with deadline countdown badges, bookmarks, and registration tracking.
- **Internship Finder (`/internships`)**: Student internships with live **Skill Match %** calculated against completed roadmap skills, work-mode/experience filters, bookmarks, and application tracking.
- **Job Preparation (`/jobs`)**:
  - **ATS Resume Builder**: Live editor with one-click import of completed Northstar skills & projects + clean Print/PDF export.
  - **Interview Prep**: Role-specific Technical, Behavioral, Case Study, and System Thinking questions with hints, sample answers, and confidence tracking.
  - **Entry-Level Jobs**: Fresher job listings with skill match indicators and tracker integration.
- **AI Career Assistant (`/assistant` & global drawer)**: Context-aware career mentor reading the student's live stage, active career, skills, and project progress. Supports optional server-side `GEMINI_API_KEY` or `OPENAI_API_KEY` with automatic fallback to the built-in guidance engine.
- **Student Dashboard (`/dashboard`)**: 7-stage progress stepper, roadmap/project KPIs, personal weekly Goals CRUD, Saved Opportunities, and Application Tracker (`Saved → Applied → Interviewing → Offer → Rejected`).
- **Admin Dashboard (`/admin`)**: Role-based protected console for managing user roles/activation status and publishing or deleting platform content (hackathons, internships, jobs).

---

## Architecture & Security Highlights

- **Authentication & Sessions**:
  - Supports **Supabase Auth** (`@supabase/ssr` + `@supabase/supabase-js`) in production, or an automatic **Local Persistent Store (`data/local-db.json`)** for instant zero-config local execution.
  - Passwords hashed with `crypto.scryptSync` (16-byte per-user random salt) and verified via `crypto.timingSafeEqual`.
  - Session tokens signed with HMAC-SHA256 in `HttpOnly`, `SameSite=Lax`, `Secure` (production) cookies.
- **Authorization & Database RLS**:
  - Role-Based Access Control (`student` / `admin`) enforced on every protected API handler.
  - Complete PostgreSQL **Row Level Security (RLS)** policies in [`supabase/migrations/002_rls_policies.sql`](./supabase/migrations/002_rls_policies.sql).
- **Input Validation, XSS, SQLi & CSRF Protection**:
  - Strict **Zod** schemas on all API endpoints (`src/lib/validation/schemas.ts`).
  - Parameterized Supabase queries (zero raw SQL concatenation).
  - Plain-text and URL protocol sanitization (`http:`/`https:` only) + strict `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Strict-Transport-Security` headers in `next.config.ts`.
  - CSRF Origin and `Sec-Fetch-Site` enforcement on all mutating endpoints (`src/lib/security/csrf.ts`).
- **API Rate Limiting & Performance**:
  - Sliding-window rate limiter (`src/lib/security/rate-limit.ts`) returning `429 Too Many Requests` with `Retry-After` headers.
  - Indexed PostgreSQL schema, `unstable_cache` with on-demand `revalidateTag("catalog")` invalidation, and HTTP `Cache-Control` headers on public catalog endpoints.

---

## Local Development Setup

### Prerequisites
- **Node.js 20+ LTS** (recommended `v22.x`) and `npm`

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
```bash
cp .env.example .env.local
```
- To run immediately in **Local Persistent Demo Mode**, leave `NEXT_PUBLIC_SUPABASE_URL` blank and set a strong `SESSION_SECRET`.
  - **Demo Student:** `student@northstar.edu` / `Student@123`
  - **Demo Admin:** `admin@northstar.edu` / `Admin@123`
- To connect **Supabase & PostgreSQL**, fill in:
  - `NEXT_PUBLIC_SUPABASE_URL`
  - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
  - `SUPABASE_SERVICE_ROLE_KEY` (server-only)
  - Optional: `GEMINI_API_KEY` or `OPENAI_API_KEY` (server-only)

### 3. Run Supabase Migrations & Seed (When Using PostgreSQL/Supabase)
Run the SQL files in order inside your Supabase SQL Editor or via Supabase CLI:
1. `supabase/migrations/001_initial_schema.sql`
2. `supabase/migrations/002_rls_policies.sql`
3. `supabase/seed.sql`

### 4. Start the Application
```bash
npm run dev
```
Open `http://localhost:3000`.

---

## Testing & Verification

```bash
# TypeScript static typecheck
npm run typecheck

# Unit & security tests (Vitest)
npm test

# Production build check
npm run build
npm run start
```

---

## Deployment Instructions (Vercel + Supabase)

1. **Provision Supabase Project**:
   - Execute `001_initial_schema.sql`, `002_rls_policies.sql`, and `seed.sql` in Supabase SQL Editor.
   - Promote your admin user in `public.profiles` (`UPDATE public.profiles SET role = 'admin' WHERE email = 'you@domain.com';`).
2. **Deploy to Vercel**:
   - Connect this repository to Vercel.
   - Add `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `SESSION_SECRET` (and optional `GEMINI_API_KEY`) in Vercel Project Environment Variables.
   - Vercel automatically builds with `npm run build` and serves over HTTPS.
