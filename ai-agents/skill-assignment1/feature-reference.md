---
title: "SKILL Assignment1 - Feature Reference"
type: "Feature Reference"
feature: "SKILL Assignment1"
category: "AI Agents"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFN7KAO"
keywords: ""
---

# SKILL Assignment1 - Feature Reference

> SKILL Assignment1 staffs Klient PSA: create resources, assign people to projects and tasks, book and move weekly hours, and swap people. Creates and updates only.

*Feature Reference · [SKILL Assignment1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFN7KAO)*

---

Feature Reference

# Klient SKILL Assignment1

Comprehensive documentation for all SKILL Assignment1 resourcing capabilities, organized by category. SKILL Assignment1 staffs work in Klient PSA — it creates and updates records only, and never deletes.

**Requires Klient MCP Data 1, version 1.2.0 or later.** SKILL Assignment1 performs every read and write through the Klient MCP Data 1 server (MCP-D1). Without that server the skill is inert — it has no capability of its own. Version 1.2.0 is a hard minimum: earlier servers cannot set a resource's Project Role or create a Work Schedule, and staffing fails without both. The server owns correctness (creation order, field traps, formula protection); the skill owns the staffing decisions.

## 1. Resources

### 1.1 Create a Project Resource

#### What it does

Creates the Project Resource record that every assignment points at, linking it to a Salesforce User and giving it a Project Role. Refuses to create a duplicate resource for a user who already has one, and hands back the existing record instead.

#### Who it's for

Resource managers and PMs onboarding a new person into delivery.

#### Why use it

Assignments require the *resource* Id, not the User Id — a distinction that trips up most integrations. The skill resolves the person from a name and creates the record correctly the first time.

#### How to Use It

Say *"add Maria Lopez as a Developer resource"*. The skill resolves the user, sets the role, and reports the new resource. It then checks whether a Work Schedule exists (see 1.4).

#### Tips

- Always give a role at creation — a resource without one cannot be assigned to anything.
- Bill and cost rates set here become the defaults every later assignment inherits.

### 1.2 Update a Resource

#### What it does

Changes a resource's name, active flag, default bill/cost rates, or Project Role.

#### Who it's for

Anyone maintaining the delivery roster.

#### Why use it

It is the supported way to repair a resource that is missing a role, and to deactivate someone who has left without deleting their history.

#### How to Use It

*"Set Maria's role to Solution Architect"* or *"deactivate Tom's resource — he's left"*.

#### Tips

- Deactivating preserves every assignment and schedule; deleting is never offered.

### 1.3 Placeholder Resources

#### What it does

Creates an unnamed resource that stands in for a role you have not filled — a "Developer" who is not anyone yet — and which assigns and schedules exactly like a real person.

#### Who it's for

PMs planning ahead of hiring or of a staffing decision.

#### Why use it

Plans rarely wait for names. A placeholder lets the plan carry realistic hours now, and transfer them intact later.

#### How to Use It

*"Add a placeholder Developer and book them 20 hours a week on Acme."* Klient's own convention names these with a `(P)` prefix — `(P) Developer`, `(P) QA` — and the skill matches whatever convention the org already uses.

#### Tips

- When the real person is known, that is a **swap** (2.3) — the schedule and role transfer to them.
- Placeholders need a Work Schedule too.

### 1.4 Work Schedule

#### What it does

Creates the record holding a person's standard week — hours per weekday, target utilization, and the org's holiday schedule.

#### Who it's for

Anyone creating a new resource. Resources set up through the Klient UI usually have one already.

#### Why use it

Klient cannot build a booking without knowing the standard week. It is also what shapes every later booking: 20 hours a week lands across four days for someone on a four-day week, not five.

#### How to Use It

The skill checks after creating a resource and offers to create one. **It asks what the person's week actually is rather than assuming nine to five** — part-time, compressed and four-day weeks are common, and this record is the basis of everything that follows.

#### Tips

- One schedule per resource; a second attempt is refused and returns the existing one.
- The weekly total is a formula and is never written.

## 2. Assignments

### 2.1 Assign to a Project

#### What it does

Creates a Project Assignment, defaulting dates from the project and rates from the resource, with an optional role and status.

#### Who it's for

Anyone putting a person on a piece of work.

#### Why use it

It is the foundation record: task-level work cannot exist without it. The skill sets the fields Klient actually requires, including the project lookup that is a common trap.

#### How to Use It

*"Put Maria on the Acme Implementation as a Developer from July 15."*

#### Tips

- Status can be set at creation — soft-book a pipeline project from the start rather than correcting it later.
- An assignment cannot be moved to a different project; that field is locked after creation.

### 2.2 Assign to a Task

#### What it does

Creates a Task Assignment and **auto-creates the prerequisite Project Assignment** when one is missing, in the correct order. The assignment's status is derived from the task's current status.

#### Who it's for

PMs assigning specific work rather than whole-project involvement.

#### Why use it

It removes the ordering rule entirely — you do not have to remember to create the project assignment first.

#### How to Use It

*"Assign Sam to the Data Migration task."* The skill reports whether a project assignment was created for you.

#### Tips

- Assigning to a not-yet-started task produces a pipeline-stage assignment by design, derived from the task.
- A task assignment that carries hours and dates needs the resource to have a Work Schedule (1.4).

### 2.3 Swap One Person for Another

#### What it does

Repoints an existing assignment to a different resource. **The schedule, role, dates and rates all carry over** — it was the same booking; only the person changed.

#### Who it's for

Anyone handling a reallocation, a departure, or filling a placeholder.

#### Why use it

Done by hand, people close one assignment and build another — and the carefully planned weekly schedule dies with it. A swap preserves the plan.

#### How to Use It

*"Replace Sam with Lee on Acme."* The skill previews who is being replaced and confirms the schedule carries over before writing.

#### Tips

- Works at both project and task level.
- If you instead want the first person's booking kept as history, that is a close plus a new assignment — say so, because the two produce very different records.
- Confirm the incoming person has a Work Schedule.

### 2.4 Hold and Release

#### What it does

Puts a task assignment on hold, and releases it again.

#### Who it's for

PMs pausing work that is blocked but not cancelled.

#### Why use it

It records a pause without destroying the booking or losing the person's place in the plan.

#### How to Use It

*"Put Sam's assignment on the API task on hold"* … later … *"release it"*.

### 2.5 Close an Assignment

#### What it does

Sets an assignment's status to closed — the skill's equivalent of taking someone off work.

#### Who it's for

Anyone ending someone's involvement.

#### Why use it

The skill never deletes. Closing keeps the record, the hours and the history, which matters when someone asks months later what was planned.

#### How to Use It

*"Take Alex off this project."* The skill states plainly that it closed the assignment rather than removing it.

## 3. Scheduling — Weekly Planned Hours

### 3.1 Book Hours

#### What it does

Writes a week of planned hours against a project or task assignment, one week per record, normalized Monday to Sunday.

#### Who it's for

Anyone committing a person's time to work.

#### Why use it

The skill interprets how you phrase the hours and lays them out correctly, then **shows you the whole plan week by week before writing anything**.

#### How to Use It

*"Give Sam 20 hours a week on Acme for July."* You see each week and its day split, and nothing is written until you approve.

#### Tips

- **The qualifier matters.** "4 hours every day" is a per-day rate — twenty hours in a standard week. "4 hours" with no qualifier is a total spread across the whole period. The skill preserves the distinction exactly as you said it.
- Hours are shaped to the person's own standard week, not a hardcoded eight-hour day.
- Salesforce itself will accept two schedule rows for the same week, which double-counts the hours. The server's refusal is what prevents it — when you are told the week exists, edit it (3.2).

### 3.2 Edit a Booked Week

#### What it does

Changes the hours on a week that is already scheduled. Only the days you name change; the rest keep their values.

#### Who it's for

Anyone adjusting a commitment.

#### Why use it

It is the correct response when a week already exists — and the guard against creating a duplicate week.

#### How to Use It

*"Change that week to 12 hours"* or *"set Tuesday to 6"*.

### 3.3 Move Hours to Another Period

#### What it does

Relocates booked hours from one period to another — writing the target weeks first, then zeroing the source.

#### Who it's for

PMs handling a slipped start date or a deferred phase.

#### Why use it

It is a multi-step operation with an ordering trap: writing the target first means a failure can never leave the hours simply gone.

#### How to Use It

*"Move Roxanne's hours from next week to August."* Both sides are previewed — the weeks being emptied and the weeks being filled — before anything is written.

#### Tips

- The source rows are zeroed, never deleted.

## 4. Reading What Is Staffed

### 4.1 Who Is on a Project

#### What it does

Lists every resource assigned to a project with their role, status, dates and total scheduled hours.

#### Who it's for

Anyone reviewing a team before a change.

#### How to Use It

*"Who's on the Acme Implementation?"*

### 4.2 What Someone Has Booked

#### What it does

Reports a person's booked hours in a date window, alongside what their Work Schedule says their standard week is.

#### Who it's for

Anyone about to book someone and wanting to see their existing commitments.

#### Why use it

These are facts you can act on — *"Maria has 24 hours booked the week of July 20 against a 40-hour week."*

#### Tips

- This is deliberately **not** an availability answer — see below.

## What SKILL Assignment1 Does Not Do

- **It never deletes.** Removing someone closes the assignment; clearing a week zeroes the hours; a departed person is deactivated. History always survives.
- **It does not rank who is available.** It reports booked hours and standard weeks — facts. Genuine availability must subtract approved time off and holiday-calendar hours, which this skill does not read. That analysis belongs to the STAFFY agent in Klient PSA, and the skill points you there rather than approximating.
- **It reports planned hours, not logged time.** Actual time worked lives in timesheets — that is SKILL Time 1.
- **It does not build project plans.** Projects, tasks, phases and dependencies are SKILL Project 1.
- **It does not write formula or rollup fields** — schedule rates, amounts and totals are computed by Klient — and it never changes record ownership.

## Quick Reference Index

| I want to… | Say | Section |
| --- | --- | --- |
| Add a new person | "Add Maria as a Developer resource" | 1.1 |
| Fix a resource missing a role | "Set Maria's role to Developer" | 1.2 |
| Staff a role before hiring | "Add a placeholder Developer" | 1.3 |
| Record someone's standard week | Prompted automatically after 1.1 | 1.4 |
| Put someone on a project | "Put Maria on Acme as a Developer" | 2.1 |
| Put someone on a task | "Assign Sam to the Data Migration task" | 2.2 |
| Replace one person with another | "Replace Sam with Lee on Acme" | 2.3 |
| Pause an assignment | "Put Sam's assignment on hold" | 2.4 |
| Take someone off the work | "Take Alex off this project" | 2.5 |
| Book weekly hours | "Give Sam 20 hours a week for July" | 3.1 |
| Change a booked week | "Change that week to 12 hours" | 3.2 |
| Shift hours to a later period | "Move her hours to August" | 3.3 |
| See the team on a project | "Who's on Acme?" | 4.1 |
| See what someone has booked | "What does Maria have booked in July?" | 4.2 |
