# Tutorly

Platform for private tutors in Lithuania. Live at [tutorly.lt](https://www.tutorly.lt), I build and run it myself and it has paying users.

The code is in a private repo since it's a business, so this is just an overview with screenshots. Happy to show the code in person.

![Landing page](screenshots/landing.png)

## What it does

Tutors usually juggle a calendar, messenger, bank transfers and a spreadsheet. Tutorly puts it in one place:

- calendar where students book free slots themselves
- video lesson room with a shared whiteboard, runs in the browser
- homework, with a bank of 3000+ math problems (grades 5-12)
- payments, invoices, income stats and a tax calculator for self-employed tutors
- separate views for students and parents

## Stack

React, TypeScript, Vite, Tailwind, Supabase (Postgres, auth, storage, edge functions), Stripe and Paysera for payments, WebRTC / Daily.co for calls, Claude API for homework hints. Hosted on Vercel.

Some things I spent the most time on:

- row level security in Postgres so tutors, students and parents only see their own data
- payment webhooks and the ledger (these have tests)
- getting video calls to work on bad connections (TURN fallback)
- python scripts that turned textbook problems into the problem bank

## Screenshots

Demo data.

![Dashboard](screenshots/dashboard.png)
![Calendar](screenshots/calendar.png)
![Lesson room](screenshots/lesson-room.png)
![Problem bank](screenshots/problem-bank.png)
![Whiteboards](screenshots/whiteboards.png)
