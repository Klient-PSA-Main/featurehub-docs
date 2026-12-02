---
title: "SKILL Time1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "SKILL Time1"
category: "AI Agents"
published: "2026-10-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZULKA4"
keywords: "get started with timey, set up the time skill, install the skill folder, first steps, where to put skill files, quick start, begin logging time, verify the skill works"
---

# SKILL Time1 - Quick Start Guide

> Get started with Klient SKILL Time 1 (TIMEY): log time on tasks, correct entries, auto-draft a week from your PSA schedule, and review timesheets in Claude.

*Quick Start Guide · [SKILL Time1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZULKA4)*

---

## What is SKILL Time 1?

**SKILL Time 1** (codename **TIMEY**) is the time-tracking skill for Klient PSA. Ask in plain language and it handles the time model for you — it can:

- **Log time on a task** for any day, with per-day hours and a day comment.
- **Correct an existing entry** — fix the hours or comment on a single logged entry.
- **Auto-draft a week** from your planned hours in the PSA schedule, then write it on your confirmation.
- **Review your time** — week status, history, utilization, work context, and which weeks are missing.

It **adds and updates only** — it never deletes time, and it never creates projects, tasks, or resource assignments (those are other skills). The weekly timesheet and its day splits are created automatically when you log an entry; you just describe the work.

**⚠ Prerequisite — install Klient MCP Data 1 first.** This skill is **inert on its own**: it drives the **Klient MCP Data 1** server. Install and connect that server before using the skill. If the server isn’t present, the skill’s actions will report the tools as unavailable.

## Install the skill

SKILL Time 1 works best in **Claude** (Claude Code or claude.ai), where it **auto-activates** when you ask to log or review time — no per-session setup.

1. Unzip the `klient-skill-time1/` folder.
2. Move it into your Claude skills directory:

  - **Personal (all your projects):** `~/.claude/skills/klient-skill-time1/` (Windows: `%USERPROFILE%\.claude\skills\klient-skill-time1\`)
  - **One project only:** `<your-project>/.claude/skills/klient-skill-time1/`

3. Confirm the folder contains `SKILL.md` at its top level (i.e. `…/.claude/skills/klient-skill-time1/SKILL.md`).
4. Restart Claude Code (or reload claude.ai) so it picks up the new skill.

*Other MCP-capable clients (Cursor, Copilot, …) won’t auto-load the skill, but it’s still usable — add its `SKILL.md` to your assistant’s context/rules and it follows the same playbook through the Klient MCP Data 1 server.*

## Verify it’s working

Ask Claude *“What Klient skills do I have?”* or *“log 4 hours on my task in Klient”* — the time lane should activate. You can also confirm it appears in the skills list.

## Your first tasks

### 1. Log time on a task

Tell the skill what you worked on, for how long, and when — for example *“log 3 hours on the Alpha build task today, note: API wiring.”* The skill resolves the task, then shows exactly what it will write (task, date, hours, comment, billable) and waits for your **explicit go-ahead** before logging. Logging the same task twice creates two separate entries (a split), each with its own comment.

### 2. Correct an entry

To fix something already logged — say *“change yesterday’s Alpha entry to 2 hours”* — the skill finds that specific entry and **overwrites** its hours or comment. (It won’t add a second entry to “fix” a number.) Always confirmed with you first.

### 3. Auto-draft a week from your schedule

Say *“fill my timesheet”* or *“draft this week from my schedule.”* The skill reads your **planned hours** from the PSA schedule, proposes a draft as a preview table, and writes it only after you confirm. It proposes only what the schedule actually contains — never invented hours.

### 4. Review a timesheet

Ask *“what did I log this week?”*, *“is my June timesheet approved?”*, *“what’s my utilization?”*, or *“which weeks am I missing?”* These are read-only reviews, presented as a clear table — reporting on logged time, not allocating it.

## Good to know

- **Nothing is written without your approval.** Every log, correction, and auto-draft batch is shown to you first and waits for a clear “yes.”
- **Submitted / approved weeks are locked.** An approver must reopen the week before edits are possible — the skill will tell you plainly when this happens.
- **Submitting for approval isn’t available here** — submit your timesheet in the Klient UI. The skill can show you exactly what’s still in Draft first.
- **It stays in its lane.** Creating projects/tasks is the planning skill; assigning resources or setting schedules is the resourcing skill. SKILL Time 1 logs and reviews time only.

---

Need help? Contact [support@klient.com](mailto:support@klient.com). Use is governed by the accompanying LICENSE.txt.
