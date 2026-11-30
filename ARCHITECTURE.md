# Architecture

The Regulator is one Next.js app on Vercel with Supabase (Postgres + Auth) behind it. Pages, server actions and API
route handlers all live in the same app. The one separate service is a small WebSocket relay on Railway that
carries live phone calls, because a serverless function can't hold a call open.

```mermaid
flowchart LR
    subgraph People
        O[Owner / partner<br/>phone-first web app, push alerts]
        V[Visitors and customers<br/>booking pages, chat widget,<br/>private proposal links]
    end

    subgraph Vercel
        N[Next.js 16 app<br/>pages, server actions, route handlers<br/>proxy.ts: login gate + public-path allow-list]
        C[Daily crons<br/>locked by a cron secret]
        subgraph lib [lib/: business rules]
            ST[Store interface<br/>SupabaseStore / MemoryStore]
            R[Rules: consent, pipeline,<br/>booking, proposals, dispatch]
        end
    end

    subgraph Supabase
        DB[(Postgres<br/>row-level security,<br/>160 SQL migrations)]
        AU[Auth]
    end

    subgraph Railway
        VR[Voice relay<br/>WebSocket, one session per call]
    end

    TW[Twilio<br/>SMS + voice]
    RS[Resend<br/>email]
    GC[Google Calendar]
    AN[Anthropic<br/>assistant Max]
    SP[Stripe<br/>deposits]
    WP[Web Push]

    O --> N
    V --> N
    N --> R --> ST --> DB
    N --> AU
    C --> R
    TW -- "signed webhooks: inbound texts, call events" --> N
    N -- "send SMS" --> TW
    TW -- "ConversationRelay WebSocket" --> VR
    VR --> AN
    VR --> DB
    N --> AN
    N <--> RS
    N <--> GC
    N --> SP
    N --> WP
```

## The parts

**Next.js app (Vercel).** Each screen is a server-rendered page; changes go through server actions or route
handlers. `proxy.ts` sends anyone without a session to the login page, except for an explicit allow-list of public
paths (booking pages, the chat widget, private proposal and estimate links, signed webhooks). That allow-list has its
own tests so a new route is private unless someone deliberately opens it.

**Business rules in `lib/`.** The rules (who can be texted, how a deal moves, when a booking slot is free, what a
proposal can still change) live in plain TypeScript modules that talk to storage through a `Store` interface. In
production that is `SupabaseStore`; in tests and demo mode it is an in-memory store. Many store tests run the same
cases against both.

**Database (Supabase Postgres).** 160 SQL migrations. Every table that holds business data has row-level security
keyed to the business owner and the partners added to that business. Schema and RLS tests load the real migration
files into PGlite (Postgres compiled to WebAssembly, in-process) with a small stand-in for Supabase's `auth` schema,
then act as different users to check what each can see.

**Messaging.** Inbound texts and call events arrive as Twilio webhooks, each verified by its signature over the
exact public URL. Outbound texts go through one consent check. Email goes through a provider interface (Resend now)
and lands in the same contact thread as texts. Alerts reach the owner's phone through Web Push.

**AI assistant ("Max").** Handles website chat and phone calls: answers from the business's own sources, qualifies
the lead, and can book a call through the same booking code the public pages use. When it reads a business's
website, it goes through a guarded fetcher (public addresses only, size, time and redirect limits, robots.txt).
Tests drive it with a scripted fake model, so no test touches the network.

**Voice relay (Railway).** A long-running Node WebSocket server bundled with esbuild. Twilio connects to it for
each call Max answers. On redeploy it stops taking calls, sends live callers to voicemail with a goodbye, and waits
for every call to be finalized before exiting.

**Crons.** Three daily Vercel crons (calendar sync, morning tasks, a business-specific daily job), each protected by a
cron secret.

## One request, end to end: a lead texts in

1. Twilio posts the inbound text to the webhook; the signature is checked over the full URL or the request gets a 403.
2. If the whole message is a carrier keyword (STOP, START, HELP and the newer opt-out words), the contact's texting
   status changes and the reason is recorded.
3. Otherwise the message is stored on the contact's thread (texts and emails share one timeline) and the owner gets
   a push alert.
4. When the owner replies, the send path checks consent (opted in, has a phone number) before Twilio is called.
5. If the conversation books a call, the booking code creates the Google Calendar event and the pipeline moves the
   deal forward to the "booked" stage, recording why it moved.
