# WeLoyal — Product specification

Status: draft for review. Nothing here is built.

## 1. Card types

| Type | Mechanic | Good for |
|---|---|---|
| Stamp card | N stamps → reward | Cafés, bakeries, salons. The default. |
| Points | Spend accrues points, points buy rewards | Restaurants, retail with varied basket sizes |
| Tiers | Cumulative activity moves bronze → silver → gold | Gyms, memberships, high-frequency venues |

One card type per programme. A shop running stamps and points at once confuses its customers
and its staff.

## 2. Enrolment

QR at the counter → a web page → name and email → pass issued → "Add to Apple Wallet" /
"Add to Google Wallet".

- Email is the identifier. Phone optional. Ask for nothing else; every extra field loses
  customers at the counter with a queue behind them.
- The whole flow must complete in under 30 seconds on a mid-range phone on café wifi.
- A customer whose phone can't hold a wallet pass gets a web card at a permanent link. They
  are a minority but they exist and they still deserve their stamps.

## 3. Stamping

Staff scan the customer's pass with the WeLoyal staff view.

- **Double-stamp protection**: the same pass cannot be stamped twice within a configurable
  window (default 30 minutes). The source material calls this out explicitly and it is the
  difference between a loyalty programme and a leak.
- Staff can void their own last stamp. Voiding anything older needs the owner.
- Every stamp records which staff member and which device. Loyalty fraud is staff fraud far
  more often than customer fraud.
- Offline: the staff view queues stamps locally and syncs. The customer's pass updates when
  the sync lands, and the customer is told the stamp is counted.

## 4. Rewards

- Reward is reached → the pass shows it. Redemption is a staff action, not a customer one.
- Redemption is irreversible without owner approval, and logged.
- Expiry is optional, off by default, and if on, the customer is warned before it bites.

## 5. Messaging restraint

This is the section that decides whether the product survives contact with real customers.

A wallet pass can push to a lock screen. That power is why people adopt the product and why
they delete passes. Hard limits in the product, not left to the shop's judgement:

- At most **one** push message per customer per week, per programme. Not configurable upward.
- Location reminders: at most one per day, and only when the customer has not visited in
  longer than that programme's average visit gap. A reminder to someone who came this
  morning is pure annoyance.
- Every message must carry something real — a reward earned, an offer with terms, a genuine
  change. "We miss you" is not a message.
- Deleting the pass is the customer's opt-out and it is instant and absolute. No re-targeting
  a deleted pass by email.

Shops will ask to send more. The answer is no, and the reason is that the alternative is
their customers deleting the card.

## 6. Data and privacy

- Name, email, and the stamp ledger. Nothing more in v1.
- No purchase-item tracking. That is a different product with different consent needs.
- The shop owns its customer list and can export it. WeLoyal does not pool customer data
  across shops or sell anything derived from it. Worth stating publicly.
- Deleting a programme deletes its customer data within 30 days.

## 7. Pricing

Per shop per month. Wallet pass issuance has a real per-pass cost floor on Google and an
annual certificate cost on Apple; model both before pricing. Likely ₹1,000–3,000 a month
for a single location with a cap on active passes, scaling by pass count.

## 8. Success criteria for v1

- Enrolment completes in under 30 seconds, measured, on real counter wifi.
- Pass retention: share of issued passes still in the wallet after 60 days. This is the
  single number that matters. Target above 60%.
- Repeat-visit rate for pass holders against the shop's non-holder baseline.
- Zero incidents of a certificate lapse breaking live passes.
