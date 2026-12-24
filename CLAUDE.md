# WeLoyal — working notes for Claude

**Read this first.** Then `docs/PRD.md`, `docs/DECISIONS.md`, `docs/TASKS.md`.

## What this is

Loyalty cards that live in Apple Wallet and Google Wallet. A customer scans a QR at the
counter, types a name, and the shop's card is in their phone's wallet next to their boarding
passes. Staff scan it to add a stamp; the card updates over the air.

No app. The install is the entire funnel for a café loyalty app, and it leaks everything.

## State

**No code.** T0 is platform access and it is the longest runway of any WEFIK product. Start it
immediately; nothing below can be rushed.

## Two facts that are permanent commitments, not setup steps

Read these before writing any code, because both are irreversible in practice.

### 1. Apple's signing certificate expires every year
If it lapses, **every pass ever issued stops updating.** This is a recurring operational task
with a hard deadline and no grace. Before the first real pass is issued there must be: a named
human who owns renewal, calendar alerts at 60/30/7 days, and a written runbook.

This is the main reason this product is harder than it looks.

### 2. The pass web service URL is baked into every issued pass
Apple registers the service URL *into* the pass. **It cannot be changed after passes exist.**
Choose the hostname once, deliberately, and treat it as immovable from then on.

Getting this wrong means re-issuing every customer's card, which in practice means losing them.

## Design facts

- **The stamp ledger is append-only.** A stamp is an event; the balance is a fold. Never a
  mutable counter — that is how a customer dispute becomes unresolvable.
- **Apple and Google do not share a model.** We define our own card model and write two
  independent adapters. A shared abstraction leaks on the first platform-specific feature.
  See ADR-0002.
- **Offline stamping needs idempotency.** Client-generated stamp ids, deduplicated
  server-side. A queued stamp that syncs twice must apply once.
- **Certificates never live in the repository.** Not once, not in a branch, not in a test
  fixture. `.gitignore` covers `*.p12`, `*.pem`, `*.key` and `certs/` — check before every
  commit anyway.

## The messaging caps are product boundaries, not settings

A wallet pass can push to a lock screen. That power is why shops adopt this and why customers
delete passes.

- **At most one push per customer per week, per programme. Not configurable upward.**
- Location reminders: at most one per day, and only when the customer has not visited in longer
  than that programme's average visit gap.
- Every message must carry something real. "We miss you" is not a message.
- Caps are enforced **server-side**, not in the dashboard UI. A shop will find the API.

Shops will ask to send more. The answer is no, and the reason is that the alternative is their
customers deleting the card.

## Things to refuse

- Raising the weekly push cap, for any customer, at any price.
- Re-targeting a deleted pass by email. Deleting the pass is the opt-out and it is absolute.
- Purchase-item tracking. That is a different product with different consent needs.
- Pooling customer data across shops, or selling anything derived from it. See ADR-0005.

## How WEFIK builds

This section is the same in every WEFIK product repository. It is the house standard, set by
`wekids`, which is the most mature product in the organisation.

### Stack
- **Front end**: Vite + TypeScript, shipped as an installable PWA.
- **Services**: Node 20+, TypeScript, ES modules.
- **Database**: Postgres (Supabase) where one is needed; row-level security for tenancy.
- **Hosting**: Cloudflare Workers, Pages and R2.
- **Tests**: Vitest for units, Playwright for end-to-end.
- **TypeScript**: `strict`, plus `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`.
  Do not weaken these to make code compile. Fix the code.

### Conventions
- Named exports. No default exports.
- `type` over `interface` for unions and aliases; `interface` for object shapes that get
  implemented.
- No `any`, and no `as` cast that discards a real type error. If a cast is unavoidable,
  comment why on the line above.
- Comments explain *why*, never *what*. Code that needs a comment to say what it does should
  be renamed instead.
- A function that cannot do its job returns a typed failure or throws. It does not return a
  plausible-looking default. **Silent fallbacks are the house's least favourite bug.**

### Definition of done
A task is done when all of these hold. Not before.
1. `npm run typecheck` passes with no errors.
2. `npm test` passes, and the new behaviour has tests that would fail without the change.
3. Edge cases and failure paths are tested, not just the happy path.
4. No `TODO` left in code you wrote. Either do it or put it in `docs/TASKS.md`.
5. The README or docs are updated where the change makes them wrong.
6. You have actually run it, not only tested it.

### Honesty rules — these are not negotiable
- **Never report work as complete when it is not.** If tests fail, say so and show the output.
- **Never fabricate a result.** If something could not be verified, say it was not verified.
- **Never mock a result to make a test pass.** A test that asserts a stub is a test that
  asserts nothing.
- If a check cannot run, report it as inconclusive. "Could not tell" and "it is fine" are
  different answers and conflating them makes the product lie.
- If you disagree with a decision in `docs/DECISIONS.md`, say so and argue it. Do not
  silently build it the other way.

### Which skills to use
Invoke these rather than improvising. If one applies, it is not optional.

| When | Skill |
|---|---|
| Before planning any feature | `superpowers:brainstorming`, then `superpowers:writing-plans` |
| Working through an approved plan | `superpowers:executing-plans` |
| Writing any new logic | `superpowers:test-driven-development` |
| A bug whose cause is not obvious | `superpowers:systematic-debugging` |
| Before claiming anything is finished | `superpowers:verification-before-completion` |
| Anything a user will see | `ui-consistency:finding-patterns` → `planning` → `implementing` → `verifying` |
| Reviewing your own diff | `code-review` |
| Touching auth, payments or personal data | `security-review` |

Do not spawn subagents unless a task below says to. Work inline.

### Git
- Branch per task: `claude/<short-topic>`.
- Commit messages say what changed and why, in prose. No bullet-point dumps of file names.
- Do not push to `main` directly once the repository has real code.
- Do not commit `.env`, keys, certificates or credentials. Check before every commit.
