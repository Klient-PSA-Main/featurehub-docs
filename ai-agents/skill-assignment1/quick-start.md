---
title: "SKILL Assignment1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "SKILL Assignment1"
category: "AI Agents"
published: "2026-10-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEm1KAG"
keywords: ""
---

# SKILL Assignment1 - Quick Start Guide

> Get started with Klient SKILL Assignment 1: add resources, assign people to projects and tasks, book weekly hours, and move or swap bookings in your AI client.

*Quick Start Guide · [SKILL Assignment1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEm1KAG)*

---

## What is SKILL Assignment 1?

**SKILL Assignment 1** is the resourcing skill for Klient PSA. Ask in plain language and it handles the staffing model for you — it can:

- **Create and maintain resources** — add someone as a Project Resource, including a placeholder for a role you have not filled yet.
- **Assign people** to projects and to individual tasks, creating the prerequisite records in the correct order.
- **Book weekly hours** — say "20 hours a week through July" and it lays them across the working days.
- **Edit, move and swap** — change a booked week, shift hours to another period, or replace one person with another without losing the schedule.
- **Report what is booked** — who is on a project, and what someone already has scheduled.

It **creates and updates only** — it never deletes. It does not build project plans and it does not log time (those are other skills).

**⚠ Prerequisite — install Klient MCP Data 1 first, version 1.2.0 or later.** This skill is **inert on its own**: it drives the **Klient MCP Data 1** server. Version 1.2.0 is a hard requirement — earlier versions cannot set a resource's Project Role or create a Work Schedule, and staffing fails without both.

## Install

1. Download **SKILL Assignment 1** from the Klient Customer Community (My Products).
2. Unzip the `klient-skill-assignment1` folder into your skills directory — `~/.claude/skills/` for all your projects, or `<your-project>/.claude/skills/` for one.
3. Confirm the folder contains `SKILL.md` at its top level.
4. Restart your AI client so it picks up the new skill.

To check it loaded, ask: *"What Klient skills do I have?"*

## Your first staffing request

Just say what you decided. For example:

- *"Put Maria on the Acme Implementation project as a Developer."*
- *"Assign Sam to the Data Migration task and book him 20 hours a week for July."*
- *"Book Lee 4 hours every day next week on the QA task."*

The skill resolves the person, the project and the task, then **shows you the plan week by week before writing anything**. Nothing is created until you approve it.

## Say what you mean about hours

The skill preserves exactly how you phrase the hours, because the difference matters:

- **"4 hours every day"** — four hours on each working day (20 hours in a standard week).
- **"20 hours a week"** — a weekly total, spread across that week's working days.
- **"half time"** — a fraction of the person's own standard week.
- **"60 hours"** with no qualifier — a total for the whole period.

Hours are shaped to the person's real week: someone who works four nine-hour days is booked across four days, not five.

## Changing a booking later

| What you want | What to say |
| --- | --- |
| Change hours already booked | *"Change that week to 12 hours"* / *"set Tuesday to 6"* |
| Shift hours to another period | *"Move her hours from next week to August"* |
| Replace one person with another | *"Replace Sam with Lee on Acme"* — the schedule, role, dates and rates carry over |
| Pause without ending | *"Put Sam's assignment on hold"* / *"release it"* |
| Take someone off the work | *"Take Alex off this project"* — the assignment is closed, never deleted |

## Two things a new resource needs

When you add someone brand new, Klient requires two things before they can be staffed. The skill handles both, but it is worth knowing why it asks:

- **A Project Role** — without one, Klient refuses to assign the resource to anything.
- **A Work Schedule** — the person's standard week. Klient cannot build a booking without it. The skill will **ask you what their week looks like** rather than assuming nine to five, because every booking you make afterwards is shaped from it.

## What it will not do

- **It never deletes.** Removing someone closes the assignment; clearing a week zeroes the hours. History stays intact.
- **It reports planned hours, not logged time.** Actual time worked lives in timesheets — that is SKILL Time 1.
- **It will not tell you who is available.** It will tell you what someone has booked and what their standard week is. Ranking who is free requires approved time off and holiday calendars, which is the STAFFY agent's job in Klient PSA.
- **It does not build project plans** — that is SKILL Project 1.

## Getting help

Ask the skill directly: *"What can you do?"* or *"What version are you?"*. For anything else, contact [support@klient.com](mailto:support@klient.com).
