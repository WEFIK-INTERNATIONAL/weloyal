# WeLoyal — Architecture

Draft. The wallet platform constraints drive almost every decision here.

## The hard parts first

### Apple Wallet
- Requires an Apple Developer Program membership and a **Pass Type ID certificate**.
- That certificate **expires annually**. If it lapses, passes stop updating. Renewing it and
  re-signing is a recurring operational task with a hard deadline, and it must be on a
  calendar owned by a person, with alerts starting 60 days out.
- Passes are signed bundles. Updates are pushed via APNs, and the device then *pulls* the
  new pass from a web service you host. You cannot push content directly.
- The pass web service must implement Apple's expected endpoints exactly: device
  registration, serial-number listing, pass retrieval, de-registration.

### Google Wallet
- Uses a Google Cloud service account and the Wallet Objects API.
- Model is class (the programme) plus object (the customer's card). Updating the object
  updates the card.
- Requires issuer-account approval before going live.

**Consequence for the architecture:** the two platforms do not share a model, and pretending
they do produces a leaky abstraction that breaks on the first platform-specific feature. We
define our own card model and write two independent adapters that translate it.

```
             WeLoyal card model
                     │
        ┌────────────┴────────────┐
        ▼                         ▼
 Apple adapter             Google adapter
 (sign, APNs,              (Wallet Objects
  pass web service)         API, service acct)
```

## Shape

```
 Customer (QR → browser → wallet)    Staff (scan, stamp)    Owner (dashboard)
            │                              │                      │
            └──────────────┬───────────────┴──────────────────────┘
                           ▼
                ┌─────────────────────┐
                │    WeLoyal API      │
                └──────────┬──────────┘
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   ┌──────────┐    ┌───────────────┐   ┌───────────┐
   │ Postgres │    │ pass adapters │   │  secrets  │
   │ (ledger) │    │ Apple / Google│   │  (certs)  │
   └──────────┘    └───────────────┘   └───────────┘
```

## Stack

| Layer | Choice | Why |
|---|---|---|
| Customer enrolment | Plain web page, minimal JS | Runs on anything, on café wifi, in 30 seconds. |
| Staff view | Installable web app with camera scan + offline queue | Shop wifi is unreliable. |
| Owner dashboard | Same app, owner role | |
| Database | Postgres (Supabase) | Stamp ledger is append-only. |
| Pass signing | Node service with certificates from a secret store | Certificates never live in the repo. Ever. |
| Hosting | Cloudflare Workers + Pages, with the Apple pass web service on a stable domain | Apple registers the service URL into issued passes — **the URL cannot change after passes exist.** Choose it once, carefully. |

## Things that will bite

1. **The stamp ledger is append-only.** A stamp is an event. The balance is a fold over
   events. Never a mutable counter — that is how disputes become unresolvable.

2. **The pass web service URL is permanent.** It is baked into every issued pass. Pick the
   hostname before issuing a single real pass and treat it as immovable thereafter.

3. **Certificate expiry is a product outage.** Monitoring, alerting at 60/30/7 days, a named
   owner, and a documented renewal runbook — before the first customer pass is issued.

4. **Offline stamping needs idempotency.** A queued stamp that syncs twice must apply once.
   Client-generated stamp ids, deduplicated server-side.

5. **Rate limiting pushes is enforced server-side**, not in the dashboard UI. A shop will
   find the API eventually.

## Repository layout (planned)

```
app/            Enrolment page, staff view, owner dashboard
api/            API, pass web service (Apple), webhooks
packages/
  cards/        Card model, stamp ledger, reward rules
  apple/        Pass generation, signing, APNs, registration endpoints
  google/       Wallet Objects API adapter
  db/
tests/
docs/
brand/
```

## Open questions

1. Apple Developer account under WEFIK — exists already, or needs creating? Enrolment takes
   time. **Blocking.**
2. Google Wallet issuer approval — timeline unknown. **Blocking.**
3. Do we need a web-card fallback in v1, or is it v2? (Recommendation: v1. It is small, and
   without it some customers simply cannot join.)
4. Per-pass cost modelling on Google at 10,000 passes. Needed before pricing.
