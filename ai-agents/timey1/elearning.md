---
title: "TIMEY1 - eLearning"
type: "eLearning"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-08-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATiHKAW"
keywords: "Salesforce Timesheet, AI Timesheet Assistant"
---

# TIMEY1 - eLearning

> Interactive course on TIMEY1, the AI timesheet agent: draft a week from schedule, calendar and history, review before confirming, turn meetings into entries, fix a single day, create and update the projects and tasks beh

*eLearning · [TIMEY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATiHKAW)*

---

TIMEY1 fills your timesheet by talking to you. It reads what you were scheduled to do, what your calendar says you actually did, and what you have logged before — then drafts the week and shows it to you. Nothing is saved until you say yes.

That confirmation gate is the whole design: TIMEY1 drafts, you approve. Timesheets feed billing, so the agent never commits on your behalf.

## In this course you'll learn

- How the chat behaves — including in French, and why it forgets you on purpose
- How to draft a whole week and what happens when you confirm it
- How to turn calendar meetings into time entries
- How to fix a single day without redrafting everything
- How to check your week and submit it, and what will stop you
- How to create and update the projects and tasks behind your timesheet
- Why TIMEY1 sometimes refuses a project, and what still works when it does

## Talking to TIMEY1

TIMEY1 is a chat panel with a welcome screen and starter buttons. Use the starters early — they demonstrate the phrasing that works.

![The TIMEY1 chat welcome screen showing the agent name, its tagline, and four starter buttons for filling, checking, submitting and reviewing a timesheet.](https://klient.com/wp-content/uploads/2026/08/timey1-welcome-screen-starter-buttons.png)

#### You get tables, not JSON

Answers come back as rendered markdown tables with totals, and project and task names appear as **clickable links straight to the Salesforce records**. You never have to read raw data.

The rendering is deliberately safe: the component rebuilds the markdown through a parser rather than injecting HTML, and only allow-listed links survive. That is why a response can be trusted to be text and links, not something executable.

#### English or French — per message

Write in either language and TIMEY1 replies in the same one. Detection happens **per message**, so two people can share a conversation in different languages without switching anything.

![The TIMEY1 chat fully localised in French, showing a French request to log two hours with a note and TIMEY1 confirming in French, with the interface labels in French too.](https://klient.com/wp-content/uploads/2026/08/timey1-bilingual-french-logging.png)

Relative days work in both: *today / tomorrow / yesterday* and *aujourd'hui / demain / hier*. The interface strings themselves follow your Salesforce language setting.

#### It has no memory — and that is a feature

TIMEY1 holds no conversational memory of its own. State is explicit: each session carries a conversation ID that scopes your pending draft to that chat. The one thing that carries over is what you teach it about meetings — learned mappings are stored against your user, not the chat.

**Clear History** starts fresh — and discards any unsaved draft attached to the old conversation. So clear it when you switch topics, but not while you are mid-draft and still intend to confirm.

#### The disclaimer that stays put

A permanent footer reads *"TIMEY can make mistakes. Always verify important time entries."* — in English and French, and not dismissible.

It is not boilerplate. Timesheets drive billing, and the confirmation gate exists for exactly the reason the disclaimer states.

## Drafting a Whole Week

The headline capability: ask TIMEY1 to draft your week and it consolidates three sources — your Klient PSA schedule, your connected calendar, and your previous logged time — into a proposed timesheet.

**Copy From Schedule** is the simpler variant when you just want the plan turned into entries.

![TIMEY1 chat showing a weekly timesheet draft with logged, scheduled and calendar rows across day columns, a Not matched meeting as a row in the draft, a total split into new and existing hours, and the row-command hints](https://klient.com/wp-content/uploads/2026/09/timey1-fill-my-timesheet-week-draft-0-7.png)

### The draft preview

TIMEY1 shows you a snapshot of what it intends to save before saving anything. Read it. You can:

- **Confirm** — commit the draft.
- **Cancel** — throw it away.
- **Modify it first** — tell TIMEY1 what to change and have it redraw the draft before you commit.

That middle step is what people skip and later regret. A draft is cheap to correct and expensive to unpick once it is saved into a submitted week.

### Row commands

In the Klient PSA chat every draft row is numbered and takes a short command: **#3 Mon hours: 2**, **#3 Mon note: text**, **#1 billable: no**, **#6-9 Project > Task**, **#4 remove** — several in one message if you like. A meeting TIMEY1 could not match shows as a **⚠️ Not matched** row; give it a task the same way, with **#N Project > Task**.

Rows already on your timesheet (**Logged**) are the exception to the preview: change their hours, note or billable from the draft and the change is saved at once, and TIMEY1 says so.

### Notes are written for you

Every drafted row gets an automatically generated note, shaped by the task's status *and your role* — Developer, QA, PM, Designer or Other — so the wording reads naturally for the work you actually do. If your organization requires notes on entries, this satisfies that without you typing a word.

### Big weeks save in the background

Confirming a large draft — a full week, a copy-from-schedule, a batch of calendar events — hands the writing to a background process instead of freezing the chat. The result message updates in place as rows commit, and when it finishes you get a **Salesforce bell notification**, on desktop and mobile, that deep-links to My Timesheet.

So you can confirm a week and carry on working; the notification tells you when it is genuinely done.

## Turning Meetings Into Time

TIMEY1 can read your calendar and log the meetings as time entries.

1. Ask it to fetch your calendar events for a day or a range.
2. Review what it found.
3. Ask it to log them to your timesheet.

![TIMEY1 listing the day's calendar meetings with day, time, duration and source, a total row, and next-step guidance offering to log just the meetings or fill the whole week.](https://klient.com/wp-content/uploads/2026/08/timey1-show-my-meetings.png)

### It learns your mappings

When you tell TIMEY1 which project and task a particular kind of meeting belongs to, it remembers that mapping — stored against your user, so it carries over to new chats — and applies it to similar events. The mapping follows your current sprint rather than one that has ended. The more you correct it early, the less you correct it later.

### Two settings that make this usable

- **Defaults for unmatched meetings** — nominate a project and task for anything TIMEY1 cannot confidently match, so unmatched time still lands somewhere sensible instead of vanishing. The default fills only the meetings nothing else matched, and only when the project is one you can log to and the task exists on it; otherwise the meetings stay Not matched for you to route.
- **Personal events are skipped** — lunch and similar personal blocks are not logged. Your calendar can stay honest without your timesheet becoming absurd.

## Fixing a Single Day

You do not have to redraft a week to correct one entry. TIMEY1 handles day-level edits conversationally — name the row and the day, and it re-queries the week so you can see the change landed.

![TIMEY1 showing the logged hours for a week, an instruction to change one row's Thursday hours, the confirmation, and the re-queried table reflecting the new value.](https://klient.com/wp-content/uploads/2026/08/timey1-week-status-row-edit-v2.png)

#### Log time on a specific day

Tell it the day, the work and the hours. Relative days work — "yesterday", "hier" — as well as explicit dates.

#### Resolve which project and task you mean

If your description is ambiguous, TIMEY1 resolves it against the projects and tasks you are actually assigned to rather than guessing. Confirm the match and it proceeds.

#### Add hours, or replace them

These are different operations and worth being explicit about. "Add two hours" tops up an existing entry; "make it six hours" replaces the value. Say which you mean.

#### Add a note, or delete an entry

Notes can be added to an existing entry, and an entry you should not have logged can be deleted. TIMEY1 asks first, naming the row and its dates, and deletes it only when you say yes.

## Creating and Updating Work

TIMEY1 does not only record time against project work — it can create and change that work. This matters most when the thing you need to log against does not exist yet.

### Creating a project you can actually log to

Ask TIMEY1 to create a project and it also puts you on the project team. That sounds like a detail and is not: a project created any way other than through the Klient PSA New Project screen — by import, by automation, by API — gets no project assignment, and a project with no assignment is invisible to Log Time. Its own creator could not book time to it. TIMEY1 creates the assignment, so the project works the moment it exists. Klient PSA requires a role on that assignment: TIMEY1 uses the role you name or the one on your own resource record, and if neither can be resolved the project is still created but the team assignment comes back as a warning.

Name tasks in the same request and they are all created together, rather than TIMEY1 stopping to ask whether you meant it.

### Updating by label, not by API name

You say what you would say out loud — "mark project Apollo as complete", "set estimated hours to 20" — and TIMEY1 resolves the label to the real field, including custom fields your organization added. It validates picklist values before writing, so an invalid value comes back as the list of valid ones rather than an error.

Where something is ambiguous — two projects with similar names, two fields matching one label, a value that is not on the picklist — TIMEY1 shows the options and asks. It does not pick one for you.

### Positional references

You can refer to a task by where it sat in a list of tasks TIMEY1 just showed you: "change the status of the 4th task to in progress". It counts from its own previous reply, so you never retype a name it has just printed.

This works for task lists only. In a timesheet draft or week table a number means a row, so it changes that row of your timesheet — never the task record itself.

## When TIMEY1 Says No

Your administrator can bound which projects TIMEY1 will work with, using Agent Instructions on the TIMEY1 agent's record in Klient PSA. This is worth understanding before you meet it, because the behaviour is deliberately uneven.

### Three different outcomes

- **Filtered** — excluded projects simply never appear in a draft, in your schedule, in your work context, or in calendar matching. TIMEY1 does not volunteer them.
- **Refused** — logging new time to one, moving an existing entry onto one, or creating a task on one is declined, with a message naming the project and telling you to speak to your administrator.
- **Always shown** — hours you already logged there stay fully visible in your week status, totals and utilization.

That last one is the important one. If TIMEY1 hid hours you had already booked, its totals would disagree with your real timesheet and you would log the same work twice. So past and future are treated differently on purpose: you will see hours on a project you can no longer add to.

### What still works

You can still **delete** an entry on an excluded project, and you can still **submit** a week that contains one. Both stay open deliberately — without them you could be left holding hours that are wrong, unfixable, unremovable and still submitted, which is worse than either extreme.

### Why it names the project

TIMEY1 tells you plainly that the project is excluded rather than saying it could not be found. Other Klient agents make a restricted record look absent; TIMEY1 does not, because a "not found" would send you hunting for a spelling mistake that is not there. The project exists, you may well be assigned to it, and only an administrator can change the rule — so the message says so.

## Check, Then Submit

Before submitting, ask TIMEY1 what state your week is in. It answers as a table with per-row and week totals rather than raw data.

![TIMEY1 reporting the logged hours for a week in a numbered table with project, task, billable flag, day-by-day hours, per-row totals and a week total.](https://klient.com/wp-content/uploads/2026/08/timey1-week-status.png)

It can report your **week status**, your **schedule**, your **utilization**, the **time entries** matching a query, any **missing timesheets**, and your general work context.

"What am I missing?" is a better pre-submit habit than scanning the grid yourself — missing timesheets are exactly the thing that is invisible when you look at the week you *did* fill in.

### Submitting

Ask TIMEY1 to submit the week for approval. The request is the go-ahead: TIMEY1 submits in the same reply and tells you how many rows and hours went. If you would rather see the week first, say "preview first" and it waits for your yes. **Submit guards** check the week first, so a submission that would be rejected or incomplete gets stopped with a reason rather than going through and bouncing back.

### You only see your own time

A **cross-user guard** restricts TIMEY1 to your own timesheet data. Ask about somebody else and it will answer only if you are actually permitted to see that person's time — otherwise it declines.

So a manager with the right access can ask about their team, and everyone else cannot, without either of them needing to know how the permission is implemented.

## Setup

Five things underpin TIMEY1. If it is missing or refuses to do something, start here.

![Salesforce Setup permission set assignments showing TIMEY Agent Permissions enabled alongside the user's other permission sets.](https://klient.com/wp-content/uploads/2026/08/timey1-permission-set-assignment.png)

- **The TIMEY agent permissions set** — users need it to use the agent at all.
- **The agent template, planner bundle and topic mapping** — the Agentforce configuration that gives TIMEY1 its capabilities. If a particular request is not understood, topic mapping is where that is decided.
- **Calendar connection** — the calendar features do nothing until a calendar is connected. Meetings not appearing is far more often a missing connection than a bug.
- **Agent instructions** — the rules on the TIMEY1 agent record that decide which projects it will suggest and log to. If TIMEY1 refuses a project, this is why, and only an administrator can change it.
- **Platform cache and draft state** — pending drafts live in cache, scoped to the conversation. This is why a draft is tied to its chat and why Clear History discards it.

The security model means TIMEY1 operates within your existing Salesforce access rather than around it — it cannot show you data you could not otherwise reach.

You drafted a full week, then clicked **Clear History** before confirming. What happened to the draft?

- It was saved automatically before the history cleared
- It was discarded — Clear History starts a new conversation and drops any unsaved draft attached to the old one
- It is still pending and can be recovered by asking TIMEY1 to resume
- It was submitted for approval

Drafts are scoped to their conversation. Clearing history discards the unsaved draft with it — so clear history between topics, not while you are mid-draft and still intend to confirm.

TIMEY1 remembers your previous conversations and builds up context about you over time.

- True
- False

False. TIMEY1 holds no conversational memory of its own. State is explicit and disposable — a conversation ID scopes pending drafts to the current chat, and clearing history throws that away. Meeting mappings you teach it are kept against your user, but that is a lookup of your corrections, not a memory of your conversations. That is a deliberate security property, not a limitation.

Your calendar mixes client meetings with lunch and personal blocks. What happens when you ask TIMEY1 to log your meetings?

- Everything on the calendar is logged and you delete the personal entries afterwards
- Personal events are skipped, and anything TIMEY1 cannot match can go to a default project and task you nominate
- TIMEY1 refuses to log the day until the calendar is cleaned up
- Only events with a project name in the title are logged

Personal events such as lunch are skipped rather than logged, and you can nominate a default project and task for unmatched meetings so that time still lands somewhere sensible — as long as that project is one you can log to and the task exists on it. Your calendar stays honest and your timesheet stays sane.

You confirm a large week and the chat stays usable while a message updates in place. What tells you the save has finished?

- The draft preview disappears
- A Salesforce bell notification, on desktop and mobile, deep-linking to My Timesheet
- TIMEY1 asks you to confirm a second time
- The conversation is cleared automatically

Large confirmations are handed to a background save so the chat does not block. The result message updates as rows commit, and completion raises a bell notification that links straight to My Timesheet — so you can confirm and carry on working.

Which of these can you ask TIMEY1 before submitting your week? Select all that apply.

- What your current week status is
- What your utilization looks like
- Whether you have any missing timesheets
- What you were scheduled to do
- A colleague's timesheet, regardless of your permissions

TIMEY1 reports week status, schedule, utilization, time entries and missing timesheets — and "what am I missing?" is the most valuable pre-submit question, because missing weeks are invisible when you only look at the week you filled in. The cross-user guard means another person's data is returned only if you are actually permitted to see it.

TIMEY1 tells you your administrator's instructions exclude a project you have hours on. What is still true?

- Those hours are hidden from your totals until the rule is lifted
- The hours you already logged are still reported in full, and you can still delete them and submit the week
- The whole week is blocked from submission
- TIMEY1 will log the time anyway if you ask a second time

Already-logged hours are facts and are never filtered — hiding them would put TIMEY1's totals at odds with your real timesheet and you would book the work twice. Deleting an entry and submitting the week both stay available on purpose. What is refused is *new* time on that project, and only an administrator can change that.

You ask TIMEY1 to create a project. Why does it also add you to the project team?

- To send you notifications about the project
- Because Klient PSA requires every project to have a team before it can be saved
- Because without a project assignment the project is invisible to Log Time — you could not book time to what you just created
- To make you the approver for time logged on it

Only the Klient PSA New Project screen creates an assignment for you. Any other route — import, automation, API, or an agent — creates none, and a project with no assignment cannot be logged against. TIMEY1 creates the assignment so the project is usable immediately.
