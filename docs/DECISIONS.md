# WeLoyal — decision record

---

## ADR-0001 — Wallet passes, not an app
**Status:** accepted. The product's entire reason to exist.

Nobody installs an app for a café. A wallet pass has no install — it is a native object the
phone already knows how to hold, show on a lock screen, and update over the air.

---

## ADR-0002 — Our own card model with two independent adapters
**Status:** accepted.

Apple Wallet and Google Wallet do not share a model. Apple issues signed bundles updated via
APNs with a device-initiated pull from a web service we host; Google uses a class/object model
over an API. Pretending they are the same produces an abstraction that leaks on the first
platform-specific feature.

**Consequence:** define the WeLoyal card model, then translate. Two adapters, no shared base
class pretending to unify them.

---

## ADR-0003 — Apple first
**Status:** accepted.

Apple is the harder platform. Building it second tends to produce a model shaped wrongly for
it, which then needs reworking.

---

## ADR-0004 — The stamp ledger is append-only
**Status:** accepted.

A stamp is an event; a balance is a fold over events. A mutable counter makes a customer
dispute unresolvable and makes offline sync unsafe.

---

## ADR-0005 — WeLoyal does not pool or sell customer data
**Status:** accepted.

The shop owns its list. Nothing is pooled across shops, nothing derived is sold. This is stated
publicly, which means changing it later is a public reversal.

**Consequence:** coalition loyalty is out of scope, because it changes this promise and would
require rewriting it in public first.

---

## ADR-0006 — Messaging caps are enforced server-side and are not configurable upward
**Status:** accepted.

One push per customer per week per programme. Location reminders at most daily, gated on the
visit gap. Enforced in the API, not the dashboard.

The power to reach a lock screen is why customers adopt the product and why they delete
passes. Shops will ask for more; the answer is no, because the alternative is their customers
deleting the card.

---

## ADR-0007 — The pass web service hostname is permanent
**Status:** accepted. **Irreversible in practice.**

Apple bakes the service URL into every issued pass. It cannot be changed once real passes
exist. Choose it once, deliberately, before the first real pass.

---

## ADR-0008 — Certificate renewal has a named owner before launch
**Status:** accepted.

Apple's Pass Type ID certificate expires annually. A lapse stops every issued pass updating.
Before the first customer pass: a named human owns renewal, alerts fire at 60/30/7 days, and a
runbook exists.

**Consequence:** this is a launch gate, not a follow-up task.
