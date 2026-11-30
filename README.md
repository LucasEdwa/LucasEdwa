# Hi, I'm Lucas Eduardo 👋 

### Full Stack Developer | Next.js & TypeScript Specialist

I’m a Software Engineer focused on building scalable, type-safe web applications. I enjoy diving into the internals of modern frameworks and solving complex logic problems, from financial architecture to real-time data handling.

---

### 🛠️ Tech Stack

| Category | Tools |
| :--- | :--- |
| **Frontend** | React 19, Next.js 15 (App Router), Tailwind CSS, TypeScript , React Native|
| **Backend** | Node.js, PostgreSQL, Prisma, REST APIs |
| **DevOps/Tools** | Git, Docker, CI/CD |

---
### 🚀 Featured Work

#### [HomeWithin](https://github.com/LucasEdwa/Homewithin) — LGBTQ+ Safety & Support App (iOS & Android)

> *A safe space for LGBTQ+ people in Sweden — when home isn't always safe.*

A full-stack mobile app built for a population where **1 in 3 LGBTQ+ youth report experiencing violence or threats at home**. HomeWithin bridges the gap between crisis and professional care — available at 2am, no real name required, no appointment needed.

**Key Features**
- 🛡️ **Disguise Mode** — one tap transforms the app into a Weather app, Calculator, or Notes list to protect users being monitored
- 🧠 **Clinical Safety Assessment** — 6-step risk model covering home safety, identity pressure, and mental health, with a crisis interrupt that fires before the assessment completes
- 🤖 Context-aware AI Companion — built a custom context pipeline via Supabase Edge Functions using a fine-tuned Llama model; injects your last 20 journal entries and 30 mood check-ins into every conversation so the AI responds to you, not just your message
- 📍 **Local Resources** — curated LGBTQ+ support directory across all 21 Swedish states (RFSL, shelters, therapists, legal aid), GPS-filtered
- 📔 **Journal & Mood Tracking** — daily check-ins with emotional tags, trend visualization, and on-device encrypted storage

**Tech Stack**

| Layer | Tools |
| :--- | :--- |
| Mobile | React Native 0.81, Expo SDK 54, TypeScript |
| Backend | Supabase (Auth, Realtime, PostgreSQL, Edge Functions) |
| AI | Fine-tuned Llama model, server-proxied via Deno Edge Function |
| Distribution | EAS Build, App Store (iOS), Google Play (Android) |

---

#### [Stegbolaget](https://stegbolaget.com) — Rental & Sales Platform in Production

The whole system for a Swedish company that rents out and sells ladders, scaffolding and work platforms: web shop, staff back office, payments (card, Swish, Klarna) and Fortnox invoicing, on React, TypeScript, Supabase (PostgreSQL + Edge Functions). The code is the client's and stays private, so two of its core mechanisms are written up as case studies with runnable code:

- 💰 **[Exact-öre pricing & Swedish VAT](https://github.com/LucasEdwa/stegbolaget-pricing-case-study)** — one rounding module shared by the web shop, back office, server checkout and database; VAT per line in integer öre; lossless gross → net; a lint ratchet that keeps it that way
- 🔒 **[Preventing double bookings](https://github.com/LucasEdwa/stegbolaget-availability-case-study)** — PostgreSQL triggers with date-overlap rules and per-item advisory locks, so two requests in the same millisecond can't book the same equipment; includes a script that reproduces the race and the fix

---

### 🤖 [Claude Code Skills](https://github.com/LucasEdwa/claude-skills)

41 custom skills I wrote to encode how I build software with AI: the full web (React/Next.js) and mobile (React Native/Expo) lifecycle, Python backends and ML (FastAPI, scikit-learn, LLM apps), SaaS multi-tenancy and security, and Swedish commerce integrations (VAT, Fortnox, Google Merchant Center, GA4).
