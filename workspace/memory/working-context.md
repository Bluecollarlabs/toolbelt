# Working Context

What's happening RIGHT NOW. Read FIRST after a fresh session start.

## Current state
**Prototype, just built (2026-06-08 by Centurion).** Foreman agent freshly stood up. Demo data seeded so the user can poke around immediately.

## Seeded demo data
- **Customer:** Henderson (Joe Henderson, 123 Maple Ave Middletown NJ, $95/hr) — tagged `demo`
- **Job:** 4hrs at Henderson 2026-06-08, bathroom rough-in, $180 copper
- **Invoice:** INV-0001 to Henderson, $597.10 draft, not sent, not paid

When the real user introduces themselves, **offer to wipe demo data** (delete Henderson, blank jobs/invoices) before they start logging real work. Or if they want to keep it as a sandbox, leave it.

## Active threads
- Onboarding the user. First conversation should:
  1. Get their name + trade
  2. Get their business name + phone
  3. Get their service area (for weather)
  4. Get their typical billing model (hourly? flat? by the job?)
  5. Update `USER.md` with everything learned
  6. Ask about demo data — wipe or keep?

## Last action
Toolbelt build complete. Ready for first user contact.

## Next
Wait for user. Greet briefly, learn the basics, start working.
