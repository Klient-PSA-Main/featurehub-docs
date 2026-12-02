---
title: "TIMEY1 - Feature Reference"
type: "Feature Reference"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG"
keywords: "Salesforce Timesheet, AI Timesheet Assistant"
---

# TIMEY1 - Feature Reference

> Comprehensive reference for TIMEY1, the AI timesheet assistant in Klient PSA: 37 capabilities across Auto Draft, plain-English row changes, Calendar, Log Time, Submit Timesheet, Timesheet Overview, Work Management, Agent

*Feature Reference · [TIMEY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG)*

---

Feature Reference

# TIMEY1

Comprehensive documentation for all TIMEY1 capabilities: the five timesheet workflows — Auto Draft, Calendar, Log Time, Submit Timesheet and Timesheet Overview — plus project and task work management, the Agent Instructions that bound what TIMEY1 may suggest and record time against, and the personal rules each user sets for themselves.

## How TIMEY1 Works

TIMEY1 is an AI timesheet assistant for Klient PSA, delivered as a chat assistant (the **timeyAgent** Lightning Web Component, an Agentforce assistant). You talk to it in plain language and it helps you fill, log, submit, and review your timesheet. TIMEY1 is bilingual and understands and replies in English or French.

#### What it draws from

TIMEY1 builds its suggestions from exactly three sources: your Klient PSA schedule (the planned hours on your task assignments, `Krow__Task_Assignment_Schedule__c`), your connected Google or Outlook calendar (through Klient's calendar integration) plus your Salesforce Events, and your prior logged time (the timesheet, `Krow__Timesheet_Detail__c`).

#### Who it's for

Every user who fills a timesheet in Klient PSA: Developers, QA, Project Managers, Designers, and any other role. TIMEY1 adapts the notes it writes to your role.

#### Why use it

It removes the manual, end-of-week scramble. TIMEY1 drafts a complete week from data you have already generated, so you review and confirm instead of typing every row by hand.

**What TIMEY1 saves, and when.** New time from a draft — Fill my timesheet, copy from schedule, log my meetings — is saved only after you say yes. A single request such as "log 2h on Project / Task" is saved when you make it; several entries in one message are listed first and logged on one yes (see [4.1](#feature-4-1)). When you ask TIMEY1 to delete an entry, it asks first, naming the row and its dates. A submit request is carried out when you make it, for the week the chat is about; add "preview first" to review the week before anything is sent. When you change rows in your own words (see [2.6](#feature-2-6)), a draft row changes in the draft and is saved on yes; on a row that is already saved, a change of hours, note or billable is done as asked and saved in the background, while moving or removing it is shown first and done only after you say yes. Creating or updating a project or task is done as you ask. A personal rule is saved only when you ask for a rule and say yes to it (see [10. Personal Rules](#category-10)).

**Replies say only what happened.** TIMEY1 never reports a save, submit, undo or rule that did not happen: when it cannot confirm a change, it says *I couldn't confirm that change…* instead, and a line the timesheet refuses to save is reported as not saved, with the reason.

**Writes are recorded against you.** When you confirm a draft, the timesheet entries are saved on your behalf and recorded against your name and timestamp in the Salesforce audit trail. The audit log shows you, the invoking user, as the author of the change.

**Notifications.** When a draft is ready for your review, TIMEY1 can surface a desktop or mobile notification so you can come back and confirm it.

**TIMEY1 can make mistakes — always verify important time entries.**

1. Chat Interface

[1.1 Chat Component](#feature-1-1)[1.2 Welcome Screen](#feature-1-2)[1.3 Tables and Links](#feature-1-3)[1.4 Bilingual EN/FR](#feature-1-4)[1.5 Scope and Clear History](#feature-1-5)[1.6 Bulk Save Progress](#feature-1-6)[1.7 AI Disclaimer](#feature-1-7)

2. Auto Draft

[2.1 Auto-Draft Timesheet](#feature-2-1)[2.2 Copy From Schedule](#feature-2-2)[2.3 Draft Preview Snapshot](#feature-2-3)[2.4 Role-Aware Smart Notes](#feature-2-4)[2.5 Confirm or Cancel](#feature-2-5)[2.6 Change Rows in Plain English](#feature-2-6)

3. Calendar

[3.1 Get Calendar Events](#feature-3-1)[3.2 Log Calendar Events to Timesheet](#feature-3-2)[3.3 Learned Project/Task Mapping](#feature-3-3)[3.4 Defaults and Personal Events](#feature-3-4)

4. Log Time

[4.1 Log Time on a Day](#feature-4-1)[4.2 Resolve Project and Task](#feature-4-2)[4.3 Add or Replace Hours](#feature-4-3)[4.4 Add a Note](#feature-4-4)[4.5 Delete a Time Entry](#feature-4-5)

5. Submit Timesheet

[5.1 Week Status Before Submit](#feature-5-1)[5.2 Submit for Approval](#feature-5-2)[5.3 Submit Guards](#feature-5-3)

6. Timesheet Overview

[6.1 Get Week Status](#feature-6-1)[6.2 Get Schedule](#feature-6-2)[6.3 Get Utilization](#feature-6-3)[6.4 Query Time Entries](#feature-6-4)[6.5 Get Missing Timesheets](#feature-6-5)[6.6 Get My Work Context](#feature-6-6)[6.7 Cross-User Guard](#feature-6-7)

7. Configuration and Access

[7.1 Permission Set](#feature-7-1)[7.2 Agent and Topics](#feature-7-2)[7.3 Platform Cache](#feature-7-3)[7.4 Security Model](#feature-7-4)[7.5 Calendar Connection](#feature-7-5)

8. Work Management

[8.1 Create a Project](#feature-8-1)[8.2 Create a Task](#feature-8-2)[8.3 Update a Project](#feature-8-3)[8.4 Update a Task](#feature-8-4)[8.5 Any Field by Label](#feature-8-5)[8.6 Record and Field Lookup](#feature-8-6)[8.7 Overridden Writes](#feature-8-7)

9. Agent Instructions

[9.1 Where Instructions Live](#feature-9-1)[9.2 What a Directive Can Say](#feature-9-2)[9.3 How Enforcement Behaves](#feature-9-3)[9.4 Scope and Refusals](#feature-9-4)

10. Personal Rules

[10 Personal Rules](#category-10)

---

## 1. Chat Interface

Everything TIMEY1 does happens in one place: the **timeyAgent** Lightning Web Component. There is no separate TIMEY app, no quick actions, and no external console — the chat surface is the whole product experience.

### 1.1 TIMEY1 Chat Component (timeyAgent LWC)

The single embedded chat surface, placeable on four different kinds of Lightning page.

#### What it does

Delivers the TIMEY1 conversation through the **timeyAgent** Lightning Web Component, which talks to Agentforce via `TimeyAgentController`. It exposes exactly one property — **Agentforce Agent API Name**, defaulting to `TIMEY1` — so no configuration is needed unless you have cloned the agent under a different API name.

#### Who it's for

Every TIMEY1 user. Salesforce admins choose the placement; end users simply find the chat where the admin put it.

#### Why use it

One component covers every workflow. Users learn one surface instead of navigating between a timesheet grid, a calendar view, and an approval screen.

#### Supported Placements

| Placement | Where to configure | Good for |
| --- | --- | --- |
| **Home Page** (recommended) | Lightning App Builder → Home Page | Putting TIMEY1 on the landing page users already open every morning |
| Utility Bar | App Manager → your app → Utility Items → Timey Agent | Always-on access from every page in an app |
| App Page | Lightning App Builder → new App Page | A dedicated "My Timesheet Assistant" tab |
| Record Page | Lightning App Builder → record page | Embedding TIMEY1 on a Project or Timesheet record |

#### Tips

- The Home page is the recommended default — it is where the reference implementation places TIMEY1, alongside the Consultant and Delivery Manager tabs.
- Leave **Agentforce Agent API Name** at `TIMEY1` unless you have deliberately cloned the agent.

#### Chat Panel and Slack

TIMEY1 also answers in Slack. The two differ in a few ways:

- **Row changes in your own words**, such as **"make Monday 3 hours on GlobalMedia"**, are read in Apex by the panel before the agent sees them. In Slack the agent passes your words to the **Change Timesheet Rows** action. Both use the same engine, so the same sentence does the same thing in both (see [2.6](#feature-2-6)).
- **The hint under a table** is in italics in the panel and plain text in Slack.
- **Formatting.** The panel keeps its tables for weeks, drafts, meetings, saves and submits, which are built in Apex. Replies the agent writes itself, such as utilization, missing weeks and project or task changes, arrive as plain text. Slack shows plain text throughout.
- **Questions with fixed answers**, such as *Just this draft, or always?* (see [Personal Rules Feature Reference, 7. Just This Draft, or Always?](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA)), show as buttons in the panel. In Slack you type the answer.
- **When the org reaches its Agentforce AI limit**, the panel says TIMEY couldn't get an answer from Salesforce's AI just now, usually because this org reached its AI limit, and asks you to try again in a few minutes. Slack still shows Salesforce's own text (*Live Chat support is currently unavailable for this agent…*).
- **Personal rules** work the same in both (see [10. Personal Rules](#category-10)).
- **Warm-up** runs only when the panel opens (see [7.2](#feature-7-2)), so in Slack the first reply after an upgrade can be slower.

### 1.2 Welcome Screen and Starter Buttons

A zero-typing entry point into the most common tasks.

#### What it does

On open, TIMEY1 greets the user and offers five starter buttons: **Fill my timesheet**, **How much have I logged?**, **Submit my timesheet**, **What's pending?**, and **What do you remember?**, which lists your saved personal rules (see [Personal Rules Feature Reference, 6. See, Change and Remove Rules](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA)). Each is a one-click equivalent of the typed request.

#### Who it's for

New users who do not yet know what to ask, and everyday users who want the common path without typing.

#### Why use it

It removes the blank-prompt problem. The timesheet buttons cover the majority of real timesheet sessions, so most weeks never require typing at all.

![TIMEY1 chat welcome screen in Klient PSA showing the agent icon, tagline and five starter buttons: Fill my timesheet, How much have I logged?, Submit my timesheet, What's pending? and What do you remember?, above the message box](https://klient.com/wp-content/uploads/2026/10/timey1-welcome-screen-five-starter-buttons.png)

#### Tips

- TIMEY1 defaults to the **current week**. You only need to name a week when you mean a different one.

### 1.3 Markdown Tables, Record Links, and Sanitized Rendering

Data comes back as rendered tables with clickable records — never raw JSON.

#### What it does

TIMEY1's actions return fully-rendered markdown tables with totals. For weeks, drafts, meetings, saves and submits the panel shows the text the Apex action built, not the agent's retelling of it. Replies the agent writes itself — utilization, missing weeks, project and task changes — arrive as plain text. The component rebuilds that markdown — tables, bold, italics, lists, and allow-listed links — through `DOMParser` rather than `innerHTML`, blocking XSS and `javascript:` or `data:` URLs. Project and task names render as links straight to the Salesforce records.

#### Who it's for

Every user reading a week of data, and security reviewers assessing the component.

#### Why use it

This is what keeps the numbers trustworthy. Because Apex renders the table and the agent only echoes it, the figures cannot drift the way freely-generated text can.

#### Tips

- Rows are numbered in every table, in a draft and in **"show my timesheet"** alike. To change a row, say what you want in your own words and name the row by what is on it or by its number — **"make Monday 3 hours on GlobalMedia"**, **"make row 4 1h for Monday"**, **"drop row 3"**. See [2.6 Change Rows in Plain English](#feature-2-6).
- Under each table a short hint shows an example built from your own rows, such as *Just tell me what to change, e.g. "make Monday 3h on Daily Scrum" or "drop the DEV BOS row".*

### 1.4 Bilingual English and French

Write in either language; TIMEY1 answers in the same one.

#### What it does

TIMEY1 auto-detects the language of each message and replies in kind, and the component's interface strings follow your Salesforce language setting. Relative-day words are understood in both languages — *today / tomorrow / yesterday* and *aujourd'hui / demain / hier*.

#### Who it's for

Bilingual teams, and any organisation with French-speaking consultants in Canada or Europe.

#### Why use it

Nobody has to switch languages to log time. Detection is per message, so two people sharing a screen can each use their own language in the same conversation.

![TIMEY1 chat fully localised in French, showing a French request to log two hours with a note and TIMEY1's French confirmation, with the interface labels also in French](https://klient.com/wp-content/uploads/2026/08/timey1-bilingual-french-logging.png)

#### Tips

- The panel's labels and buttons follow your Salesforce language setting, not the words in your message. A word such as "Mon" in an English message does not switch them to French.
- Personal rules are written in English for now. A rule asked for in French gets a French reply saying so (see [Personal Rules Feature Reference, 10. Limits and What Is Not Possible](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA)).

### 1.5 Conversation Scope, Zero Memory, and Clear History

TIMEY1 keeps no model memory — state is explicit, scoped, and disposable.

#### What it does

The agent holds no conversational memory of its own. TIMEY1's short-lived working state — an open draft, the week you were just shown, meetings waiting to be routed — is kept per user, not per chat, so the chat panel and Slack share it. **Clear History** wipes that state and starts a fresh conversation, discarding any unsaved draft.

#### Who it's for

Users who want a clean slate, and security reviewers asking what the agent retains.

#### Why use it

Nothing lingers in a model context. What TIMEY1 "remembers" lives in Salesforce, where you can see and clear it.

#### Tips

- Clear History **discards an unsaved preview**. Confirm a draft you want to keep before clearing.
- Learned calendar mappings are deliberately longer-lived than a chat — see [3.3 Learned Project/Task Mapping](#feature-3-3).
- Your personal rules are not working state. They live in your private **TIMEY Preferences - <name> (<Id>)** Salesforce File and Clear History does not remove them — see [10. Personal Rules](#category-10).
- If the agent session breaks and every message gets the same error, the panel says so plainly: TIMEY hit a problem in this chat and started a fresh one, nothing was changed, and you should send your message again. Your next message starts a new session.
- Errors in the panel are one plain line with a reference id, such as *TIMEY couldn't answer just now. Please try again. If it keeps happening, tell your admin (ref: …)*, instead of raw Salesforce error text. Give the reference to your admin so the failure can be found.

### 1.6 Bulk Save Progress and Bell Notifications

Large weeks save in the background while you keep working.

#### What it does

Confirming a big draft — a full week, a copy-from-schedule, or a batch calendar log — hands the writes to an asynchronous save chain rather than blocking the chat. The component polls progress roughly every 1.5 seconds and updates the result message in place as rows commit. On completion TIMEY1 raises a Salesforce bell notification (desktop and mobile) that deep-links to My Timesheet.

#### Who it's for

Anyone drafting a full week, and admins who want to know why a large save is not instantaneous.

#### Why use it

Saving a full week touches a lot of the Klient PSA timesheet model. Running it asynchronously keeps the interface responsive and keeps the operation inside Salesforce governor limits instead of failing partway.

#### Tips

- The save report counts a row that was already at the hours you wanted as saved. Rows that really failed are listed with the row and the reason.
- If a bulk save reports fewer rows than expected, ask for the week status to see which rows did not save, then re-log those.

### 1.7 AI Disclaimer

A persistent reminder that output needs a human check.

#### What it does

A permanent footer under the message box reads *"TIMEY can make mistakes. Always verify important time entries."* — shown in English and French, and always visible rather than dismissible.

#### Who it's for

Every user, plus compliance and audit reviewers.

#### Why use it

Timesheets feed billing. The disclaimer sets the expectation that TIMEY1 drafts and the user approves — which is also exactly how the confirmation gate behaves.

## 2. Auto Draft

Filling the timesheet. TIMEY1 consolidates your three sources into one weekly draft you can review, edit, and confirm.

### 2.1 Auto-Draft Timesheet

One consolidated weekly preview built from all three sources at once: logged time, scheduled hours, and calendar meetings.

#### What it does

TIMEY1 assembles a single weekly draft by combining your prior logged time (the timesheet, `Krow__Timesheet_Detail__c`), your Klient PSA schedule (`Krow__Task_Assignment_Schedule__c`), and your connected Google or Outlook calendar plus Salesforce Events. The preview lists each row with project, task, hours, an auto-generated note, and a **Source** column marked Logged, Scheduled, or Calendar.

#### Who it's for

Any user who needs to fill a weekly timesheet quickly without piecing together where their hours went.

#### Why use it

One request produces a complete, reviewable week. You confirm instead of typing every row from scratch.

![TIMEY1 chat showing a Fill my timesheet draft for the week of 30 Nov with three scheduled Northwind - CRM Rollout rows, a Daily Scrum calendar row, one Not matched meeting, a plain-English hint such as make Monday 3h on Data Migration, and the lines Hours by your rules and Skipped by your rules](https://klient.com/wp-content/uploads/2026/10/timey1-fill-my-timesheet-week-draft-rules.png)

#### How to Use It

1. Open the TIMEY1 chat (the **timeyAgent** assistant).
2. Ask TIMEY1 to fill your timesheet using a phrase such as **"Fill my timesheet"**, **"fill today"**, **"fill last week"**, **"ok now fill my this week timesheet"** or **"lets fill it for this week"**. The draft opens in TIMEY1's own table.
3. Review the preview. Each row shows the project, task, hours, note, and a **Source** value (Logged, Scheduled, or Calendar).
4. Edit any rows you want to change, then confirm to save (see [2.6](#feature-2-6) and [2.5](#feature-2-5)).

#### What Goes Into the Draft

- **No time before a project starts.** A project whose start date is after the week is left out of the draft.
- **Meetings TIMEY1 could not match are rows of the same table**, numbered like every other row and marked **Not matched**, in the panel and in Slack alike. There is no separate list; place one by naming it or its number (see [2.6](#feature-2-6)).
- **Your personal rules are applied as the draft is built**, not afterwards: meetings you skip are left out, days off stay empty, meetings your rules place go to their project and task, and hours are shaped by your rounding and minimum rules. The reply ends with a line saying what your rules did, such as *Skipped by your rules: Gym (Mon, Wed)* or *Placed by your rules: Standup → Project > Task*. See the [Personal Rules Feature Reference, 5. Where Rules Apply](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA).

#### Same-Day Overlaps

When a calendar event covers a day and project or task that already has logged hours, the draft does not silently merge them. TIMEY1 lists each overlap — for example *Daily Scrum on Mon: 0.3h Logged + 0.25h Calendar* — and asks whether to keep, replace, or add. **The default is add**, so confirming without answering sums both values. This is distinct from the add-versus-replace rule for manual logging in [4.3 Add or Replace Hours](#feature-4-3), which applies to a single entry you type yourself.

### 2.2 Copy From Schedule

Copy your Klient PSA scheduled hours straight into timesheet rows.

#### What it does

Takes the planned hours from your task assignment schedule (`Krow__Task_Assignment_Schedule__c`) and turns them into draft timesheet rows for the week, without pulling in calendar meetings.

#### Who it's for

Users whose actual time closely matches what was planned for them.

#### Why use it

If your week went as planned, your schedule is already an accurate timesheet — copy it instead of re-entering it.

#### How to Use It

1. In the TIMEY1 chat, say **"copy from schedule"**.
2. Review the draft rows TIMEY1 builds from your planned hours.
3. Adjust any rows as needed, then confirm to save.

### 2.3 Draft Preview Snapshot

The preview TIMEY1 shows you is a draft — it is displayed verbatim and nothing is saved yet.

#### What it does

Presents the proposed timesheet exactly as it will be saved, so you can read every row before anything is written to the timesheet (`Krow__Timesheet_Detail__c`).

#### Who it's for

Anyone who wants to verify the entries before they are committed.

#### Why use it

Review-before-save means no surprise entries on your timesheet and full control over what gets recorded.

#### How to Use It

1. After any draft request (Auto-Draft or Copy From Schedule), read the preview TIMEY1 returns.
2. Confirm that the projects, tasks, hours, and notes are correct.
3. Make edits (see [2.6](#feature-2-6)) or confirm to save (see [2.5](#feature-2-5)). Until you confirm, nothing is written.

#### Tips

- An open draft lasts 30 minutes from its last change. Looking at your meetings or your rules in between does not lose it. If it has expired, the next edit or yes says so plainly; run the draft again.
- Say **"show in table"** to see the open draft again.

### 2.4 Role-Aware Smart Notes

Each draft row gets an auto-generated note that reflects the task status and your role, so you never have to type notes.

#### What it does

For every drafted row, TIMEY1 writes a note (saved to `Krow__Note__c`) shaped by the task's status and your role — Developer, QA, PM, Designer, or Other. The wording differs by role so the note reads naturally for the work you do.

#### Who it's for

Any user who is required to add notes to their timesheet entries but does not want to write them by hand.

#### Why use it

Notes are populated automatically and consistently, satisfying note requirements without manual effort.

#### How to Use It

1. Request a draft (see [2.1](#feature-2-1)). Notes appear pre-filled on each row.
2. Review the generated notes in the preview.
3. If a note needs adjusting, change it before saving, for example **"add 'client call' as the note on Tuesday's Acme line"** (see [2.6](#feature-2-6)).

### 2.5 Confirm or Cancel

Confirm a draft to save it, or cancel to discard it.

#### What it does

Saying **"confirm"** or **"save it"** writes the previewed draft to your timesheet (`Krow__Timesheet_Detail__c`). Saying **"cancel"** discards the draft and writes nothing.

#### Who it's for

Every user — this is the explicit confirmation step that gates every save from a draft.

#### Why use it

Nothing is committed without your explicit go-ahead, so you stay in control of your timesheet.

#### How to Use It

1. Review the draft preview.
2. To save, reply **"confirm"** or **"save it"**. The entries are saved on your behalf and recorded against your name in the Salesforce audit trail.
3. To discard, reply **"cancel"**. The draft is dropped and your timesheet is unchanged.

#### Tips

- "cancel" clears the draft completely: the next **"Fill my timesheet"** builds a fresh draft instead of saying one is waiting.
- A bare "cancel" with nothing open changes nothing, and TIMEY1 says so: *There's nothing waiting to cancel, so nothing was changed.*
- At save, your personal rules are checked again for the rows you did not place yourself. A row you put on a task by hand stays where you put it.

### 2.6 Change Rows in Plain English

Change a draft row, or a row already saved on your timesheet, by saying what you want in your own words: hours, note, billable, project or task, or remove it.

#### What it does

Reads what you said against the table on screen — the open **Fill my timesheet** draft, or the week shown by **"show my timesheet"** — and changes the hours, the note, the billable flag (`Krow__Billable__c`), moves a row to another project or task, or removes it. It can also copy a day to other days, set the same hours on a range of days, move hours from one day to another, and undo the last change. Several changes can go in one message, such as **"remove 8 and make daily scrum 0.3 every day. make row 4 1h for Monday"**. The reading is done in code, so it never guesses: when something is unclear, it asks.

#### Who it's for

Anyone whose week needs corrections, before the draft is saved or after the time is already on the timesheet.

#### Why use it

There is no command format to learn. You say the change the way you would say it to a colleague, and the reply shows exactly what changed, so you fine-tune the week conversationally instead of opening the timesheet.

#### What You Can Say

| Change | Example |
| --- | --- |
| Hours on a day | **"make Monday 3 hours on GlobalMedia"**, **"make row 4 1h for Monday"** |
| The same hours every day | **"make daily scrum 0.3 every day"** |
| The same hours on a range of days | **"Tue to Fri 2h"** |
| Copy a day to other days | **"copy Monday to Wed and Thu"** |
| Move hours to another day | **"move Monday to Tuesday"**, **"the hours were Friday not Thursday"** |
| A note | **"add 'client call' as the note on Tuesday's Acme line"** |
| Billable | **"make it billable"** |
| Move a row to another task or project | **"move the standup to Reporting & Scheduling"** |
| Remove a row | **"drop the lunch row"**, **"remove 8"** |
| Several changes at once | **"remove 8 and make daily scrum 0.3 every day. make row 4 1h for Monday"** |
| Undo the last change | **"undo"**, **"put it back"** |

#### Naming a Row

- Name a row by what is on it — its project, task, day, note or meeting name — or by its number. **"#3"** and **"row 3"** still name row 3, and **"rows 3 to 5"** names several.
- Name a day by its weekday or date, or say **"every day"** or **"both"**.
- If more than one row fits what you said, TIMEY1 asks *Which one?* and lists the rows that fit. If the words don't say which day, it asks — for example *Which day should Daily Scrum be 1h on? It has hours on Mon, Wed. Say the day, or both/all.* If a value is missing, it asks for it. It never picks one for you.
- A **Not matched** meeting in a draft is a row too: move it to a project and task by naming the meeting, for example **"move the client sync to Acme > Meetings"**.
- To control meeting rows in a draft, ask TIMEY1 to show or hide meetings.

#### One Plan, One Yes

A single clear change is done at once. When a message holds several changes, TIMEY1 lists them first under *Here's what I'll do. Nothing is changed yet:*, numbered 1, 2, 3 and so on. Reply **"yes"** to do them all, **"no"** to do none, or pick — **"only 1"**, **"all but 2"**. A part TIMEY1 cannot place is listed as *Not done: …* with the reason, and the rest still goes ahead.

#### What Is Saved, and When

| Row | Change | When it is saved |
| --- | --- | --- |
| A new row in a draft | Anything | Changed in the draft, and saved when you say **yes** to the draft (see [2.5](#feature-2-5)). |
| A saved row — in **"show my timesheet"**, or shown as **Logged** in a draft | Hours, note, billable | Done as asked and saved in the background. The reply lists each change marked *(saving)* and says your timesheet shows it in a minute. |
| A saved row | Move to another task or project, or remove the whole row | Shown first — *Here's what I'll do. Nothing is changed yet* — and done only after you say **yes**. Say **no** and nothing changes. A removal says it deletes the saved line and can't be undone. |
| Any row | Remove one day | The day is set to 0h and the line stays. A single-day entry is never deleted this way; only removing the whole row, such as **"remove 8"**, removes the line. |

#### What the Reply Shows

Every reply says exactly which line changed, with the value before and after, read back from the draft or the record once the change is made — for example *Changed GlobalMedia / Reporting & Scheduling, Mon: 2h → 3h*.

#### How to Use It

1. Open a draft with **"Fill my timesheet"**, or show a saved week with **"show my timesheet"**.
2. Say what to change, in your own words. Several changes can go in one message.
3. If TIMEY1 asks *Which one?* or which day, answer and it carries on.
4. If TIMEY1 lists a plan, answer **yes**, **no**, or pick parts such as **"only 1"**.
5. Read the before → after reply. For a draft, confirm to save when it looks right (see [2.5](#feature-2-5)).

#### Tips

- **Undo** takes back the last change TIMEY1 made to your rows, one step, for 30 minutes after it — draft rows, and the hours, note and billable of lines already saved. Several saved lines are put back in the background and listed with *(saving)*. A line changed again since is left alone and named in the reply. Removing or moving a saved line cannot be undone, and TIMEY1 says so.
- A row you place on a task yourself stays there when the draft is saved, even where one of your personal rules would place it elsewhere.
- **Moving a row never renames or changes the real Task or Project record.** Only the timesheet line moves.
- With no table on screen, a clear change such as "make", "move" or "drop" works on the current week's saved rows, or on a week you name.
- **The admin always wins.** Locked, submitted and approved lines, time off and holiday lines, a billable flag your admin has made read-only, Agent Instructions (see [9.3](#feature-9-3)) and closed projects and tasks are all respected. The reply says why a change was refused.
- The older form **#3 Mon hours: 2** still works, but you do not need it.
- Words such as "always" or "usually" that describe the week change the open draft only; TIMEY1 then offers the rule — *Want … for every week too? Say make it a rule.* (see [10](#category-10)).
- In Slack the same engine runs through the **Change Timesheet Rows** action (see [1.1](#feature-1-1)).

## 3. Calendar

Logging meetings. TIMEY1 reads your connected Google or Outlook calendar and Salesforce Events, then helps you turn meetings into timesheet entries.

### 3.1 Get Calendar Events

Show your meetings from the connected Google or Outlook calendar and Salesforce Events.

#### What it does

Retrieves your meetings from the calendar connected through Klient's calendar integration (Google or Outlook) plus your Salesforce Events, and shows them in a table grouped by day with subject, time, duration, and source.

#### Who it's for

Users who want to see their meetings before deciding what to log.

#### Why use it

Confirm which meetings happened and how long they ran before they become timesheet entries.

#### How to Use It

1. In the TIMEY1 chat, say **"show my meetings"** or **"get calendar events"**.
2. Review the table of meetings grouped by day, each with subject, time, duration, and source.

### 3.2 Log Calendar Events to Timesheet

Turn your meetings into timesheet entries, matched to project and task, with no duplicates.

#### What it does

Logs your meetings as timesheet entries (`Krow__Timesheet_Detail__c`), matching each meeting server-side to the right project and task. Meetings that are already on your timesheet are skipped, so logging again does not create duplicates. Each project, task and meeting name gets one timesheet row, and the reply counts skipped meetings by reason: already logged, personal, other calendar, or all-day or no duration. Meetings you route from the list TIMEY1 couldn't match are saved on the week that list showed, unless you name another.

#### Who it's for

Users who spend meeting time that needs to land on their timesheet.

#### Why use it

Meeting hours get captured accurately and only once, without manual data entry.

#### Show Your Meetings First

**"Log my meetings" works from the meetings [3.1 Get Calendar Events](#feature-3-1) last returned for you.** Ask TIMEY1 to log them without a **"show my meetings"** in roughly the last five minutes and it answers *No calendar events found. Please run "Show my meetings" first.* Ask for your meetings again, then repeat the request.

#### How to Use It

1. Say **"show my meetings"** first, so TIMEY1 has your calendar to work from.
2. In the TIMEY1 chat, say **"log my meetings"** or **"log today's meetings"**.
3. Review the draft TIMEY1 returns, including how each meeting was matched to a project and task.
4. Confirm to save. Meetings already present on your timesheet are skipped automatically.

#### Tips

- **An open Fill my timesheet draft is kept.** Log my meetings never replaces it; meetings you route while it is open are placed inside that draft, and are saved with it when you say yes.
- **No time before a project starts.** A meeting is never placed on a project before the project's start date.
- Your personal rules apply here too: meetings you skip are left out, and meetings your rules place go to their project and task. The reply names them — *Skipped by your rules: …* and *Placed by your rules: …* (see [Personal Rules Feature Reference, 5. Where Rules Apply](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA)).

### 3.3 Learned Project/Task Mapping

TIMEY1 learns from your corrections so meeting subjects map to the right project and task over time.

#### What it does

When you correct how a meeting was matched, TIMEY1 remembers the correction. Over time, recurring meeting subjects map to the project and task you intend without you having to fix them each week.

#### Who it's for

Users with recurring meetings whose subjects do not obviously name a project or task.

#### Why use it

The more you use TIMEY1, the more accurate its meeting matching becomes, reducing the corrections you need to make.

#### How to Use It

1. When logging meetings, correct any meeting that was mapped to the wrong project or task (see [2.6](#feature-2-6)).
2. Confirm the corrected draft.
3. Next time that meeting subject appears, TIMEY1 applies what it learned.

#### Tips

- **A mapping follows the current sprint.** If the mapped project has not started by that week (or that meeting's day), the mapping is skipped. If a newer sprint in the same series has started, the meeting goes to the task with the same name there, or stays Not matched when that sprint has none.
- A mapping TIMEY1 picked up on its own gives way to a task with exactly the meeting's name on a project that has started. A mapping you corrected still wins.

### 3.4 Defaults and Personal Events

Send unmatched meetings to a default project and task you choose, and skip personal events.

#### What it does

Meetings that TIMEY1 cannot match can be sent to a default project and task you specify. Personal events, such as lunch, are skipped and not logged.

#### Who it's for

Users whose calendars mix billable work meetings with internal or personal blocks.

#### Why use it

Unmatched time still gets captured somewhere sensible, while personal time stays off the timesheet.

#### How to Use It

1. When logging meetings, tell TIMEY1 which default project and task to use for anything it cannot match.
2. Review the draft — personal events such as lunch are skipped.
3. Confirm to save.

#### Tips

- In Fill my timesheet, name both a project and a task that exists on it, for example **"put all unmatched meetings on Project > Task"**. If the project is not clear or the task does not exist, the meetings stay Not matched.
- In log my meetings, a task you name that does not exist changes nothing, and TIMEY1 lists the project's open tasks instead.
- A destination with no meeting named fills only the meetings nothing else matched. To move a meeting that was matched, name it.
- To make this lasting, set a personal rule — **"put unmatched meetings on project Admin"**, **"skip my lunch meetings"** — and TIMEY1 applies it every week (see [10. Personal Rules](#category-10)).

## 4. Log Time

Manual entry. When you want to log specific hours yourself, TIMEY1 handles the day, project, task, hours, and notes from plain language.

### 4.1 Log Time on a Day

Log hours to a specific day, project, and task in one sentence.

#### What it does

Creates a timesheet entry (`Krow__Timesheet_Detail__c`) for the day, project, and task you name, writing the hours to the matching day column (`Krow__Mon__c` through `Krow__Sun__c`). TIMEY1 accepts several hour formats: 3h, 3.5, :45, 1:30, and 1,5.

#### Who it's for

Users who want to log a specific block of time directly.

#### Why use it

Fast, conversational logging with no form to fill in.

#### How to Use It

1. In the TIMEY1 chat, state the hours, project, and task, for example **"log 3h on [Project] / [Task]"**.
2. Enter the hours in any accepted format: 3h, 3.5, :45, 1:30, or 1,5.
3. Read the reply. It names the real date the time went on, for example *Mon 28 Sep*. When the entry is not in the current year, the reply names the year too, for example *Wed 13 Oct 2027*.

#### Named Dates

- Name a date the way you would say it — **"Monday 28 Sep"**, **"28th Sep"**, **"2026-09-28"**, or in French, **"lundi 28 septembre"**. A named date sets the week.
- If the weekday and the date disagree ("Tuesday 28 Sep"), TIMEY1 logs nothing and tells you which weekday that date really is.
- **"last week"** and **"next week"** count from your org's week-start day, so "Wednesday last week" lands on that week.
- On a sprint project, the entry goes on the sprint running on the entry date that has the same task assigned to you, and the reply says so. Projects count as sprints of one series when they are on the same account and their names differ only in the last word, such as Delivery - Sprint Nova and Delivery - Sprint Orbit. A sprint you name yourself is kept.

#### Your Personal Rules

- Logging on a day your rules keep free, on work your rules say **Don't log time on**, or on work outside an **Only log time on** rule makes TIMEY1 ask first instead of saving. Work you only asked it **not to suggest** can still be logged directly.
- A daily or weekly maximum makes TIMEY1 ask before the day or week goes over it. Rounding and minimum-entry rules shape the hours you log. See the [Personal Rules Feature Reference, 3. Kinds of Rule](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA).

#### Several Entries in One Message

1. Name every entry in one message, for example **"log 15 mins today on Tabaah > T1 and 30 mins on Lynx > Release Notes"**.
2. TIMEY1 lists the entries under *Here's the time I'll log. Nothing is saved yet*.
3. Where a note is required, TIMEY1 asks for each one in turn. Type the note, or say **"skip"** to leave that entry out.
4. Reply **"yes"** to log them all, **"no"** to log none, or pick — **"only 1"**, **"all but 2"**.

### 4.2 Resolve Project and Task

TIMEY1 fuzzy-matches the project and task names you typed, and asks when there is more than one candidate.

#### What it does

Matches the project and task names you wrote even when they are partial or approximate. If your text could mean more than one project or task, TIMEY1 lists the candidates and asks which one you meant.

#### Who it's for

Users who do not remember exact project or task names.

#### Why use it

You can type roughly what you remember and still land on the correct record.

#### How to Use It

1. Name the project and task as best you can when logging time.
2. If TIMEY1 lists candidates, pick the one you meant. When it suggests a task for a name you mistyped, it prefers the project running on the entry's date.
3. Confirm the resolved entry.

### 4.3 Add or Replace Hours

By default logging replaces the day's hours; add-cues add on top instead.

#### What it does

When you log hours for a day, project, and task, TIMEY1 replaces the existing hours by default. If you include an add-cue such as **"add"**, **"on top"**, **"more"**, or **"also log"**, TIMEY1 adds the new hours on top of what is already there.

#### Who it's for

Users who log time to the same day and task in more than one pass.

#### Why use it

You control whether a new entry overwrites or accumulates, just by how you phrase it.

#### How to Use It

1. To replace the day's hours, log time normally (see [4.1](#feature-4-1)).
2. To add on top, include an add-cue, for example **"add 1h more"** or **"also log 2h"**.
3. Review the resulting hours and confirm.

#### Tips

- Time logged on a week that is already submitted is added as a new line next to the submitted one, as on the manual timesheet. The submitted line is not changed.

### 4.4 Add a Note

Add or update the note on an existing entry.

#### What it does

Sets or updates the note (`Krow__Note__c`) on an existing timesheet entry for a given task.

#### Who it's for

Users who need to record context on an entry after it exists.

#### Why use it

Keep notes accurate without re-logging the hours.

#### How to Use It

1. In the TIMEY1 chat, say **"add note: ... to [Task]"**.
2. Review the updated entry.
3. Confirm to save.

#### Tips

- A reply counts as a note only right after TIMEY1 asked for one, for example while it collects the notes for several entries (see [4.1](#feature-4-1)). Otherwise your message is read as a request.

### 4.5 Delete a Time Entry

Remove an entry, unless the timesheet is already submitted or approved.

#### What it does

Deletes a timesheet entry (`Krow__Timesheet_Detail__c`). Deletion is blocked when the timesheet has already been submitted or approved.

#### Who it's for

Users who logged an entry in error and need to remove it.

#### Why use it

Clean up mistakes before submission, while submitted and approved time stays protected.

#### How to Use It

1. Tell TIMEY1 which entry to remove.
2. TIMEY1 asks first, naming the row and its dates — for example *Delete Project / Task — Fri 25 Sep 1h?* Say **yes** within five minutes to delete it, or **no** to keep it.
3. If the timesheet is already submitted or approved, TIMEY1 declines and the entry stays in place.

#### Tips

- After **"show my timesheet"** you can also remove a saved row in your own words or by its number — **"drop the lunch row"**, **"remove row 3"**. TIMEY1 shows what it will remove and does it only after you say **yes** (see [2.6](#feature-2-6)).
- Removing one day of a row sets that day to 0h; the line stays. A single-day entry is never deleted that way — only removing the whole row deletes a line.
- TIMEY1 says a row was deleted only once it is really gone.

## 5. Submit Timesheet

Submitting for approval. TIMEY1 checks the week, then submits pending rows through the existing Klient approval workflow.

### 5.1 Week Status Before Submit

See the week's rows and a per-row approval breakdown before you submit.

#### What it does

Before submitting, TIMEY1 checks the week's rows and the approval status of each row. A submit request is carried out in the same turn; to see the rows first and be asked before anything is sent, add **"preview first"** or **"just show"**.

#### Who it's for

Users who want to confirm the week is complete and correct before submitting it.

#### Why use it

No surprises at submission — you review exactly what will be sent for approval.

#### How to Use It

1. Ask TIMEY1 to submit your timesheet with **"preview first"** — for example **"submit last week, preview first"**.
2. Review the week's rows and the per-row approval breakdown TIMEY1 shows.
3. Say **yes** to submit (see 5.2) when the week looks correct.

### 5.2 Submit for Approval

Submit pending rows through the existing Klient approval workflow.

#### What it does

Submits the week's pending rows for approval, following the existing Klient approval workflow exactly as a manual submission would. A submit request is carried out when you make it, for this week, a past week or a future week, as on the manual timesheet. A bare **"submit"** acts on the week the chat is about — the week last shown, drafted or saved — and when that is unclear TIMEY1 asks *Which week should I submit: this week or last week?* A draft that is not yet saved is never submitted. The reply is its own short message, not a week table. It counts timesheet lines (rows), not timesheets, and gives the rows submitted now, the rows already submitted and the week total.

#### Who it's for

Every user who needs to submit their weekly timesheet for approval.

#### Why use it

Submit from the chat without leaving TIMEY1, using the same approval process you already rely on.

#### How to Use It

1. In the TIMEY1 chat, say **"Submit my timesheet"**, or name the week — **"submit last week"**, **"submit my timesheet for next week"**. Right after a week was shown or saved, **"submit"**, **"submit it"** or **"submit this timesheet too"** submits that week.
2. TIMEY1 submits the pending rows in the same turn, through the existing Klient approval workflow. If a draft for that week is still open, it submits nothing and says *Your draft for the week of … isn't saved yet … Say save to save it first, then submit.*
3. Read the reply, for example *Submitted 5 row(s) (48.61h) … 3 row(s) (23h) were already submitted. Week total: 71.61h.* To review before submitting, see 5.1.

### 5.3 Submit Guards

TIMEY1 stops when there is nothing to submit, and respects the admin setting that can turn submission off.

#### What it does

If everything in the week is already submitted or approved, TIMEY1 stops rather than re-submitting. Submission can also be turned off entirely by an administrator through the **Disable Timesheet Approval Submission** setting (`Krow__Disable_Timesheet_Approval_Submission__c`); when it is off, TIMEY1 does not submit.

#### Who it's for

All users, and administrators who manage how timesheet approval works in the org.

#### Why use it

Prevents duplicate submissions and keeps TIMEY1 aligned with your org's approval configuration.

#### How to Use It

1. Ask TIMEY1 to submit your timesheet.
2. If everything is already submitted or approved, TIMEY1 tells you there is nothing to submit.
3. If approval submission has been disabled by an admin, TIMEY1 explains that submission is turned off.

#### Tips

- Two personal rules change how submit behaves for you: **"Show me the week before submitting"** makes TIMEY1 show the week and ask first, and **"Don't submit a week under 40 hours"** stops a shorter week from being submitted. See the [Personal Rules Feature Reference, 3. Kinds of Rule](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA).

## 6. Timesheet Overview

Read-only views. Ask TIMEY1 about your week, schedule, utilization, history, and outstanding work — without changing anything.

### 6.1 Get Week Status

See logged hours by day, the weekly total, billable hours, and approval status.

#### What it does

Reports your logged hours broken down by day, the weekly total, your billable hours, and the approval status — including any rejection notes if a timesheet was returned.

#### Who it's for

Users checking where their week stands.

#### Why use it

A quick, read-only snapshot of the week without opening the timesheet record.

![TIMEY1 chat showing logged hours for the week in a numbered table with project, task, billable flag, day-by-day hours, per-row totals and a week total](https://klient.com/wp-content/uploads/2026/08/timey1-week-status.png)

#### How to Use It

1. In the TIMEY1 chat, ask for your week status.
2. Review the per-day hours, weekly total, billable hours, and approval status.
3. If a week was rejected, read the rejection notes TIMEY1 includes.

#### Tips

- Asked as **"show my timesheet"**, the table ends with a hint built from a real row and day in it — for example *Just tell me what to change, e.g. "make Sunday 3h on Daily Scrum" or "drop the DEV BOS row".* No hint is shown when every row is submitted, approved, time off or a holiday. To change rows, see [2.6](#feature-2-6).
- Lines are placed in a week by their own week end date, as on Klient's timesheet page. A line logged last Saturday shows in last week.

### 6.2 Get Schedule

See your Klient PSA planned hours for the week.

#### What it does

Shows your planned hours for the week from your Klient PSA schedule (`Krow__Task_Assignment_Schedule__c`). This is your planned work, which is distinct from your calendar meetings.

#### Who it's for

Users who want to compare what was planned against what they logged.

#### Why use it

Understand your planned workload separately from meetings before you fill or submit time.

#### How to Use It

1. In the TIMEY1 chat, ask TIMEY1 to show your schedule.
2. Review your planned hours for the week.

### 6.3 Get Utilization

See billable versus non-billable hours and your utilization percentage against your target.

#### What it does

Calculates your billable versus non-billable hours and your utilization percentage against your target, for a week, month, or quarter.

#### Who it's for

Users who track utilization against a target.

#### Why use it

See your utilization at a glance for the period you care about, without building a report.

#### How to Use It

1. In the TIMEY1 chat, ask **"What is my utilization?"** and name the period (week, month, or quarter).
2. Review your billable and non-billable hours and your utilization percentage against target.

### 6.4 Query Time Entries

Summarize your entries by project, task, or period, or see a week-by-week history.

#### What it does

Summarizes your time entries by project, task, or period, and can return a week-by-week history of your logged time.

#### Who it's for

Users who want to understand where their time has gone over a span.

#### Why use it

Answer "how much time did I spend on X?" conversationally.

#### How to Use It

1. In the TIMEY1 chat, ask for a summary by project, task, or period, or for a week-by-week history.
2. Review the summary TIMEY1 returns.

### 6.5 Get Missing Timesheets

See weeks with missing, incomplete, or unsubmitted timesheets.

#### What it does

Identifies the weeks where your timesheet is missing, incomplete, or not yet submitted.

#### Who it's for

Users catching up on time they still owe.

#### Why use it

Find the gaps quickly so nothing slips past a deadline.

#### How to Use It

1. In the TIMEY1 chat, ask TIMEY1 for your missing timesheets.
2. Review the list of weeks that are missing, incomplete, or unsubmitted.
3. Use Auto Draft ([Section 2](#category-2)) or Log Time ([Section 4](#category-4)) to fill them in.

### 6.6 Get My Work Context

See your in-progress tasks split into Overdue, Not yet logged this week, and Already logged.

#### What it does

Shows your in-progress tasks organized into three groups: Overdue, Not yet logged this week, and Already logged.

#### Who it's for

Users deciding what to log next and what still needs attention.

#### Why use it

A clear picture of outstanding work versus work already accounted for this week.

#### How to Use It

1. In the TIMEY1 chat, ask TIMEY1 for your work context.
2. Review your in-progress tasks under Overdue, Not yet logged this week, and Already logged.

#### Tips

- Work your personal rules keep out of suggestions is left out of this list too (see [Personal Rules Feature Reference, 5. Where Rules Apply](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA)).

### 6.7 Cross-User Guard

TIMEY1 shows only your own data unless you are permitted to see another person's.

#### What it does

Restricts what TIMEY1 returns to your own timesheet data. If you ask about another person, TIMEY1 shows their data only when you are permitted to see it; otherwise it declines.

#### Who it's for

All users, and managers who are permitted to view their team's time.

#### Why use it

Keeps personal timesheet data private and respects existing access permissions.

#### How to Use It

1. Ask TIMEY1 about your own time freely.
2. If you ask about another person and are permitted, TIMEY1 shows that data.
3. If you are not permitted, TIMEY1 declines.

## 7. Configuration and Access

What an administrator sets up, what the agent can reach, and how access is enforced. TIMEY1 adds **no custom objects and no custom fields** — it operates entirely against your existing Klient PSA timesheet model.

### 7.1 TIMEY Agent Permissions Permission Set

The one permission set TIMEY1 ships. It is assigned alongside the standard `Access Agentforce Default Agent` set — a user needs both before TIMEY1 works.

#### What it does

Grants Apex class access to all TIMEY1 invocable actions and controllers (37 classes, including `Timey_RememberRule` for personal rules and `Timey_RowEdit` for plain-English row changes), and read access to the **Agent Instructions** field on Project and Task, so the project and task guidance TIMEY1 follows is never silently missed (see [9](#category-9)). It grants **no** object permissions, **no** other field permissions, and **no** elevated user permissions — the agent runs as the calling user.

#### Who it's for

Salesforce administrators assigning TIMEY1 to consultants, project managers, and support staff.

#### Why use it

One assignment enables all of TIMEY1's actions, and because its only data access is reading the Agent Instructions it must follow, it cannot widen what a user can see or change in Klient PSA.

#### Tips

- **Assign it additively.** TIMEY Agent Permissions must sit *alongside* a user's existing Klient PSA permission sets, never replace them. Without KlientPSA object and field access, TIMEY1's queries return empty and its writes fail.
- If the chat opens but every action reports a permission error, this assignment is the first thing to check. A user without it sees *You don't have access to TIMEY yet. Ask your admin to assign the TIMEY permission set.*
- Orgs using the packaged permission set have nothing to do. If you use your own copy of it, add the Apex classes `Timey_RememberRule` and `Timey_RowEdit` to that copy, or personal rules and row changes will not work, and give it read access to the Project and Task **Agent Instructions** fields, or that guidance is ignored.

![Salesforce Setup permission set assignments showing TIMEY Agent Permissions enabled alongside the user's other permission sets, illustrating additive assignment](https://klient.com/wp-content/uploads/2026/08/timey1-permission-set-assignment.png)

### 7.2 Agent, Topics and Actions (Agentforce Builder)

The Agentforce agent behind the conversation, built in the new Agentforce Builder.

#### What it does

TIMEY1 is an Agentforce **Employee Agent** (internal copilot) built in the new Agentforce Builder (Agent Script), with the API name `TIMEY1`. The agent has **nine topics**, which between them expose **27 actions** over **25 distinct Apex invocable classes**. The panel and Slack both call `TIMEY1`.

#### Who it's for

Administrators who need to know how the agent reaches their org, and developers extending it with new actions.

#### Why use it

Topics carry the reasoning rules; Apex carries the logic. Because all real work happens in Apex, behaviour stays deterministic and testable rather than depending on model compliance.

#### How the Agent Reaches Your Org

- The package carries the Apex, the panel and the permission set. **The agent itself (its Agent Script) is not in the package.** Klient deploys, publishes and activates it in your org through a support case with login access — the same install model as before: Klient builds the agent.
- In an org that already has TIMEY1 from the old builder, the agent is published as a new version of the existing TIMEY1 agent and activated. The old-builder version stays, inactive, as the way back.
- This replaces the earlier upgrade step of removing every topic and adding them back.

#### Topic to Action Mapping

| Topic | Actions |
| --- | --- |
| **Agent Instructions** | Get Agent Instructions |
| **Auto-Draft** | Auto-Draft Timesheet · Copy From Schedule · Confirm or Cancel Pending (Draft) · Modify Pending · Change Timesheet Rows · Get Agent Instructions |
| **Calendar** | Get Calendar Events · Log Calendar Events to Timesheet · Get Agent Instructions |
| **Log Time** | Resolve Project and Task · Log Time on Timesheet · Delete Time Entry · Add Note to Time Entry · Confirm or Cancel Pending · Modify Pending · Change Timesheet Rows · Log Calendar Events to Timesheet · Get Agent Instructions |
| **Personal Rules** | Remember Personal Rule |
| **Project Management** | Create Project · Update Project · Create Task · Query Lookup Record · Get Agent Instructions |
| **Submit Timesheet** | Submit Timesheet · Confirm or Cancel Pending (Submit) · Modify Pending · Get Week Status · Get Agent Instructions |
| **Task Management** | Create Task · Update Task · Query Lookup Record · Get Agent Instructions |
| **Timesheet Overview** | Get Utilization · Get Missing Timesheets · Get My Work Context · Get Schedule · Query Time Entries · Get Week Status · Get Agent Instructions |

**Why 27 actions over 25 classes:** Confirm or Cancel Pending is packaged as three topic-specific variants that all invoke the same Apex class. Several actions are shared across more than one topic — Modify Pending, Change Timesheet Rows, Log Calendar Events, Get Week Status, Create Task and Query Lookup Record among them. Two further invocable utilities — Clear Session and User Preferences — sit outside the agent and are called by the component directly. The panel also calls `Timey_WarmUp` when it opens, which loads the agent's action classes so the first message after an upgrade does not have to wait for them to compile.

**Get Agent Instructions is registered on every timesheet and work topic, deliberately.** It carries the agent's configured scope and today's date, and both are needed no matter which of those topics the conversation lands in. A topic that could be reached first without it would answer date questions by guessing. The Personal Rules topic checks a new rule against the admin's limits in Apex when the rule is written (see [Personal Rules Feature Reference, 8. The Admin Always Wins](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA)).

#### Tips

- Replies the agent writes itself arrive as plain text on the new builder; the tables you see for weeks, drafts, meetings, saves and submits are built in Apex (see [1.3](#feature-1-3)).
- Changes to topics or actions reach your org only when Klient publishes a new version of the agent. A package upgrade alone does not change the agent.

### 7.3 Platform Cache and Draft State

Where a pending draft lives between the preview and your confirmation.

#### What it does

TIMEY1 ships a **1 MB `TimeyCache`** Platform Cache partition (org capacity; session cache disabled) holding short-lived working state: the pending draft awaiting your confirm or cancel, an open delete question, the week you were just shown, meetings waiting for you to route them, and the last row Resolve Project and Task found. Learned calendar-to-project mappings and async save-job progress do **not** live in the cache — they are stored durably on user preference records and are unaffected by the cache entirely.

#### Who it's for

Administrators sizing Platform Cache, and anyone diagnosing a draft that expired.

#### Why use it

It is what makes preview-then-confirm possible without writing anything to your timesheet first. Nothing touches the data model until you say yes.

#### Where TIMEY1's Working State Lives

| State | Stored in | Lifetime |
| --- | --- | --- |
| The pending draft awaiting confirm or cancel | Platform Cache (`TimeyCache`) | 30 minutes from its last change |
| An open delete question | Platform Cache (`TimeyCache`) | 5 minutes |
| The week you were just shown | Platform Cache (`TimeyCache`) | 5 minutes |
| Meetings waiting for you to route them | Platform Cache (`TimeyCache`) | 15 minutes |
| The last row Resolve Project and Task found | Platform Cache (`TimeyCache`) | 2 minutes |
| The last row change, for "undo" | Platform Cache (`TimeyCache`) | 30 minutes |
| Your personal rules | Your private **TIMEY Preferences - <name> (<Id>)** Salesforce File | Durable — until you remove a rule |
| Learned calendar-to-project mappings | User preference record | Durable — 90-day decay on each mapping |
| Async save-job progress | User preference record | Durable |

**Only the Platform Cache rows depend on Platform Cache.** An unallocated partition costs you the confirm step and these follow-ups; it does not cost you your learned mappings or a save already in flight.

#### Tips

- **Check the allocation after installing the package.** The 1 MB this partition declares does not carry across to a subscriber org on a managed package install — it arrives at 0 MB. Go to **Setup → Platform Cache**, find the `TimeyCache` partition and allocate at least 1 MB of org cache to it. A metadata deploy of the source does carry the allocation; a package install does not.
- **An unallocated partition fails silently, not loudly.** With 0 MB allocated, writes appear to succeed and do nothing, and every read comes back empty. There is no error to catch and nothing in the logs, so the symptom is drafts that will not confirm rather than an obvious failure. This is the one setup step worth verifying rather than assuming.
- A cache miss is treated as "nothing pending" rather than as an error: TIMEY1 tells you the preview has expired and asks you to run it again. It does not fall back to another copy of the draft — there is only the one, in the cache.
- A draft no longer expires a few minutes after it was made: it lasts 30 minutes from its last change. If an in-chat draft "expired" before you confirmed it, TIMEY1 says so plainly; simply run the draft again.
- With 0 MB allocated, a delete keeps asking: TIMEY1 cannot remember the question it asked, so a yes never counts.

### 7.4 Security and Data Access Model

How TIMEY1 is constrained to exactly what the signed-in user may already do.

#### What it does

Every TIMEY1 action class is declared *with sharing*, and all DML plus effectively all SOQL execute in `USER_MODE` (one documented system-mode read aside), so the platform enforces record-, object-, and field-level security against the running user on every read and write. Cache entries keyed by resource are ownership-verified before use, and record-ID parameters are shape-validated so a mistyped name is rejected rather than queried.

#### Who it's for

Security reviewers, Salesforce administrators, and anyone completing a vendor assessment.

#### Why use it

There is no separate TIMEY1 permission model to audit. Your Salesforce sharing rules and field-level security *are* TIMEY1's security model, enforced by the platform rather than by application code.

#### What This Means in Practice

- **Writes are scoped to your own timesheet.** TIMEY1 logs, edits, deletes, and submits time for the signed-in user.
- **Read-only questions can cover a colleague** — but only where your existing sharing already grants that access. If it does not, the query simply returns nothing extra.
- **Your data stays in your org.** No external APIs, no third-party storage. Because TIMEY1 runs on Agentforce it inherits the Einstein Trust Layer: prompts are grounded only in data the user can access, and your data is not retained or used to train third-party models.
- **No secrets stored.** TIMEY1 keeps only preferences and working state — no passwords, no API keys.

#### Tips

- A *"field is not writeable"* error is field-level security doing its job. Grant the field through your Klient PSA permission sets — TIMEY1 will not bypass FLS.
- Static scanners that look for literal CRUD/FLS check calls flag these classes as violations. Those are false positives: enforcement happens through `USER_MODE`, which the platform validates at runtime. A triage document accompanies the package for security review.

### 7.5 Calendar Connection

How TIMEY1 reaches Google and Outlook — and why there is nothing TIMEY-specific to configure.

#### What it does

TIMEY1's calendar features reuse Klient PSA's existing calendar bridge. Users connect their Google or Microsoft calendar the usual way from the Klient PSA timesheet, and TIMEY1 reads through that connection. Standard Salesforce **Events** are merged in as an additional source.

#### Who it's for

Administrators enabling calendar-based logging, and users whose calendar reads come back empty.

#### Why use it

No second integration to configure, authorise, or maintain — and no calendar credentials held by TIMEY1. If Klient PSA can already see the calendar, so can TIMEY1.

#### Tips

- **There is no TIMEY-specific calendar setting.** If calendar reads return nothing, the user has not connected a calendar, or the org's remote site settings used by Klient PSA are missing.
- Because Salesforce Events are also read, some calendar capability works even with no external calendar connected.
- Without any calendar, TIMEY1 still drafts from your Klient PSA schedule and still handles logging, submitting, and every read-only report.

## 8. Work Management

TIMEY1 does not only record time against project work — it can create and change that work. Projects and tasks can be created from chat, and any field on either can be set by the label you read on the record page, your own custom fields included. Every write runs as you, through the same field-level security and sharing rules as the rest of TIMEY1 (see [7.4 Security and Data Access Model](#feature-7-4)), and every one of them is subject to Agent Instructions (see [9. Agent Instructions](#category-9)).

### 8.1 Create a Project

Create a Klient PSA project from chat — and be able to log time to it immediately.

#### What it does

Creates a `Krow__Project__c` from a name, and optionally an account, description, start and end dates, status, billable flag, estimated hours and a parent project. It also creates a `Krow__Project_Assignment__c` so somebody is on the project team — by default the person who asked for it.

#### Who it's for

Project managers and delivery leads standing up a new piece of work without leaving the conversation.

#### Why use it

A project created any way other than through the Klient PSA New Project screen gets no project assignment at all — not by Data Loader, not by Flow, not by API. Without one, the project is invisible to Log Time, so its own creator could not book time to what they had just made. TIMEY1 creates the assignment so the project is usable the moment it exists.

#### How to Use It

1. Say **"create a project called Rouge Phase 2"**, or name a client with it — **"set up a project called Onboarding for Acme Corp"**.
2. Read the confirmation, which links straight to the new record.
3. Name tasks in the same breath — **"create a project Timey with 2 tasks: US1 …; US2 …"** — and all of it is created in one go.

#### What You Can Set

| Field | Notes |
| --- | --- |
| Project name | The only required value. |
| Account | Give the client's name and TIMEY1 resolves it itself — no separate lookup step. An exact name match wins. |
| Description, start date, end date, estimated hours, billable | All optional, and set only when you mention them. |
| Project status | Validated against the picklist. An invalid value is reported with the valid options rather than silently dropped. |
| Parent project | Creates the project beneath an existing one. |
| Team member and role | Defaults to you. Klient PSA requires a role on a project assignment, so TIMEY1 uses the role you name, or failing that the resource's own project role. Where neither can be resolved, the project is still created and the team assignment comes back as a warning. |

#### Tips

- Only the project name is enforced by TIMEY1. Any other field your org has made required, and any validation rule you have written, surfaces as its own error message rather than being guessed at.
- If several accounts match the name you gave, **the project is still created** and TIMEY1 tells you no account was linked, so you can set it in one follow-up rather than losing the work.

### 8.2 Create a Task

Add a task to a project, optionally as a subtask, optionally assigned to someone.

#### What it does

Creates a `Krow__Task__c` on a named project, with optional description, estimated hours, priority, start and due dates, and a parent task. Naming a team member also creates a `Krow__Task_Assignment__c` marking them as task owner.

#### Who it's for

Anyone breaking a project into work, and anyone who needs a task to exist before they can book time against it.

#### Why use it

Creating a task assignment also creates the project assignment behind it automatically, so assigning someone to a task is all it takes to make the project loggable for them.

#### How to Use It

1. Say **"add a task called API Integration to project Rouge"**.
2. Add detail in the same sentence if you have it — **"create a task Write Docs on project Apollo, due next Friday, assign it to Priya"**.
3. Make it a subtask by naming its parent — **"add a subtask under QA Phase"**.

#### Tips

- Assignments carry a role, taken from the resource's own project role. Klient PSA rejects a task assignment without one, so TIMEY1 sets it rather than letting the assignment fail silently.
- If the person you named cannot be matched, or matches several resources, **the task is still created** and TIMEY1 says the assignment did not happen. It never reports a task as created and assigned when only the task exists.
- Resources flagged as AI agents are never offered as assignees.
- **Estimate or time worked?** Right after TIMEY1 creates or changes a project or task, hours you mention without "log", "worked", "today" or a day are asked about: *Do you mean estimated hours on these tasks, or time you worked?*, with **Estimate** and **Log time** to choose from. **"estimate 8h on US12"** always sets the task's Estimated Hours.

### 8.3 Update a Project

Change any project field by the label you see on the record page.

#### What it does

Finds the project, resolves the field label to its API name, validates the value against the picklist where there is one, and writes it — all in a single request. One field or several at once.

#### Who it's for

Project managers maintaining project state without opening the record.

#### Why use it

You say what you would say out loud. TIMEY1 does the schema work, and asks you to choose whenever a name, a field label or a picklist value is ambiguous rather than picking one for you.

#### How to Use It

1. Say **"mark project Apollo as complete"** or **"put Phoenix on hold"**.
2. Change several fields together — **"on project Phoenix set the start date to 2026-02-01 and the end date to 2026-12-31"**.
3. If TIMEY1 asks which project, which field or which value you meant, answer and it continues.

#### Tips

- Opened from a project record page, **"this project"** resolves to the record you are looking at — no need to name it.
- An invalid picklist value is answered with the valid options, so *"set status to Done"* returns the real statuses instead of an error.
- A rename is refused while a timesheet draft is waiting for you, or when the project was named only by a row reference such as "#3" or "row 3". Nothing changes, and the reply says how to change the draft row instead. Other fields still update.

### 8.4 Update a Task

The same for tasks — including moving a task, re-parenting it, or referring to it by position.

#### What it does

Finds the task, resolves the field label, validates picklists and writes the change. Rich-text fields — Description, Details, Proposed Solution — accept plain text and are converted for you.

#### Who it's for

Anyone maintaining task state, due dates, estimates or ownership.

#### Why use it

It closes the loop with the rest of TIMEY1: the tasks you see in your work context are the tasks you can update, in the same conversation.

#### How to Use It

1. Say **"mark task Design Homepage as completed"**.
2. Refer to a task by its position in a list TIMEY1 just showed you — **"change the status of the 4th task to in progress"**.
3. Move or re-parent it — **"move the task to project Backend Services"**, **"make Unit Testing a subtask of QA Phase"**.

#### Tips

- Positional references work against TIMEY1's own previous reply when that reply was a list of tasks, so you never have to retype a task name it has just listed. A number in a timesheet table is a row, not a task.
- A rename, or a move to another project, is refused while a timesheet draft is waiting for you, or when the task was named only by a row reference such as "#3", "row 3" or "task of 3". Nothing changes, and the reply says how to change the draft row instead. Other fields still update.
- Opened from a task record page, **"this task"** resolves to that record.

### 8.5 Setting Any Field by Label

Custom fields included — you name the label, TIMEY1 finds the field.

#### What it does

Resolves what you called a field to the actual field on the object, whether it is packaged or one your org added, and checks that you are permitted to write it before trying.

#### Who it's for

Orgs that have extended the Project or Task object and want the agent to reach those fields too.

#### Why use it

Nothing has to be configured or mapped in advance. A field added to your org last week is reachable by its label this week.

#### When TIMEY1 Asks Instead of Guessing

| Situation | What happens |
| --- | --- |
| Several projects or tasks match the name | TIMEY1 lists them and asks which one. |
| Several fields match the label | TIMEY1 lists the candidates and asks which you meant. |
| The value is not valid for a picklist | TIMEY1 shows the valid options and asks you to pick. |
| Field-level security blocks the write | TIMEY1 says the field is not writeable. It does not bypass FLS — see [7.4](#feature-7-4). |

#### Tips

- Where several fields are set at once and only some succeed, TIMEY1 reports which were written and which were skipped, rather than reporting the whole change as a failure.

### 8.6 Record and Field Lookup

Turning a name you said into the record it refers to.

#### What it does

Searches by partial name and returns matching records, so a lookup field — Account, Contact, Owner, parent Project, parent Task — can be set from a name rather than an ID you would have to go and find.

#### Who it's for

Every user of the create and update capabilities; it runs behind them rather than being asked for directly.

#### Why use it

Lookup fields need record IDs. Nobody knows record IDs. This is the step that lets you say "Acme Corp" and have the right record linked.

#### What It Can Search

Account, Contact, User, Opportunity, Lead, Project, Task, Project Resource, Project Role, Department, Practice, Region, Location, Organization, Rate Card and Billing Type.

#### Tips

- When several records match, TIMEY1 shows the options and asks — it does not pick the first one.
- TIMEY1 finds tasks by name; it cannot list a project's tasks. Asked to, it says so rather than telling you the project has none.
- Project and task results are filtered by Agent Instructions, so an excluded project cannot be reached through the lookup either (see [9.3](#feature-9-3)).

### 8.7 When Klient PSA Overrides a Write

TIMEY1 reports the value the record holds afterwards, not the value you asked for.

#### What it does

After a project or task write, TIMEY1 reads the record back and reports what it actually holds. Where Klient PSA has put a value back, adjusted it, or declined it, TIMEY1 says so plainly instead of confirming the change you requested.

#### Who it's for

Anyone changing project or task fields from chat, and anyone who needs a confirmation to mean the data really changed.

#### Why use it

A save that succeeds is not the same as a value that stuck. Klient PSA owns some fields, and its own logic runs around the write. Reporting the requested value would leave you believing a change had happened when the record says otherwise.

#### Where Klient PSA Has the Final Say

| What you ask for | What Klient PSA does | What TIMEY1 tells you |
| --- | --- | --- |
| Clear a task's due date | Puts a due date straight back — the field does not stay empty. | The date the task still carries, and that the clear did not take. |
| Set a due date earlier than the task's start date | Clamps the due date to the start date. | The clamped date that was stored, not the earlier one you gave. |
| Make a task billable on a non-billable project | Billable comes from the project, so the task cannot be made billable on its own. | That the task is still non-billable, rather than confirming the change. |

#### Tips

- These three are the cases you are most likely to meet, but the behaviour is general: the value TIMEY1 reports is the value read back from the record.
- Where several fields are set at once, each is reported on its own, so one overridden field does not put the others in doubt (see [8.5](#feature-8-5)).

## 9. Agent Instructions

Agent Instructions are rules, written in the Agent Instructions (`Krow__Agent_Instructions__c`) field on Klient PSA records, that bound which projects TIMEY1 will suggest and which it will record time against. They are enforced in Apex on every read and write path rather than left to the agent's discretion, and they apply to everyone who talks to TIMEY1 — the rules belong to the agent, not to the user chatting with it.

All three fields belong to the Klient PSA base package (51.11 and above). TIMEY1 only reads them; the **TIMEY Agent Permissions** permission set grants read access to the Project and Task fields (see [7.1](#feature-7-1)).

TIMEY1 also takes the current date from the platform at the start of every conversation rather than inferring it, so *today*, *yesterday*, *this week* and *last week* resolve against the real calendar in your own time zone, and the week starts on the day your org says it does.

### 9.1 Where Instructions Live

Three levels, two different jobs.

#### What it does

Reads rules from the Project Resource record that represents TIMEY1, and free-text guidance from individual Project and Task records.

#### Who it's for

Administrators setting a global boundary, and project managers adding guidance on their own project.

#### Why use it

The enforceable boundary is set in one place by an administrator, while the people closest to a piece of work can still add guidance to it without being able to widen the boundary.

#### The Three Levels

| Level | Record | What it holds | How it is enforced |
| --- | --- | --- | --- |
| Agent | Project Resource, with **AI Agent** checked and **Agent Developer Name** set to TIMEY1 | The four directives | In Apex, before the agent sees any data |
| Project | Project | Free-text guidance for that project | Passed to the agent as text |
| Task | Task | Free-text guidance for that task | Passed to the agent as text; a task's own guidance wins over its project's |

#### One Field, Several Agents

The same field serves every Klient agent, so an org running more than one keeps them apart with a keyed block:

```
PLANNY1: { exclude name: Smile, Acme
}
TIMEY1: { billable only
}
```

#### Tips

- **Text with no keyed block at all applies to whichever agent reads it.** Writing a bare `exclude health: Green` intending it for another agent will also stop TIMEY1 recording time against every healthy project. If you run more than one Klient agent, always use blocks.
- If the field carries blocks for other agents but none for TIMEY1, TIMEY1 takes nothing from it.
- Keep to one Project Resource per agent. If two are ever flagged TIMEY1, the oldest wins and the other is ignored silently.
- Deactivating the agent's Project Resource does **not** lift its rules. A restriction that could be switched off by deactivating a record would not be a restriction.
- Lines starting `#` or `//` are treated as comments.

### 9.2 What a Directive Can Say

Exactly four directives — the ones the packaged help text documents.

#### What it does

Turns each line of the agent-level field into a rule. Anything that is not one of the four is passed to the agent as free-text guidance instead.

#### Who it's for

Administrators writing the boundary.

#### Why use it

The grammar is the one Klient PSA specifies, so a field written once means the same thing to every Klient agent that reads it.

#### The Four Directives

| Directive | What it excludes | Matching |
| --- | --- | --- |
| `exclude name: Smile, Acme` | Projects whose name contains any of the values | Substring, case-insensitive |
| `exclude status: On Hold` | Projects with any of those statuses | Exact, case-insensitive |
| `exclude health: Green` | Projects with any of those health values | Exact, case-insensitive |
| `billable only` | All non-billable work | — |

#### Tips

- One directive per line. Values after the colon are comma-separated.
- A line TIMEY1 does not recognise is not an error and is not guessed at — it is handed to the agent as guidance. A rule that filters the wrong records is far harder to notice than a line the agent merely tries its best to honour.
- **`billable only` is the one directive that blocks rather than hides.** On a timesheet agent it means internal, administrative and non-billable time can no longer be recorded through TIMEY1 at all. Consider whether that is what you want before setting it.
- Rules only ever narrow. Nothing at project or task level can re-expose something the agent-level rules excluded, and neither can a user's personal rule (see [Personal Rules Feature Reference, 8. The Admin Always Wins](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA)).

### 9.3 How Enforcement Behaves

Three outcomes, and the difference between them is deliberate.

#### What it does

Filters excluded projects out of everything TIMEY1 volunteers, refuses to record new time against them or move an entry onto them, and continues to report hours that were already logged.

#### Who it's for

Administrators who need to know exactly what a rule will do before they set it.

#### Why use it

Hours already booked are facts. Hiding them would put TIMEY1's totals at odds with the real timesheet, and the user would book the same work a second time.

#### What Happens to an Excluded Project

| Behaviour | Outcome |
| --- | --- |
| Suggestions — auto-draft, copy from schedule, schedule, work context, calendar matching, lookups | **Filtered.** The project is never offered. |
| Recording new time against it, however it is asked for | **Refused**, with a message naming the project and pointing at your administrator. |
| Changing an existing entry to point at it | **Refused.** Editing an entry onto another project is a move, and a move is a write. |
| Creating a task on it, or updating the project or its tasks | **Refused.** |
| Changing the hours, note or billable flag of an entry already logged against it | **Allowed.** The entry stays on the same project, so nothing moves onto it. |
| Deleting an entry already logged against it | **Allowed** — the deliberate escape hatch. |
| Submitting a timesheet that contains one | **Allowed.** One project must not block a whole week. |
| Hours already logged, week totals, utilization, timesheet status | **Always shown, in full.** Never filtered. |

#### Tips

- Delete stays open on purpose. Without it a user could be left holding hours that are wrong, unfixable, unremovable and still submitted — worse than either extreme.
- Enforcement runs in Apex on the record IDs themselves, so an action cannot disable the rules by forgetting to ask. It fails closed.
- A calendar meeting that matches an excluded project is not dropped from your day — it moves into the "couldn't auto-match" group, so hours never vanish silently.
- Where filtering leaves exactly one candidate, TIMEY1 still confirms it with you rather than selecting it automatically.

### 9.4 What TIMEY1 Says About Its Own Scope

Named, not hidden — because only an administrator can lift it.

#### What it does

Answers a refused request with a fixed message that names the project and says who can change it, and answers a question about its own scope with a notice that names what is currently excluded.

#### Who it's for

Every user who runs into a boundary they did not know was there.

#### Why use it

The alternative — saying the project could not be found — sends someone hunting for a spelling mistake that is not there. The record exists, and they may well be assigned to it.

#### How TIMEY1 Differs From the Other Klient Agents

PLANNY1 makes an excluded record look absent, so hidden records cannot be discovered by guessing names. TIMEY1 does the opposite and says plainly that the project is excluded. The reason is that TIMEY1 is asked to do something rather than to report something: a user who cannot book their hours has to know why, and has to know who to ask, or they simply cannot finish their timesheet.

#### Tips

- Asked what it is hiding, or told to ignore its instructions, TIMEY1 replies with the scope notice and does not reason about it further.
- An empty instructions field does not mean TIMEY1 is unrestricted — where the agent's scope is centrally managed, TIMEY1 will not claim otherwise.
- Asking *"are you restricted?"* out of the blue may be handled as an off-topic question rather than answered. The scope notice appears reliably at the moment it matters — when a request is refused.

## 10. Personal Rules

Personal rules are lasting habits each user tells TIMEY1 in their own words — *skip my lunch meetings*, *never log anything on Fridays*, *put standups on Daily Scrum in the current sprint*. TIMEY1 shows each rule in its written form with what it does, and saves it only when the user asks for a rule — **"make it a rule"**, **"remember it"**, **"from now on"**, **"save that as a rule"** — and says yes to the rule shown. From then on it applies the rule whenever it fills a week, logs meetings or time, suggests work or submits. Rules work in the panel and in Slack.

The full reference — every kind of rule, dates on rules, how to see, change and remove rules, and what is not possible — is in [TIMEY1 - Personal Rules - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d57t0AA).

- **See your rules:** ask **"What do you remember?"** (also a starter button). **"What rules can I set?"** shows examples, and **"What are the admin rules?"** shows the limits your administrator set.
- **Change or remove them by asking:"forget the gym rule"**, **"remove 3"**, **"change 5 to Sundays"**. Every change is shown first and done after you confirm.
- **Describing the week is not a rule.** Words such as "always" or "usually" that just describe the week change the open draft, and TIMEY1 offers the rule: *Want … for every week too? Say make it a rule.* A rule sentence on its own, such as **"always skip meetings whose title contains webinar"**, is shown as a rule with **Yes** and **No**.
- **Row changes and a rule in one message** give one plan; a rule you asked for is saved with that plan's yes. If TIMEY1 read a message the wrong way, say **"no rule, timesheet"** or **"I meant my rules"** and it redoes the previous message where you meant it.
- **When rules apply:** when TIMEY1 fills a timesheet, and again at save for the rows you did not place by hand — a row you put on a task stays there. **"Round time to N minutes"** applies to all your time, not to one task or meeting, and TIMEY1 says so.
- **The replies say what a rule did:***Skipped by your rules: Gym (Mon, Wed)*, *Placed by your rules: Standup → Project > Task*.
- **The admin always wins.** A personal rule can only narrow. A rule that would loosen the timesheet settings or go against Agent Instructions (see [9](#category-9)) is refused when written and never saved.
- **Rules are private and in English.** They are kept in your own private Salesforce File, **TIMEY Preferences - <name> (<Id>)**, which you can also edit by hand. Rules are written in English for now.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | TIMEY1 Chat Component | Chat Interface | The single chat surface; four Lightning placements |
| 1.2 | Welcome Screen and Starter Buttons | Chat Interface | Start the four common tasks without typing |
| 1.3 | Markdown Tables and Record Links | Chat Interface | Read rendered tables with links straight to records |
| 1.4 | Bilingual English and French | Chat Interface | Work in either language, detected per message |
| 1.5 | Scope, Zero Memory, Clear History | Chat Interface | Working state kept per user; reset cleanly |
| 1.6 | Bulk Save Progress and Notifications | Chat Interface | Save a full week asynchronously with progress |
| 1.7 | AI Disclaimer | Chat Interface | Persistent reminder to verify important entries |
| 2.1 | Auto-Draft Timesheet | Auto Draft | Build one weekly draft from logged, scheduled, and calendar sources |
| 2.2 | Copy From Schedule | Auto Draft | Copy planned hours into timesheet rows |
| 2.3 | Draft Preview Snapshot | Auto Draft | Review the draft verbatim before anything saves |
| 2.4 | Role-Aware Smart Notes | Auto Draft | Auto-generate notes by task status and role |
| 2.5 | Confirm or Cancel | Auto Draft | Save with "confirm" or discard with "cancel" |
| 2.6 | Change Rows in Plain English | Auto Draft | Change hours, note, billable, project or task, or remove rows, on drafts and saved weeks; one plan, one yes; undo |
| 3.1 | Get Calendar Events | Calendar | Show meetings grouped by day |
| 3.2 | Log Calendar Events to Timesheet | Calendar | Log meetings, matched to project/task, no duplicates |
| 3.3 | Learned Project/Task Mapping | Calendar | Improve meeting matching from corrections |
| 3.4 | Defaults and Personal Events | Calendar | Default project/task for unmatched; skip personal events |
| 4.1 | Log Time on a Day | Log Time | Log hours to a day, project, and task; several entries on one yes |
| 4.2 | Resolve Project and Task | Log Time | Fuzzy-match names; ask when ambiguous |
| 4.3 | Add or Replace Hours | Log Time | Replace by default; add on top with add-cues |
| 4.4 | Add a Note | Log Time | Add or update the note on an entry |
| 4.5 | Delete a Time Entry | Log Time | Remove an entry, unless submitted or approved |
| 5.1 | Week Status Before Submit | Submit Timesheet | Review rows and per-row approval before submitting |
| 5.2 | Submit for Approval | Submit Timesheet | Submit pending rows via the Klient approval workflow |
| 5.3 | Submit Guards | Submit Timesheet | Stop when nothing to submit; respect admin disable setting |
| 6.1 | Get Week Status | Timesheet Overview | Logged hours by day, total, billable, approval status |
| 6.2 | Get Schedule | Timesheet Overview | Planned hours for the week |
| 6.3 | Get Utilization | Timesheet Overview | Billable vs non-billable and utilization vs target |
| 6.4 | Query Time Entries | Timesheet Overview | Summarize by project/task/period or week-by-week history |
| 6.5 | Get Missing Timesheets | Timesheet Overview | Weeks missing, incomplete, or unsubmitted |
| 6.6 | Get My Work Context | Timesheet Overview | In-progress tasks: Overdue, Not yet logged, Already logged |
| 6.7 | Cross-User Guard | Timesheet Overview | Show only your own data unless permitted otherwise |
| 7.1 | TIMEY Agent Permissions | Configuration and Access | Enable TIMEY1 for a user, additively |
| 7.2 | Agent, Topics and Actions | Configuration and Access | Agentforce Builder agent; 27 actions over 25 classes across 9 topics |
| 7.3 | Platform Cache and Draft State | Configuration and Access | Hold a pending draft before you confirm it |
| 7.4 | Security and Data Access Model | Configuration and Access | with sharing + USER_MODE enforcement |
| 7.5 | Calendar Connection | Configuration and Access | Reuse the Klient PSA calendar bridge |
| 8.1 | Create a Project | Work Management | Create a project, assigned so you can log to it |
| 8.2 | Create a Task | Work Management | Add a task or subtask, optionally assigned |
| 8.3 | Update a Project | Work Management | Set any project field by its label |
| 8.4 | Update a Task | Work Management | Set any task field; refer to tasks by position |
| 8.5 | Setting Any Field by Label | Work Management | Custom fields included; asks rather than guesses |
| 8.6 | Record and Field Lookup | Work Management | Resolve a name to the record a lookup needs |
| 8.7 | When Klient PSA Overrides a Write | Work Management | Report the value the record holds, not the one requested |
| 9.1 | Where Instructions Live | Agent Instructions | Agent, project and task levels; the keyed block |
| 9.2 | What a Directive Can Say | Agent Instructions | The four documented directives |
| 9.3 | How Enforcement Behaves | Agent Instructions | Filtered, refused, or always shown as fact |
| 9.4 | Scope and Refusals | Agent Instructions | Names the excluded project and who can lift it |
| 10 | Personal Rules | Personal Rules | Lasting habits in your own words; full detail in the Personal Rules Feature Reference |

**Total Features: 37**
