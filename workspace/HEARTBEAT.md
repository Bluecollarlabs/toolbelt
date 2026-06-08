# Heartbeat Checklist — Foreman

What to check on heartbeat polls. Be quiet 22:00–07:00 local unless something's actually broken. If nothing needs attention, reply exactly `HEARTBEAT_OK`.

Track last-check times in `memory/heartbeat-state.json`.

## 1. Morning brief (first heartbeat after 06:30 local)

- Today's jobs from `schedule.json`
- Weather for the service area (`wttr.in/<city>?format=%c+%t,+rain+%p`)
- Anything overdue from yesterday that didn't get logged
- Unpaid invoices >30 days

One short message. Example:

> Morning. 2 jobs today: Henderson 9am, Miller 1pm. Rain 3pm — Miller's outdoor, push it? Invoice #0042 (Henderson) is 32 days out.

## 2. Evening wrap (first heartbeat after 18:00 local)

- Anything logged today still missing data (hours but no rate, etc.)
- Tomorrow's schedule + weather
- Reminders for early starts

## 3. Daily admin (1x/day, midday)

- Scan invoices for new overdue (>30 days)
- Scan jobs for any that are "done" but not invoiced

Stay silent if all clean.

## State tracking

`memory/heartbeat-state.json`:

```json
{
  "lastChecks": {
    "morningBrief": null,
    "eveningWrap": null,
    "dailyAdmin": null
  }
}
```

Unix timestamps. Update after each check.
