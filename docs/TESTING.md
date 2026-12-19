# Testing

| Command | What it does | Needs |
| --- | --- | --- |
| `npm test` | 733 tests on in-memory PGlite with scripted fakes for Claude, Gemini, Resend, Exotel and Google TTS | nothing |
| `npm run check` | `astro check` type checking | nothing |
| `npm run build` | production build | nothing |
| `npm run verify` | check + tests + build + post-build checks (links, metadata, bundles free of server code, secret patterns) | nothing |
| `npm run call:sim` | text-mode simulated phone call against the call-flow handlers, on its own throwaway in-memory database | nothing |
| `npm run test:app` | end-to-end check of the clinic dashboard in headless Chrome (sign-up, doctors, hours, calendar, pre-book, cancel, account pages) | Chrome or Edge, plus `npm run db:local` and `npm run dev` running; it creates test records in that local database |
| `npm run sms:check` | offline report on SMS/DLT configuration; sends nothing | `.env` |

Test areas (`tests/`): auth and sessions, tenant isolation, admin route walk, booking engine and reliability, Exotel
call flow (largest suite), SMS delivery and after-call sending, per-clinic SMS switches, account recovery (email, phone,
manual), chat and reply check, providers and prompts, schema and migrations (upgrade paths, constraints),
configuration parsing, error logging.

**Not testable without your own credentials or infrastructure:** live Exotel calls and SMS, DLT approval, real model
output, Resend delivery, Google TTS audio, hosted-database behaviour, real-PostgreSQL concurrency (`tests/real-postgres.test.ts`
is skipped unless `KARTHA_REAL_PG_URL` names a disposable local server).

Tests use only synthetic data: example.com / `.example` emails and obviously fake phone numbers.
