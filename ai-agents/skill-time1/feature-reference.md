---
title: "SKILL Time1 - Feature Reference"
type: "Feature Reference"
feature: "SKILL Time1"
category: "AI Agents"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZhFKAW"
keywords: "log a time entry with the skill, auto draft a week, correct an entry by detail id, timesheet review status history utilization, missing weeks, reconstruct a day or week, mcp data 1 required, adds and updates only never deletes, billable flag and day comment, resource resolved from identity"
---

# SKILL Time1 - Feature Reference

> SKILL Time1 logs and reviews time in Klient PSA: log entries, auto-draft a week from the schedule, correct entries, and review timesheets. Adds/updates only.

*Feature Reference · [SKILL Time1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZhFKAW)*

---

Feature Reference

# Klient SKILL Time1

Comprehensive documentation for all SKILL Time1 time-tracking capabilities, organized by category. SKILL Time1 logs and reviews time in Klient PSA — it adds and updates entries only, and never deletes.

**Requires Klient MCP Data 1.** SKILL Time1 performs all of its reads and writes through the Klient MCP Data 1 server (MCP-D1). Without that server installed, the skill is inert — it has no time-tracking capability of its own. The server owns correctness (it creates the weekly timesheet and per-day splits, places hours in the right day column, honors the org's first-day-of-week, and refuses to touch a Submitted or Approved week); the skill owns logging the time accurately. SKILL Time1 resolves your resource automatically from your Salesforce identity — the signed-in user is matched to their Project Resource, so there is no setup interview to say who you are.

Logging Time

[1.1 Log a Time Entry](#feature-1-1) [1.2 Correct an Entry](#feature-1-2)

Auto-Draft

[2.1 Auto-Draft a Week](#feature-2-1)

Timesheet Review

[3.1 Week Status](#feature-3-1) [3.2 History](#feature-3-2) [3.3 Utilization](#feature-3-3) [3.4 Work Context](#feature-3-4) [3.5 Missing Weeks](#feature-3-5)

Reconstruct

[4.1 Reconstruct a Day or Week](#feature-4-1)

---

## 1. Logging Time

### 1.1 Log a Time Entry

Record hours worked against a task for any specific day, with an optional day comment and a billable flag.

#### What it does

Adds a new time entry to a task for a chosen date — hours, an optional comment, and billable yes/no. The weekly timesheet and its per-day splits are created automatically; the day column and comment are placed from the date. Each "add" creates a distinct entry, so a task can carry more than one entry on the same day (a split), each with its own note.

#### Who it's for

Anyone who tracks billable or internal time in Klient PSA — consultants, project team members, and resources logging their own hours.

#### Why use it

Log time conversationally — just say what you worked on and for how long. The skill resolves the task, shows exactly what will be written, and only saves after you say yes, so entries land on the right task and day without you touching the timesheet grid.

#### How to Use It

1. Tell the skill **what you worked on, how long, and which day** (e.g. "log 3h on the Alpha rollout task today").
2. The skill **resolves the task** and confirms the match if the name is ambiguous.
3. It shows the entry plainly — **task, date, hours, comment, billable** — and waits for your explicit go-ahead.
4. On your **yes**, it writes the entry; the weekly timesheet and per-day split are created for you.

#### Tips

- Add vs. update matters: "log/add time" creates a *new* entry — two "add 2h" calls make two separate 2h entries, not one 4h entry. To change a number already logged, correct the entry (1.2) instead.
- Every write needs your explicit approval first — the skill never auto-logs, never writes on a guess, and never treats resolving a task as permission to log.

### 1.2 Correct an Entry

Overwrite the hours and/or comment on a single existing time entry, or change its billable flag.

#### What it does

Edits one existing entry, identified by its detail Id: it overwrites that day's hours and/or comment, or flips billable. It does *not* add a second entry — it changes the one you already logged.

#### Who it's for

Anyone who logged the wrong number, the wrong note, or the wrong billable flag and needs to fix it before the week is submitted.

#### Why use it

Fixes a mistake cleanly without leaving a stray duplicate entry behind. The skill finds the exact entry, confirms the change with you, and updates that one row.

#### How to Use It

1. Tell the skill **which entry to fix and what to change** (e.g. "change yesterday's Alpha entry to 4h").
2. The skill **finds the specific entry** and reads it back so you can confirm it's the right one.
3. It shows the change, gets your **yes**, then overwrites that single entry.

#### Tips

- Never use "add" to fix a number — that creates a second entry. Correcting always edits the existing one.
- If the week is **Submitted or Approved**, the entry is locked; an approver must reopen it before any edit.

## 2. Auto-Draft

### 2.1 Auto-Draft a Week from the PSA Schedule

Pre-fill a whole week of timesheet entries from your planned hours, then save them on confirmation.

#### What it does

Reads your **planned hours** for the week from the PSA schedule (task and project assignment schedules), proposes a matching draft of entries as a preview table, and writes them only after you approve the batch. Notes are plain and honest ("Scheduled: <task>"). It never fabricates hours — it proposes only what the schedule actually contains.

#### Who it's for

Resources whose week largely follows their planned allocation and who want to fill the timesheet in one pass instead of logging task-by-task.

#### Why use it

Turns "fill my timesheet" into a single reviewed action. You see every proposed row before anything is written, edit or drop rows, and approve the set — far faster than manual entry, with no invented time.

#### How to Use It

1. Use an explicit fill phrase — **"fill my timesheet"**, **"draft this week"**, or **"pre-fill from schedule"**.
2. The skill **resolves the week** and reads your planned hours for that week.
3. It **previews the draft** as a table (project, task, day, hours, note, billable) with a total.
4. Edit rows if needed ("drop row 2", "change #3 to 4h"), then **approve the set**; only then is each row written.

#### Tips

- An empty schedule means an empty draft — the skill says so and stops rather than padding hours.
- "Schedule" here is your PSA *planned* hours, not a calendar. Auto-Draft never mixes planned hours into a "what did I log" report.
- A Submitted/Approved week is locked; Auto-Draft will relay that rather than write into it.

## 3. Timesheet Review (read-only)

Timesheet review reports per-day directly from the underlying timesheet splits (`Krow__Timesheet_Split__c`), so totals bound cleanly on the calendar date rather than on a whole timesheet row.

### 3.1 Week Status

See what you logged for a week, the day-by-day breakdown, and whether it's approved.

#### What it does

Reports the per-day logged time for a week from the underlying per-day timesheet splits (`Krow__Timesheet_Split__c`) — project, task, billable, hours, date — with a total and the week's approval status. If status is mixed, it notes how many entries are still Draft or Rejected.

#### Who it's for

Anyone checking "what did I log this week" or "is my timesheet approved yet" before they submit or follow up.

#### Why use it

A clear, table-formatted answer drawn straight from logged data — never fabricated — so you know exactly where the week stands.

#### How to Use It

1. Ask **"what did I log this week"**, **"my hours"**, or **"is it approved?"**
2. The skill queries the week's logged time and presents it as a table with a total and the week's date range.

### 3.2 Multi-Period History

Review logged hours across a month, a named period like "June", a quarter, or the last N weeks.

#### What it does

Reports logged time over a date range. For a span of weeks it groups by week (newest first) with totals and status; for a single period it breaks down by project. Because reporting reads the per-day splits (`Krow__Timesheet_Split__c`), a calendar month or quarter bounds cleanly on the date rather than straddling weekly rows.

#### Who it's for

Anyone reviewing a stretch of time — a month-end check, a quarterly look-back, or the last several weeks.

#### Why use it

Accurate period totals without manually adding up weeks, and without week-boundary errors creeping into a month or quarter.

#### How to Use It

1. Ask for a period — **"last month"**, **"June"**, **"Q1"**, or **"the last 8 weeks"**.
2. The skill returns a grouped table for the range, by week or by project as appropriate.

### 3.3 Utilization

See your utilization and capacity over a period — billable vs. non-billable against your target.

#### What it does

Computes utilization from logged hours over a period against the resource's standard/target hours, with a metrics table (utilization %, billable, non-billable, total, target) and a per-project breakdown. If the org doesn't expose a target, it reports logged hours and says the target isn't available rather than inventing one.

#### Who it's for

Consultants and resources checking "am I at capacity?" and how their billable time stacks up.

#### Why use it

A reporting-only view of utilization on demand — no spreadsheet math, no allocation changes (that's the resourcing lane). Just the numbers from what you logged.

#### How to Use It

1. Ask **"my utilization"** or **"am I at capacity?"** for a period.
2. The skill returns a metrics table plus a per-project breakdown.

### 3.4 Work Context

See your open assigned tasks and which already have time logged this week.

#### What it does

Reads your assigned, open tasks and groups them — Overdue, Not yet logged, and Logged — so you can see at a glance what still needs time this week.

#### Who it's for

Anyone deciding "what should I work on" or "what haven't I logged against yet" before filling the rest of the week.

#### Why use it

Connects your open work to your timesheet in one read, so nothing assigned slips through unlogged.

#### How to Use It

1. Ask **"what should I work on"** or **"my open tasks"**.
2. The skill returns your open tasks grouped by Overdue, Not yet logged, and Logged.

### 3.5 Missing Weeks

Find weeks with no or low logged hours against what was expected.

#### What it does

Identifies weeks where logged hours fall short of the expected total, summing logged hours per week and flagging the gaps in a table of week, status, hours, and expected.

#### Who it's for

Anyone catching up on time tracking who needs to know which weeks are incomplete.

#### Why use it

Surfaces gaps before they become a chase from a manager or finance — pair it with Auto-Draft to fill the missing weeks.

#### How to Use It

1. Ask **"which weeks am I missing?"**
2. The skill returns a table of weeks with their status, logged hours, and expected hours.

## 4. Reconstruct

### 4.1 Reconstruct a Day or Week from Calendar / Gmail / Slack

Rebuild a day or a week from your calendar events, emails, and Slack activity into a proposed timesheet you review and approve before anything is logged.

#### What it does

Reconstructs the time you actually spent by reading your **Calendar, Gmail, and Slack** activity for a chosen day or week — through your AI client's own connectors — and matching it to your Klient tasks. It proposes a draft timesheet as a preview table; **nothing is written until you approve**. Like every Time1 write, it is add/update-only and never deletes.

#### Who it's for

Anyone rebuilding time after the fact — you didn't log as you went, and you want to recover a forgotten day or week from what you actually did (meetings, emails, messages).

#### Why use it

Turns the trail you already left across calendar, email, and chat into a reviewed draft, so you can recover a day without staring at a blank grid. You see and edit every proposed row, and only the rows you approve are logged — no invented time.

#### How to Use It

1. Ask to reconstruct — **"reconstruct my day"**, **"rebuild Tuesday from my calendar"**, or **"what did I do last week"**.
2. The skill reads your **Calendar / Gmail / Slack** activity for that span through your AI client's connectors.
3. It matches the activity to your tasks and **previews a proposed timesheet** (project, task, day, hours, note, billable) with a total.
4. Edit or drop rows, then **approve the set**; only approved rows are written — nothing is logged before your yes.

#### Tips

- Reconstruct reads from your AI client's connectors (Calendar, Gmail, Slack); if a connector isn't authorized, that source is simply skipped and the draft is built from what is available.
- Nothing is written until you approve — like Auto-Draft, it is a reviewed, add/update-only proposal, never an auto-log.
- A Submitted/Approved week is locked; Reconstruct will relay that rather than write into it.

## What SKILL Time1 Does Not Do

SKILL Time1 stays strictly in the time-tracking lane. It **adds and updates only — it never deletes** a time entry. It does **not** create projects, tasks, or sections (that's the planning lane), and does **not** assign resources or set planned schedules (that's the resourcing lane) — though it can *read* the schedule to auto-draft a week. It cannot **submit or approve** a timesheet (the MCP Data server has no submit tool — submit in the Klient UI). It never fabricates hours, and it never logs without your explicit approval first — including when reconstructing from calendar, email, or chat.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Log a Time Entry | Logging Time | Record hours on a task for a day, with a comment and billable flag |
| 1.2 | Correct an Entry | Logging Time | Overwrite the hours/comment/billable of one existing entry |
| 2.1 | Auto-Draft a Week | Auto-Draft | Pre-fill a week from the PSA planned schedule, then save on confirmation |
| 3.1 | Week Status | Timesheet Review | See what was logged for a week and its approval status |
| 3.2 | Multi-Period History | Timesheet Review | Review logged hours across a month, quarter, or last N weeks |
| 3.3 | Utilization | Timesheet Review | See utilization/capacity, billable vs. non-billable vs. target |
| 3.4 | Work Context | Timesheet Review | See open assigned tasks and what's already logged this week |
| 3.5 | Missing Weeks | Timesheet Review | Find weeks with no or low logged hours against expected |
| 4.1 | Reconstruct a Day or Week | Reconstruct | Rebuild a day/week from Calendar / Gmail / Slack into a reviewed draft, logged only on approval |

**Total Features: 9**
