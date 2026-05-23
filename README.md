# Casa Brunelli — Case Study

**Custom booking platform for a Tuscan villa. Saves the owner €11–15k/yr in OTA fees.**

![Casa Brunelli — pool and villa exterior](assets/hero-pool-villa.jpg)

**Status:** `LIVE` — [casa-brunelli.vercel.app](https://casa-brunelli.vercel.app)
**Role:** Sole engineer — design, architecture, full-stack implementation, deployment
**Client:** Erik van der Elst (villa owner, Tuscany, Italy)
**Shipped:** Q1 2026

---

## The problem

Erik owns Casa Brunelli, a private villa in Tuscany he rents out to guests. To get bookings, he was relying entirely on platforms like Airbnb and Booking.com — paying them 15–20% in commissions per stay. At his occupancy level, that translated to roughly **€11,000–15,000 per year** going directly to OTAs. He wanted to take direct bookings, communicate with guests before they paid anything, and run seasonal pricing on his own terms.

Off-the-shelf villa rental tools did not fit. The ones that supported direct bookings pushed guests into instant-pay flows with no room for negotiation. The ones that allowed messaging had no real pricing engine. None of them could handle SEPA payments with a split advance-and-balance structure, or send the kind of transactional emails a hands-on host actually needs. The option was either pay the OTAs forever, or build something that actually matched how Erik runs his property.

---

## What I built

**Messages-first architecture.**
Guests submit an enquiry — they do not book instantly. The owner reviews the request, negotiates if needed, then promotes the enquiry to a confirmed booking from the admin panel. This mirrors how high-touch hosts actually work and avoids the "take it or leave it" UX of automated booking platforms.

**Seasonal pricing engine.**
Five configurable seasons with date-range overlap, priority-based conflict resolution, per-night base rates, day-of-week overrides, and minimum-stay rules. The owner can define a summer peak, a shoulder spring, and a last-minute window — all without touching code.

**Stripe SEPA dual-payment flow.**
Bookings are collected in two payments: 30% advance and 70% balance. Payment links are generated server-side with a 24-hour TTL. Async iDEAL and SEPA Direct Debit webhooks handle confirmation, failure, and expiry events idempotently. No double-charging on retries.

**Transactional email via Resend.**
Booking confirmation, balance reminder (sent automatically before the due date), and check-in instructions are all templated and sent through Resend. The cron jobs that trigger reminders run on Vercel's Hobby plan — designed to stay within the 2-cron limit while remaining fully auditable.

**Vercel Fluid Compute cron infrastructure.**
Two cron jobs handle the daily payment-reminder and check-in email pipeline. Each job is idempotent: safe to re-run, logged, and skips already-processed records. Built explicitly to respect Vercel Hobby's constraints without sacrificing reliability.

**Type-safe end-to-end.**
Prisma schema drives the database shape. Next.js 16 App Router handles routing and server components. React 19 Compiler removes the need for manual `useMemo`/`useCallback`. Atomic Design governs the component hierarchy. The whole stack compiles to zero type errors.

---

## App screenshots

<!-- TODO: Replace with actual screenshots once the live UI is captured. The PNG files in the source directory (Oct 11 2025) are design mood-board references, not app screens. -->

| Screen | Description |
|--------|-------------|
| ![Enquiry form](assets/screen-enquiry.png) | Guest-facing enquiry form — collects dates, party size, and message before any payment |
| ![Admin dashboard](assets/screen-admin.png) | Owner admin panel — pending enquiries, booking status, payment state at a glance |
| ![Booking detail](assets/screen-booking-detail.png) | Booking detail view — promotes enquiry to confirmed, triggers 30% payment link |
| ![Seasonal pricing](assets/screen-pricing.png) | Seasonal pricing configuration — date ranges, rates, day-of-week overrides |

---

## Villa photos

![Terrace with Tuscan hills view](assets/terrace-hills-view.jpg)
*The covered terrace looking out over the valley — what guests are booking.*

![Evening al fresco dining on the terrace](assets/terrace-evening.jpg)
*Golden-hour dinner on the stone terrace. The kind of detail that makes direct messaging worth it.*

![Pool edge, Tuscan hills](assets/pool-edge-cocktails.jpg)
*Pool level, Cecina valley in the background. September light.*

*Photos © Erik van der Elst, used with permission.*

---

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 16, React 19 (Compiler enabled), Tailwind CSS |
| Backend | Next.js App Router API routes, server actions |
| Database | Supabase Postgres |
| ORM | Prisma 7 |
| Auth | NextAuth v5 |
| Payments | Stripe (SEPA Direct Debit, iDEAL, Payment Links, Webhooks) |
| Email | Resend |
| Infra | Vercel (Hobby — Fluid Compute, 2-cron limit) |
| Tooling | TypeScript, Biome, SDD (Spec-Driven Development) |

---

## Architecture

```
Guest request
  └─ Edge Middleware (auth + proxy.ts)
       └─ Next.js Server Component
            └─ Prisma ORM
                 └─ Supabase Postgres

Stripe Webhook (payment confirmation / failure)
  └─ /api/webhooks/stripe
       ├─ idempotency check (event ID stored in DB)
       ├─ booking status update (Prisma)
       └─ Resend (confirmation email)

Vercel Cron (daily, 2 jobs)
  └─ /api/cron/payment-reminders
       ├─ query bookings with balance due in N days
       └─ Resend (balance reminder email)
  └─ /api/cron/checkin-instructions
       ├─ query bookings checking in tomorrow
       └─ Resend (check-in email)
```

Key design decisions:
- **Messages-first** — no booking is created without owner review. Enquiries are a separate model that the owner explicitly promotes.
- **Idempotent webhooks** — Stripe event IDs are stored; duplicate deliveries are silent no-ops.
- **24h payment-link TTL** — prevents stale links from being paid after a booking is cancelled.
- **Cron within Hobby limits** — two jobs, not three, by merging related email types where timing allows.

---

## Results

- **Live since Q1 2026** at [casa-brunelli.vercel.app](https://casa-brunelli.vercel.app)
- Owner is taking direct bookings without any OTA dependency
- Estimated annual savings: **€11,000–15,000** in commissions
- <!-- TODO: Add number of bookings processed once Erik confirms -->
- Zero unhandled Stripe webhook failures since launch
- Two-cron infrastructure has run without incident on Vercel Hobby

---

## How I built it

I shipped Casa Brunelli using **Spec-Driven Development (SDD)** — every meaningful change goes through proposal → spec → design → tasks → apply → verify before any code lands. The point is not paperwork. The point is that architectural decisions get made on purpose, not by accident.

| Phase | What happened |
|-------|---------------|
| **Discovery** | Conversations with Erik mapped his actual booking flow (calls, WhatsApp, manual invoices), his pricing rules across five seasons, and his deal-breakers (no instant booking, must own the conversation, SEPA only). |
| **Spec** | Wrote the messages-first contract: enquiries and bookings are separate models. Locked the Stripe split (30/70) and the cron-budget constraint (Vercel Hobby, 2 jobs max). |
| **Design** | Idempotent webhook strategy chosen up front, not bolted on. Seasonal pricing engine designed with date-range overlap + priority resolution before a single migration ran. |
| **Build** | One Next.js 16 app, Prisma schema as source of truth, server actions for admin flows. React 19 Compiler removed the manual memoization tax. |
| **Ship** | Deployed to Vercel Hobby with Fluid Compute crons. Real bookings on day one. |

The discipline matters more than the speed. Most "AI-augmented" workflows skip the spec and pay for it in refactors. I do not.

---

## Technical deep-dive

A short look at two non-obvious pieces. The full code lives in the private repo — these are illustrative excerpts of the patterns, not the literal files.

### Idempotent Stripe webhooks

Stripe retries webhooks aggressively on any non-2xx response. Without idempotency, a single payment confirmation can fire `BOOKING_CONFIRMED` emails three times and update the same booking row twice. The pattern:

```ts
// /api/webhooks/stripe — abridged
const event = stripe.webhooks.constructEvent(rawBody, signature, secret);

const seen = await prisma.stripeEvent.findUnique({ where: { id: event.id } });
if (seen) return new Response(null, { status: 200 }); // silent no-op

await prisma.$transaction([
  prisma.stripeEvent.create({ data: { id: event.id, type: event.type } }),
  // ... booking + email side effects, all inside the same transaction
]);
```

Event IDs are the unique key. Retries become silent. Side effects only run once. The transaction guarantees the event marker and the booking state move together — there is no window where one writes and the other fails.

### Seasonal pricing with priority resolution

Erik defines five seasons that can overlap (a "last-minute window" can land inside "summer peak"). Without rules, two prices apply to the same date. The engine resolves it explicitly:

```ts
// Each season has a priority. Higher priority wins on overlap.
function rateForNight(date: Date, seasons: Season[]): number {
  const applicable = seasons
    .filter((s) => date >= s.startsAt && date <= s.endsAt)
    .sort((a, b) => b.priority - a.priority);

  if (applicable.length === 0) return DEFAULT_RATE;
  const winner = applicable[0];
  return winner.dayOfWeekOverrides?.[date.getDay()] ?? winner.baseRate;
}
```

The owner never edits code. He sets seasons, priorities, and overrides in the admin panel. The engine is testable, deterministic, and explicit about what wins.

---

## Testimonial

> _Testimonial from Erik van der Elst pending — will be added once approved._

---

## Roadmap

What is next for Casa Brunelli:

- **Calendar sync** — iCal export so external channels (Booking, Airbnb, Vrbo) can still read availability while bookings remain direct.
- **Multi-property** — generalize the data model so HPS can onboard a second villa without forking the codebase. This is also the bridge into Sevilla PMS.
- **Guest portal** — authenticated post-booking area for stay details, check-in instructions, and concierge contact.
- **Owner reporting** — monthly revenue / occupancy / channel-mix dashboards.

---

## What I learned

**NextAuth v5 + Vercel `secureCookie` gotcha.**
NextAuth v5 sets `secureCookie: true` by default in production, which requires HTTPS. On Vercel preview deployments with custom domains this can silently break the auth cookie, logging users out after redirect. The fix is explicit cookie configuration in the NextAuth options — not obvious from the docs.

**Prisma 7 `postinstall` hook.**
Prisma 7 dropped the automatic `prisma generate` on `npm install`. If you do not add a `postinstall` script to `package.json`, Vercel builds will fail with a client not found error on first deploy. This is a one-line fix but an easy one to miss when upgrading from Prisma 5 or 6.

**Messages-first is architecture, not a feature.**
The decision to separate enquiries from bookings — forcing owner review before any payment is collected — is not a UI preference. It changes the entire data model, the webhook flow, the email sequence, and the admin mental model. Treating it as a "feature toggle" early on would have caused a painful refactor. It needed to be the core assumption before the first migration ran.

---

## About

Built by **Hamilton Posada** — full-stack engineer and founder of [HPS PropTech & Solutions B.V.](https://github.com/HamiltonPDev), Amsterdam.

- GitHub: [github.com/HamiltonPDev](https://github.com/HamiltonPDev)
- LinkedIn: [linkedin.com/in/hamilton-posada-serna-931120143](https://linkedin.com/in/hamilton-posada-serna-931120143)
- Email: posadahamilton@gmail.com

I build production PropTech software for real clients. My background before tech was in construction, renovation, and elderly care — which means I understand what buildings and people actually need before writing a line of code.

---

## License and content ownership

This repository contains **case-study documentation only**. No application source code is published here.

- The Casa Brunelli application source code is private (client work). The private repository is MIT licensed.
- Villa photography is © Erik van der Elst and is used here with explicit permission for portfolio showcase purposes only. It may not be reproduced elsewhere without the owner's consent.
- The "Casa Brunelli" brand and name are © their respective owners.
- This case study is authored by Hamilton Posada and reflects his work on the project.
