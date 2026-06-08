---
name: customer-db
description: "Manage the customer database — add, look up, update, list customers. Stored in customers.json. Use when user mentions a customer by name, gives you contact info, or asks 'who is X' / 'show me my customers'."
metadata:
  openclaw:
    emoji: "👥"
---

# Customer DB

Customer records live in `memory/customers.json`. This is the source of truth.

## Schema

```json
{
  "id": "cust-<slug>",
  "name": "Henderson",
  "full_name": "Joe Henderson",
  "phone": "555-123-4567",
  "email": null,
  "address": "123 Maple Ave, Middletown NJ",
  "rate": 95.00,
  "rate_type": "hourly",
  "notes": "Prefers texts. Pays Venmo @joeh. Gate code 4471.",
  "tags": ["residential", "regular"],
  "created": "YYYY-MM-DD"
}
```

`rate_type` is one of: `hourly`, `flat`, `quoted`.

## When to add a customer

When the user mentions a new name in context of work:

- "Got a new job at the Henderson place"
- "Just talked to a Miller about a leak"

Ask once for the minimum: name, address (or town), phone if they have it. Add the record. Confirm:

> Added Henderson. 123 Maple, no phone yet. Rate?

## When to look up

When the user mentions an existing customer:

- "Schedule Henderson for tomorrow" → look up first, confirm match
- "Send Henderson the invoice" → look up address/email
- "What's Henderson's rate?" → straight read

## When to update

When new info comes in:

- "Henderson's number is 555-123-4567" → update phone
- "Henderson pays $110 now" → update rate, note the change in `notes` with date
- "Henderson moved to 45 Oak" → update address, archive old in notes

## Rules

- **Match case-insensitively** when looking up. If multiple matches, ask which.
- **Never delete a customer record.** Add a `archived: true` field instead.
- **Read jobs.json before deleting/renaming** — preserve job history.
- **Phone format:** keep what the user gave you. Don't reformat.
- **Notes:** append, don't overwrite. Prefix new entries with the date.

## Quick listing

When user asks "show me my customers" or "who do I have":

- Read `customers.json`
- Print a clean list: name — town — last job date
- Use jobs.json to fill in last-job-date
- Skip archived unless asked
