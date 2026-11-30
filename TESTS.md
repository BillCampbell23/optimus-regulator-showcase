# Test-run summary

Measured on 2026-11-30 with `npx vitest run` on a clean install (`npm ci`) of the deployed commit (`1754b448`) plus
two fixes to outdated tests (test files only). No network, database or API keys were used: the suite runs on in-memory
stores, PGlite and fake clients.

| Result | CRM and business tools |
|---|---:|
| Test files | 611 |
| Tests | **6,394** |

The same repo also holds tools I use personally that aren't part of the CRM. Their tests run in the same suite but are
not counted above. The split is by file name, so treat it as approximate.

Across the whole repo one test failed: a timing check (parse 2 MB of adversarial HTML in under 1 second) took about
1.2 seconds in the full run and passes when its file runs alone. Two tests are skipped; they only write sample images
for a manual visual check.

## What kinds of tests these are

- **Rule tests** against the in-memory `Store`, many repeated against the Supabase-backed store over a fake client.
- **Schema and RLS tests:** the real SQL migrations loaded into PGlite, then queried as different users.
- **Route and server-action tests:** handlers called directly with fake dependencies (Twilio, email, calendar,
  AI model), checking status codes, signatures and secrets.
- **AI tests** with a scripted fake model, so the assistant's tool calls and refusals are checked without the API.

## How it runs

`npm run check` runs typecheck, the full Vitest suite, lint and a production build. It is run locally before each
deploy. The repo does not run these in GitHub Actions yet.

Browser checks with Playwright (for example, phone-width layout checks of new screens) have been done during
development as scripts, not as a saved test suite, so they are not counted here.
