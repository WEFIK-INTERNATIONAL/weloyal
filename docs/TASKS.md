# WeLoyal — task backlog

---

## T0 — Platform access. The longest runway in the WEFIK set
**Start immediately.** Nothing below can be rushed by coding faster.

- [ ] Apple Developer Program membership under WEFIK.
- [ ] Pass Type ID and signing certificate.
- [ ] **Write the renewal runbook the day the certificate is issued, not later.**
- [ ] Calendar alerts at 60, 30 and 7 days, owned by a **named person** (ADR-0008).
- [ ] Google Cloud project, service account, Wallet issuer account, approval submitted.
- [ ] **Decide and register the permanent hostname for the Apple pass web service** (ADR-0007).
      This cannot be changed after real passes exist.
- [ ] One pilot café willing to put a QR on its counter.

**Acceptance:** all of the above evidenced in writing in this repository, with the named
certificate owner recorded.

---

## T1 — One card, one shop, Apple only
**Depends on:** T0. **Size:** large. **Decisions:** ADR-0002, 0003, 0004.
**Skills:** `superpowers:test-driven-development`, `security-review`.

- [ ] WeLoyal card model and append-only stamp ledger.
- [ ] Enrolment page: QR → name, email → pass issued.
- [ ] Apple pass generation and signing. **Certificates from a secret store, never the repo.**
- [ ] Apple pass web service: device registration, serial listing, pass retrieval,
      de-registration. Implemented to Apple's expected contract exactly.
- [ ] Over-the-air update on stamp, via APNs.
- [ ] Staff view: scan, stamp, with double-stamp protection.

**Acceptance:** a stamp given at the counter appears on an iPhone's pass within seconds,
reliably, a hundred times in a row.

**Verify before merging:** no certificate, key or credential is in the repository or its history.

---

## T2 — Google Wallet
**Depends on:** T1. **Size:** medium.

- [ ] Wallet Objects class and object mapping from the card model.
- [ ] Enrolment offers the right button per platform; both work.
- [ ] Update on stamp.

**Acceptance:** the pilot café's customers split across both platforms and neither is
second-class.

---

## T3 — Rewards and the shop's card
**Depends on:** T1. **Size:** medium. **Implements:** S3, S5.

- [ ] Reward thresholds, reached state, staff redemption, owner-gated reversal, audit log.
- [ ] Card designer: logo, colours, reward wording, preview on both platforms.
- [ ] Points and tier card types.
- [ ] Web-card fallback for phones that cannot hold a pass.

---

## T4 — Reaching customers, carefully
**Depends on:** T2. **Size:** medium. **Decisions:** ADR-0006. **Implements:** S4.

- [ ] Push messages with the weekly cap **enforced server-side**.
- [ ] Location reminders with the visit-gap condition.
- [ ] Offer composer that refuses an empty message.

**Acceptance:** pass retention at 60 days stays above 60% **with messaging switched on.** If
messaging drops retention, the caps were too loose and get tightened, not loosened.

---

## T5 — Many shops
**Depends on:** T3. **Size:** large. **Implements:** S6.

- [ ] Self-serve onboarding and card design without WEFIK present.
- [ ] Owner dashboard: new cards, stamps, redemptions, repeat rate, 60-day retention.
- [ ] Offline stamp queue with idempotent sync (client-generated ids, server dedupe).
- [ ] Billing, active-pass counting, per-pass cost reporting.
- [ ] Programme deletion removing customer data within 30 days.

---

## Never

Purchase-item tracking, POS integration, coalition loyalty across shops, referral mechanics,
gift cards, raising the push cap, re-targeting a deleted pass.
