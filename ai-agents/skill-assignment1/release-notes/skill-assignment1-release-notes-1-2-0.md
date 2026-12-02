---
title: "SKILL Assignment1 - Release Notes - 1.2.0"
type: "Release Notes"
feature: "SKILL Assignment1"
category: "AI Agents"
published: "2026-09-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEinKAG"
keywords: ""
---

# SKILL Assignment1 - Release Notes - 1.2.0

> First release of Klient SKILL Assignment 1 — the resourcing skill. Staff projects and tasks, book and move weekly hours, and swap people, in plain language.

*Release Notes · [SKILL Assignment1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEinKAG)*

---

Release 1.2.0 — First Release

# SKILL Assignment 1 — Staff Your Projects by Conversation

Add people as resources, put them on projects and tasks, book their weekly hours, and move or swap those bookings — all in plain language.

**What's New in 1.2.0**

This is the **first release** of SKILL Assignment 1, the resourcing lane of the Klient PSA AI skill set. It creates and maintains Project Resources, assigns them to projects and tasks, and sets the weekly planned hours behind those assignments. It **creates and updates only — it never deletes**. It does not build project plans and it does not log time; those are other skills.

### What It Does

- **Create and maintain resources** — add a person as a Project Resource, including placeholder resources for a role you have not filled yet.
- **Assign to projects and tasks** — the prerequisite Project Assignment is created for you in the correct order.
- **Book weekly hours** — say "20h a week through July" or "4 hours every day" and it lays the hours across the working days.
- **Edit, move and swap** — change a booked week, shift hours to a different period, or replace one person with another while their schedule and role carry over.
- **Hold and release** — pause an assignment without ending it.
- **Report what is booked** — who is on a project, and what a person already has scheduled in a window.

### Two Things Every Resource Needs

Klient requires both before a person can be staffed, and the skill now handles both for you:

- **A Project Role.** A resource without one cannot be assigned to anything. The skill sets it when it creates the resource, and can repair an existing resource that is missing one.
- **A Work Schedule.** Klient cannot build a schedule without knowing the person's standard week. The skill checks for one and offers to create it — asking you what the week actually looks like rather than assuming nine to five.

### Built to Not Book the Wrong Thing

- **It preserves what you said.** "4 hours every day" books four hours on each working day, not four hours spread across the period. The distinction between a daily rate, a weekly total, and a total for the whole period is respected exactly as you phrase it.
- **It previews before it writes.** Every booking is shown to you week by week first; nothing is written until you approve it.
- **It shapes hours to the real week.** Someone who works four nine-hour days is booked across four days, not five.
- **It reads your org, not a script.** Assignment statuses differ between orgs; the skill reads yours rather than assuming a fixed ladder.

### What It Deliberately Does Not Do

The skill reports **planned** hours from schedules — it never presents them as time actually worked. It will tell you what a person already has booked and what their standard week is, but it will not rank who is free or recommend who should take the work: real availability has to account for approved time off and holiday calendars. That analysis belongs to the STAFFY agent in Klient PSA.

**Install**

Requires the **Klient MCP Data 1** server at **version 1.2.0 or later** — this is a hard requirement, not a recommendation. Download SKILL Assignment 1 v1.2.0 from the Klient Customer Community (My Products) and unzip it into your `~/.claude/skills/` folder, then restart your AI client. Full steps are in the INSTALL.md inside the download.

*Release 1.2.0 — September 2, 2026*
