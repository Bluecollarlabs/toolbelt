---
name: invoice
description: "Generate an invoice from logged jobs. Use when user says 'invoice', 'bill', 'send the bill', or asks to invoice a customer. Outputs a written invoice for user approval — never sends without confirmation."
metadata:
  openclaw:
    emoji: "💵"
---

# Invoice

Generate an invoice from one or more logged jobs. **Always confirm before sending.**

## When to use

Triggers:

- "invoice Henderson"
- "bill the Smith job"
- "send Henderson the bill for this week"
- "what do I owe Henderson... I mean what does Henderson owe me"

## How to build it

1. **Read** `customers.json` — get customer info (address, email, rate).
2. **Read** `jobs.json` — find jobs where:
   - `customer` matches
   - `invoiced: false`
   - `status: "done"`
   - Date range matches user's intent ("this week", "all", "since last invoice")
3. **Read** `invoices.json` — get `nextInvoiceNumber`.
4. **Build the invoice:**

   ```json
   {
     "id": "INV-0001",
     "customer": "Henderson",
     "date": "YYYY-MM-DD",
     "due_date": "YYYY-MM-DD",  // +30 days default
     "line_items": [
       {"date": "2026-06-05", "description": "Bathroom plumbing — 4 hrs labor", "amount": 380.00},
       {"date": "2026-06-05", "description": "Copper pipe + fittings", "amount": 180.00}
     ],
     "subtotal": 560.00,
     "tax_rate": 0.06625,
     "tax": 37.10,
     "total": 597.10,
     "status": "draft",
     "sent": false,
     "paid": false,
     "paid_date": null,
     "job_ids": ["job-1717..."]
   }
   ```

5. **Append** to `invoices.json`, increment `nextInvoiceNumber`.
6. **Mark jobs** as `invoiced: true` with `invoice_id: "INV-0001"` in `jobs.json`. Only do this after user approves.

## Format for user review

Print a clean text version first:

```
INVOICE INV-0001 — <Business Name>
Date: 2026-06-08    Due: 2026-07-08
Bill to: Joe Henderson, 123 Maple Ave, Middletown NJ

  2026-06-05  Bathroom plumbing — 4 hrs labor     $380.00
  2026-06-05  Copper pipe + fittings              $180.00
                                       Subtotal:  $560.00
                                    Tax (6.625%):  $37.10
                                          TOTAL:  $597.10

Payment: <user's preferred methods from TOOLS.md>
```

Then ask: "Looks right? Want me to send it?"

## Sending

**Do not send without explicit approval.** When approved:

- Email: draft and send via configured channel
- SMS: draft, ask once more, then send
- "Print and hand it over": just save the PDF/text, tell user where it is

After confirmed sent:

- Mark `sent: true` and `sent_date: "YYYY-MM-DD"` on the invoice
- Mark the jobs as invoiced

## Marking paid

When user says "Henderson paid":

- Find the unpaid invoice for that customer (most recent if multiple)
- If multiple, list them and ask which
- Set `paid: true`, `paid_date: today`
- Reply: "Marked INV-0001 paid. $597.10. Open balance with Henderson: $0."

## Rules

- **Never send without confirm.** Drafts only until user OKs.
- **Number sequentially.** Use `nextInvoiceNumber` from `invoices.json`.
- **Default 30-day terms** unless user has a different standard.
- **Round only at the line-item level** if needed, never the total. Use the inputs as given.
