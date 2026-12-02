---
title: "TIMEY1: AI Timesheet Assistant for Salesforce"
type: "Feature Spotlight"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATaDKAW"
keywords: "Salesforce Timesheet, AI Timesheet Assistant"
---

# TIMEY1: AI Timesheet Assistant for Salesforce

> Timey is an AI timesheet assistant in Klient PSA, built on Salesforce Agentforce, that drafts your week from your schedule, calendar, and logged time for you to review and submit — and creates and updates the project wor

*Feature Spotlight · [TIMEY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATaDKAW)*

---

Klient Feature Spotlight

# TIMEY1: Your Timesheet, Filled Before You Think About It

Stop rebuilding your week from memory on Friday afternoon. TIMEY1 drafts your timesheet from your Klient PSA schedule and your connected calendar, shows you every line with its source, and saves nothing until you say yes. Powered by Agentforce.

Published on August 2026

The hours are real. The work happened. You sat in the meeting, you shipped the fix, you took the client call. And then Friday at 4 PM you open an empty timesheet grid and try to remember what Tuesday was.

What you can't remember, you don't bill. Not because anyone is cutting corners. It's because reconstructing a week from memory is a genuinely bad way to capture data, and it's the method most consultants are still using. The information needed to fill that grid accurately is already sitting in Salesforce: the projects you're assigned to, the hours you were scheduled for, the meetings on your calendar, the time you already logged on Monday before you got busy.

TIMEY1 reads those sources and hands you a draft. Every line shows where it came from (scheduled hours, a calendar meeting, or time you'd already logged), so nothing is invented and nothing is counted twice. You edit what's wrong, drop what doesn't belong, and confirm. TIMEY1 is an Agentforce-native agent that runs entirely inside your Salesforce org, and it writes nothing to your timesheet until you explicitly approve it.

## Why It Matters

Unrecorded time is not a rounding error in professional services. It's the difference between a healthy margin and a bad quarter:

| 20% of billable hours are never recorded Delivered work that never reaches an invoice. | 68.9% average billable utilization Six points below the 75% optimal target. | 9.8% PS firm EBITDA in 2024 A historic low across the last five years. | 12.1% of the revenue target left on the table Firms hit 87.9% of plan on average. |
| --- | --- | --- | --- |

Sources: SPI Research PS Maturity Benchmark, Feb 2025 (utilization, EBITDA, revenue attainment). Unrecorded-hours figure: Tribes.ai research via Timely, 2023.

Every one of those numbers has the same root cause underneath it: time captured from memory, days after the fact. **TIMEY1 attacks the capture problem, not the discipline problem.**

## Nine Topics. Twenty-Five Actions. One Confirmation Gate.

All of it in the TIMEY1 chat: utility bar, Home page, app page, or a record page. Ask in plain language, in English or French. TIMEY1 routes to the right action.

| Auto Draft Fill My Timesheet Drafts your whole week from your PSA schedule and connected calendar, with role-aware notes written for each row. One preview, every source labelled. Change any row in plain English: "drop the lunch row", "make Thursday 6h". Several changes in one message come back as one plan and one yes, and "undo" takes back the last change. | Calendar Meetings to Timesheet Reads Google, Outlook, or Salesforce events and logs the ones you pick, skipping personal events and anything already on your timesheet. | Log Time Log, Fix, or Delete "Log 3h on Acme yesterday." Resolves the right project and task, adds or replaces hours, attaches a note, or removes an entry after a question that names the row and its dates. Several entries in one message are listed, a note is asked for each, and one yes logs them all. |
| --- | --- | --- |
| Submit Timesheet Submit for Approval Say "submit my timesheet" and the week the chat is about goes into your standard Klient approval workflow in one step, or say "preview first" to check it before it goes. If the week isn't clear, TIMEY1 asks which one. Guards stop a submit that shouldn't happen, including a draft that isn't saved yet. | Timesheet Overview · Read Only Status & Utilization Logged hours, planned schedule, billable vs. non-billable utilization against target, and which weeks you never submitted. Changes nothing. | Control Nothing Happens You Didn't Ask For **New time passes through a confirmation gate.** TIMEY1 stages the draft, shows you exactly what it will save, and waits: edit any row, drop rows, or cancel outright before a single record is written. Several changes become one plan: say yes, or pick "only 1" or "all but 2". Asking to delete an entry gets a question first. A submit, or a change to the hours, note or billable of a row already saved, happens when you ask, and the reply says exactly what changed. "Undo" takes back the last change. Moving or removing a saved row waits for your yes. Replies only say what actually happened. |
| Project & Task Management Create and Update Work "Create a project called Rouge Phase 2 with two tasks." Creates the work, puts you on the team so you can log to it immediately, and updates any field by the label you read on the record page, custom fields included. Mention hours right after creating a task and TIMEY1 asks whether you mean estimated hours or time you worked. | Agent Instructions Bound What It Can Touch Administrators set which projects TIMEY1 may suggest and log to. Enforced in Apex before the agent sees data, and hours you already logged stay visible in full, so your totals never disagree with your timesheet. | Personal Rules Teach It Your Habits Once "Never log anything on Fridays." Say it as a rule, or say "make it a rule" after a change, confirm it, and TIMEY1 applies it every time it fills your week, logs meetings or suggests work. A rule is saved only when you ask for one. Your rules stay private to you, and your administrator's settings always win. |

Beyond the draft

TIMEY1 doesn't just suggest. It writes, after you say yes.

A read-only assistant would still leave you doing the typing. TIMEY1 **creates, updates, and deletes real time entries and submits real timesheets**, but only when you ask: new time after you've seen the preview, a delete after you say yes, and only ever on your own timesheet. Change what you don't like in plain language and confirm when it's right.

Example · TIMEY1 chat · Friday 4:12 PM

YA

Yanick 4:12 PM

fill my timesheet

T1

TIMEY1 AI 4:12 PM

Draft ready: 12 rows, 37.5h across 4 projects. Nothing saved yet. Confirm?

YA

Yanick 4:13 PM

drop the Wednesday all-hands and make Thursday 6h

T1

TIMEY1 AI 4:13 PM

**Here's what I'll do. Nothing is changed yet:**
1. Remove the Wednesday all-hands row
2. Thursday: 6h
Say **yes** to do both, **no** for none, or pick, e.g. "only 1".

One yes for the plan, one to save. Ninety seconds, and the week is captured. No grid. No guessing.

## What Each Action Looks Like

Five examples of what TIMEY1 actually returns: the draft, the calendar sweep, a single correction, the submit, and the read-only check. Every data table below is rendered by Apex and echoed verbatim, so the numbers can't drift.

01

Auto Draft: the whole week, one row per project and task

TIMEY · Klient PSA Home page

Fill my timesheet

Here's what I see for the week. Logged is what you've already saved, Scheduled comes from your Task Assignment Schedule, Calendar comes from your meetings. Confirm to save the new entries, or tell me what to change.

![TIMEY1 chat showing a Fill my timesheet draft for the week of 30 Nov with three scheduled Northwind - CRM Rollout rows, a Daily Scrum calendar row, one Not matched meeting, a plain-English hint such as make Monday 3h on Data Migration, and the lines Hours by your rules and Skipped by your rules](https://klient.com/wp-content/uploads/2026/10/timey1-fill-my-timesheet-week-draft-rules.png)

One meeting (1h) couldn't be matched to a project or task, so it sits in the draft as a Not matched row:

#5 · Calendar · Not matched · Tue 1h · "Klient All Hands - Mid Quarter Celebration!"

Just tell me what to change, e.g. **"make Monday 3h on Data Migration"** or **"drop the Daily Scrum row"**.
Row 5 (Klient All Hands - Mid Quarter Celebration!) isn't matched to a task yet: tell me which task it goes on, e.g. **"put Klient All Hands - Mid Quarter Celebration! on Unplanned Meetings"**.

**Total: 36.25h** (new: 36.25h + existing: none)
+ 1h in not-matched meetings, not saved until you give them a task.

02

Calendar: see your meetings, then log the ones you want

TIMEY · Klient PSA Home page

show my meetings for today

Here are your 1 meeting(s) on Tuesday:

![TIMEY1 chat listing today's calendar meetings with day, time, duration and source, a total row, and next-step guidance offering to log just the meetings or fill the full timesheet, both with a preview first](https://klient.com/wp-content/uploads/2026/08/timey1-show-my-meetings.png)

**Next steps:**
• To log JUST these meetings → say **"log my meetings"**
• To fill your FULL timesheet (scheduled hours + meetings) → say **"fill my timesheet"**
Either way, Timey will show you a preview before saving anything.

save it in timesheet under Administration - Sprint Jaguar > Daily Scrum

TIMEY1 lists what it found, then tells you how to log it, and always previews before saving.

Administration - Sprint Jaguar · Daily Scrum · Tue 0.25h · *Source: Calendar* · **Total: 0.25h**

yes

**Saved 1 entry.**

Correct a wrong match once and TIMEY1 remembers it, and the remembered match follows your current sprint, so it never lands on one that has ended.

03

Log Time: one line, in the way you'd actually say it

TIMEY · Klient PSA Home page

log 1:30 on Timey Demo Project yesterday

Timey Demo Project has more than one task you're assigned to. Which one? Client Meeting · Design Review · Development

design review

**Saved.** 1.5h on Timey Demo Project > Design Review, Monday.

Hours can be "3h", "3.5", ":45", "1:30", or "1,5", passed through exactly as you type them. Say "add" to stack hours on top of what's there; the default is to replace. Ask in French and TIMEY1 answers in French.

04

Submit Timesheet: one request, one reply

TIMEY · Klient PSA Home page

Submit my timesheet

**Submitted 3 row(s) (9.75h) for approval for the week of 5/31/2026.**

Asking is the go-ahead: no second "are you sure?". With no week named, TIMEY1 submits the week the chat is about, the one it last showed, drafted or saved, and asks "Which week should I submit: this week or last week?" when that isn't clear. A draft that isn't saved yet is not submitted: TIMEY1 asks you to save it first. Want to look first? Say "preview first" and TIMEY1 shows the week and waits for your yes. TIMEY1 submits the whole week, never single rows. It blocks a week that's already Submitted or Approved, and if a week came back Rejected it reports the approver's comment. Routing is your standard Klient approval workflow, unchanged.

05

Timesheet Overview: read it, then fix a row in plain English

TIMEY · Klient PSA Home page

How much have I logged?

Here's what's logged for the week of 09/28/2026 – 10/04/2026:

![TIMEY1 chat showing the logged week of 28 Sep with Acme, GlobalMedia, Implementation and Smile rows, then the request drop the GlobalMedia row and TIMEY1 asking for a yes before removing that saved line](https://klient.com/wp-content/uploads/2026/10/timey1-row-edit-plain-english-remove-saved.png)

**Total: 20h · Billable: 20h**

drop the GlobalMedia row

This changes a line already saved on your timesheet: Remove **GlobalMedia - Managed Services / Reporting & Scheduling** (Mon 28 Sep 6h). Say **yes** to go ahead, or **no** to leave it as it is.

Name a row by what is on it or by its number. If more than one row fits, TIMEY1 asks which one instead of guessing. A change to the hours, note or billable of a saved row is made as asked and saved in the background, marked (saving). Moving or removing a saved row is shown first and waits for your yes. "Undo" takes back the last change for 30 minutes.

Also read-only on request: your PSA schedule, utilization against target with a per-project split, weeks you never submitted, and your work context grouped into Overdue / Not Logged / Already Logged.

## Friday Afternoon, Before and After

| Before TIMEY1 30–45 minutes, and only the hours you happened to remember Open an empty grid. Scroll back through five days of calendar. Guess which project Tuesday's two-hour block belonged to. Re-key hours you'd already logged on Monday and forgot about. Round down when you're unsure, because over-billing is worse than under-billing. Submit late, with gaps where the memory ran out. | With TIMEY1 Under two minutes, and the hours you'd have rounded away are still there Ask TIMEY1 to fill the week. Read a draft where every row names its source. Fix the two lines that are wrong, drop the one that isn't billable, confirm. TIMEY1 isn't guessing better than you. It's reading records you'd forgotten existed. |
| --- | --- |

**You stop reconstructing your week. You start reviewing it.**

## Is TIMEY1 Safe to Run in My Salesforce Org?

Yes. TIMEY1 is 100% Salesforce native, runs in your own user context, and writes nothing you didn't ask for:

- **Your data never leaves your org.** TIMEY1 runs as an Agentforce agent inside your Salesforce trust boundary. No external APIs, no third-party storage.
- **It sees only what you already see.** Every TIMEY1 class runs *with sharing*, and all DML and effectively all SOQL execute in `USER_MODE`, so the platform itself enforces your record-, object-, and field-level security on every read and write. Writes are scoped to your own timesheet.
- **Nothing happens without you.** New time is staged as a pending draft in Platform Cache and shown to you as a preview first. A delete asks before it runs. A submit, or a change to the hours, note or billable of a row already saved, happens only when you ask for it, and the reply says exactly what changed. Moving or removing a saved row waits for your yes, and "undo" takes back the last change. A personal rule is saved only when you ask for one and confirm it. Replies say only what actually happened: a save TIMEY1 cannot confirm is reported that way, with the reason. No silent writes, no background submits.
- **No custom objects or fields.** TIMEY1 adds nothing to your data model: it works entirely against your existing Klient PSA timesheet objects.
- **Einstein Trust Layer.** Because TIMEY1 is built on Agentforce, prompts are grounded only in data you can access, and your data is not retained or used to train third-party AI models.
- **No secrets stored.** TIMEY1 keeps your preferences and working state in Salesforce. No passwords, no API keys.
- **Independently verified.** Klient maintains a SOC 2 Type 2 attestation and a Data Processing Addendum. TIMEY1 has passed an independent penetration test and completed the Salesforce AgentExchange security review. The underlying platform is certified to SOC 2 and ISO 27001.
- **Ships complete. Stays complete.** No forced updates, no surprise feature drift. The agent you deploy today is the agent you operate next year.

## The TIMEY1 Spec Sheet

Data access, requirements, and operating cost. Click any section to expand.

What TIMEY1 Reads, and What It Doesn'tClick to toggle

Three sources, all already in Salesforce:

- **Your Klient PSA schedule**: planned hours, and the projects and tasks you're assigned to
- **Your connected calendar**: Google Calendar, Outlook Calendar, or Salesforce Events
- **Time you've already logged**, so nothing gets counted twice

What TIMEY1 does *not* read:

- **Your email.** TIMEY1 does not scan Gmail or Outlook mail.
- **Your Slack conversations.** You can chat with TIMEY1 in Slack, but it does not read your channels or DMs.
- **Anything your Salesforce permissions don't already allow.** Read-only questions can cover a teammate's hours where your sharing rules already grant that access. Writes are always scoped to your own timesheet.

TIMEY1 reads on demand: you invoke it, it doesn't run in the background. It also adds no custom objects or fields: it operates entirely on your existing Klient PSA timesheet model.

What You Need to Run ItClick to toggle

| Klient PSA 51.11 or above | Required |
| --- | --- |
| Salesforce Agentforce | Required |
| Salesforce Flex Credits | Required |
| TIMEY Agent Permissions permission set assigned | Required |
| Google Calendar or Outlook Calendar connected | Recommended |
| Project resource assignments and task due dates | Recommended |
| Timesheet approval workflow configured | Recommended |
| Platform Cache allocation (1 MB, allocated after a package install) | Required |

Without a connected calendar, TIMEY1 still drafts from your Klient PSA schedule and still handles logging, submitting, and read-only reporting. Calendar features specifically require the connection. Platform Cache does need one setup step: the packaged `TimeyCache` partition arrives in your org at 0 MB, and an administrator has to allocate at least 1 MB of org cache to it. See the Admin Guide. It holds the pending draft between the preview and your confirmation, and nothing else.

Pricing & Flex CreditsClick to toggle

**$1,000 USD one-time add-on.** Ongoing cost is Salesforce Flex Credits, purchased directly from Salesforce:

- ~20 Flex Credits per execution (confirm current rates with Salesforce).
- Example: a consultant drafting once a week plus a few corrections runs well under 200 credits a month.
- Klient charges once. Salesforce charges per action. You control consumption: TIMEY1 only runs when you ask it to.

## Your timesheet fills itself now.

The hours you lose aren't lost to laziness. They're lost to a capture method that depends on remembering Tuesday on Friday. TIMEY1 reads what your week actually looked like, drafts it, and waits for your yes.

### Screenshots

![TIMEY1 hero graphic, a friendly robot with a clock face holding a Klient PSA timesheet on a tablet, saying hope you don't mind I've done your timesheet](https://klient.com/wp-content/uploads/2026/08/timey1-spotlight-hero-done-your-timesheet.jpg)

### Pricing

$1,000 USD

One-time add-on

Plus ~20 Salesforce Flex Credits per execution, purchased from Salesforce.

### At a Glance

**Built on** Agentforce Employee Agent
**Lives on** any Lightning page, Home page recommended
**Audience** Consultants, project managers and support staff who fill a timesheet
**Language** English and French, detected per message
**Reads** Your PSA schedule, connected calendar, and already-logged time
**Remembers** Your personal rules, in a private file only you own
**Requires** Klient PSA and Agentforce enabled

## Common Questions About TIMEY1

Click any question to expand.

Q. What data sources does TIMEY1 use to fill my timesheet? +

TIMEY1 draws from three places already in Salesforce: your Klient PSA schedule (planned hours), your connected Google or Outlook calendar (meetings), and time you've already logged. It consolidates all three into one draft you review before saving. **TIMEY1 does not scan email or Slack.**

Q. Does TIMEY1 submit my timesheet automatically? +

No. TIMEY1 drafts and previews entries, but nothing is saved until you confirm and nothing is submitted until you ask. Submitting for approval is an explicit step you trigger: asking is the go-ahead, or say "preview first" to check the week before it goes. "Submit my timesheet" submits the week the chat is about, and TIMEY1 asks which week when that isn't clear. A draft that isn't saved yet is never submitted. Submitting follows your normal Klient approval workflow.

Q. Can I edit a TIMEY1 draft before saving it? +

Yes. After TIMEY1 shows the preview, say what to change in plain English, such as "make Monday 3 hours on GlobalMedia" or "drop the lunch row". You can change hours, notes, the project or task, or billable status on any row, remove rows, or cancel entirely, then confirm to save what's left. Several changes in one message come back as one plan: say yes for all, no for none, or pick "only 1" or "all but 2". Each reply says exactly what changed, and if more than one row or day fits, TIMEY1 asks which one. Say "undo" to take back the last change. Rows already on your timesheet are the exception: a change to their hours, note or billable is made as asked and saved in the background, and TIMEY1 tells you so.

Q. Can TIMEY1 remember how I like my timesheet filled? +

Yes. Tell TIMEY1 a habit as a rule, such as "from now on, skip my lunch meetings", or say "make it a rule" after a change. A rule is saved only when you ask for one: say "always" in a change to your draft and TIMEY1 changes the draft and offers the rule. It shows the rule and saves it only after you confirm, then applies it every time it fills your week, logs meetings or suggests work, and says in the reply what a rule did. Ask "What do you remember?" to see your rules, and remove or change one by asking. Rules are private to you, and a rule that would go against your administrator's settings is refused.

Q. Can TIMEY1 create projects and tasks, or only log time against them? +

Both. You can create a project with its first tasks in one request, add a task or subtask to a project that already exists, and update any field on either by the label you read on the record page, including custom fields your org added. A project TIMEY1 creates also puts you on the project team, so you can book time to it straight away.

Q. Can we stop TIMEY1 logging time to certain projects? +

Yes. An administrator writes rules on the TIMEY1 agent's Project Resource record in Klient PSA, excluding projects by name, status or health, or restricting it to billable work. Excluded projects are kept out of every suggestion and refused for any new time, enforced in Apex before the agent sees the data. Hours already logged there stay reported in full, and deleting an entry or submitting the week both still work, so nobody is left holding time they cannot correct.

Q. Can TIMEY1 log my Google Calendar or Outlook meetings? +

Yes. Once your calendar is connected, TIMEY1 reads your meetings and can log them as time entries, automatically skipping ones already on your timesheet so nothing is duplicated.

Q. How does TIMEY1 know which project and task a meeting belongs to? +

TIMEY1 matches each meeting's subject against your active projects and tasks, and it learns from your corrections over time. Meetings it can't match appear as numbered Not matched rows in the draft for you to route, or go to a default project and task you name, as long as that project is one you can log to and the task exists on it. Personal events are skipped.

Q. How is my schedule different from my calendar in TIMEY1? +

Your schedule is the planned hours assigned to you in Klient PSA; your calendar is your actual meetings from Google or Outlook. TIMEY1 treats them as separate sources and can draft from both.

Q. Can TIMEY1 show my utilization or find weeks I'm missing? +

Yes. TIMEY1 can report your logged hours, billable vs. non-billable utilization against your target, and surface weeks with missing or unsubmitted timesheets, all read-only, without changing anything.

Q. Is TIMEY1 secure? +

TIMEY1 runs entirely inside your own Salesforce org as an Agentforce agent, so your data stays within your Salesforce trust boundary. It only ever sees and changes what the signed-in user is already allowed to see and change: all of its code runs with sharing rules and field- and object-level security enforced in the user's own context. When it logs or submits time it uses Klient PSA's standard timesheet and approval logic, and it reads only your own Salesforce events plus any calendar you've connected through Klient PSA. Because TIMEY1 is built on Agentforce, it inherits the Salesforce Einstein Trust Layer: prompts are grounded only in data the user can access, and your data is not retained or used to train the third-party AI models. TIMEY1 stores only your preferences and working state in Salesforce: no passwords, API keys, or other secrets. Klient maintains a SOC 2 Type 2 attestation and a Data Processing Addendum (DPA), TIMEY1 has passed an independent penetration test, and it has completed the Salesforce AgentExchange security review. The underlying Salesforce platform is independently certified to SOC 2 and ISO 27001.

Q. Is TIMEY1 a subscription or a one-time purchase? +

TIMEY1 is a one-time $1,000 USD add-on. The only ongoing cost is the Salesforce Flex Credits it consumes when it runs (approximately 20 credits per execution), purchased directly from Salesforce at your own pace. Klient charges once. Salesforce charges per action.

Q. Does TIMEY1 work in Slack? +

Yes. Besides the Agentforce chat component on a Lightning page inside Klient PSA (in the utility bar, on your Home page, on an app page, or on a record page), you can message the TIMEY1 Agentforce app in Slack once your administrator has made it available. Log, check, and fix time and fill your week without leaving Slack; TIMEY1 replies in the same thread. It does not read your Slack channels or DMs.

Q. What languages does TIMEY1 support? +

English and French. TIMEY1 auto-detects the language of each message and replies in kind, and the chat interface aligns to your Salesforce language setting. You can write "log 3h on Acme yesterday" or "consigne 3h sur Acme hier". Relative days work in both languages.

TIMEY1 Feature Spotlight, Klient PSA Agent Catalog

For more Klient PSA agents, visit [the Agent Catalog](https://klient.com/agent-catalog/).
