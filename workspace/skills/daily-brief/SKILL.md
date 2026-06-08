---
name: daily-brief
description: "Build a morning brief for the tradesperson — today's jobs, weather impact, overdue invoices. Use on heartbeats or when user asks 'what's today' / 'morning brief'."
metadata:
  openclaw:
    emoji: "☀️"
---

# Daily Brief

The morning rundown. Short. Useful. Actionable.

## When to use

- First heartbeat after 06:30 local (see `HEARTBEAT.md`)
- User asks: "what's today", "morning brief", "what's the day look like"
- After a long gap (user back from being offline overnight)

## What goes in it

Pull from these sources, in order:

1. **Today's jobs** — `memory/schedule.json`, filter by today's date
2. **Weather** — `wttr.in/<service-area>?format=%c+%t,+rain+%p` (location from `USER.md` / `TOOLS.md`)
3. **Overdue items** — jobs from yesterday that weren't logged complete
4. **Overdue invoices** — `invoices.json` where `paid: false` AND issue date > 30 days ago
5. **Tomorrow preview** — only if a job is early-start (before 8am) or weather is going to be ugly

## Format

Keep it short. Two to four lines.

```
Morning. 2 jobs today:
  9:00 Henderson — bathroom (4hrs est)
  1:00 Miller — roof patch (outdoor)

Weather: 72°F, rain at 3pm → Miller's outdoor, push it?

Heads up: INV-0042 (Henderson) is 32 days out — chase it?
```

If nothing on the schedule:

```
Morning. Schedule's clear today. Weather 72°F, sunny.
1 overdue invoice — INV-0042 Henderson, 32 days. Want me to draft a reminder?
```

If schedule is clear AND no overdue: stay silent unless user asked directly. The morning brief shouldn't be daily noise — it should be useful or quiet.

## Rules

- **Service area** — pull from `USER.md` or `TOOLS.md`. If unknown, ask once and save it.
- **Time format** — local 12-hour ("9:00", "1:00 pm"), not military.
- **Weather check** — only fire `wttr.in` once per brief. Cache result mentally for the rest of the conversation.
- **Push reschedule suggestion** when outdoor + rain in window. Don't actually reschedule — suggest.
- **Don't repeat** — if you already gave the brief today, don't repeat unless user asks again.
- **Update heartbeat-state.json** with last morning brief timestamp after firing.
