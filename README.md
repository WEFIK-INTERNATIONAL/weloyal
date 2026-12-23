# WeLoyal

**A loyalty card that lives in Apple Wallet and Google Wallet. No app to download, no
plastic, no stamp diary.**

A customer at the counter scans a QR, types a name, and the shop's card is in their phone's
wallet — next to their boarding passes and bank cards. The shop scans that card to add a
stamp. The card updates itself.

WeLoyal is a WEFIK product.

## Why wallet, not an app

Every café that has tried a loyalty app has learned the same thing: nobody installs an app
for a café. The install is the entire funnel and it leaks everything. A wallet pass has no
install — it is a native object the phone already knows how to hold, show on the lock screen
and update over the air.

| | Loyalty app | Paper stamp card | WeLoyal |
|---|---|---|---|
| To join | Install, sign up, verify | Take a card | Scan, name, done |
| Customer forgets it | Deleted after a week | Left at home | It's in their wallet |
| Shop updates a reward | Ship an app update | Reprint everything | Push, instantly |
| Reaching the customer | Needs push permission | Impossible | Lock screen |

## What's in it

**Card design.** The shop's logo, colours and reward. Stamp cards, point balances, or tiers
(bronze to gold). What the business is decides which.

**Joining.** QR at the counter. Name and email. The pass is issued and added to the wallet.

**Stamping.** Staff scan the customer's pass. One tap, one stamp, and the card updates on
the customer's phone over the air. Double-stamping the same visit is blocked.

**Offers.** The shop writes one message; it arrives on the lock screen of everyone holding
the card.

**Location reminders.** A pass can surface itself when the customer is near the shop. Used
sparingly this is the single most valuable thing a wallet pass does. Used badly it is why
people delete passes — see the restraint rules in the spec.

**Reporting.** New cards, stamps given, rewards redeemed, repeat rate. Month on month.

## Who it is for

Cafés, restaurants, salons, bakeries, gyms, small retail — any single or few-location
business with repeat customers and no loyalty system beyond a rubber stamp.

## The honest constraints

Apple Wallet and Google Wallet are not open doors. Issuing passes requires developer
accounts, signing certificates, and — for Apple — certificates that **expire annually and
break every issued pass if they lapse**. This is operational work forever, not a one-time
setup. It is the main reason this product is harder than it looks, and it is covered
properly in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Status

**Planning.** No code yet. See [`docs/ROADMAP.md`](docs/ROADMAP.md) and
[`docs/PRODUCT-SPEC.md`](docs/PRODUCT-SPEC.md).
