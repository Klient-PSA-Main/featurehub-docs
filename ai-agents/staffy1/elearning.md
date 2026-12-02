---
title: "STAFFY1 - eLearning"
type: "eLearning"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2cnKAC"
keywords: "STAFFY1 training, STAFFY1 course, AI resource management training, capacity scan, utilization thresholds, staffing gaps, approval gated writes, Klient PSA agent"
---

# STAFFY1 - eLearning

> Interactive course on STAFFY1, the AI resource-management agent: how the chat behaves, reading capacity correctly (planned versus actual, active projects, several weeks, sourcing), taking a gap to a written assignment, b

*eLearning · [STAFFY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2cnKAC)*

---

STAFFY1 answers resource-management questions by talking to you. It reads live schedule data — who is booked, who is free, which tasks are short of people — and answers in the chat, then makes the staffing change you ask for. Nothing is written until you approve it.

That approval gate is the whole design: STAFFY1 proposes, you decide. Staffing changes move people's weeks, so the agent never commits on your behalf.

## In this course you'll learn

- How the chat behaves, and why its tables can be trusted
- How to read capacity correctly — planned versus actual, and which projects count
- How to take a staffing gap all the way to a written assignment
- How to book hours so they land the way you meant
- How to add, remove and swap people, and run resource requests
- How to spot conflicts and move work off someone who is overloaded
- Why STAFFY1 sometimes shows less than you expect, and what is behind it

## Talking to STAFFY1

STAFFY1 is a chat panel with a welcome screen and five starter buttons: Capacity Scan, Staffing Gaps, Match, Conflict Alert and Run staffing review. Use them early — they send a complete question for you and show the phrasing that works.

![STAFFY chat panel showing the welcome message and five tappable starter actions for capacity scan, staffing gaps, match, conflict alert, and full staffing review](https://klient.com/wp-content/uploads/2026/08/staffy1-welcome-starter-action-chips.png)

#### You get tables and chips, not raw data

Answers come back as tables built in Apex, with names of people, projects and tasks as **links straight to their records**. Under a reply, **action chips** — Match on a gap row, Details on a capacity row, Approve or Confirm under a preview — send the next question when you tap them.

The rendering is deliberately safe: a record name is always shown as text, and links open only Salesforce pages or ordinary web pages. A reply can be trusted to be text and links, never something that runs.

#### Follow-ups keep their context

After asking about one person, *"what about next week"* stays on that person rather than going back to a team-wide scan. *"Any gaps on it"* after a project detail stays on that project. You do not need to repeat the name.

#### It answers what you asked

Each question gets the report it asked for, and STAFFY1 says only what its actions returned: it never invents a person, a figure or a saved change. The one deliberate exception is the full staffing review, which runs capacity, gaps, matches and conflicts together because you asked for the whole cycle.

#### The disclaimer that stays put

A permanent footer reads *"STAFFY1 can make mistakes. Review before approving assignments."*

It is not boilerplate. A preview is cheap to read and a wrong booking is expensive to unpick, which is exactly why every write waits for you.

## Reading Your Team's Capacity

The capacity scan is where most staffing conversations start: utilization, planned hours, available hours and a status for every active resource.

![STAFFY chat panel showing a capacity table listing each resource with utilization percentage, planned hours, available hours, and status](https://klient.com/wp-content/uploads/2026/08/staffy1-weekly-capacity-scan-utilization-free-hours-status.png)

### How utilization is calculated

Scheduled task hours, plus approved time off, plus holidays, divided by the resource's work-schedule capacity — 40 hours a week by default. That is the same basis the Klient PSA Resource Planner uses, so the numbers reconcile. **Available** is below 90 percent, **At capacity** is 90 to 100 percent, and **Over-allocated** is above 100 percent.

Every table prints a **Basis** line underneath restating exactly what was counted. When a number looks wrong, read that line first.

### Planned, not actual

Every capacity figure comes from schedules and looks forward. A consultant at 95 percent has 38 hours scheduled against a 40-hour week — not 38 hours worked. Only **Plan vs Actual Variance** (*"did last week go to plan?"*) reads logged timesheets, and it defaults to the last completed week.

### Active projects only

Capacity counts hours on projects that are **In Progress** or **At Risk**. At-risk work counts on purpose, because troubled delivery still consumes real capacity. Pipeline, On Hold, Complete and Canceled projects are left out, and archived projects and projects excluded from the planner are always ignored.

### One week or many

Name a span — *"who is free from October 1 for 6 weeks"* — and the scan covers the whole window, up to 13 weeks. Read the **Sustainable** column: the most that person can take *every* week, rather than a total one idle week can flatter. *"Next 2 weeks"* starts today. For a week-by-week heatmap, ask for a forecast — 4 weeks by default, up to 12 — and it tells you the week someone frees up and the first week they tip over 100 percent.

### Sourcing before the work exists

State a headcount and an hours total — *"I need 2 Project Managers for 6 weeks, 240 hours total"* — and STAFFY1 works out each person's weekly share and names who can sustain it, saying plainly when fewer people qualify than you asked for.

## From Gap to Written Assignment

The core loop: find the work that is short of people, get a proposal, and write it — with you approving every step that changes a record.

### Three kinds of gap

Staffing Gaps looks at tasks on **In Progress** projects that have estimated hours, and classifies each by exact hour comparison:

- **At risk** — logged hours have passed the estimate or the schedule. This one uses actuals.
- **Under-staffed** — scheduled hours fall short of the estimate.
- **Over-staffed** — scheduled hours exceed the estimate.

### Proposals with reasons

Match scores candidates on free hours, role, skills and prior history on the project, and shows its reasoning so you can tell availability from genuine fit. One hard rule sits above the score: **nobody at or above 100 percent is ever proposed**, so a match cannot create a new over-allocation.

Match needs a scope — a task, a project, or *"every open task"*. Without one it asks, rather than sweeping the portfolio and returning the oldest overdue work. Ask for someone else and you get the next-best candidate, never one already suggested.

### Approving the set

Adjust the proposals first — change hours, reject a row, swap a person — then approve in words, a subset if you like (*"approve all except the Acme row"*). STAFFY1 shows a preview of exactly what it will create; confirm it and only those rows are written.

The gate is enforced on the server: an approval writes only when it carries the confirmation code that STAFFY1's own preview issued for that exact set. A yes to something else earlier never counts, which is why STAFFY1 sometimes asks again.

### Check what landed

Ask *"what assignments were created this week?"* to review recent writes. Every change is recorded against your name in the Salesforce audit trail, exactly as if you had made it by hand.

## Booking Hours Without Surprises

Scheduling is where a misread phrase does the most damage, so the wording you use matters.

### The qualifier decides the distribution

- **"4 hours every day"**, **"4 a day"** — that many hours on each working day.
- **"20 per week"**, **"20h/week"** — that many hours in each week.
- **"Mon 4, Tue 6"** — those hours on those weekdays.
- **"half time"**, **"50 percent"** — scaled against the work schedule.
- **"8 hours"** with no qualifier — a *total*, spread across the whole period.

"Book Sam 8 hours on Acme for July" therefore books 8 hours in July, not 8 a day.

### The preview is the safeguard

Before anything is written, STAFFY1 shows the booking week by week, with any warning it raises. A daily rate you expected shows hours in every week; a total shows a much thinner spread. Read it before confirming.

### Edit, move or delete

Change one week (*"change Sam's week of July 20 to 12h"*), move hours to another period, or delete them — each previewed first. A wrong booking never needs to be deleted and redone: ask STAFFY1 to change the affected week to the right number.

## Staffing a Project

Beyond single bookings, STAFFY1 manages who is on a project and the requests that bring people onto it.

### Add, remove, swap

- **Add** a resource with a role, dates, status and weekly pattern — *"add Sam to Acme as a Developer from July 15 at 20h/week"*.
- **Swap** one resource for another; the schedule and role stay intact.
- **Remove** a resource from the project.

**Removal is destructive.** Taking someone off a project also deletes their task assignments, resource requests and scheduled hours for it, and the preview lists every one of them before you confirm. Read that list.

At task level you can add or remove a contributor, set the owner, hold or release an assignment, or reassign a task by naming both people.

### Resource requests in three stages

- **Raise** a request for a role on a project.
- **Propose** a resource onto it — a soft booking.
- **Book** it, which flips the request, the application and the placeholder assignment to Booked.

Booking is a real commitment, so it is previewed and confirmed like every other write.

## Protecting the Plan

Staffing is not finished when the gaps are filled. These three tools catch what a change breaks.

### Conflict Alert

Over-allocations with the projects driving them, deadline risks and cascading gaps, in one view. Ask it a what-if before you commit — *"if I put Sam on the Acme task, does it break coverage?"*

### Offload

A guided flow for someone who is overloaded: name the person, pick a task, choose the hours to move — all of them or a block such as one day — then pick who takes them from the candidates STAFFY1 surfaces. The move is previewed and applied on your confirmation.

### Full Staffing Review

The whole weekly cycle in one pass — capacity, open roles, matches and conflicts — from the **Run staffing review** starter. Act on its proposals through the same approval step as Match.

## When STAFFY1 Shows Less Than You Expect

A missing person, project or task is almost always one of four things — and none of them is a bug.

#### The project is not active

Capacity counts In Progress and At Risk projects; the Resource Planner grid counts every status. Someone with hours on a finished or paused project reads lower in STAFFY1. Ask what they are working on to see the projects behind the number, and update a status if the work is really live.

#### Gap reports are narrower than capacity

Staffing Gaps, Match and Conflict Alert cover In Progress projects only, and need estimated hours on the task. At-risk work raises someone's utilization without appearing as a gap.

#### An administrator has excluded it

Administrators can set Agent Instructions that keep specific projects, tasks, resources or timesheet rows out of every answer. They are enforced inside the actions, so rephrasing a question does not get around them, and STAFFY1 does not show the rule or say that filtering happened. If something is missing for everyone, ask your administrator.

#### You cannot see it in Klient PSA either

STAFFY1 works inside your own access. It names only records your Klient PSA sharing lets you see, and it cannot show you data you could not otherwise reach.

## Setup

Five things underpin STAFFY1. If it is missing or refuses to do something, start here.

- **Three permission sets** — STAFFY1 Agent Access for its actions, Access Agentforce Default Agent, and the STAFFY1 agent's own generated permission set. Missing the last one is why administrators can use STAFFY1 while everyone else is turned away.
- **A Klient PSA license and your usual Klient PSA access** — STAFFY1 grants no data access of its own.
- **The agent script** — STAFFY1 is built in the new Agentforce Builder. Your administrator loads the script for the installed version, then commits and activates it; after a package upgrade, the new script must be loaded before new behaviour appears.
- **The chat component** — STAFFY1 has no way in until an administrator adds the staffyAgent component to a page.
- **Agent Instructions** — the optional rules on STAFFY1's resource record that decide what it may show. Only an administrator can change them.

The security model means STAFFY1 operates within your existing Salesforce access rather than around it, and every write is yours, approved and recorded against your name.

A resource shows 95 percent utilization in a capacity scan. What is their status?

- Available, because they are still below 100 percent
- At capacity, because they fall between 90 and 100 percent
- Over-allocated, because they are above 90 percent

Available is below 90 percent, At capacity is 90 to 100 percent, and Over-allocated is above 100 percent. At 95 percent there is little room left, but the person is not yet over-allocated.

The utilization figures in a STAFFY1 capacity scan are planned hours from schedules, not hours logged on timesheets.

- True
- False

True. Every capacity figure comes from schedules and looks forward. Only Plan vs Actual Variance reads logged timesheets — ask "did last week go to plan?" when you need actuals.

STAFFY1 shows a lower utilization for a resource than the Resource Planner grid. What is the most likely reason?

- STAFFY1 leaves approved time off and holidays out of its calculation
- STAFFY1 always applies each resource's target utilization
- The resource holds scheduled hours on an inactive project, such as On Hold or Complete, which STAFFY1 does not count and the grid does

The math is the same; the scope differs. STAFFY1 counts In Progress and At Risk projects only, while the grid has no status filter. Time off and holidays are included in both, and target utilization applies only when you ask for it.

You type "book Sam 8 hours on Acme for July". What does the preview show?

- 8 hours on every working day in July
- 8 hours in total, spread across July
- 8 hours in each week of July
- Nothing — STAFFY1 asks you to rephrase

An hours phrase with no qualifier is a total spread across the period. For a daily rate say "8 hours every day", and for a weekly one "8h/week". The week-by-week preview shows the difference before anything is written.

You ask STAFFY1 to remove Sam from the Acme project. What does the preview list as being deleted? Select all that apply.

- Sam's task assignments on Acme
- Sam's resource requests on Acme
- Sam's scheduled hours on Acme
- The Acme project itself

Removing a resource from a project also deletes their task assignments, requests and scheduled hours for that project. The project stays. Because the removal is destructive, the preview lists every dependent record before you confirm.

You type "match resources" and STAFFY1 asks what you want matched instead of proposing anyone. Why?

- Everyone on the team is over-allocated
- Match needs a scope — a task, a project, or "every open task" — and none was given
- Match only works from the starter button
- Your administrator has turned Match off

Match works on tasks that already exist and needs to know which. Without a scope it asks, rather than sweeping the portfolio and returning the oldest overdue work instead of an answer.

You said "yes" to an earlier question, then STAFFY1 shows a preview of new assignments and asks you to approve. Why does your earlier yes not count?

- STAFFY1 forgot the earlier message
- Approval applies only to the preview in front of you; an approval writes only with the confirmation code that preview issued
- Only administrators can approve assignments
- Approvals expire after one minute

The approval gate is enforced on the server. An assignment set is written only when the approval carries the confirmation code STAFFY1's own preview issued for that exact set, so a yes to something else can never write a set you have not seen.

A project your team works on never appears in STAFFY1's answers, for anyone, although it is In Progress. What is the most likely reason?

- STAFFY1 only shows projects created in the last 90 days
- An administrator has excluded it with Agent Instructions
- The project has no tasks with estimated hours
- STAFFY1 needs to be asked about it in a new conversation every time

Agent Instructions keep specific data out of every answer, for every user, and STAFFY1 does not say that filtering happened. A missing estimate only keeps a task out of gap reports, not the whole project out of every answer. Ask your administrator to review the rules.
