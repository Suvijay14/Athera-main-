<div align="center">

# Athera

**The workspace that sets itself up around how you work.**

Add your work like a to-do list. Athera finds your clients, builds the structure,
and tells you what's slipping. You approve every change.

[![Live site](https://img.shields.io/badge/Live_site-athera--main--hazel.vercel.app-111?style=for-the-badge&logo=vercel)](https://athera-main-hazel.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-000?style=flat-square&logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)

<img src="docs/screenshot.jpg" alt="Athera landing page" width="900">

</div>

## The problem

Tutors, coaches, freelancers and consultants run their business out of their head.
To-do apps give them a flat list. AI chatbots give them advice. Neither one notices
that six tasks belong to the same client, that an invoice is overdue, or that the
same check-in gets typed every Monday.

## What Athera does

| | |
|---|---|
| **Automatic structure** | Groups tasks by client and opens list, calendar or client views on its own |
| **Client pages** | Pull together the work, notes and contacts for each client |
| **Overdue alerts** | Flags slipping work and drafts a follow-up you can send, edit or ignore |
| **Repeat detection** | Spots recurring entries and offers to automate them |
| **Paste your week** | Paste a messy week and Athera sorts it into spaces and clients |
| **You stay in control** | Every suggested change waits for your approval. Export all your data any time |

Coming next: a Today brief, a Weekly recap, and Ask Athera.

## How it's built

```
app/workspace/      The product: spaces, views, paste-week import, recurrence and archive suggestions
app/api/cron/       Nightly pattern detection and data retention jobs
app/api/billing/    Stripe checkout and customer portal
app/api/integrations/google-calendar
supabase/           Auth and database schema
landing/            The marketing site at the live link
lib/server/         Server-only logic: LLM routing (Groq / Ollama), Gmail, Canvas, tools, voice
tests/              Tests for the adaptation layer
```

The repo also keeps the earlier **local-first assistant** that Athera grew out of: voice
commands, Gmail, bCourses (Canvas), local text-to-speech (Kokoro) and local models (Ollama).
That code runs on macOS for a single trusted user on localhost. It reads local files and the
clipboard, so it is not meant for a public host. See [DEV_WORKFLOW.md](DEV_WORKFLOW.md) and
[COMMANDS.md](COMMANDS.md).

## Run it locally

```bash
nvm use                      # Node version from .nvmrc
npm install
cp .env.example .env.local   # every variable the app reads is documented there
npm run dev                  # http://localhost:3001
```

| Command | What it does |
|---|---|
| `npm run dev` | Dev server on port 3001 |
| `npm run build` / `npm run start` | Production build and serve |
| `npm run lint` | ESLint |

## Team

Built by **Suvijay Mahendru** (architecture), with **Rheanna** (reasoning and intelligence layer)
and **Aishi** (product and UX). The project was first called Athena and was renamed Athera.

<div align="center">

[Live site](https://athera-main-hazel.vercel.app) · [Become a design partner](https://athera-main-hazel.vercel.app) · [More projects](https://github.com/Suvijay14)

</div>
