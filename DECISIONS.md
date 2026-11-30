# Design decisions

The choices I'd point a reviewer to first, and why I made them.

1. **Business rules sit behind a `Store` interface.** Rules like "can this contact be texted" or "move this deal
   forward" don't know about Supabase. Production uses a Supabase-backed store; tests and demo mode use an in-memory
   one. Many store tests run the same cases against both, so the fast store can't drift from the real one.

2. **Schema and row-level security are tested in-process with PGlite.** The tests load the real SQL migration files
   into Postgres running in WebAssembly, add a small stand-in for Supabase's `auth` schema, and then query as
   different users. That checks the RLS policies themselves, not a mock of them, and needs no Docker or cloud
   project.

3. **One consent rule for every text.** Every send path calls the same `canText` check (opted in, and has a phone
   number). Carrier keywords only count when they are the whole message, and the opt-out list includes the words
   the FCC added in 2025 (REVOKE, OPT OUT).

4. **Every Twilio webhook is signature-checked over the exact public URL.** The HMAC covers the path and query
   string, so a call id in the URL can't be swapped, and the comparison is constant-time. An unsigned request gets
   a 403.

5. **Private by default, with a tested allow-list of public paths.** The login gate lets through only listed
   prefixes and exact paths (booking pages, chat widget, private proposal links, signed webhooks). Tests pin both
   sides: the public links open, and look-alike paths like `/chat.jsx` or `/proposals/new` stay private.

6. **Email goes through an adapter boundary.** Only one file knows a given provider's field names. When my first
   email provider turned down the account, switching to Resend was a contained change, and the old provider stays
   as a dormant fallback.

7. **Third-party tokens are encrypted at rest.** Google Calendar tokens are stored with AES-256-GCM in a versioned
   format (`v1.<iv>.<tag>.<ciphertext>`), so the scheme can change later without guessing what old rows contain.

8. **The AI assistant is tested with a scripted fake model.** The fake plays back scripted turns (text, tool calls,
   refusals, errors) and records each request. Tests of the assistant are fast, repeatable and never call the API.

9. **The assistant reads websites through a guarded fetcher.** Before reading a business's site, it resolves the
   address and refuses private and reserved IP ranges (IPv4 and IPv6 checked separately), caps page size, time and
   redirects, and honors robots.txt. Each failure has a plain-English reason the owner sees.

10. **Phone calls run on a separate long-lived service.** Live calls need a WebSocket held open for minutes, which
    serverless functions don't do. The relay is bundled into one file, has a build-time smoke check, and drains
    calls on redeploy: new calls stop, live callers go to voicemail with a goodbye, and it exits only after every
    call is saved.

11. **Pipeline moves are automatic but forward-only.** Qualifying a lead or booking a call can move a deal to a
    configured stage. Moves are atomic, never go backward, never reopen a Won or Lost deal, and the contact history
    says why the deal moved.

12. **One engine, many kinds of business.** Instead of forking the app per industry, each business picks an
    "operations profile" (HVAC, plumbing, auto repair, food and events, agency) that sets its vocabulary, pipeline
    preset and work-order fields on the same dispatch and CRM code.

13. **Owners and partners are different.** A partner added to a business can work its inbox, jobs and calls, but
    only the owner can change its setup, who has access, or its phone and email. The check reads through the
    signed-in person's RLS client, so a business they can't see is simply "not owner".

14. **Demo mode can't reach production.** The whole app can run on in-memory sample data with a fake text sender,
    but the switch requires a non-production build, so a stray environment variable can't put demo data in front of
    a real customer.

15. **Sent proposals are locked.** Once a proposal is sent, its scope and pricing can't change; a change means a new
    revision. Database triggers allow deleting drafts only, and the live payment switch stays off until it's
    configured on purpose.
