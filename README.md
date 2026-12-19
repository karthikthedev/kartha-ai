<p align="center">
  <img src="docs/assets/banner.svg" alt="Kartha AI: phone booking and front-desk automation for Indian clinics" width="100%">
</p>

<p align="center">
  <a href="https://github.com/karthikthedev/kartha-ai/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/karthikthedev/kartha-ai/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="Node 22.23.4 or newer" src="https://img.shields.io/badge/node-%E2%89%A5%2022.23.4-2b2f86">
  <img alt="Astro 7" src="https://img.shields.io/badge/Astro-7-2b2f86">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-2b2f86">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-via%20pg-2b2f86">
</p>

<p align="center">
  <a href="https://mykartha.com"><b>Website: mykartha.com</b></a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#implementation-status">Status</a> ·
  <a href="#try-it-locally">Try it</a> ·
  <a href="docs/ARCHITECTURE.md">Architecture</a> ·
  <a href="ROADMAP.md">Roadmap</a>
</p>

# Kartha AI

**Kartha lets a patient book a clinic appointment by pressing keys on any phone, and gives the clinic a dashboard to run
the schedule.** It is built for small Indian clinics first, where most bookings still arrive by phone, the front desk is
busy, and many patients have no smartphone or data plan.

This repository is a **curated public copy of Kartha's application code**: the API, the clinic and operator dashboards,
the phone-booking call flow, the booking SMS logic, the web chat receptionist, the database migrations and the tests. It
holds no production configuration, credentials or customer data, and it runs locally with fakes and an offline mock
unless you bring your own provider accounts.

> **Early stage, one builder.** Kartha is a young product built by one person. This README separates what the code
> does and the tests prove from what needs live provider accounts, what is mocked, and what is only planned. See
> [Implementation status](#implementation-status).

## The problem

- Small clinics take most bookings by phone. Calls go unanswered when the front desk is busy, and every call interrupts
  the person who is also checking patients in.
- Many patients can't use an app or WhatsApp: no smartphone, no data, or no comfort with typing in English.
- Booking by phone still has to respect each doctor's weekly hours, holidays and daily token limits, and never double
  book a slot.

## What Kartha does

| | |
| --- | --- |
| **Phone keypad booking** | A patient calls the clinic's number, picks English, Kannada or Hindi and a doctor, hears the next free token with its day and time, and presses a key to book it. Works on any phone, no app and no typing. |
| **Clinic dashboard** (`/app`) | Doctors and weekly hours, holidays and blocked times, a day/week/month calendar, pre-booking, confirming and cancelling, and the status of each booking's confirmation SMS. |
| **Operator dashboard** (`/admin`) | Kartha staff create and configure clinics, invite owners, switch features per clinic and see activity. |
| **Booking confirmation SMS** | Sent after the call ends, using India's DLT-registered templates, with delivery tracking. Off by default and switched on per clinic. |
| **AI chat receptionist** (`/chat`) | A web assistant answers customers only from the business's own approved information, saves enquiries and hands over to a person. Every reply passes a checking step first. |

**Who it serves:** patients (callers on any phone), clinic owners and front-desk staff, Kartha's own operators, and
website visitors who use the chat. Clinics come first. The long-term idea is other appointment-based local businesses
such as salons and home services; that is a design direction, not built (see
[extending to other industries](docs/ARCHITECTURE.md#extending-to-other-industries)).

## Screenshots

Real screens from a local development run with fictional data (a made-up clinic, doctor and patients).

<table>
  <tr>
    <td width="50%"><img src="docs/assets/screenshots/dashboard-overview.png" alt="Clinic dashboard overview with today's slots and pre-bookings to confirm"><br><sub><b>Clinic dashboard:</b> today's slots per doctor and pre-bookings waiting for confirmation.</sub></td>
    <td width="50%"><img src="docs/assets/screenshots/calendar-day.png" alt="Day calendar with available, booked, pre-booked and cancelled tokens"><br><sub><b>Day calendar:</b> every token of the doctor's day and its status.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/screenshots/calendar-month.png" alt="Month calendar showing free slots per day and days off"><br><sub><b>Month calendar:</b> free slots per day, days off and bookings at a glance.</sub></td>
    <td width="50%"><img src="docs/assets/screenshots/bookings.png" alt="Bookings list with status chips"><br><sub><b>Bookings:</b> filter by date, doctor and status.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/assets/screenshots/operator-clinic.png" alt="Operator dashboard showing one clinic's bookings"><br><sub><b>Operator dashboard:</b> Kartha staff see a clinic through the same checked routes its owner uses.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/screenshots/mobile-calendar.png" alt="The day calendar on a phone" width="46%"><br><sub><b>On a phone:</b> the dashboard is responsive.</sub></td>
  </tr>
</table>

## How it works

### A phone call becomes a booking

```mermaid
sequenceDiagram
  participant P as Patient
  participant X as Exotel (telephony)
  participant S as Kartha API
  participant D as PostgreSQL
  P->>X: dials the clinic's number
  X->>S: GET /api/exotel/‹secret›/menu
  S->>D: find the clinic by the number called, create a call_sessions row
  S-->>X: greeting and language menu
  X->>S: language, doctor and token steps
  S-->>X: next free token for the chosen doctor
  X->>S: choice (1 = book this token)
  S->>D: bookSlot() in one transaction, a unique index decides races
  S-->>X: confirmation, then hang up
```

**No AI is involved in booking.** Tokens, times and confirmations come from the database; the menu is a fixed keypad
flow with synthesised voice prompts. A unique index is the final guard against double booking. A caller can also be put
through to the clinic's reception: after repeated silence or wrong keys, when a doctor has no tokens, or when they press 9.

### The confirmation SMS

```mermaid
sequenceDiagram
  participant S as Kartha API
  participant D as PostgreSQL
  participant C as Scheduled function (every minute)
  participant X as Exotel
  participant P as Patient
  S->>D: booking saved, plus a pending sms_messages row (only if SMS is switched on for the clinic)
  C->>X: Call Details: has the call ended?
  X-->>C: ended
  C->>X: send the DLT-approved template
  X->>P: confirmation SMS
  X->>S: delivery report to a signed URL
  S->>D: record the delivery status
```

The SMS is sent only after the call ends, never twice, and a message that may not have gone out is marked uncertain
rather than reported as sent. SMS is the only automated message Kartha sends to patients. WhatsApp was planned and is
paused; there is no WhatsApp code here.

### Where AI is used

| Part | Uses AI? | How |
| --- | --- | --- |
| Phone booking | **No** | Fixed keypad menus, database-driven tokens, synthesised voice prompts (Google Text-to-Speech for Kannada, Hindi and English) |
| Web chat receptionist | **Yes** | A model (Claude or Gemini through adapters) answers from the business's approved information and uses two tools, *save enquiry* and *request human*. Customer text and model output are treated as untrusted. |
| Reply check | Yes (a second pass only when needed) | Every chat reply is checked before the customer sees it, and revised once if it corrects itself or breaks the rules, so the customer gets one final answer |

```mermaid
flowchart LR
  M[Customer message] --> T["Model with two tools<br/>save enquiry · request human"]
  T --> R{Reply check}
  R -- fine --> F[One final reply]
  R -- corrects itself or breaks a rule --> V[Revise once] --> F
  U[Model unavailable or not configured] -.-> N["'Assistant unavailable' message<br/>(the rest of the app keeps working)"]
```

### System overview

```mermaid
flowchart LR
  subgraph People
    P[Patient<br/>any phone]
    V[Web visitor]
    O[Clinic owner]
    A[Kartha operator]
  end
  subgraph Kartha
    W[Chat page /chat]
    D[Clinic dashboard /app]
    M[Operator dashboard /admin]
    API[One API handler /api/*]
    C[Scheduled function<br/>every minute]
    DB[(PostgreSQL)]
  end
  subgraph Providers
    X[Exotel<br/>voice and SMS]
    AI[Claude or Gemini]
    G[Google TTS]
    R[Resend email]
  end
  P -- keypad call --> X
  X -- webhook per menu step --> API
  V --> W --> API
  O --> D --> API
  A --> M --> API
  API --> DB
  API -- tool loop --> AI
  API -- SMS, call details --> X
  API -- Kannada and Hindi prompts --> G
  API -- recovery email --> R
  C --> API
```

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/INTEGRATIONS.md](docs/INTEGRATIONS.md) and
[docs/PRODUCT.md](docs/PRODUCT.md).

## Technology

| Layer | Choice |
| --- | --- |
| Frontend | Astro 7 with React 19 islands (dashboards, chat widget) |
| Backend | One serverless handler (Netlify Functions style) in TypeScript with a small router, `src/server/http.ts` |
| Database | PostgreSQL through `pg`; in-memory PGlite for tests and local development; 14 numbered SQL migrations |
| Validation | zod at every boundary |
| AI | Anthropic SDK with adapters for Claude (direct or through a compatible gateway) and Gemini, plus an offline `mock` provider |
| Telephony and SMS | Exotel (call-flow webhooks, SMS with DLT templates) over plain `fetch` |
| Speech | Google Cloud Text-to-Speech for Kannada, Hindi and English prompts (optional) |
| Email | Resend over plain `fetch` (account recovery) |
| Tests | Vitest, with scripted fakes for every provider |

## Implementation status

Statuses describe **this code**. **✅** implemented and covered by automated tests · **🔌** needs your own provider
account to run live · **🧪** an offline mock exists for local use · **⏸** paused · **🗓** planned, not built.

| Capability | Status | Notes |
| --- | --- | --- |
| Booking engine: tokens, weekly schedules, closures, double-booking guard | ✅ | Tested on PGlite, including the unique-index race |
| Phone keypad call flow (English, Kannada, Hindi menus; reception hand-off; silence and wrong-key limits) | ✅ 🔌 | Tested with simulated Exotel requests; a real call needs an Exotel account, number and call flow |
| Clinic dashboard: doctors, hours, closures, calendar, pre-book, confirm, cancel | ✅ | Browser-checked locally (`npm run test:app`) |
| Operator dashboard: clinics, invites, per-clinic switches | ✅ | Every `/api/admin` route is tested as a visitor and as a clinic user |
| Account recovery: email link, SMS code, operator-assisted | ✅ 🔌 | Email needs Resend; the SMS code needs Exotel and DLT |
| Booking confirmation SMS with DLT template checks and delivery tracking | ✅ 🔌 🧪 | Needs Exotel and DLT registration. `BOOKING_SMS_PROVIDER=mock` sends nothing |
| Web chat receptionist with reply check | ✅ 🔌 🧪 | Needs an Anthropic or Gemini key. Local runs use the offline mock, which says so in every reply |
| Kannada and Hindi voice prompts | ✅ 🔌 | Needs a Google Cloud Text-to-Speech key |
| Tenant isolation (every query scoped by a server-established business id) | ✅ | `tests/isolation.test.ts` |
| Call history view in the dashboard | 🗓 | In development privately, not in this repository |
| WhatsApp booking | ⏸ | Paused by decision; no code here |
| Appointment reminders, staff role narrower than owner, calendar sync | 🗓 | See [ROADMAP.md](ROADMAP.md) |
| Other industries (salons, home services) | 🗓 | Needs "doctor" generalised to a bookable resource |

**Real-world use, stated carefully.** Phone booking and the confirmation SMS have been switched on in a production
deployment for **one pilot clinic** since December 2026, after a controlled test call. That deployment is not part of
this repository and nothing here can prove it, so treat it as the founder's statement. There are **no usage, revenue or
customer figures to show, and none are claimed.** Nothing in this repo's tests proves that live Exotel calls, live SMS
delivery or real model output behave as the fakes do.

## Try it locally

Needs Node 22.23.4 or newer (see `.nvmrc`). No accounts, keys or network services are required.

```bash
npm ci
npm run setup:local      # writes .env with fresh random secrets and AI_PROVIDER=mock
npm run db:local         # terminal 1: local PGlite Postgres server (keep it running)
npm run db:migrate       # terminal 2: apply the 14 migrations
npm run db:seed          # a fictional demo clinic and owner (the password is printed once)
npm run dev              # site and API at http://localhost:4321
npm run call:sim         # play the phone keypad menu in your terminal; nothing real is called
```

`call:sim` runs the real call-flow handlers against a model of Exotel's flows and prints what the caller would hear.
This is an actual run (keys 1 for English, 1 for the first doctor, 1 to book), shortened:

```text
Call simulator — Monday, 21 December 2026 at 9:30 am (India)
🔊 Welcome to Green Valley Dental Clinic. For English, press 1. ಕನ್ನಡಕ್ಕಾಗಿ ಎರಡನ್ನು ಒತ್ತಿರಿ. हिंदी के लिए तीन दबाएँ।
   ⌨  pressed 1
🔊 Please choose your doctor. For Doctor Ramesh Kumar, General physician, press 1. ... To talk to the reception, press 9.
   ⌨  pressed 1
🔊 ... the next available token is number 1, today, Monday 21 December, from 10:00 to 10:15 AM. Press 1 to book this token.
   ⌨  pressed 1
🔊 Your token with Doctor Ramesh Kumar, General physician, is booked. Token number 1 ... Thank you for calling.
Bookings so far (1):
  2026-12-21  Dr. Ramesh Kumar     token   1  10:00 to 10:15 AM  +919845012345
```

This is a **simulation of Kartha's code against a model of Exotel**, not proof of how a live call behaves. The
demo clinic, doctors and numbers are fictional. For all environment variables see [`.env.example`](.env.example)
(placeholders only; `.env` is gitignored).

### Tests and checks

```bash
npm test          # 733 tests, no credentials, no network, no real provider (6 more are skipped, see below)
npm run check     # astro check (type checking)
npm run build     # production build
npm run verify    # check + tests + build + post-build checks, including a secret scan of the sources
```

The 6 skipped tests need a disposable real PostgreSQL (`KARTHA_REAL_PG_URL`). Live Exotel, DLT, model, Resend and
Google behaviour cannot be tested without your own credentials. Details: [docs/TESTING.md](docs/TESTING.md).

## Project structure

```text
src/server/            API: routing, auth, sessions, clinic and admin routes, chat, AI tool loop
  booking/             booking engine (bookSlot), slots, calendar, Exotel call-flow steps, voice, SMS status
  ai/                  prompt, tool loop, reply check, provider adapters, offline mock
  notify/              Resend and Exotel adapters, DLT template rules, message texts
  account/             recovery, OTP, invites, admin grants, settings
  db/                  pool, migrations runner
src/components/        React islands (app/, admin/, chat/) and Astro components
src/pages/             /, /chat, /app/*, /admin
db/migrations/         14 numbered SQL migrations
tests/                 29 test files plus helpers with fake providers
scripts/               local setup, migrate, seed, call simulator, SMS readiness check, browser checks
netlify/functions/     the /api/* entry point and the SMS check schedule
docs/                  product, architecture, integrations, testing and the publication audit
```

About 20,700 lines of application and tooling code and 15,700 lines of tests (counted with `git ls-files`).

## Security and privacy

Passwords use scrypt; sessions are random tokens stored only as hashes; state-changing requests must be same-origin; every
body is validated with zod; logins and SMS are rate-limited with keyed hashes so raw IPs and emails aren't stored for
that; every tenant query is scoped by a business id the server established, never one the client sent; Exotel webhook
URLs carry a secret compared in constant time; SMS delivery reports use a per-message signed URL; and model output is
treated as untrusted. Kartha keeps the minimum personal data: **no call recordings and no transcripts**, and phone
numbers are masked in log lines.

Full detail and how to report a problem privately: [SECURITY.md](SECURITY.md). How this repository was prepared and
checked before it was made public: [docs/PUBLICATION_AUDIT.md](docs/PUBLICATION_AUDIT.md). No independent security
review or penetration test has been done.

## How it was built

One person, working with AI coding assistants (Claude Code), under strict rules: every behaviour change needs a test, the
booking path stays free of AI, tenant scoping is tested for every route, and status is never reported as done unless the
code, a provider or a command confirmed it. The private repository's history behind this snapshot has 115 commits and 26
merged pull requests between 11 October and 17 December 2026. Selected milestones:

| When (2026) | Milestone |
| --- | --- |
| 11 Oct | Web chat receptionist MVP: AI tool loop, PostgreSQL, offline mock |
| 14 Oct | Secure owner account recovery |
| 22 Oct | Clinic and operator dashboards; phone keypad booking |
| 26-27 Oct | Fixes to the Exotel integration found while testing against real call flows (content types, Connect format, language menu) |
| 28 Oct | Kannada and Hindi spoken prompts |
| 31 Oct | WhatsApp dropped; SMS-only confirmations behind DLT safeguards |
| 13 Nov | SMS delivery tracking, safe retries, offline mock |
| 4-5 Dec | After-call SMS that is never sent twice; per-clinic SMS switch |
| 9-10 Dec | Dependency security remediation |
| 16-17 Dec | Reception failover and reliability; production hardening: database safety, booking concurrency and security tests |

## Roadmap

**Next milestone:** more real-call and real-SMS verification beyond the simulated tests, and the dashboard's call
history view (in development, not in this repository). After that, in rough order: a staff role narrower than owner,
SMS appointment reminders, and generalising "doctor" so salons and home-service businesses can use the same booking
engine. Full list with statuses: [ROADMAP.md](ROADMAP.md).

**Where extra tooling access would help.** This is a one-person project, so time is the constraint. More capable coding
and review assistants would go first into the work that is mostly careful engineering: extending the test suite (real
PostgreSQL concurrency, load tests, the generalised bookable-resource model), reviewing security-sensitive code such as
auth and tenant isolation, and keeping the documentation true to the code as it changes.

## Licence and contributions

No licence file is included, so **no open-source licence has been granted**: the code is published here for review and
evaluation. The author may choose a licence later. Issues are welcome; for anything security-related use
[private reporting](SECURITY.md). See [CONTRIBUTING.md](CONTRIBUTING.md).

## Founder and contact

Built and maintained by **Karthik Suresh** ([@karthikthedev](https://github.com/karthikthedev)), founder of Kartha.
Product website: **[mykartha.com](https://mykartha.com)**. For questions about this repository, open an issue.
