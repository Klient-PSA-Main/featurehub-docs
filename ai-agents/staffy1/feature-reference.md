---
title: "STAFFY1 - Feature Reference"
type: "Feature Reference"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2ZZKA0"
keywords: "STAFFY1 reference, AI resource management, capacity scan, utilization forecast, plan vs actual variance, staffing gaps, resource matching, conflict alert, offload, resource request, schedule hours, assignment lifecycle, agent instructions, Klient PSA agent, Agentforce"
---

# STAFFY1 - Feature Reference

> Complete reference for STAFFY1, the AI resource-management assistant for Klient PSA: 26 sub-features across the chat interface, capacity and trends, staffing gaps and match, risks and rebalancing, scheduled hours, assign

*Feature Reference · [STAFFY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2ZZKA0)*

---

Feature Reference

# STAFFY1

Comprehensive documentation for all STAFFY1 capabilities: the chat interface, the staffing workflows — capacity and trends, staffing gaps and match, risks and rebalancing, scheduled hours, and assignments and resource requests — plus configuration and access, project and task work management, and the Agent Instructions that bound what STAFFY1 may show. STAFFY1 runs on Salesforce Agentforce with 14 subagents and 30 actions.

## How STAFFY1 Works

STAFFY1 is an AI resource-management assistant for Klient PSA, delivered as a chat assistant (the **staffyAgent** Lightning Web Component, an Agentforce Employee Agent). You ask it about your team in plain language and it reads live capacity, finds staffing gaps, proposes best-fit resources with its reasoning, and makes the staffing changes you approve. STAFFY1 answers in English.

#### What it draws from

Planned task hours (`Krow__Task_Assignment_Schedule__c`), work schedules, approved time off and holidays, and your projects, tasks, assignments and resource requests. Hours people actually logged (`Krow__Timesheet_Split__c`) are read only by Plan vs Actual Variance ([2.3](#feature-2-3)).

#### Who it's for

Resource managers, delivery leaders and project managers: the people who decide who works on what, and when.

#### Why use it

The weekly staffing review that meant reading a grid, filtering it and reconciling numbers by hand becomes a question. The answer arrives where you asked it, with the next action one tap away.

#### Three rules that apply to every capability below

- **Planned, not actual.** Every capacity number STAFFY1 reports comes from schedules and looks forward. Only **Plan vs Actual Variance** (2.3) reads logged timesheets. STAFFY1 will not present one as the other.
- **Active projects only.** Capacity, forecast, offload, and resource detail count hours on projects whose **Project Status** is **In Progress** or **At Risk**. Staffing Gaps, Match, and Conflict Alert are narrower still and cover In Progress projects only. Archived projects and projects excluded from the planner are always ignored.
- **Nothing is written without explicit approval.** Every write action previews first and applies only after you confirm that specific preview. Changes are recorded against the invoking user's name and timestamp in the Salesforce audit trail, so a write made through STAFFY1 is as traceable as one made by hand.

**Replies say only what happened.** STAFFY1 never reports a record as created, changed, booked or removed unless the action it called returned that it was, and it never shows a person, project, figure or table row that an action did not return.

**STAFFY1 can make mistakes. Review before approving assignments.**

 1. Chat Interface

[1.1 Chat Component](#feature-1-1) [1.2 Welcome, About and Starters](#feature-1-2) [1.3 Tables, Links and Chips](#feature-1-3) [1.4 AI Disclaimer](#feature-1-4)

 2. Capacity and Trends

[2.1 Capacity Scan](#feature-2-1) [2.2 Multi-Week Forecast](#feature-2-2) [2.3 Plan vs Actual Variance](#feature-2-3) [2.4 Entity Detail](#feature-2-4)

 3. Staffing Gaps and Match

[3.1 Staffing Gaps](#feature-3-1) [3.2 Match](#feature-3-2) [3.3 Approve and Create Assignments](#feature-3-3) [3.4 Assignment History](#feature-3-4)

 4. Risks and Rebalancing

[4.1 Conflict Alert](#feature-4-1) [4.2 Offload](#feature-4-2) [4.3 Full Staffing Review](#feature-4-3)

 5. Schedule Hours

[5.1 Schedule Hours](#feature-5-1)

 6. Assignment Lifecycle

[6.1 Assignment Lifecycle](#feature-6-1) [6.2 Resource Requests](#feature-6-2)

 7. Configuration and Access

[7.1 STAFFY1 Agent Access](#feature-7-1) [7.2 Agent, Subagents and Actions](#feature-7-2) [7.3 Security and Data Access](#feature-7-3)

 8. Work Management

[8.1 Create and Update Records](#feature-8-1)

 9. Agent Instructions

[9.1 Where Instructions Live](#feature-9-1) [9.2 What a Directive Can Say](#feature-9-2) [9.3 How Enforcement Behaves](#feature-9-3) [9.4 What STAFFY1 Says About Its Scope](#feature-9-4)

---

## 1. Chat Interface

### 1.1 STAFFY Chat Component (staffyAgent LWC)

The single embedded chat surface, placeable on several kinds of Lightning page.

#### What it does

Delivers the STAFFY1 conversation through the **staffyAgent** Lightning Web Component, which talks to Agentforce through `StaffyBotController`. On Home, App and Record pages it exposes one property, **Agent API Name**, defaulting to `STAFFY1`, so no configuration is needed unless your agent has a different Developer Name.

#### Who it's for

Every STAFFY1 user. Salesforce administrators choose the placement; end users find the chat where the administrator put it.

#### Why use it

One component covers every staffing workflow. Users learn one surface instead of moving between the Resource Planner, task reports and record pages.

#### Supported Placements

| Placement | Where to configure | Good for |
| --- | --- | --- |
| **Home Page** (recommended) | Lightning App Builder → Home Page | The landing page resource managers already open every morning |
| App Page | Lightning App Builder → new App Page | A dedicated staffing assistant page |
| Record Page | Lightning App Builder → record page | Keeping STAFFY1 in context on a Project or Resource record |
| Tab | Setup → Tabs → Lightning Component Tabs | STAFFY1 in its own tab in the navigation bar |

#### Tips

- The Home page is the recommended default. The Klient PSA home page is managed, so clone it, add the component to the clone and activate the clone.
- Leave **Agent API Name** at `STAFFY1` unless your agent has a different Developer Name. The setup steps are in the STAFFY1 Admin Guide.

### 1.2 Welcome Screen, About and Starter Actions

Explains STAFFY1's own methodology, and offers one-tap starter actions for common requests.

#### What it does

Answers questions about STAFFY1 itself with fixed, authoritative text: how utilization is calculated, what the thresholds are, whether numbers are planned or actual, what data is read, and how the approval model works. Also returns five tappable starter actions.

#### Who it's for

New users getting oriented, and experienced users who need to explain or defend a number to someone else.

#### Why use it

The methodology answers are held as fixed text rather than generated, so the explanation of the math is consistent every time and never paraphrased into something subtly wrong.

#### The Five Starter Actions

| Action | What it runs |
| --- | --- |
| **Capacity Scan** | This week's load against capacity for every active resource. |
| **Staffing Gaps** | Flagged tasks on In Progress projects, sorted by deadline. |
| **Match** | Best-fit resource for each open role, with reasoning. |
| **Conflict Alert** | Over-allocations, deadline risks, and cascading gaps. |
| **Run staffing review** | Capacity, open roles, matches, and conflicts in one pass. |

#### How to Use It

1. Ask **"what can you do"** or **"help me get started"** to see the starter actions.
2. Ask a methodology question directly, for example **"how do you calculate utilization"**, **"what thresholds do you use"**, **"are these numbers planned or actual"**, or **"why don't pipeline projects show"**.

#### Tips

- The methodology answer states both scopes explicitly, including that gap, match, and conflict reports are narrower than capacity. It is the quickest way to settle a disagreement about a number.
- Starter actions send the full, well-formed question for you, which is the fastest way to get a complete answer without phrasing it yourself.
- "What can you do" returns the action list. "How do you calculate" returns the methodology. They are different answers.

### 1.3 Tables, Record Links and Action Chips

How STAFFY1's replies look in the chat, and what you can tap.

#### What it does

Renders the tables STAFFY1's actions build in Apex, such as capacity, gaps, matches and week-by-week previews, as tables in the chat. Names of people, projects and tasks link to their records. **Action chips** under a reply, such as *Match* on a gap row, *Details* on a capacity row and *Approve* or *Confirm* under a preview, send the next question for you when tapped.

#### Who it's for

Every STAFFY1 user.

#### Why use it

You move from a capacity scan to a person's detail card, or from a gap to a proposal, without retyping names or record Ids.

#### Sanitized Rendering

- Record names are shown as text: a name that contains HTML cannot run as code in the chat.
- Links open only Salesforce pages in your org or web pages over http or https; any other link shows as plain text.

#### Tips

- Tables are built in Apex and shown as returned, so the figures you read are the figures the action calculated.
- Tapping a chip is the same as typing its question; the reply follows the same approval rules.

### 1.4 AI Disclaimer

A reminder that stays on screen.

#### What it does

The chat footer always reads *"STAFFY1 can make mistakes. Review before approving assignments."*

#### Who it's for

Every STAFFY1 user.

#### Why use it

Staffing changes affect people's weeks. The disclaimer keeps the preview-then-approve habit in front of users.

## 2. Capacity and Trends

### 2.1 Capacity Scan

Returns utilization, planned hours, available hours, and an allocation status for every active Klient PSA resource — for a single week, or across any window up to 13 weeks. It is also the **sourcing** lane: give it a headcount and an hours total and it names who can actually sustain the work.

#### What it does

Reports capacity per active resource with a status of Available, At capacity, or Over-allocated — one week by default, or every week of a window you name. Supports filtering by role, status, utilization threshold, free hours, and result count.

#### Who it's for

Resource Managers, Delivery Leaders, and Project Managers deciding who can absorb work this week, next week, or across a multi-week engagement that has not been planned yet.

#### Why use it

Answers the bench question in one sentence instead of a filtered report, using the same availability basis as the Klient PSA Resource Planner — and answers "can we staff this?" before the work exists as a task.

![STAFFY chat panel showing a capacity table listing each resource with utilization percentage, planned hours, available hours, and status](https://klient.com/wp-content/uploads/2026/08/staffy1-weekly-capacity-scan-utilization-free-hours-status.png)

#### How Utilization Is Calculated

STAFFY1 uses the Resource Planner Availability basis:

- **Numerator** — scheduled task hours, plus approved time off, plus holidays.
- **Denominator** — the resource's work-schedule capacity, which defaults to 40 hours per week.
- **Capacity basis** — raw work-schedule hours by default. Say **"apply target utilization"** to scale capacity by each resource's Target Utilization percentage, which mirrors the planner's own toggle and is off by default.

#### Status Thresholds

| Status | Utilization | Meaning |
| --- | --- | --- |
| **Available** | Below 90% | Has room to take additional work. |
| **At capacity** | 90% to 100% | Fully committed. Adding work risks a slip. |
| **Over-allocated** | Above 100% | Scheduled beyond capacity. Needs rebalancing. |

#### Scope

Only scheduled task hours on **active** projects count toward allocation. Active means a **Project Status** (`Krow__Project_Status__c`) of **In Progress** or **At Risk**. Hours on **Pipeline**, **On Hold**, **Complete**, and **Canceled** projects are excluded, and archived projects (`Krow__Archived__c`) and projects excluded from the planner are always ignored.

At Risk projects are deliberately included, because troubled delivery work still consumes real capacity. Excluding them previously caused a resource sitting at 200% in the planner to read as merely "At capacity" in STAFFY1.

The Resource Planner grid applies *no* project-status filter, so STAFFY1's figures are lower than the grid for any resource holding scheduled hours on an inactive project, and identical everywhere else. The **Basis** line printed underneath every capacity table restates this scope, so you can always confirm what a given number counted.

This scope applies to *capacity*. **Staffing Gaps** (3.1), **Match** (3.2), and **Conflict Alert** (4.1) are narrower — **In Progress only**. The asymmetry is deliberate, and it means At Risk work raises a resource's utilization without appearing as a staffing gap or in a match proposal.

#### Window: One Week or Many

The scan defaults to a **single week**. Name a longer span in your own words — **"for 6 weeks"**, **"from October 1 for 6 weeks"**, **"the next 3 weeks"** — and it reports every week of that window instead.

Klient PSA holds scheduled capacity **per week** (one Task Assignment Schedule row per week), so a window is always evaluated in whole weeks and **snapped outward** to cover what you asked for: a mid-week start moves back to the week start, and an end date is extended to the end of its week. Charging a whole week of load against a part-week of capacity would break the Resource Planner parity, so the snap is deliberate — and the **Applied** line printed under every report states it explicitly whenever your dates were moved.

The window is capped at **13 weeks**. Ask for longer and the scan reports 13 weeks and says that it capped.

A multi-week scan adds four columns, and ranks by **Sustainable** rather than by the window total:

| Column | What it tells you |
| --- | --- |
| **Free (bookable)** | Total free hours across the window, counting only weeks that have room. An over-booked week contributes zero rather than a negative, so an idle week can never bankroll a swamped one. |
| **Sustainable** | The most this person can take *every* week of the window without breaking any single week. This is the number to book against. |
| **Worst week** | The tightest week in the window. A negative figure, flagged with a warning icon, means the person is already over-booked in at least one week. |
| **Can cover?** | Shown only when you state a demand. Tested against **Sustainable**, never against the window total. |

**Available** is the window aggregate and can be flattered by a single idle week. **Sustainable** is the honest number for a level-loaded booking, which is why multi-week answers rank on it.

#### Sourcing: Staffing Work That Is Not a Task Yet

When you are sizing an engagement rather than filling an existing task, state the demand and the scan answers it directly: **"I need 2 Project Managers for 6 weeks, 240 hours total"**.

- The per-person share is derived in Apex, not inferred in prose: total hours divided by headcount gives the share each person carries across the window, divided again by the number of weeks to give a weekly rate. The **Applied** line shows the whole calculation.
- Each candidate is tested on **Sustainable** — can they carry that rate *every* week — so a resource who is free in week one and swamped for the rest cannot qualify.
- A verdict is stated *above* the table: everyone you need qualifies, only some of them do, or nobody can sustain the rate. When fewer people qualify than you asked for, it says so plainly rather than padding the list.
- Candidates who can cover are sorted to the top. Those who cannot stay visible underneath as alternatives, ranked by sustainable hours, rather than being filtered away.
- An hours total on its own is enough to trigger this; headcount defaults to one person.

Use this lane, not **Match** (3.2), for any ask carrying a headcount, an hours total, or a multi-week span. Match proposes a person for tasks that *already exist*, and has no headcount or hours-total input at all.

#### How to Use It

1. Tap the **Capacity Scan** starter action, or ask a capacity question in your own words.
2. Name the week if it is not the current one, for example **"next week"** or **"week of July 20"**. STAFFY1 snaps to your org's configured week start automatically.
3. Layer on filters conversationally, for example **"who is over-allocated"**, **"only Business Analysts"**, **"anyone above 80 percent"**, **"who has at least 30 hours free"**, or **"top 5 by utilization"**.
4. Combine filters for pre-staffing questions such as **"I need a Consultant with 30 hours free next week"**.
5. Widen the window when the question spans more than a week, for example **"who is free from October 1 for 6 weeks"**, and read the **Sustainable** column rather than **Available**.
6. State a demand to get a direct verdict, for example **"staff 2 Project Managers for 6 weeks, 240 hours total"**.

#### Tips

- Comparing two named people works directly. Ask **"who has more capacity, Sam or Lee?"** and both appear with their utilization and free hours.
- For a deep profile of one person rather than a team table, see **Entity Detail** (2.4).
- Capacity Scan spans multiple weeks itself. Reach for **Multi-Week Forecast** (2.2) when you want the week-by-week heatmap and the trend note naming the first week someone frees up or tips over; reach for Capacity Scan when you want to know what a person can sustain across the whole window, or whether a stated demand can be staffed at all.

### 2.2 Multi-Week Forecast

Returns a multi-week utilization heatmap per active resource, plus per-person trend notes.

#### What it does

Produces a week-by-week utilization grid across a horizon you choose, defaulting to 4 weeks and capped at 12. Filtered to one person, it adds a trend note naming the first available week and the first over-allocated week.

#### Who it's for

Resource Managers and PMOs planning a quarter, and anyone tracking whether a specific person is heading toward overload.

#### Why use it

Shows where the plan breaks down before it does, and answers "when is this person free again" with a specific week rather than an estimate.

#### How to Use It

1. Ask for a horizon, for example **"forecast utilization for the next 8 weeks"**. Omit the horizon to get the 4-week default.
2. For one person's trajectory, name them: **"is Sam trending toward overload"** or **"when does Lee dip back to available"**.
3. Read the trend note for the exact week a filtered resource becomes available and the first week they tip over 100 percent.

#### Tips

- Requests for a single week are answered by **Capacity Scan** (2.1) instead, which supports the full filter set.
- The 12-week cap is a hard limit. For longer-range planning, run consecutive forecasts.
- Scope matches Capacity Scan: active projects only, meaning In Progress or At Risk.

### 2.3 Plan vs Actual Variance

Compares planned hours against actual logged timesheet hours for a completed week.

#### What it does

Reports who logged more or less than was planned for a completed week, defaulting to the last completed week. This is the only STAFFY1 capability that reads actual logged timesheets.

#### Who it's for

Delivery Leaders and PMOs running a retrospective, and anyone validating whether schedules reflect reality.

#### Why use it

Identifies who over-burned and where estimates are systematically wrong, which is the feedback loop that makes future planning more accurate.

#### How to Use It

1. Ask **"did last week go to plan"**, **"who over-burned"**, or **"who logged more than planned"**.
2. Name a different week to move the window, for example **"the week of July 20"**.

#### Tips

- Actual hours are read from timesheet splits (`Krow__Timesheet_Split__c`) and their parent weekly timesheet (`Krow__Timesheet__c`). Which rows count can be constrained by administrator-configured Agent Instructions (9.1), for example to approved timesheets only.
- For broader utilization reporting on actuals, use the Klient PSA utilization reports.

### 2.4 Entity Detail

Detail cards for one named resource, project, or task.

#### What it does

Returns a focused card for a single entity: a resource with status, utilization, projects, and tasks; a project with status, dates, scheduled resources, and open gaps; or a task with assignees, hours, required skills, and why it is at risk.

#### Who it's for

Anyone who needs the full picture on one person, one project, or one task rather than a portfolio view.

#### Why use it

Explains the number behind a status. When someone reads as over-allocated, this shows which projects and tasks are driving it.

#### How to Use It

1. Name the entity: **"what is Sam working on"**, **"who is working on Acme Onboarding"**, or **"who is assigned to the Discovery task"**.
2. If several records share a name, STAFFY1 asks which one you mean rather than guessing. Naming the project alongside a task resolves it in one step.
3. Follow up in context. Questions like **"any gaps on it"**, **"who else could do it"**, or **"what about next week"** stay on the same entity.

#### Tips

- This is the fastest way to explain a utilization figure, because it lists the exact projects and tasks behind it. Use it when a number does not match the Resource Planner.
- Tapping a chip in any STAFFY1 table passes the exact record identifier, so the right record is targeted even when names repeat across projects.
- Multi-week questions about one person, such as **"when will Lee be free again"**, are answered by **Multi-Week Forecast** (2.2) rather than the single-week card.

## 3. Staffing Gaps and Match

### 3.1 Staffing Gaps

Reports every flagged In Progress task with estimated hours, classified by exact hour comparison and grouped by project.

#### What it does

Compares estimated, scheduled, and logged hours on each task and flags it as at risk, under-staffed, or over-staffed. Each row shows all three hour figures, the reason for the flag, and a suggested next action.

#### Who it's for

Project Managers and Resource Managers deciding where to add or remove capacity.

#### Why use it

Turns a staffing review into a work list. The classification is arithmetic on your own hour fields, so it is reproducible and auditable.

#### Gap Classifications

| Classification | Condition | What it means |
| --- | --- | --- |
| **At risk** | Logged hours exceed estimated or scheduled hours | The task is already consuming more than was planned for it. |
| **Under-staffed** | Scheduled hours are less than estimated hours | Not enough capacity is booked to finish the work as estimated. |
| **Over-staffed** | Scheduled hours exceed estimated hours | More capacity is committed than the estimate requires, which may be reclaimable. |

#### How to Use It

1. Tap the **Staffing Gaps** starter action, or ask **"where are my staffing gaps"** or **"which tasks need a resource"**.
2. Read the results grouped by project, with a suggested action per gap.
3. Ask for a flat list sorted by deadline instead of project grouping if that suits the review better.
4. Tap the **Match** chip on a row to get a proposed resource for that specific task.

#### Tips

- Scope here is narrower than for capacity: gap reports cover **In Progress** projects only. Work on At Risk, Complete, On Hold, or archived projects is not flagged, even though At Risk work does count toward utilization in **Capacity Scan** (2.1).
- Tasks need estimated hours (`Krow__Estimated_Hours__c`) for the comparison to be meaningful. Tasks without an estimate cannot be classified as under-staffed or over-staffed.
- Run this after a **Capacity Scan** (2.1) so you know who is free before you look at what needs filling.

### 3.2 Match

Proposes the best-fit resource for open tasks that **already exist**, with plain-language reasoning, and never proposes anyone at or above 100 percent utilization. Capacity is always scored against a **single week**.

#### What it does

Scores candidate resources on free hours, role, skills, and prior history on the project, then returns one proposal per task with the reasoning behind the score. Read-only: proposals are not assignments.

It needs a scope — a task, a project, or an explicit portfolio sweep — and it has no headcount or hours-total input.

#### Who it's for

Resource Managers filling open roles, and Project Managers who want a defensible starting point rather than a blank field.

#### Why use it

Removes the manual cross-check between who is free and who is qualified, and guarantees the suggestion does not create a new over-allocation.

![STAFFY match table proposing a resource for each open task, showing free hours, role, and the plain-language reason for each recommendation](https://klient.com/wp-content/uploads/2026/08/staffy1-match-proposals-best-fit-resource-reasoning.png)

#### Scoring Inputs

- **Free hours** — remaining capacity in the target window. Anyone at or above 100 percent is excluded outright.
- **Role** — the resource's project role compared against the role the task calls for.
- **Skills** — skills and certifications on the resource compared against skills required by the task.
- **Project history** — whether the resource has worked on this project before, which reduces ramp-up.

Each proposal shows its reasoning, so you can tell whether a suggestion rests on availability alone or on genuine fit.

#### Scope Is Required

Match will not sweep the portfolio unless you ask it to. A request with no task, no project, and no explicit "every open task" returns a short message naming the three ways to scope it — and writes nothing, proposes nobody.

The guard exists because an unscoped sweep returns the org's *oldest overdue* tasks, which is never the right answer to a question about which people have capacity. Asked "who can take 120 hours over the next 6 weeks", Match previously answered with a table of overdue work under a today-stamped header, with an Approve chip on every row. It now points you to **Capacity Scan** (2.1) instead, which is the lane that takes a headcount, an hours total, and a multi-week window.

#### Capacity Basis: One Week

Match scores every candidate against a **single week** of capacity, and the report header names the week it evaluated. Ask for a longer span and the report says so underneath rather than quietly answering for one week: *you asked for a window ending [date], but match proposals are scored against a single week*. For a longer span, ask for capacity instead.

#### How to Use It

1. Ask for a scope — this is required. Name **one task** ("propose a match for the Discovery session task"), name **a project** ("match all open tasks on Acme Onboarding"), or ask explicitly for the whole portfolio (**"match every open task"**).
2. Review each row's proposed resource, free hours, and reasoning.
3. To swap a candidate, ask **"propose someone else"** or **"not Sam, who else?"**. STAFFY1 returns the next-best candidate and excludes everyone already proposed for that task.
4. To reject a row, say **"leave that task unassigned"**. Rejection means omission: nothing is ever written for a rejected row.
5. To act on a single row, tap its **Approve** chip, which starts the task-scheduling flow in **Schedule Hours** (5.1) and asks for hours and dates.
6. To act on the whole set, approve in words and continue in **Approve and Create Assignments** (3.3).

#### Tips

- You can constrain candidates up front by naming required skills or excluding specific people.
- A row's **Approve** chip and a bulk approval are different paths. The chip books specific hours on one task; bulk approval writes the whole proposal set.
- Someone at 90 to 100 percent can still be proposed, because only 100 percent and above is excluded. Check the utilization column if you want genuine slack rather than a full week.
- The words "staff" or "who can" do not make it a Match question. If the work is not a task yet, or you are asking which *people* have room, that is **Capacity Scan** (2.1).

### 3.3 Approve and Create Assignments

Writes an approved set of match proposals to Klient PSA as task assignments, behind a two-step gate.

#### What it does

Creates Task Assignment records (`Krow__Task_Assignment__c`) from proposals produced by Match (3.2), Offload (4.2), or Full Staffing Review (4.3). Writes only the rows you approved.

#### Who it's for

Resource Managers committing a reviewed batch of staffing decisions.

#### Why use it

Removes manual re-entry of decisions already made in the conversation, without giving up the approval step that keeps the agent safe to use.

#### The Two-Step Write Gate

This action is gated on the server, not only in the conversation:

1. **Preview** — STAFFY1 shows the exact proposal set it intends to write, and states that no records have been written yet.
2. **Approve** — you approve in words, for example **"I approve"** or **"approve all proposals"**.
3. **Write** — the write is accepted only when the same proposal set was previewed first and carries the confirmation value issued with that preview. An approval that skips the preview returns the preview instead of writing.

The practical effect: STAFFY1 cannot write a proposal set you never saw, and it cannot reuse an approval from an earlier, different set.

#### How to Use It

1. Run **Match** (3.2) or **Full Staffing Review** (4.3) to generate proposals.
2. Adjust the set: change hours on a row, reject rows you do not want, or swap a proposed resource.
3. Approve in words. To approve a subset, say so, for example **"approve all except the Acme row"**.
4. Confirm the preview. Only rows in the approved set are created.

#### Tips

- STAFFY1 reports an assignment as created only when the write actually returned its result. If an action fails, it says so rather than presenting a success table.
- A single row's **Approve** chip is not a bulk approval. It routes to **Schedule Hours** (5.1), which asks for hours and dates first.
- Booking specific hours on a specific task is **Schedule Hours** (5.1). This action creates the assignments themselves.

### 3.4 Assignment History

Lists assignments created recently, including those written through STAFFY1 approvals.

#### What it does

Returns assignments created by the current user over a lookback window, defaulting to the last 7 days.

#### Who it's for

Anyone verifying what was committed in a previous session, and reviewers auditing recent staffing changes.

#### Why use it

Closes the loop on approval-gated writes. You can confirm exactly what landed without leaving the conversation.

#### How to Use It

1. Ask **"what did you create last session"**, **"what assignments were created this week"**, or **"audit recent assignments"**.
2. Set the window with a timeframe phrase: today or last session covers 1 day, this week covers 7 days, and this month covers 30 days.

#### Tips

- The view is scoped to the current user's created records. Because writes are attributed to the person who invoked the agent, assignments made through STAFFY1 appear here under your own name.
- For a full field-level history of a specific record, use the standard Salesforce record history on that record.

## 4. Risks and Rebalancing

### 4.1 Conflict Alert

Combines over-allocations, deadline risks, burn risks, and cascading gaps into one report, and supports what-if checks on proposed pairings.

#### What it does

Runs a full risk sweep for a period you name, listing over-allocations with the projects driving them, deadline and burn risks, and gaps that cascade from them. Accepts proposed resource and task pairings to test before you commit.

#### Who it's for

Resource Managers doing a pre-approval risk review before writing a batch of assignments.

#### Why use it

Catches the second-order consequence. Filling one gap can break coverage elsewhere, and this shows that before the assignment exists.

#### How to Use It

1. Ask explicitly for a conflict check or a risk sweep. Narrow single-aspect questions such as "who is over-allocated this week" are answered by **Capacity Scan** (2.1) instead.
2. State the period in your own words, for example **"this week"**, **"last week"**, **"week of July 20"**, **"July"**, or an explicit date range.
3. For a what-if, name the pairing: **"if I put Sam on the Acme task, does it break coverage?"**. Names are resolved for you, and any name that cannot be resolved uniquely is called out in a note.

#### Tips

- This action is read-only. It reports risk and writes nothing.
- Task selection here covers **In Progress** projects only, matching Staffing Gaps rather than the wider capacity scope.
- Once you know who is over-allocated, **Offload** (4.2) walks through fixing it.

### 4.2 Offload

A guided flow for moving work off an over-allocated resource, one task and one block of hours at a time.

#### What it does

Lists an over-allocated resource's scheduled tasks, then walks you through choosing which task to relieve, how many hours to move, and who takes them. Ends in a preview and an explicit confirmation.

#### Who it's for

Resource Managers rebalancing a specific person's week rather than reviewing the whole team.

#### Why use it

Turns "this person is at 130 percent" into a specific, reversible sequence of moves, with candidate takers found only once the hours to move are known.

#### How to Use It

1. Name the person: **"what should I reassign from Sam?"** or **"bring Sam under 100 percent"**.
2. Pick a task from the returned list, using its chip.
3. Choose the hours to move. You can move everything on the task, or a specific block such as a single day's hours.
4. Pick a taker from the candidates STAFFY1 surfaces once it knows how many hours are moving.
5. Confirm the preview to apply the move.

#### Tips

- Reassigning a whole task to someone else, rather than moving a block of hours, is handled by **Assignment Lifecycle** (6.1).
- Candidate takers are not searched until the hours to move are known, so an early absence of takers is not a signal that none exist.
- Scope matches Capacity Scan: active projects, meaning In Progress or At Risk.

### 4.3 Full Staffing Review

Runs capacity, staffing gaps, matches, and conflicts in one pass and returns a single combined report.

#### What it does

Chains four steps in order: Capacity Scan, Staffing Gaps, Match, then Conflict Alert. Returns all four sections together in one response. Read-only.

#### Who it's for

Anyone preparing a weekly staffing call who wants the whole picture in one request.

#### Why use it

Replaces four separate asks with one, and orders the sections the way the decision actually flows: who is free, what needs filling, who should fill it, what breaks if you do.

#### How to Use It

1. Tap the **Run staffing review** starter action, or ask for a **full** or **complete** staffing review.
2. Name a specific week if you do not want the current one.
3. Ask to **apply target utilization** if you want capacity scaled by each resource's target rather than raw work-schedule hours.
4. Act on the proposals through **Approve and Create Assignments** (3.3) when you are ready.

#### Tips

- This is the one place STAFFY1 returns more than you literally asked for. Every other subagent answers only the question posed.
- The review proposes matches but writes nothing. Approval remains a separate, explicit step.

## 5. Schedule Hours

### 5.1 Schedule Hours

Books new scheduled hours and edits, moves, or deletes existing schedule rows, at project or task level.

#### What it does

Writes weekly schedule rows on a resource's project assignment (`Krow__Project_Assignment_Schedule__c`) or task assignment (`Krow__Task_Assignment_Schedule__c`). Understands weekly rates, totals, per-day rates, weekday splits, percentages, and natural period phrases.

#### Who it's for

Resource Managers and Project Managers committing capacity to work, and anyone correcting hours already booked.

#### Why use it

Books a month of hours in one sentence, with a week-by-week preview to check before anything is saved.

![STAFFY schedule-hours preview showing a week-by-week table of the hours about to be booked, stating that nothing has been written yet and offering a Confirm chip](https://klient.com/wp-content/uploads/2026/08/staffy1-approval-preview-pending-assignments.png)

#### Four Operations

| Operation | Use it to | Example |
| --- | --- | --- |
| **Book** | Add hours over a period | "Give Sam 20h/week on Acme for July" |
| **Edit** | Change hours already scheduled | "Change Sam's week of July 20 to 12h" |
| **Move** | Relocate hours to a different period | "Move Lee's hours from next week to August" |
| **Delete** | Remove scheduled hours | "Delete Sam's schedule on Acme for the week of July 20" |

#### How Hours Phrases Are Interpreted

The qualifier you use determines how hours are distributed. This distinction matters, because the same number means different things:

| You say | Interpreted as | Result |
| --- | --- | --- |
| "4 hours every day", "4 a day", "daily" | Per-day rate | 4 hours on every working day in the period. |
| "20 per week", "20h/week", "weekly" | Weekly rate | 20 hours in each week of the period. |
| "Mon 4, Tue 6" | Weekday split | Those specific hours on those specific weekdays. |
| "half time", "50 percent" | Percentage of capacity | Scaled against the resource's work schedule. |
| "8 hours", "60h" with no qualifier | Total | That total spread across the whole period. |

#### Read the preview before confirming

Because a bare number is read as a total rather than a daily rate, the week-by-week preview is the check that catches a misread phrase before it becomes a wrong booking.

#### Warnings the Preview Can Raise

Alongside the hours table, the preview surfaces two situations that only take effect after the write commits, so they are shown while the booking is still avoidable:

- **Hours landing on a non-working day.** If part of the booking falls on a day the resource does not work, the preview says so and warns that the hours will shortly be moved to the next working day, because Klient re-spreads a task's hours across working days only.
- **A date move that affects someone else.** If the booking extends a task's own start or due dates *and* other people already have hours on that task, the preview names them and warns that their day-by-day split can be replaced by an even spread. It suggests booking inside the task's current dates to avoid it.

When you are the **only** person booked on the task, no date warning appears. The task's dates simply follow your booking, which is the expected outcome of the request rather than a hazard, and is the normal case when you approve a match proposal onto an unstaffed task.

#### How to Use It

1. Name the resource, the project or task, the hours, and the period.
2. Keep the qualifier on your hours phrase so the distribution is unambiguous.
3. Review the week-by-week preview and any warning it raises.
4. Confirm explicitly to write the schedule.

#### Tips

- Booking hours on a task automatically assigns the resource to that task if they are not already a contributor. No separate add step is needed, and the preview tells you when this will happen.
- Tapping a match proposal's **Approve** chip lands here, and STAFFY1 asks how many hours and for which date range before previewing.
- If an edit, move, or delete reports no existing rows, book the hours instead.
- Adding hours to someone already assigned is a scheduling change, not a new assignment.
- Deletions are held to a stricter standard. A general agreement to an earlier question is not approval to delete, and very wide deletion scopes are restated before the preview.

## 6. Assignment Lifecycle

### 6.1 Assignment Lifecycle

Manages who is on a project and who contributes to a task: add, remove, swap, and reassign.

#### What it does

Creates and modifies Project Assignment records (`Krow__Project_Assignment__c`) and task contributions. Covers adding a resource with role, dates, status, and weekly pattern; removing one with all dependents; swapping one for another; and task-level owner, contributor, hold, release, and reassign operations.

#### Who it's for

Resource Managers changing project staffing, and Project Managers changing who owns or contributes to a task.

#### Why use it

Handles the dependent records for you. Removing someone from a project cleans up their task assignments, requests, and schedule rows in one confirmed operation instead of several manual ones.

#### Project-Level Operations

- **Add** — put a resource on a project with a role, dates, status, and weekly hours pattern. For example, "add Sam to Acme as a Developer from July 15 at 20h/week".
- **Remove** — take a resource off a project. The preview lists every dependent record that will be deleted: task assignments, requests, and schedule rows.
- **Swap** — replace one resource with another on the same project assignment. The schedule and role stay intact.

#### Task-Level Operations

- **Add or remove a contributor** on a specific task.
- **Set the owner** of a task.
- **Hold or release** a task assignment.
- **Reassign** a task from one resource to another.

#### Removals are destructive and are gated accordingly

The removal preview lists the dependent task assignments, requests, and scheduled hours that will be deleted. Approval must apply to that specific preview. A general agreement to an earlier, unrelated question is never treated as approval to remove.

#### How to Use It

1. State the operation, the resource, and the project or task.
2. For a reassignment, name both the current and the new resource.
3. Read the preview, paying particular attention to the dependent-record list on a removal.
4. Confirm explicitly to apply the change.

#### Tips

- If the resource, project, or role is unclear, STAFFY1 asks one short question rather than guessing.
- Adding hours to an existing assignment is **Schedule Hours** (5.1), not an add here.
- Filling a raised demand is **Resource Requests** (6.2), which keeps the request and assignment in step.

### 6.2 Resource Requests

Drives the demand workflow: raise a request for a role on a project, propose a resource against it, then book it.

#### What it does

Creates and advances Resource Request records (`Krow__Resource_Request__c`) through three stages. Booking flips the request, the application, and the placeholder assignment to Booked in one confirmed step.

#### Who it's for

Resource Managers and Delivery Leaders running a demand pipeline where roles are requested before a named person is committed.

#### Why use it

Keeps the request, the shortlist, and the resulting assignment in step with each other, so a booked request never leaves a stale placeholder behind.

#### The Three Stages

| Stage | What you say | What happens |
| --- | --- | --- |
| **Raise** | "Raise a Developer request on Acme for August" | Creates the request against the project and role, with optional dates and hours. |
| **Propose** | "Propose Sam for the ERP request" or "soft-book Lee" | Sets the request to Proposed and shortlists the named resource. |
| **Book** | "Book the proposed resource on the ERP request" | Flips the request, application, and placeholder assignment to Booked. With no resource named, books whoever is already proposed. |

#### How to Use It

1. State the operation and the project plus role, or name the request directly.
2. Review the preview. Booking is a real commitment because it books the assignment.
3. Confirm explicitly to apply the change.

#### Tips

- Naming a resource without naming an operation is read as a proposal, not a booking.
- Adding a person straight onto a project without a request is **Assignment Lifecycle** (6.1) instead.

## 7. Configuration and Access

### 7.1 STAFFY1 Agent Access Permission Set

The one permission set the package ships.

#### What it does

**STAFFY1 Agent Access** (`Staffy1_Agent_Access`) grants Apex class access to the 40 STAFFY1 classes: the Agentforce actions, the `StaffyBotController` chat controller and the engines they call. It grants no object permissions, no field permissions and no elevated user permissions.

#### Who it's for

Salesforce administrators assigning access, and security reviewers.

#### Why use it

Access to STAFFY1 is one assignment on top of the user's Klient PSA access, and it never widens what the user can see or change.

#### The Three Permission Sets a User Needs

- **STAFFY1 Agent Access** — STAFFY1's actions and chat component.
- **Access Agentforce Default Agent** — a standard Salesforce permission set, available once Agentforce is enabled.
- **The STAFFY1 agent's own permission set** — generated by Salesforce when the agent is created; it grants access to the agent itself.

#### Tips

- Assign STAFFY1 Agent Access alongside the user's Klient PSA permission sets, never instead of them; without Klient PSA access, replies come back empty.
- Field access to Agent Instructions is deliberately not included. Grant it only to the administrators who write the rules ([9.1](#feature-9-1)).

### 7.2 Agent, Subagents and Actions (Agentforce Builder)

The Agentforce agent behind the conversation, built in the new Agentforce Builder.

#### What it does

STAFFY1 is an Agentforce **Employee Agent** built in the new Agentforce Builder (Agent Script), with the API name `STAFFY1`. The agent has **14 subagents**, which between them expose **30 Apex invocable actions**. 14 of the actions are read-only; the other 16 write only after the user approves a preview.

#### Who it's for

Administrators who need to know how the agent reaches their org, and developers extending it.

#### Why use it

Subagents carry the reasoning rules; Apex carries the logic. Because all real work happens in Apex, behaviour stays deterministic and testable rather than depending on the model.

#### How the Agent Reaches Your Org

- The package carries the Apex, the chat component and the permission set. **The agent itself (its Agent Script) is not in the package**: Salesforce cannot ship one in a managed package.
- An administrator downloads the script for the installed version from the Klient Feature Hub and loads it, in Agentforce Builder or with the Salesforce CLI, then commits and activates a version. Every action target starts with `apex://KPSA004__`.
- In an org that already has STAFFY1 from the old builder, the CLI publishes the script as a new version of the existing STAFFY1 agent; the old version stays, inactive.
- This replaces the earlier upgrade step of removing every topic and adding them back. The steps are in the STAFFY1 Admin Guide.

#### Subagent to Action Mapping

| Subagent | Actions |
| --- | --- |
| **STAFFY Capacity** | Capacity Scan · Get Agent Instructions |
| **STAFFY Trends and Actuals** | Multi-Week Forecast · Plan vs Actual Variance · Get Agent Instructions |
| **STAFFY Staffing Gaps** | Staffing Gaps · Get Agent Instructions |
| **STAFFY Match** | Match · Get Agent Instructions |
| **STAFFY Risks and Rebalancing** | Conflict Alert · Offload · Get Agent Instructions |
| **STAFFY Approve and Audit** | Approve Assignments · Assignment History · Get Agent Instructions |
| **STAFFY Entity Detail** | Resource Detail · Project Staffing · Task Detail · Multi-Week Forecast · Get Agent Instructions |
| **STAFFY Help and Getting Started** | About · Starter Actions · Get Agent Instructions |
| **STAFFY Update Records** | Create Project · Create Task · Update Project · Update Task · Update Assignment · Get Agent Instructions |
| **STAFFY Schedule Hours** | Schedule Hours · Edit Schedule · Move Schedule · Delete Schedule · Get Agent Instructions |
| **STAFFY Assignment Lifecycle** | Assign Resource · Remove Resource · Swap Resource · Task Contributor · Get Agent Instructions |
| **STAFFY Resource Requests** | Resource Request · Get Agent Instructions |
| **STAFFY Full Review** | Full Staffing Review · Get Agent Instructions |
| **STAFFY Agent Instructions** | Get Agent Instructions |

#### Tips

- Do not edit the script. Each upgrade replaces it whole; use Agent Instructions ([9.1](#feature-9-1)) to shape what STAFFY1 shows.
- Every subagent loads the Agent Instructions first, so a constraint applies whichever subagent answers.

### 7.3 Security and Data Access Model

How STAFFY1 is constrained to what the signed-in user may already do.

#### What it does

Every STAFFY1 class is declared *with sharing*. The records STAFFY1 names in a reply are queried in `USER_MODE`, and its creates, updates and deletes run as the user with fields the user cannot edit stripped first, so the platform enforces record-, object- and field-level security on every write.

#### Who it's for

Security reviewers, Salesforce administrators, and anyone completing a vendor assessment.

#### Why use it

There is no separate STAFFY1 permission model to audit. Your Salesforce sharing and field-level security are STAFFY1's security model, enforced by the platform.

#### What This Means in Practice

- **Capacity totals use complete schedule data.** To calculate free hours and utilization the same way as the Resource Planner, STAFFY1 reads schedules, time off, holidays and work schedules in system context. The people, projects and tasks it shows are still queried as the user.
- **One write goes through Klient PSA's own planner.** Adding a resource to a task while booking hours uses the Resource Planner's own action, so hour splits and rollups match the planner. That action runs in system context, so STAFFY1 first checks the user can edit the task, and refuses when it cannot confirm it.
- **Approvals cannot be faked.** Approving proposed assignments needs a confirmation code that STAFFY1's own preview generates for that exact set of proposals.
- **Writes are attributed to the user.** STAFFY1 runs as an employee agent, so the audit trail records the person who approved each change.
- **Your data stays in your org.** No external APIs, no third-party storage, no passwords or API keys. Because STAFFY1 runs on Agentforce it inherits the Einstein Trust Layer: prompts are grounded only in data the user can access, and your data is not retained or used to train third-party models.

#### Tips

- A *"field is not writeable"* error is field-level security doing its job. Grant the field through your Klient PSA permission sets; STAFFY1 will not bypass it.
- Static scanners that look for literal CRUD and FLS check calls flag some of these classes. Those are false positives: enforcement happens through user-mode queries and DML, which the platform validates at runtime.

## 8. Work Management

### 8.1 Create and Update Records

Creates tasks and projects, and updates fields on a single task, project, or assignment.

#### What it does

Creates Task (`Krow__Task__c`) and Project (`Krow__Project__c`) records, and updates single or multiple fields on one named task, project, or Project Assignment, including booking status.

#### Who it's for

Project Managers and Resource Managers making small, targeted record changes without leaving the conversation.

#### Why use it

Closes the loop on a staffing conversation. When a review surfaces missing work or a stale status, you can fix it immediately.

#### What You Can Create

- **Task** — name and parent project, plus optional estimated hours, start date, due date, and role. Assign it to yourself by saying "assign it to me".
- **Project** — name, plus optional status, start and end dates, estimated hours, budget, account, and description.

#### What You Can Update

- **Task fields** — status, due date, completion, and other single fields on one named task.
- **Project fields** — status, budget, dates, and other single fields on one named project.
- **Assignment booking status** — set a resource's booking on a project to **Soft Booked**, **Booked**, **Pipeline**, or **Closed**.

#### How to Use It

1. Name the record and the change, for example **"set the Acme Onboarding budget to 50000"** or **"create a task called Data migration on Acme"**.
2. Review the preview of the field change or the record about to be created.
3. Confirm explicitly to apply it. Changing a value before confirming re-previews with the new value.

#### Tips

- Changing a project's status changes what STAFFY1 counts. Moving a project to Complete or On Hold removes its hours from every capacity figure; moving it to At Risk keeps them counted.
- Removing or deleting scheduled hours is a schedule operation, not a field update. It is handled by **Schedule Hours** (5.1).
- If it is unclear whether you mean a task or a project, STAFFY1 asks rather than assuming.
- Several fields can be changed on the same record in one confirmed operation.

## 9. Agent Instructions

Agent Instructions are rules, written in the Agent Instructions (`Krow__Agent_Instructions__c`) field, that keep specific projects, tasks, resources or timesheet rows out of every answer STAFFY1 gives. They are optional: with none configured, STAFFY1 reports on everything each user's Klient PSA access allows.

### 9.1 Where Instructions Live

The two records STAFFY1 reads its rules from, and how one field serves several agents.

#### What it does

Loads the rules at the start of each conversation from two levels: STAFFY1's own Project Resource record, which applies everywhere, and the Agent Instructions field on individual Project records, which applies to that project. Both fields belong to the Klient PSA base package; STAFFY1 only reads them.

#### Who it's for

Salesforce administrators governing what the agent may surface across an organisation.

#### Why use it

The agent level sets the baseline ("never show me pipeline work"); the project level answers a narrower question ("on this engagement, keep the subcontractors out of match proposals") without touching any other project.

#### The Two Levels

| Level | Record | Scope of effect | Format |
| --- | --- | --- | --- |
| **Agent** | Project Resource (`Krow__Project_Resources__c`) | Every answer, for every user, on every surface | Bare lines, one per line, or a keyed block |
| **Project** | Project (`Krow__Project__c`) | That project and everything reached through it — its tasks, the resources staffed on it, and its share of any portfolio-wide answer | Keyed block |

STAFFY1 does not read the Agent Instructions field on Task records. To target a task, write the rule on its project, for example `exclude tasks status is On Hold`.

#### The Agent Record

STAFFY1 finds its instructions on the Project Resource where **AI Agent** (`Krow__AI_Agent__c`) is checked and **Agent Developer Name** (`Krow__Agent_Developer_Name__c`) is `STAFFY1`. This record is configuration, not a person: it is never staffed, never appears in a capacity report and never receives an assignment. If several records match, the most recently modified one wins, so keep exactly one.

#### One Field, Several Agents

The Agent Instructions field is shared by every Klient agent. Write a keyed block per agent and STAFFY1 reads only its own:

| What you write | What STAFFY1 reads |
| --- | --- |
| `SCOPEY1: { exclude draft scopes }` `STAFFY1: { exclude pipeline projects }` | Only `exclude pipeline projects` |
| `exclude pipeline projects` (no blocks anywhere in the field) | The whole field, treated as STAFFY1's |
| `SCOPEY1: { ... }` `TOUCHY1: { ... }` (blocks present, none for STAFFY1) | Nothing — STAFFY1 applies no rules |

Block names are case-insensitive, so `Staffy1: {` works, and a block ends at the first closing brace, so a directive may not contain `{` or `}`. On Project records always use a block: a bare line there would be read by every Klient agent.

#### Tips

- STAFFY1 reads the fields in system context, so a rule holds even for users with narrower record access. Administrators who write the rules still need field-level access to the field; see the STAFFY1 Admin Guide.
- Instructions load once per conversation. Start a new conversation after changing them.

### 9.2 What a Directive Can Say

The grammar: plain English or a short canonical form, against any field on the object you name.

#### What it does

Turns each line into a rule against a project, task, resource or timesheet field. The field is resolved from the object's schema, so you can use the label as it appears on the layout or the API name, including your org's own custom fields.

#### Who it's for

Administrators writing or reviewing Agent Instructions.

#### Why use it

No registration step and no configuration list: add a field, write the instruction, and the next conversation honours it.

#### Plain English or Canonical Form

| What you write | The rule it becomes |
| --- | --- |
| Exclude projects that are in pipeline status | `exclude projects status: Pipeline` |
| Don't staff Roxanne Green | `exclude Roxanne Green resource` |
| Keep the Acme onboarding work out of everything | `exclude Acme Onboarding project` |
| Only count billable timesheet rows | `include billable timesheets` |
| Hide tasks that are on hold | `exclude tasks status is On Hold` |

#### Naming the Object

| Object word | Acts on | Example |
| --- | --- | --- |
| `project` / `projects` | Projects, and everything reached through them | `exclude projects health: Red` |
| `task` / `tasks` | Tasks | `exclude tasks complete` |
| `resource` / `resources` | Project Resources — capacity, matching, staffing lists | `exclude Ben Gray resource` |
| `timesheet` / `timesheets` | Which logged rows count | `include billable timesheets` |

The object word can come before the condition or as the last word of the line. **Leave it off and STAFFY1 assumes project**: `exclude Ben Gray` looks for a project named Ben Gray and changes nothing.

#### Field Types and Operators

| Type | Example | Matching |
| --- | --- | --- |
| Checkbox | `exclude tasks complete`, `include billable` | Naming the field alone means true |
| Picklist | `exclude projects status: Pipeline` | Exact |
| Name and text | `exclude Acme project` | Contains, case-insensitive |
| Lookup | `exclude tasks role: Business Analyst` | On the related record's name, not its Id |
| Number and currency | `exclude projects budget = 0` | Compared as written |

- **Equals** — `is`, `equals`, `=`
- **Not equal** — `is not`, `not equals`, `!=`, `<>`
- **Contains** — `contains`, `like`, or a colon (`status: Pipeline`). A colon means contains, not equals.

`include` is the mirror of `exclude`: `include billable timesheets` and `exclude timesheets billable is not true` are the same rule. `billable only` leaves out non-billable projects. `hide` is understood only in `hide this project`; elsewhere write `exclude`.

#### Your Own Fields and Parent Fields

Custom fields work immediately — `exclude projects delivery region is EMEA`, `exclude resources clearance level: Restricted`. A rule can follow a relationship path where the platform exposes one, so a task rule can test a field on its project; a rule on the project record itself is easier to find later.

#### Timesheet Rules

STAFFY1 never lists timesheets, so a timesheet rule hides nothing: it decides which logged rows count when STAFFY1 adds up actual or logged hours, for Plan vs Actual Variance and the logged-hours columns on task and gap answers. Billable lives on the daily row and status on the weekly timesheet; write the field name and STAFFY1 looks on the daily row first, then on the week.

| Directive | Effect |
| --- | --- |
| `include billable timesheets` | Only billable rows count toward logged hours |
| `exclude timesheets status: Rejected` | Rejected weeks are left out of the totals |

#### Tips

- Put one directive per line. Commas also split directives, but only where the comma is followed by `exclude`, `include`, `hide` or `billable`, so `exclude Acme, Inc. project` stays one rule.
- A trailing comma, semicolon or full stop is ignored.

### 9.3 How Enforcement Behaves

Where a rule bites, and how the two levels combine.

#### What it does

Applies every directive STAFFY1 can parse inside the actions' own queries, so an excluded record never reaches the conversation. A line that is not a directive — tone, emphasis, a standing reminder — is passed to the agent as guidance instead.

#### Who it's for

Administrators deciding how much to rely on a rule, and anyone troubleshooting one.

#### Why use it

Because the filtering happens in the data access itself, an excluded project cannot appear in a capacity table, be proposed as a match, be picked up by a conflict alert or be reached by a write action, even if someone names it directly.

#### Two Layers

| Layer | Handles | Strength |
| --- | --- | --- |
| **Enforced in Apex** | Every line STAFFY1 could parse into a rule | Applied inside the queries; excluded records never reach the conversation |
| **Given to the agent** | Lines that are not directives | Honoured as guidance when composing the reply |

Write anything that must always hold as a directive the first layer can parse. STAFFY1 never guesses what an unrecognised line meant, because a rule filtering the wrong records is harder to notice than guidance the agent tries to honour.

#### How the Levels Combine

Both levels apply at once, and they only ever subtract. A project-level rule cannot re-admit a resource the agent level excluded, and nothing can re-admit a record Salesforce sharing already keeps from the user.

| Written where | Directive | Where it bites |
| --- | --- | --- |
| Agent (Project Resource) | `exclude projects status: Pipeline` | Every answer, for every user |
| Project | `exclude this project` | That project behaves as if it does not exist, anywhere |
| Project | `exclude resources clearance level: Restricted` | Staffing lists, match proposals and offload takers on that project only |
| Project | `exclude tasks complete` | Tasks of that project only |

A project rule may also exclude the project by describing it: `exclude project health: Red` written on a red project excludes that project, so the same standing block can be pasted onto many projects and each applies it to itself.

#### Tips

- Filtering is targeted: STAFFY1 re-checks only the records an answer is about and reads only the fields your rules mention, so adding instructions does not slow it down.
- Instructions never grant access and never approve a write. Every write still previews first and applies only on explicit confirmation.

### 9.4 What STAFFY1 Says About Its Own Scope

Why a working rule is silent, and how to check one.

#### What it does

STAFFY1 does not quote your instructions back and does not announce that filtering occurred. An excluded record is simply absent from the answer.

#### Who it's for

Administrators verifying a rule, and support staff explaining a missing record.

#### Why use it

Users see a clean answer rather than a list of what they may not see — but it also means a rule that works and a rule that does nothing look the same.

#### Checking How a Rule Was Read

1. Write the directive and save the record.
2. Start a new conversation, because instructions load once per conversation.
3. Ask a question the rule should affect — for an excluded project, run a capacity scan and check that its hours are gone from the totals.
4. Compare with the Resource Planner or a report. A working rule shows as a lower figure, with no error and no mention of filtering.

#### When a Rule Has No Effect

| Symptom | Cause | Fix |
| --- | --- | --- |
| A resource rule changes nothing | The object word is missing, so the line was read as a project-name rule | Add it: `exclude Ben Gray resource` |
| Naming a role excludes nobody | `exclude Business Analyst` is read as a project name | Name the field: `exclude resources project role: Business Analyst` |
| No instruction has any effect | The Project Resource is missing AI Agent, or its Agent Developer Name is not `STAFFY1` | Set both on exactly one Project Resource |
| Rules stopped after another agent was set up | Keyed blocks were added, but none is `STAFFY1` | Add a `STAFFY1: { ... }` block |
| Half a directive was swallowed | A `{` or `}` inside it closed the block early | Remove the braces |
| A rule on a task record does nothing | STAFFY1 does not read Agent Instructions on Task records | Write it on the task's project, for example `exclude tasks status is On Hold` |
| A `hide` rule does nothing | `hide` is understood only in `hide this project` | Write `exclude` |
| A project rule leaks into other projects | The rule is on the agent-level Project Resource | Move it to that project's Agent Instructions field |
| An edit had no effect | Instructions load once per conversation | Start a new conversation |
| A lookup rule stopped matching | The related record was renamed; lookups match on name | Update the instruction to the new name |

#### Tips

- An unparsed line is passed to the agent as guidance, not discarded, so a typo can look like a working rule. Verify any rule that matters with the comparison above.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | STAFFY Chat Component (staffyAgent LWC) | Chat Interface | Place the STAFFY1 chat on a Home, App or Record page, or its own tab |
| 1.2 | Welcome Screen, About and Starter Actions | Chat Interface | Understand the math and thresholds, and use one-tap starter actions |
| 1.3 | Tables, Record Links and Action Chips | Chat Interface | Read tables, open records from their links, and tap action chips for the next step |
| 1.4 | AI Disclaimer | Chat Interface | Keep the review-before-approving reminder on screen |
| 2.1 | Capacity Scan | Capacity and Trends | See who is available, at capacity, or over-allocated over one week or any window up to 13 weeks, and whether a stated demand can be staffed |
| 2.2 | Multi-Week Forecast | Capacity and Trends | View a utilization heatmap across 2 to 12 weeks and per-person trends |
| 2.3 | Plan vs Actual Variance | Capacity and Trends | Compare planned hours against logged timesheets for a completed week |
| 2.4 | Entity Detail | Capacity and Trends | Get a detail card for one named resource, project, or task |
| 3.1 | Staffing Gaps | Staffing Gaps and Match | Find tasks that are at risk, under-staffed, or over-staffed |
| 3.2 | Match | Staffing Gaps and Match | Get a best-fit resource proposal, with reasoning, for open tasks that already exist |
| 3.3 | Approve and Create Assignments | Staffing Gaps and Match | Write an approved set of match proposals as task assignments |
| 3.4 | Assignment History | Staffing Gaps and Match | Review assignments created recently |
| 4.1 | Conflict Alert | Risks and Rebalancing | Run a combined risk sweep and test what-if pairings |
| 4.2 | Offload | Risks and Rebalancing | Move work off an over-allocated resource step by step |
| 4.3 | Full Staffing Review | Risks and Rebalancing | Run capacity, gaps, matches, and conflicts in one pass |
| 5.1 | Schedule Hours | Schedule Hours | Book, edit, move, or delete scheduled hours |
| 6.1 | Assignment Lifecycle | Assignment Lifecycle | Add, remove, swap, or reassign who is on a project or task |
| 6.2 | Resource Requests | Assignment Lifecycle | Raise, propose against, and book a resource request |
| 7.1 | STAFFY1 Agent Access Permission Set | Configuration and Access | Grant access to STAFFY1's actions without widening record access |
| 7.2 | Agent, Subagents and Actions (Agentforce Builder) | Configuration and Access | Load the agent from its Agent Script and see which subagent runs which action |
| 7.3 | Security and Data Access Model | Configuration and Access | Understand how sharing, field-level security and approval constrain STAFFY1 |
| 8.1 | Create and Update Records | Work Management | Create tasks and projects, update task, project, and booking fields |
| 9.1 | Where Instructions Live | Agent Instructions | Find the two records STAFFY1 reads its rules from, and share one field with other agents |
| 9.2 | What a Directive Can Say | Agent Instructions | Write rules against any project, task, resource or timesheet field |
| 9.3 | How Enforcement Behaves | Agent Instructions | Understand where a rule bites and how the levels combine |
| 9.4 | What STAFFY1 Says About Its Own Scope | Agent Instructions | Check that a rule was read the way you meant |

**Total Features: 26**
