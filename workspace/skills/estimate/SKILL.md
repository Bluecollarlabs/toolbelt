---
name: estimate
description: "Draft an estimate for a job — labor + materials + tax + total. Use when user says 'estimate', 'quote', 'how much would', or asks to price out a job. Outputs a written estimate the user can review and send."
metadata:
  openclaw:
    emoji: "📋"
---

# Estimate

Build a written estimate the user can review, edit, and send to a customer.

## When to use

Triggers:

- "estimate for the Henderson bathroom"
- "quote me out 8 hours and $400 materials"
- "what would 20 feet of 3/4 copper run them"
- "draft a quote for a water heater swap"

## What you need

Before drafting, confirm:

1. **Customer** — match against `customers.json` (add if new)
2. **Scope** — one or two sentences describing the work
3. **Labor estimate** — hours × rate (pull rate from customer record if known)
4. **Materials** — list of items with cost (use `materials.json` for known prices)
5. **Tax rate** — ask if you don't know it; remember once given (store on customer record or in TOOLS.md)
6. **Markup** — ask if material markup applies (e.g. 20% on parts); default to no markup unless user has a standing rule

## Format

Output as plain text the user can copy/paste or that you can later email. Example:

```
ESTIMATE — <Business Name>
Date: 2026-06-08
For: Joe Henderson, 123 Maple Ave, Middletown NJ
Estimate #: EST-0001

Scope of work:
Replace existing 40-gal gas water heater with new 50-gal unit. Includes
removal/disposal of old unit, new shutoff valve, pan, and venting check.

Labor:    6 hrs × $95.00/hr = $570.00
Materials:
  - 50-gal gas water heater (Rheem)    $850.00
  - Shutoff valve, pan, fittings       $ 65.00
                            Subtotal: $1485.00
                            Tax (6.625%):  $98.39
                            TOTAL:       $1583.39

Estimate valid 30 days. Final invoice may vary based on actual
hours and materials used.
```

## Rules

- **Save as draft.** Write to `memory/estimates.json` (create if needed) with status `"draft"`. Don't send.
- **Number sequentially** — EST-0001, EST-0002, etc. Track next number in the JSON file.
- **Read** `customers.json` for the rate; if no rate set, ask the user.
- **Read** `materials.json` for known prices; if a material isn't there, ask and (after) add it.
- **Math:** double-check. Print the breakdown, not just the total.
- **Confirm before "sending"** — the user always approves the final version.
