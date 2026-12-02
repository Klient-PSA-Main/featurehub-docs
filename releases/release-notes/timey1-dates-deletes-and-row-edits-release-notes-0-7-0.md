---
title: "TIMEY1 - Dates, Deletes and Row Edits - Release Notes - 0.7.0"
type: "Release Notes"
feature: ""
category: ""
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cQj30AE"
keywords: ""
---

# TIMEY1 - Dates, Deletes and Row Edits - Release Notes - 0.7.0

> TIMEY1 0.7.0 saves time on the date and week you name, confirms a delete you ask for by name or date before making it, and lets you edit draft rows by number without ever renaming a real task or project.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cQj30AE)*

---

Release 0.7.0

# TIMEY1: Dates, Deletes and Row Edits

TIMEY1 now lands time on the date and week you name, asks before deleting an entry you name, and lets you fix the rows of a draft with a short command — without ever touching the real task behind it.

#### What's New

**A release about getting the small things exactly right.** The date you type is the date that is saved, the week you were just shown is the week a follow-up acts on, and a delete you ask for happens only after you have seen the row and its real dates and said yes. In the panel, draft rows are now edited by row number in Apex before the agent sees the message, and in the panel and Slack alike a row edit can no longer rename a real task or project.

### Key Capabilities

- **The date you name is the date that is saved.** Log Time now reads a weekday beside a date (*"Monday 28 Sep"*), ordinals (*"the 28th of September"*), ISO dates (*2026-09-28*) and French months (*"lundi 28 septembre"*). A named date wins over any week the agent assumed. Where the weekday and the date disagree, TIMEY1 logs nothing and tells you which day that date falls on, instead of guessing, and every Log Time reply names the real date it saved on.
- **"Last week" and "next week" land on that week.** *"Log 1h on Grooming on Tuesday last week"* now saves on last week's Tuesday, in the panel and in Slack, with weeks counted from your org's week-start setting rather than from Sunday. Follow-ups such as *"submit it"*, *"fill my timesheet"* or routing a meeting act on the week you were just shown, and naming a week other than the current one always wins. Clear History starts the next chat from a clean slate.
- **A delete you ask for is confirmed first.** TIMEY1 names the row and its real dates — *"Delete … — Fri 25 Sep 1h? Say yes to delete it"* — and only a yes to that question, within five minutes, deletes it — in the panel, as your next message. A no keeps the row. After deleting, TIMEY1 checks the row is really gone before saying so. A row command such as *"#4 remove"* on the table just shown is itself the instruction and can remove that row straight away. In Slack, a delete now uses the row TIMEY1 just found, and the question names its dates, so a row is never deleted unseen.
- **Edit draft rows with short commands.** In the panel, on a Fill my timesheet draft, `#2 task: Name`, `#6-9 Project > Task`, `#3 Mon hours: 2` and `#4 remove` change the rows you name, several in one message. A command TIMEY1 cannot read gets a *"Write it like this"* example, and one with no row number is asked which row it is for. Not matched meetings are rows of the same draft, so you route them the same way.
- **A row edit never renames a real task or project.** While a draft is waiting, or when a task or project was named only by a row reference (*"task of 3"*, *"row 3"*), TIMEY1 refuses to rename or move the real record and tells you how to change the draft row instead. This holds in Slack as well as in the panel.
- **Saved rows are edited in place.** Changing the hours, note or billable flag of a row that is already saved, from inside a draft, saves the change immediately and says so. Moving or removing a saved row from a draft is refused, with the command that does work. *"Show my timesheet"* now ends with the commands a row takes, on a real row and day from the table.
- **Time lands on the project that is running.** Where the same task name exists on several projects in a series, TIMEY1 uses the one running at the time: on the entry's date for Log Time and Log my meetings, and in the week being filled for Fill my timesheet. Log Time picks the project where that task is assigned to you and says in its reply when it moved an entry. A project you name is kept, a task named exactly as you typed it wins over a looser match, and remembered meeting mappings follow the project that is running now. Projects that have ended are left out.
- **"Submit last week" submits in one turn.** The request is the confirmation: TIMEY1 checks the week and submits it, and the reply names the rows submitted now and, when some were already submitted, those rows and the week total. Say *"preview first"* to see the table and confirm before submitting. Future weeks can be submitted, as on the manual timesheet.

### Fixes

- **"Log my meetings" saves exactly what it shows.** A yes used to save an older draft instead of the meetings. The preview is now the one that saves, with one row per project, task and meeting name.
- **A task that does not exist changes nothing.** *"Put these under Nova > Webinar"* on a project with no such task used to force every meeting onto the project with no task. TIMEY1 now lists the project's real open tasks and leaves the waiting preview as it was.
- **"Log the rest to…" fills only the unmatched meetings.** A destination with no meeting named no longer moves meetings that were already matched, and routed meetings save on the week they were shown for.
- **Skipped meetings are counted by their reason.** *"Skipped personal: 6"* for six meetings already logged now reads *"Already logged: 6"*, with Personal, Other calendar and All-day or no duration shown only when they occur.
- **A default project for your meetings must be clear.** Fill my timesheet uses a default only when it names a project you can log to and a task that exists on it. Meetings no longer land on the alphabetically first project whose name happened to contain the text.
- **A typed project or task is found.** An exact project name no longer gets *"Project is required"*, and every task assignment is read rather than the first 50.
- **Creating a project or task shows the real confirmation** in the panel, instead of *"I couldn't confirm that change"* after the records had been created.
- **The first reply after an upgrade is faster.** The panel now loads TIMEY1's actions as it opens, so the first *"Fill my timesheet"* after an upgrade no longer times out. This applies to the panel only; the first Slack message after an upgrade can still be slow.
- **A failed call shows the real reason** in the panel instead of a bare *"Something went wrong"*, which makes a missing permission set easier to spot.
- **"Show me tasks for <project>" gets an honest reply.** TIMEY1 cannot list a project's tasks yet, and now says so instead of implying the project has none.

#### 🚨 Upgrade Considerations 🚨

- **Remove every topic from the agent and add them all back.** This release changes the **Submit Timesheet**, **Task Management** and **Project Management** topics, adds a **Scope** input to **Delete Time Entry**, and rewrites the date inputs of **Log Time on Timesheet**. Topics already on your agent keep the version they were added with, so without a refresh *"submit last week"* still stops at a table. Remove and re-add all eight — **Agent Instructions**, **Auto Draft**, **Calendar**, **Log Time**, **Project Management**, **Submit Timesheet**, **Task Management**, **Timesheet Overview** — then commit a new version and activate it.
- **Check customised copies of TIMEY Agent Permissions.** The permission set now grants `Timey_GetAgentInstructions` and `Timey_WarmUp`. If your users have a copy of it rather than the packaged set, add both classes by hand. Without them, TIMEY1 loses the week dates and the user's resource Id that Get Agent Instructions provides, so "last week" and Slack deletes go wrong.
- **Platform Cache now also holds delete confirmations.** The `TimeyCache` partition must have its allocation in place — at least 1 MB of org cache. Without it, drafts will not confirm and deletes will not go through.
- **Klient PSA 51.11 or above is required,** as for 0.6.0.
- **No data model changes.** TIMEY1 still adds no custom objects or fields, and upgrading leaves time already logged untouched.

Version-by-version steps are in the [TIMEY1 Admin Guide — 4. Upgrade Notes by Version](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATdRKAW#upgrades). New install? Follow the Admin Guide's setup steps.

#### Good to Know

- New time from a draft is saved only after you say yes, and a delete you ask for is confirmed first. A submit request, a change to a row that is already saved, and a row command such as *"#4 remove"* are carried out as asked, and the reply says what changed. Say *"preview first"* to check a week before it is submitted.
- The panel reads draft row commands itself, before the agent sees the message. In Slack the agent handles row changes; the protection against renaming a real task or project applies in both.
- To change a row that is already saved, say *"show my timesheet"* for that week and use the commands shown under the table. Submitted, approved, PTO and holiday rows cannot be changed, so no command is offered for them.
- Within a long chat, naming the project or starting a new chat with Clear History is the surest way to put time on a particular project.

#### Learn more

[TIMEY1 Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG) — section 2 covers Auto Draft and draft rows, section 4 covers Log Time and deletes, section 5 covers Submit Timesheet.

*Release 0.7.0 — Released September 30, 2026*
