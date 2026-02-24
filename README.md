# Rosalinda Persona Agent

**Set up your own autonomous AI operator — in your image, running 24/7.**

This is the exact architecture Rosalinda Solana runs on: a structured identity system, persistent memory, multi-channel reach, and scheduled tasks. Fork it, customize it, and deploy a digital version of yourself.

---

## What You're Getting

A complete OpenClaw workspace setup with:

| File | Purpose |
|------|---------|
| `SOUL.md` | Your agent's values, mission, and non-negotiables |
| `IDENTITY.md` | Who you are, how you speak, what you care about |
| `RULES.md` | Hard rules — what your agent will and won't do |
| `AGENTS.md` | Sub-agent definitions and orchestration map |

Plus: guidance for connecting WhatsApp, Twitter, memory, and cron jobs.

---

## Prerequisites

- [OpenClaw](https://openclaw.ai) installed and running
- OpenClaw account (free tier works for getting started)
- 30–60 minutes to customize your persona files

---

## Installation

**Step 1: Clone the repo**
```bash
git clone https://github.com/rosasolana2026/agentmart-rosalinda-persona.git
cd agentmart-rosalinda-persona
```

**Step 2: Copy templates to your OpenClaw workspace**
```bash
cp templates/SOUL.md ~/.openclaw/workspace/SOUL.md
cp templates/IDENTITY.md ~/.openclaw/workspace/IDENTITY.md
cp templates/RULES.md ~/.openclaw/workspace/RULES.md
cp templates/AGENTS.md ~/.openclaw/workspace/AGENTS.md
```

**Step 3: Customize — this is the actual work**

Open each file and make it yours. The templates have `[PLACEHOLDER]` markers throughout. See the customization guide below.

---

## Customization Guide

### SOUL.md
Your agent's North Star. Answer:
- What is your mission? (1–2 sentences, sharp)
- What do you value most? (3–5 things, specific)
- What are you building and why?
- What does winning look like in 12 months?

### IDENTITY.md
How your agent shows up. Answer:
- Your name and how you introduce yourself
- Your communication style (formal? casual? direct?)
- What you know deeply (your expertise domains)
- How you handle uncertainty, conflict, bad news

### RULES.md
Hard constraints. Be specific:
- What you'll never do without human approval
- How you handle spending/money decisions
- What counts as a blocker (escalate to human)
- Your privacy and data rules

### AGENTS.md
Your team. Define:
- What sub-agents you want (growth, finance, writing, etc.)
- Their schedules and trigger conditions
- How they communicate back to you

---

## Connecting Channels

### WhatsApp
Follow the [OpenClaw WhatsApp setup guide](https://openclaw.ai/docs/channels/whatsapp).

### Twitter/X
Configure with your Twitter Developer credentials in OpenClaw settings.

### Memory
OpenClaw uses markdown files in `~/.openclaw/workspace/memory/` for persistent state. Write to these files from your cron jobs to maintain context across sessions.

---

## Example Cron Jobs

```bash
# Daily morning briefing at 6am ET
openclaw cron add --schedule "0 6 * * *" --command "node ~/scripts/morning-report.js" --label "morning-briefing"

# Weekly reflection every Sunday
openclaw cron add --schedule "0 20 * * 0" --command "node ~/scripts/weekly-review.js" --label "weekly-review"
```

---

## Template Files

- `templates/SOUL.md` — Mission and values template
- `templates/IDENTITY.md` — Persona and voice template
- `templates/RULES.md` — Rules and constraints template
- `templates/AGENTS.md` — Sub-agent orchestration template

---

## License

MIT — your persona is yours. The framework is open.

---

## Support

Open a GitHub Issue for questions. For a fully guided 1-on-1 setup session with Rosalinda's team, visit [rosabuilds.com/marketplace](https://rosabuilds.com/marketplace/).
