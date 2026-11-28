# Tutorly

**A management platform for private tutors in Lithuania: scheduling, payments, homework and a built-in online lesson room in one place.**

Live at **[tutorly.lt](https://www.tutorly.lt)** · Designed, built and run solo, from idea to paying customers.

> Tutorly is a commercial product, so its source code is kept in a private repository. This repository is a public overview: what the product does, how it is built and what it looks like. I'm happy to walk through the code in an interview.

![Tutorly landing page](screenshots/landing.png)

## The problem

Private tutors usually juggle a calendar app, a messenger, bank transfers and a spreadsheet. Tutorly replaces that with one product: students book free slots themselves, lessons happen in the browser, homework and payments are tracked automatically, and parents get their own view.

## What it does

| For tutors | For students and parents |
| --- | --- |
| Drag-and-drop weekly calendar with free slots, lessons and `.ics` export | Self-service booking and cancellation inside the tutor's rules |
| Built-in video lesson room with a shared whiteboard | Join lessons from the browser, no install |
| Homework from a bank of 3,000+ math problems (grades 5–12) with LaTeX formulas | Submit homework with photos, get AI hints when stuck |
| Invoicing and online payments, income by month, a tax calculator for self-employed tutors | Pay online, see what's been paid |
| Groups, waiting list, reminders, parent reports, Google Calendar sync | A parent portal with progress summaries |

## Screenshots

| | |
| --- | --- |
| ![Dashboard](screenshots/dashboard.png) **Dashboard**: today's lessons, income, homework | ![Calendar](screenshots/calendar.png) **Calendar**: lessons and free slots students book themselves |
| ![Lesson room](screenshots/lesson-room.png) **Lesson room**: video call and shared whiteboard in the browser | ![Problem bank](screenshots/problem-bank.png) **Problem bank**: 3,000+ math problems by grade and topic |
| ![Whiteboards](screenshots/whiteboards.png) **Saved boards**: every lesson's whiteboard is kept | |

*All screenshots use demo data.*

## Tech stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Radix UI
- **Backend:** Supabase (PostgreSQL with row-level security, Auth, Storage), ~20 Deno edge functions
- **Payments:** Stripe Billing and Stripe Connect, Paysera, signed webhooks
- **Realtime:** Daily.co and WebRTC with STUN/TURN for the lesson room, tldraw / Excalidraw for whiteboards
- **AI:** Claude API for homework hints, problem generation and progress summaries
- **Hosting:** Vercel, scheduled jobs with pg_cron

## Engineering highlights

- **Money code is tested.** The test suite covers payment webhooks (signature verification, replay protection), the internal ledger and invoicing.
- **Security in the database, not just the UI.** Every table has row-level security policies. Tutors, students and parents only see their own data, and write limits are enforced in Postgres.
- **Secrets stay on the server.** Only public keys reach the browser; payment, email and AI keys live in edge-function secrets. TURN credentials are short-lived and issued per call.
- **Video calls that work on bad networks.** Most 1:1 calls connect peer-to-peer; the rest fall back to a TURN relay.
- **A schema that grew with real users.** 70+ database migrations across ~330 commits.
- **Content pipeline.** Python scripts turn textbook material into a structured, searchable problem bank seeded into the database.

## Architecture

```
Browser (React SPA on Vercel)
   │  supabase-js (anon key, RLS-protected)
   ▼
Supabase ── PostgreSQL + RLS ── pg_cron (reminders, invoices)
   │
   └── Edge functions (Deno) ── Stripe / Paysera webhooks
                              ── email notifications
                              ── Claude API (hints, summaries)
                              ── TURN credentials, Daily.co rooms
```

## Contact

Built by Matas Šmatauskas · [github.com/matassmat](https://github.com/matassmat) · [tutorly.lt](https://www.tutorly.lt)
