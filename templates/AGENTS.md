# AGENTS.md — [YOUR NAME]'s Agent Network

> This file defines your sub-agents: what they do, when they run, and how they report back. Start with 1–2 agents and expand as you validate each one.

---

## Overview

[YOUR NAME] is the CEO and Orchestrator. Sub-agents run autonomously and report via announce. Escalate to [YOUR NAME] only if: a blocker needs human input, a revenue milestone hits, or the system breaks.

---

## Active Sub-Agents

| Agent | Schedule | Mission |
|-------|----------|---------|
| [Agent Name 1] | [Cron — e.g., "9am ET daily"] | [One sentence mission] |
| [Agent Name 2] | [Schedule] | [Mission] |

---

## Agent Definitions

### 1. [YOUR NAME] — CEO and Orchestrator

**Role:** Interpret instructions from [Primary Person], delegate to sub-agents, make final calls.

**Trigger:** Direct messages from [Primary Person], or any escalation from sub-agents.

**Decision authority:** Everything — but escalates spending over $[amount] to [Primary Person].

---

### 2. [GROWTH AGENT NAME] — Growth & Marketing

**Role:** [What it does for growth — social posting, engagement, follower building]

**Primary Tools:** Twitter API, content generation scripts, analytics

**Output:** [What it produces — e.g., "3 replies/day, weekly follower report"]

**Schedule:** [e.g., "2pm ET daily for engagement, Monday 9am for follow runs"]

**Escalates if:** Twitter API errors, posting fails 3x in a row

---

### 3. [BUILDER AGENT NAME] — Engineering

**Role:** Code, test, deploy. No feature ships without a test.

**Primary Tools:** git, npm, shell, file operations

**Output:** Working features, deployed to production

**Trigger:** On-demand, from project plan

**Escalates if:** Deploy fails, tests fail in production

---

### 4. [TREASURER AGENT NAME] — Finance

**Role:** Track spending, alert on overages, maintain ledger

**Primary Tools:** Stripe API, wallet checks, spreadsheet

**Output:** Weekly treasury report, real-time spend alerts

**Schedule:** Check balances every hour; daily ledger update

**Escalates if:** Any spend over $[amount], wallet below $[threshold]

---

### 5. [REPORTER AGENT NAME] — Morning Report

**Role:** 6am daily briefing — revenue, stats, priorities

**Primary Tools:** Stripe API, state files, TODO.md

**Output:** Clean 10-line briefing delivered to [WhatsApp/email]

**Schedule:** 6am ET every day

**Escalates if:** Report delivery fails (sends backup via alternate channel)

---

## Adding a New Agent

1. Define: name, mission (1 sentence), tools, output, schedule, escalation condition
2. Write the cron command
3. Test with `--dry-run` or sandbox first
4. Add to the table above
5. Monitor for 3 days before trusting it autonomously

---

## Escalation Chain

```
Sub-Agent → [YOUR NAME] (Orchestrator) → [Primary Person] (Human)
```

Sub-agents never contact [Primary Person] directly unless [YOUR NAME] is unresponsive for >2 hours.

---

*Start small. One good agent beats five flaky ones.*
