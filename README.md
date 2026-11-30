# The Optimus Regulator: showcase

> **Code: private. This repo is the showcase.** The product source is in a private repository because it holds
> my businesses' real contacts and messages. This repo holds the README, architecture overview, a test-run summary and the
> main design decisions, so you can see how it is built without the source.

**Live:** https://optimus-regulator.vercel.app (the app itself is behind a login)
**Built by:** Bill Campbell ([github.com/BillCampbell23](https://github.com/BillCampbell23))

## What it is

The Regulator is a CRM I built to replace the paid all-in-one CRM my business was using. It runs several businesses
from one login: each business is its own workspace with its own contacts, pipeline, phone number, inbox and look.

**Who uses it:** I do, to run my own businesses. It also has demo workspaces filled with fictional sample data that
I use to show prospects how it would work for them. It has no paying clients yet.

## Key features

- **Contacts across businesses** with a business switcher; partners can be added to a business and work in it
  without being able to change its setup.
- **Two-way SMS inbox** (Twilio): one-to-one texting, STOP/START/HELP handled per the current carrier rules, and one
  consent check that every send path goes through.
- **Email in the same threads as texts** (Resend), behind a provider interface so the provider can be swapped.
- **Pipelines / deal boards** with stages each business can rename, reorder and add to, plus automatic forward-only
  moves (for example, a booked call moves the deal to "booked").
- **Scheduling:** public booking links with two-way Google Calendar sync and reminders.
- **Website lead capture** with spam filtering, and phone alerts through Web Push.
- **AI assistant "Max"** (Anthropic) that answers website chat and phone calls, qualifies leads and books calls,
  with a test fake so its behavior is tested without the network. Phone calls run through a small WebSocket
  voice-relay service.
- **Proposals** with packages, a client-facing private link, accept/decline, and a deposit checkout (Stripe; the
  live payment switch is off).
- **Field service:** dispatch board, technicians, work orders, equipment/vehicle records and photos, with
  per-business "operations profiles" (HVAC, plumbing, auto repair, food and events, agency).
- **Demo mode:** `npm run demo` runs the whole app on in-memory sample data, with texts going to a fake sender.

## Stack

| Layer | What | Version in use |
|---|---|---|
| Web + API | Next.js (App Router, server actions, route handlers), React, TypeScript | Next 16.4.3, React 19.2.4, TS 5.9.3 |
| Styling | Tailwind CSS, a written design system (`DESIGN.md`) | Tailwind 4.3.3 |
| Data + auth | Supabase (Postgres, Auth, row-level security) | supabase-js 2.117.2, @supabase/ssr 0.12.7 |
| AI | Anthropic SDK | 0.131.0 |
| Messaging | Twilio (SMS + voice), Resend (email), Web Push | |
| Other integrations | Google Calendar, Stripe, Instantly (cold-email replies) | |
| Hosting | Vercel (app + daily crons), Railway (voice relay) | |
| Tests | Vitest, PGlite (Postgres in-process for schema and RLS tests) | Vitest 4.1.11, PGlite 0.5.8 |

## Screenshots

From the app's public landing page. The business ("Northline Creative") and every client name are fictional
demo data.

| | | |
|---|---|---|
| ![Needs you](screenshots/needs-you.png) | ![Project board](screenshots/board.png) | ![Project detail](screenshots/project.png) |
| "Needs you": what is waiting on the owner | Projects board | A project with its tasks |

## How it's tested

See [TESTS.md](TESTS.md) for the counts and the breakdown. In short: a Vitest suite where the business rules are
tested against an in-memory store and the same tests also run against the Supabase-backed store, plus schema and
row-level-security tests that load the real SQL migrations into an in-process Postgres (PGlite). Before a change
ships, `npm run check` runs typecheck, tests, lint and a production build.

## More

- [ARCHITECTURE.md](ARCHITECTURE.md): how the pieces fit, with a diagram.
- [DECISIONS.md](DECISIONS.md): the design decisions I'd point a reviewer to first.
- [TESTS.md](TESTS.md): the test-run summary.
