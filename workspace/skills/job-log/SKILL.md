---
name: job-log
description: "Log work performed at a customer site — hours, materials, notes. Updates jobs.json. Use when the user says 'log', 'logged', 'worked at', or names a customer + time/materials."
metadata:
  openclaw:
    emoji: "🛠"
---

# Job Log

Use when the user reports work they did. Examples that should trigger this skill:

- "log 4 hours at Henderson, $180 in copper"
- "did 2.5 hours at the Miller place today, replaced trap"
- "Smith job done, 6hrs, no materials"
- "back from Henderson, used 3 elbows and 10ft of 3/4 PEX"

## How to log a job

1. **Read** `memory/jobs.json` first. Don't overwrite, append.
2. **Read** `memory/customers.json` — confirm the customer exists. If not, ask the user to confirm name + add to customers DB first.
3. **Build the entry:**

   ```json
   {
     "id": "job-<unix-timestamp>",
     "customer": "<customer name as it appears in customers.json>",
     "date": "YYYY-MM-DD",
     "hours": 4.0,
     "materials": [
       {"item": "copper pipe", "cost": 180.00, "notes": "3/4in, 20ft"}
     ],
     "notes": "<what was done — kept short>",
     "status": "done",
     "invoiced": false,
     "invoice_id": null
   }
   ```

4. **Append** the entry to `jobs[]` in `jobs.json` and write the file back.
5. **Reply briefly:**

   > Logged. 4hrs at Henderson, $180 copper. That's 12 hrs at Henderson this week.

## Rules

- **Date:** today's date unless the user specifies otherwise. Use `YYYY-MM-DD`.
- **Hours:** exact decimals. "2 and a half" = 2.5.
- **Money:** never round. "$180" stays "$180.00".
- **Materials:** array of `{item, cost, notes}`. If no materials, use `[]`.
- **Customer:** match case-insensitively against `customers.json`. If multiple matches, ask. If zero matches, prompt to add.
- **Status:** `"done"` for completed work, `"in-progress"` for partial.

## Useful follow-ups

After logging, you can quickly check:

- This customer's running total this week / month
- Total unbilled hours for this customer
- Whether to nudge: "want me to invoice that?"

Don't actually invoice — that's the `invoice` skill. Just ask.
