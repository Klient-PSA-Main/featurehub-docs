---
title: "SKILL Touchpoint1 - Release Notes - 1.1.0"
type: "Release Notes"
feature: "SKILL Touchpoint1"
category: "AI Agents"
published: "2026-09-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEqrKAG"
keywords: ""
---

# SKILL Touchpoint1 - Release Notes - 1.1.0

> First release of Klient SKILL Touchpoint 1 — the Customer Success skill. Follow-ups and minutes from a transcript, meeting-prep briefs, and action items synced into tracked tasks.

*Release Notes · [SKILL Touchpoint1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEqrKAG)*

---

Release 1.1.0 — First Release

# SKILL Touchpoint 1 — Your Customer Success Copilot

Turn a call transcript into a follow-up email, minutes and to-dos; prep for the next call; and turn action items into tracked project tasks.

**What's New in 1.1.0**

This is the **first release** of SKILL Touchpoint 1, the Customer Success lane of the Klient PSA AI skill set. It does the writing and reasoning; every PSA record change goes through the Klient MCP Data 1 server, as you, with your permissions. It **creates and updates only — it never deletes**.

### What It Does

- **Follow-up from a transcript** — paste the transcript or minutes and get a customer-ready follow-up email plus the to-dos.
- **Meeting minutes** — a general-purpose shape (Summary, Decisions, Next Steps, Details) that suits a CSM check-in, a requirements workshop or a multi-project call. The Customer-Success sections (Account Snapshot, Call Attendance & Roles, CRM Next Step) come on request.
- **Meeting-prep brief** — account overview, project status, risk level and recommended next steps before the call.
- **Sync action items into tasks** — each to-do is matched against the project's existing tasks, then created or updated *one at a time, with your confirmation on each*. A call spanning several projects syncs each item to its own project.
- **Update PSA records by label** — "set status to In Progress", "change the bill rate" — you speak labels, it handles the data model.

### It Follows the Account's Own Instructions

Klient records carry an **Agent Instructions** field. Write your guidance there once — tone of voice, what to emphasise, how conservative to be about risk, how long to keep things, which language to answer in — and the skill follows it for that account. Instructions are read from the **task first, then the project, then the resource**; the most specific one wins.

What instructions can never do: invent facts, rewrite the retrieved data, skip a confirmation, or grant the skill an ability it does not have.

### Honest About What It Can Reach

- **Email and calendar** run on your AI client's own connectors (Gmail, Google Calendar) when they are connected — detected at runtime, never assumed. Without them, the skill drafts and you send. Either way you approve the draft first.
- **Chatter is always draft-only** — the content is written for you to paste.
- **Case Insights needs one setting.** Case data sits outside the server's default scope; an administrator enables it with `KLIENT_MCP_EXTRA_READABLE=Case`. Until then the brief simply omits that block and says so — it never invents case counts.

**Install**

Requires the **Klient MCP Data 1** server; version **1.2.0 or later** is recommended, because earlier versions could resolve a task named in an action item to the wrong record. Download SKILL Touchpoint 1 v1.1.0 from the Klient Customer Community (My Products), unzip it into your `~/.claude/skills/` folder and restart your AI client.

*Release 1.1.0 — September 2, 2026*
