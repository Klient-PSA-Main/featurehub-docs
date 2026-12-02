---
title: "SKILL Touchpoint1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "SKILL Touchpoint1"
category: "AI Agents"
published: "2026-10-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEu5KAG"
keywords: ""
---

# SKILL Touchpoint1 - Quick Start Guide

> Get started with Klient SKILL Touchpoint 1: write a follow-up from a transcript, produce meeting minutes, build a meeting-prep brief, and sync action items into Klient PSA tasks.

*Quick Start Guide · [SKILL Touchpoint1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEu5KAG)*

---

## What is SKILL Touchpoint 1?

**SKILL Touchpoint 1** is the Customer Success skill for Klient PSA. Give it a call transcript or your notes and it handles the write-up — it can:

- **Write the follow-up email** — customer-ready, covering every topic from the call.
- **Produce meeting minutes** — Summary, Decisions, Next Steps, Details by default.
- **Extract the to-dos** and **sync them into project tasks**, one at a time with your confirmation on each.
- **Build a meeting-prep brief** before the call — account overview, project status, risk and next steps.
- **Update PSA records by label** — "set status to In Progress", "push the due date a week".

It **creates and updates only** — it never deletes. It does not build project plans from scratch and it does not log time (those are other skills).

**⚠ Prerequisite — install Klient MCP Data 1 first.** This skill is **inert on its own**: it drives the **Klient MCP Data 1** server. Version **1.2.0 or later** is recommended — earlier versions could resolve a task named in an action item to the wrong record.

## Install

1. Download **SKILL Touchpoint 1** from the Klient Customer Community (My Products).
2. Unzip the `klient-skill-touchpoint1` folder into `~/.claude/skills/` (all projects) or `<your-project>/.claude/skills/` (one project).
3. Confirm the folder contains `SKILL.md` at its top level.
4. Restart your AI client.

## Your first follow-up

Paste the transcript or your notes and say what you want:

- *"Generate the follow-up for this call."*
- *"Give me the meeting minutes."*
- *"What are the to-dos from this?"*

You get the follow-up email first. Ask for the other sections when you want them — minutes, to-dos, or the Customer-Success sections (Account Snapshot, Call Attendance & Roles, CRM Next Step).

**Paste the text.** The skill has no attachment-reading tool, so give it the transcript directly rather than pointing at a file.

## Turning to-dos into real tasks

Say *"sync these action items"*. For each to-do the skill:

1. Checks the project's existing tasks for a match.
2. Proposes either **update this task** or **create a new one** (with an assignee).
3. Waits for your yes, does it, then moves to the next item.

One item at a time, never in bulk. If the call covered several projects, each item goes to its own project — and anything it cannot place confidently, it asks about first.

## Prep for the next call

Ask *"meeting prep for [account or project]"* and you get the account overview, project status with milestones and overdue tasks, a risk level with its reasoning, and recommended next steps.

## Make it write the way you want

Every Klient record has an **Agent Instructions** field. Put your guidance there once and the skill follows it for that account:

```
TOUCHY1: {
Warm, concise CSM voice. No corporate jargon.
Always name the exec sponsor and surface renewal risk.
Keep emails under 120 words with one clear call to action.
}
```

Instructions on a task beat the project's, which beat the resource's — most specific wins. They can shape tone, focus, risk framing, length, persona, language and how tasks get created. They can never make the skill invent facts or skip a confirmation.

## What it can and cannot reach

| Action | What happens |
| --- | --- |
| Send the follow-up email | Uses your AI client's Gmail connector if you have one connected — after you approve the draft. Otherwise it drafts and you send. |
| Read a meeting's attendees | Uses your Google Calendar connector if connected; otherwise paste the invite. |
| Post to Chatter | Always drafted for you to paste — there is no Chatter tool. |
| Case Insights in the brief | Needs `KLIENT_MCP_EXTRA_READABLE=Case` on the server. Until then the block is omitted and the skill says so. |

## Getting help

Ask the skill directly: *"What can you do?"* or *"What version are you?"*. For anything else, contact [support@klient.com](mailto:support@klient.com).
