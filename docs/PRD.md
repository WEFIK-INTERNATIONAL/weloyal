# WeLoyal — product requirements

Version 0.1. Owner: WEFIK. Status: planning, no code.

## 1. Problem

Every café that has tried a loyalty app has learned the same thing: nobody installs an app for
a café. The install is the entire funnel and it leaks everything. The alternative in use is a
paper card and a rubber stamp, which the customer leaves at home and the shop cannot measure.

| | Loyalty app | Paper stamp card | WeLoyal |
|---|---|---|---|
| To join | Install, sign up, verify | Take a card | Scan, name, done |
| Customer forgets it | Deleted after a week | Left at home | It is in their wallet |
| Shop changes a reward | Ship an app update | Reprint everything | Push, instantly |
| Reaching the customer | Needs push permission | Impossible | Lock screen |

## 2. Who it is for

Cafés, restaurants, salons, bakeries, gyms, small retail. Single or few locations, repeat
customers, no loyalty system beyond a stamp.

## 3. Card types

| Type | Mechanic | Good for |
|---|---|---|
| Stamp card | N stamps → reward | Cafés, bakeries, salons. The default |
| Points | Spend accrues points | Restaurants, retail with varied basket sizes |
| Tiers | Cumulative activity moves bronze → gold | Gyms, memberships |

One card type per programme. A shop running stamps and points at once confuses its customers
and its staff.

## 4. User stories with acceptance criteria

### S1 — Enrolment
> As a customer at the counter, I want the card on my phone before the queue behind me grows.

- [ ] QR → web page → name and email → pass issued → add to Apple or Google Wallet.
- [ ] Email is the identifier; phone optional. **Nothing else is asked.** Every extra field
      loses customers at a counter with a queue behind them.
- [ ] Completes in **under 30 seconds** on a mid-range phone on café wifi. Measured, not assumed.
- [ ] A phone that cannot hold a wallet pass gets a web card at a permanent link.

### S2 — Stamping
- [ ] Staff scan the customer's pass; one tap, one stamp.
- [ ] **Double-stamp protection:** the same pass cannot be stamped twice within a configurable
      window, default 30 minutes. This is the difference between a programme and a leak.
- [ ] Staff can void their own last stamp. Anything older needs the owner.
- [ ] Every stamp records staff member and device. Loyalty fraud is staff fraud far more often
      than customer fraud.
- [ ] Offline: stamps queue locally and sync; the customer is told the stamp is counted.
- [ ] Pass updates over the air within seconds of a stamp.

### S3 — Rewards
- [ ] Reward reached → the pass shows it.
- [ ] Redemption is a staff action, irreversible without owner approval, logged.
- [ ] Expiry optional, off by default; if on, the customer is warned before it bites.

### S4 — Reaching customers *(see the caps — they are boundaries)*
- [ ] Push messages, weekly cap enforced server-side.
- [ ] Location reminders with the visit-gap condition.
- [ ] An offer composer that refuses an empty message.

### S5 — The shop's own card
- [ ] Logo, colours, reward wording, with a preview on both platforms.

### S6 — Reporting
- [ ] New cards, stamps given, rewards redeemed, repeat rate, month on month.
- [ ] **Pass retention at 60 days** — the number that actually matters.

## 5. Data and privacy

- Name, email, and the stamp ledger. Nothing more in v1.
- No purchase-item tracking.
- **The shop owns its customer list and can export it. WeLoyal does not pool customer data
  across shops or sell anything derived from it.** Worth stating publicly.
- Deleting a programme deletes its customer data within 30 days.
- Deleting the pass is the customer's opt-out: instant, absolute, and never re-targeted.

## 6. Success measures

| Measure | Target |
|---|---|
| Enrolment time | Under 30 seconds on real counter wifi |
| **Pass retention at 60 days** | **Above 60% — the single number that matters** |
| Repeat-visit rate for holders | Against the shop's non-holder baseline |
| Certificate lapses breaking live passes | Zero. Ever |

## 7. Pricing

Likely ₹1,000–3,000 per month for a single location with an active-pass cap, scaling by pass
count.

Cost floors to model first: Google's per-pass cost at volume, and Apple's annual certificate.
Model both before pricing.

## 8. Out of scope

POS integration, cross-shop coalition loyalty, referral mechanics, gift cards, purchase-item
tracking.

## 9. Open questions

1. Apple Developer account under WEFIK — exists, or needs creating? Enrolment takes time. **Blocking.**
2. Google Wallet issuer approval — timeline unknown. **Blocking.**
3. Web-card fallback in v1 or v2? **Recommendation: v1.** It is small, and without it some
   customers simply cannot join.
4. Per-pass cost on Google at 10,000 passes. Needed before pricing.
