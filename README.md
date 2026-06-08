# Toolbelt

**An AI assistant for tradespeople.** Built on [OpenClaw](https://docs.openclaw.ai).

Meet **Foreman** — your second pair of hands. He logs jobs, tracks customers, drafts estimates and invoices, watches the weather, and keeps the books straight while you're swinging a hammer.

```
You: log 4 hours at Henderson, $180 in copper
Foreman: Logged. 4hrs Henderson, $180 copper. That's 12 hrs at Henderson this week.
```

---

## What you get

Five trades-specific skills out of the box:

| Skill | What it does |
|---|---|
| `job-log` | Log hours and materials at a customer site |
| `customer-db` | Simple CRM — name, phone, address, rate, notes |
| `estimate` | Draft a quote with labor + materials + tax |
| `invoice` | Generate an invoice from logged work (always confirms before sending) |
| `daily-brief` | Morning rundown — today's jobs, weather impact, overdue invoices |

Plus the useful stuff from OpenClaw: weather, Apple Reminders, Apple Notes, SMS, camera, PDF tools.

---

## Install (one line)

**Requirements:** macOS or Linux. That's it.

```bash
curl -fsSL https://raw.githubusercontent.com/Bluecollarlabs/toolbelt/main/install.sh | bash
```

The installer:

1. Installs OpenClaw if you don't have it (via Homebrew or npm)
2. Sets up `~/.toolbelt/` with the workspace, skills, and demo data
3. Drops a `toolbelt` command into `~/.local/bin/`

It will NOT touch your existing OpenClaw setup if you have one — Toolbelt runs alongside it on a different port.

After it finishes:

```bash
toolbelt status         # verify everything is healthy
toolbelt skills list    # see all the skills
```

---

## Set up a free AI model (5 minutes)

Toolbelt needs an AI model to power Foreman. **Cheapest path: Google Gemini's free tier.** No credit card.

### Option A — Google Gemini (free, recommended for testing)

1. Go to **https://aistudio.google.com/apikey** and sign in with any Google account.
2. Click **Create API Key**, copy it.
3. Run:

   ```bash
   toolbelt config set models.providers.google.apiKey "YOUR_KEY_HERE"
   toolbelt config set agents.defaults.model.primary "google/gemini-2.5-flash"
   ```

4. Restart the gateway and you're done:

   ```bash
   toolbelt gateway restart
   ```

Gemini Flash is fast, free, and plenty good for the trades workflow.

### Option B — Groq (free, very fast)

1. Get a key at **https://console.groq.com/keys** (free, no card).
2. Run:

   ```bash
   toolbelt config set models.providers.groq.apiKey "YOUR_KEY_HERE"
   toolbelt config set agents.defaults.model.primary "groq/llama-3.3-70b-versatile"
   toolbelt gateway restart
   ```

### Option C — Claude (best quality, paid or Claude Pro)

If you already have Claude Code installed and a Claude Pro subscription, Toolbelt picks up the OAuth automatically and the default config works. Otherwise it requires an Anthropic API key with credits.

---

## Use it

The simplest way — local terminal chat:

```bash
toolbelt chat
```

Try saying things like:

- `show me my customers`
- `log 4 hours at Henderson, replaced a faucet, $45 in parts`
- `what's Henderson's balance`
- `draft an invoice for Henderson`
- `weather tomorrow in Middletown NJ`
- `morning brief`

### Talk to Foreman from your phone

Toolbelt supports the same channels OpenClaw does — Telegram, iMessage, Signal, Discord, etc. Easiest is Telegram:

1. Create a bot with **@BotFather** on Telegram, copy the bot token.
2. Run:

   ```bash
   toolbelt channels add telegram
   ```
3. Paste the bot token when asked.
4. Start a chat with your bot. Now you can log jobs from a roof.

---

## Where your data lives

Everything is in plain JSON files at `~/.toolbelt/workspace/memory/`:

```
~/.toolbelt/workspace/memory/
├── customers.json    # your CRM
├── jobs.json         # every job logged
├── invoices.json     # every invoice issued
├── materials.json    # material price cache
└── schedule.json     # upcoming work
```

No vendor lock-in. Open them in any text editor. Back them up to a USB stick.

The installer seeds one demo customer (Henderson) + one job + one draft invoice so you can poke at it immediately. When you're ready for real work, ask Foreman:

> wipe the demo data

---

## Uninstall

```bash
rm -rf ~/.toolbelt
rm ~/.local/bin/toolbelt
```

Done. No system traces.

---

## What's not built yet

This is a prototype. Known gaps:

- **PDF invoice export** — invoices are plain text right now (chain in the `nano-pdf` skill manually if you want PDFs).
- **Payment integration** — no Stripe/Square hookup yet.
- **Auto-start on boot** — run `toolbelt gateway run` manually, or wire up a `launchd` service later.
- **Material catalogs** — no built-in supplier pricing. You teach Foreman material prices as you go.

Open an issue or PR if any of these are blocking you.

---

## License

MIT. See [LICENSE](LICENSE).

Built by [Blue Collar Labs](https://bluecollarlabs.org).
