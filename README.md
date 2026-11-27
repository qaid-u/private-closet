<div align="center">

# 👗 Private Closet (MyStyle AI)

**Your wardrobe, your style, reimagined: outfit suggestions assembled strictly from clothes you already own.**

<a href="https://mystyle-ai-three.vercel.app/"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20LIVE%20DEMO-Open%20MyStyle%20AI-2F5D50?style=for-the-badge&logoColor=white" alt="Live Demo" height="48"></a>

![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%26%20DB-3ECF8E?logo=supabase&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-AI-8E75B2?logo=googlegemini&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8?logo=pwa&logoColor=white)
![Vitest](https://img.shields.io/badge/Tested%20with-Vitest%20%2B%20Playwright-6E9F18?logo=vitest&logoColor=white)

</div>

---

## 🎬 Demo

Try it now: **[mystyle-ai-three.vercel.app](https://mystyle-ai-three.vercel.app/)** (use *Explore Demo Closet* on the landing page).

<p align="center">
  <img src="docs/screenshots/home.png" alt="MyStyle AI landing page on desktop" width="100%">
</p>

<p align="center">
  <img src="docs/screenshots/closet.png" alt="My Closet screen with category filters, search and clothing cards" width="68%">
  <img src="docs/screenshots/home-mobile.png" alt="MyStyle AI landing page on mobile" width="24%">
</p>

<p align="center"><sub>Landing page (desktop), My Closet with sample wardrobe, and the mobile layout. Screenshots captured from the live deployment.</sub></p>

## ✨ Features

- **Own-wardrobe first:** recommendations only use garments the user owns; the AI stylist is guarded against empty or insufficient wardrobes so it never invents garments.
- **Digital closet:** add items, browse with category chips, search (name, color, style, brand) and sort, mark availability (available, in laundry, being repaired, in storage, unavailable, archived), favorite items, and track wear counts.
- **Outfit compatibility engine:** deterministic scoring in `src/services/compatibilityEngine.ts` (colour harmony, silhouette balance, occasion formality, weather readiness, freshness).
- **AI Stylist:** generate looks from your closet, with save, like, dislike and wear-today feedback.
- **Outfit Library and Planner:** save looks, schedule outfits on a calendar, and build travel packing capsules.
- **Wardrobe Insights** and **Style Profile / Style DNA:** optional measurements, proportions, colour profile and style preferences, with toggles for what may be shared with AI.
- **Multi-provider AI with fallback:** Gemini, Groq and Ollama providers plus a rule-based provider, selected via a router and environment variables; works in demo mode when keys are absent.
- **Accounts and persistence:** Supabase Auth (login, register, password reset) with Row-Level Security migrations; local demo mode and offline fallback via Dexie (IndexedDB).
- **Privacy and quality:** privacy center and settings, guarded network access, light/dark theme, responsive layout (bottom nav on mobile, side rail on desktop), PWA manifest, accessibility checks with axe-core.

> Status note: `PROGRESS.md` lists remaining work (live Supabase CRUD coverage for all flows, account export/deletion, multi-user RLS tests, broader E2E coverage).

## 🧰 Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 14 (App Router), React 18, TypeScript (strict) |
| UI | Tailwind CSS, Lucide icons, Fraunces and Inter fonts |
| State and data | Zustand, Zod, Dexie (IndexedDB), Supabase (`@supabase/ssr`) |
| AI | Google Generative AI (Gemini), Groq, Ollama, rule-based fallback |
| Testing | Vitest, Testing Library, Playwright, axe-core |

## 🚀 Quick start

```bash
git clone https://github.com/qaid-u/private-closet.git
cd private-closet
npm install
cp .env.local.example .env.local   # fill in Supabase and (optional) Gemini keys
npm run dev
```

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Next.js dev server |
| `npm run build` / `npm start` | Production build and server |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript check |
| `npm test` | Unit tests (Vitest) |
| `npm run test:e2e` | Playwright end-to-end tests |

Environment variables (see `.env.local.example`): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_SECRET_KEY`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `AI_VISION_PROVIDER`, `AI_TEXT_PROVIDER`, `AI_ALLOW_PAID_MODELS`, `AI_REQUESTS_PER_USER_PER_DAY`, `AI_ENABLE_RULE_BASED_FALLBACK`. Keep secret keys server-side only. Database migrations are in `supabase/migrations/`.

## 🗂️ Project structure

```
src/
  app/        Next.js routes: landing, auth, onboarding, protected pages
              (dashboard, closet, stylist, outfits, planner, insights, profile, settings, ai-settings), API routes
  features/   Screens: closet, today, outfits, style-profile, onboarding, me, pwa
  services/   compatibilityEngine
  engine/     Colour science, outfit generation, proportion, weather/occasion, freshness logic
  lib/        AI providers and services, Supabase clients, demo data
  data/       Dexie schema, repositories, seed and backup services
  stores/     Zustand stores
  ui/         Design-system components
supabase/     SQL migrations (schema, RLS, Style DNA)
tests/        Playwright E2E tests
docs/         SPEC, TECH_DESIGN, FINAL_REPORT, screenshots
```

## 📚 Documentation

- [`docs/SPEC.md`](docs/SPEC.md): product specification and design system
- [`docs/TECH_DESIGN.md`](docs/TECH_DESIGN.md): technical design and data model
- [`docs/FINAL_REPORT.md`](docs/FINAL_REPORT.md): engineering and verification report
- [`PROGRESS.md`](PROGRESS.md): latest progress and remaining work
