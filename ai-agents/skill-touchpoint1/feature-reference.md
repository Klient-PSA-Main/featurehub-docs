---
title: "SKILL Touchpoint1 - Feature Reference"
type: "Feature Reference"
feature: "SKILL Touchpoint1"
category: "AI Agents"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFOjKAO"
keywords: ""
---

# SKILL Touchpoint1 - Feature Reference

> SKILL Touchpoint1 is the Customer Success copilot for Klient PSA: follow-ups and minutes from a transcript, meeting-prep briefs, and action items synced into tracked tasks.

*Feature Reference · [SKILL Touchpoint1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFOjKAO)*

---

Feature Reference

# Klient SKILL Touchpoint1

Comprehensive documentation for all SKILL Touchpoint1 Customer Success capabilities, organized by category. SKILL Touchpoint1 writes up your customer calls and turns their commitments into tracked work — it creates and updates records only, and never deletes.

**Requires Klient MCP Data 1** (version 1.2.0 or later recommended). The skill's reasoning and writing are its own; every PSA record change goes through the MCP Data 1 server (MCP-D1) as the signed-in Salesforce user. Without that server the skill can still draft, but it cannot read or write anything in Klient. Version 1.2.0 matters because earlier servers could resolve a task named in an action item to the wrong record.

## 1. From a Transcript

### 1.1 Follow-up Email

#### What it does

Turns a call transcript or your notes into a customer-ready follow-up email covering every topic discussed, with a subject line in a consistent format and a warm sign-off in the sender's name.

#### Who it's for

CSMs and account teams who need the recap out while it is still fresh.

#### Why use it

It reads the whole source and consolidates, rather than summarising the loudest ten minutes. It never invents a next meeting date, a commitment or an attendee that is not in the source.

#### How to Use It

Paste the transcript and say *"generate the follow-up"*. Review, ask for edits, then send.

#### Tips

- **Paste the text.** The skill has no attachment-reading tool, so give it the transcript directly rather than pointing at a file.
- Set your email conventions once in the record's agent instructions (4.1) — greeting style, sign-off, word limit.

### 1.2 Meeting Minutes

#### What it does

Produces structured minutes in a general-purpose shape: **Summary, Decisions, Next Steps, Details**.

#### Who it's for

Anyone who has to circulate a record of the meeting — CSM check-in, requirements workshop, or multi-project steering call.

#### Why use it

The default shape suits all of those. **Decisions are only decisions** — a discussion that did not conclude is never promoted into one.

#### How to Use It

*"Give me the meeting minutes."* For the Customer-Success shape instead — Account Snapshot, Call Attendance & Roles, CRM Next Step — ask for it by name, or set it once in the agent instructions.

#### Tips

- When a call spans several projects, Details are grouped by project and the split is noted in the Summary.

### 1.3 To-Dos

#### What it does

Extracts the action items as a structured list — the input to the task sync in section 2.

#### Who it's for

Anyone responsible for the commitments made on the call.

#### How to Use It

*"What are the to-dos from this?"* The skill then offers what it can do with them.

### 1.4 Customer-Success Sections (on request)

#### What it does

Produces the CSM-specific sections when asked: **Account Snapshot** (what is working well and what is not), **Call Attendance & Roles** (customer-side contacts with their influence roles), and **CRM Next Step**.

#### Who it's for

CSMs maintaining account records in CRM.

#### Why use it

These are point-in-time reads of the relationship, useful for a QBR or a renewal review. They are produced on request rather than every time, because most meetings do not need them.

#### How to Use It

Ask for the section by name, or set the shape in the agent instructions.

## 2. Action Items into Tracked Work

### 2.1 Sync Action Items to Project Tasks

#### What it does

Takes each to-do, matches it against the tasks already on the project, and either updates the matching task or creates a new one — **one item at a time, with your confirmation on each**.

#### Who it's for

PMs and CSMs who need commitments to survive the meeting.

#### Why use it

This is where a follow-up usually decays into a forgotten bullet list. Per-item confirmation means you never end up with a pile of half-right tasks created in bulk.

#### How to Use It

*"Sync these action items."* For each one the skill proposes update-or-create, waits for your yes, acts, and moves on.

#### Tips

- New tasks can carry an assignee, created alongside the task.
- **One call, several projects:** each item is synced to the project it actually belongs to — not all onto the one you started from. Anything the skill cannot place confidently, it asks about first.

### 2.2 Update PSA Records by Label

#### What it does

Updates project, task, project-assignment and task-assignment fields using the labels people say — "status", "due date", "bill rate" — rather than API names.

#### Who it's for

Anyone making the small record changes that follow a call.

#### Why use it

Picklist values are validated against your org before writing, so an invalid status is caught with the valid options rather than a raw error.

#### How to Use It

*"Set the Acme project status to In Progress"*, *"push the kickoff task due date a week"*.

#### Tips

- Positional references work — "the third task" from a list the skill just showed you.
- Creating projects is out of scope; this updates existing records.

### 2.3 Post-Call Tracking Fields

#### What it does

Writes the call's outcome onto the project or task record — a next-step note, a status, a review date — using fields discovered live on the object, never assumed.

#### Who it's for

Teams whose process expects the record to reflect the last conversation.

#### How to Use It

The skill proposes the exact field and value and waits for confirmation. If no suitable field exists it says so rather than inventing one. This is always a separate, confirmed step — never a side effect of generating the follow-up.

## 3. Meeting Preparation

### 3.1 Meeting-Prep Brief

#### What it does

Assembles a pre-call brief: **Account Overview** (contacts and their titles), **Project Status** (milestones and overdue tasks), **Case Insights** where enabled, and a generated **Insights & Recommended Actions** block carrying a risk level and next steps.

#### Who it's for

Anyone walking into a customer call.

#### Why use it

The factual blocks are assembled from records and echoed as retrieved — the reasoning sits on top of them, clearly separated, so you can tell data from judgement.

#### How to Use It

*"Meeting prep for Acme."* Works from an account, a project, or the task representing the meeting.

#### Tips

- **Case Insights needs one setting.** Case data sits outside the MCP server's default scope; an administrator enables it with `KLIENT_MCP_EXTRA_READABLE=Case`. Until then the block is omitted and the skill says so — it never invents case counts.
- **There is no Chatter block.** The server cannot read a feed, so the TOUCHY agent's "Recent Activity" has no equivalent here.
- Risk levels follow explicit rules — an overdue signature, payment or contract task raises the level, and the reasoning is stated.

### 3.2 Meeting Reminder Draft

#### What it does

Drafts a short reminder for an upcoming meeting.

#### How to Use It

If a **Google Calendar connector is present in your session**, the skill can read the event and draft from its actual attendees. If not, paste the invite text and it drafts from that.

## 4. Steering the Skill

### 4.1 Agent Instructions

#### What it does

Reads the `Krow__Agent_Instructions__c` field on the record and follows the guidance written there — tone, emphasis, risk framing, length, persona, terminology, language, and how tasks get created.

#### Who it's for

CSMs and admins who want consistent output per account without repeating themselves.

#### Why use it

Write it once on the account's project and every call inherits it. Put different rules on one delicate meeting and that meeting overrides — without touching anything else.

#### How to Use It

Instructions are read **Task first, then Project, then Resource — first match wins, never combined**, and only the `TOUCHY1` block is used:

```
TOUCHY1: {
Warm, concise CSM voice. No corporate jargon.
Only mark High risk with a concrete blocker.
Respond in French.
}
```

#### Tips

- ⚠️ The packaged field is `Krow__Agent_Instruction**s**__c` — *plural*. Some orgs also carry a singular field in a second namespace.
- An org can name its own status field for single-task status updates. If that field cannot be found or written, the skill **asks** rather than quietly writing the standard one.
- Instructions can never make the skill fabricate content, rewrite retrieved data, skip a confirmation, or perform an action it has no tool for.

## What SKILL Touchpoint1 Does Not Do

- **It never deletes.**
- **It never fabricates.** Anything not in the source is omitted or flagged as absent — no invented attendees, quotes, dates, commitments or product features. This outranks every formatting rule and every instruction.
- **It does not post to Chatter.** That content is always drafted for you to paste; there is no Chatter tool or connector.
- **Email and calendar are not its own.** Sending a follow-up or reading an invite works through your AI client's session connectors (Gmail, Google Calendar) when they are connected — detected at runtime, never assumed. Without them the skill drafts and you send. Either way you approve the draft first, and it never reports something as sent that was not.
- **It does not build project plans** (SKILL Project 1), **log time** (SKILL Time 1), or **staff resources and book hours** (SKILL Assignment 1).
- **It does not write bulk changes off generated content.** Generate, review, approve, then write — one item at a time.

## Quick Reference Index

| I want to… | Say | Section |
| --- | --- | --- |
| Write the follow-up email | Paste transcript, "generate the follow-up" | 1.1 |
| Get meeting minutes | "Give me the meeting minutes" | 1.2 |
| Pull out the action items | "What are the to-dos?" | 1.3 |
| Get the CSM sections | "Generate the Account Snapshot" | 1.4 |
| Turn to-dos into tasks | "Sync these action items" | 2.1 |
| Change a field | "Set the project status to In Progress" | 2.2 |
| Record the call outcome | "Save the next step to the project" | 2.3 |
| Prepare for a call | "Meeting prep for Acme" | 3.1 |
| Draft a meeting reminder | "Draft a reminder for this meeting" | 3.2 |
| Make it write my way, per account | Set agent instructions on the project | 4.1 |
