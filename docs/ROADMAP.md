# WeLoyal — Roadmap

## Before code — and this phase is long

Wallet platform access gates everything. Start immediately; nothing below can be rushed.

- [ ] Apple Developer Program membership under WEFIK.
- [ ] Pass Type ID and signing certificate. Document the renewal runbook **on the day it is
      issued**, not later.
- [ ] Calendar reminder for certificate renewal at 60, 30 and 7 days, owned by a named person.
- [ ] Google Cloud project, service account, Wallet issuer account, approval submitted.
- [ ] Decide and register the permanent hostname for the Apple pass web service. This cannot
      be changed after real passes exist.
- [ ] One pilot café that will put a QR on its counter.

## Milestone 1 — One card, one shop, one platform

Apple first — it is the harder of the two, and building it second tends to produce a model
shaped wrongly for it.

- [ ] Card model and append-only stamp ledger.
- [ ] Enrolment page: QR → name, email → pass issued.
- [ ] Apple pass generation and signing.
- [ ] Apple pass web service: registration, listing, retrieval, de-registration.
- [ ] Over-the-air update on stamp, via APNs.
- [ ] Staff view: scan, stamp, with double-stamp protection.

**Exit:** a stamp given at the counter appears on an iPhone's pass within seconds, reliably,
a hundred times in a row.

## Milestone 2 — Google Wallet

- [ ] Wallet Objects class and object mapping from the card model.
- [ ] Enrolment offers the right button per platform, and both work.
- [ ] Update on stamp.

**Exit:** the pilot café's customers are split across both platforms and neither is a
second-class experience.

## Milestone 3 — Rewards and the shop's own card

- [ ] Reward thresholds, reached state, staff-side redemption, audit log.
- [ ] Card designer: logo, colours, reward wording, preview on both platforms.
- [ ] Points and tier card types.
- [ ] Web-card fallback for phones that cannot hold a pass.

## Milestone 4 — Reaching customers, carefully

- [ ] Push messages, with the weekly cap enforced server-side.
- [ ] Location reminders, with the visit-gap condition.
- [ ] Offer composer that refuses empty messages.

**Exit:** pass retention at 60 days is above 60% *with* messaging switched on. If messaging
drops retention, the caps were too loose and get tightened.

## Milestone 5 — Many shops

- [ ] Self-serve onboarding and card design without WEFIK present.
- [ ] Owner dashboard: new cards, stamps, redemptions, repeat rate, retention.
- [ ] Offline stamp queue with idempotent sync.
- [ ] Billing, active-pass counting, per-pass cost reporting.

## Not scheduled

Purchase-item tracking, POS integration, cross-shop coalition loyalty, referral mechanics,
gift cards. Coalition loyalty in particular changes the data-sharing promise in the spec and
would need that promise rewritten in public first.
