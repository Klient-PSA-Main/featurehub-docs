---
title: "SKILL Project1 - Feature Reference"
type: "Feature Reference"
feature: "SKILL Project1"
category: "AI Agents"
published: "2026-09-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATf3KAG"
keywords: "Klient PSA project planning, Salesforce project management, AI project planner, Agentforce project management, agile sprint planning, project health insights"
---

# SKILL Project1 - Feature Reference

*Feature Reference · [SKILL Project1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATf3KAG)*

---

Feature Reference

# SKILL Project1 - Feature Reference

Comprehensive reference for every SKILL Project1 capability, organized by workflow. SKILL Project1 is an AI-powered, conversational planning skill that runs in Claude Code or claude.ai and drives the Klient MCP Data server to build and read Klient PSA projects in Salesforce. It is delivered as a Klient skill, and it complements Agentforce by shaping structured plans through a natural conversation rather than a UI.

 1. Getting Started & Project Shape

[1.1 Three Ways to Start](#feature-1-1) [1.2 Choosing the Project Shape](#feature-1-2) [1.3 Naming Style Preference](#feature-1-3) [1.4 Resolve Before Create](#feature-1-4)

 2. Building a Phased Plan

[2.1 Parent-Task Hierarchy](#feature-2-1) [2.2 Filling Task Fields](#feature-2-2) [2.3 Dependencies](#feature-2-3) [2.4 Milestones](#feature-2-4) [2.5 Order of Operations](#feature-2-5)

 3. Agile / Sprint Planning

[3.1 Grouping by the Named Sprint Field](#feature-3-1) [3.2 Acceptance Criteria as Checklists](#feature-3-2)

 4. Sections & Checklists

[4.1 Task Sections vs Parent-Task Nesting](#feature-4-1) [4.2 Checklists on Tasks](#feature-4-2)

 5. Insights Mode (Read-Only)

[5.1 Project Health](#feature-5-1) [5.2 PM Portfolio](#feature-5-2) [5.3 Attention Items](#feature-5-3) [5.4 Week Ahead](#feature-5-4) [5.5 Brief (Morning / Night)](#feature-5-5) [5.6 Resource Brief](#feature-5-6) [5.7 How Indices Are Read](#feature-5-7)

 6. QA Hand-off

[6.1 Hand a Finished Task to QA](#feature-6-1)

 7. Lane Discipline & Guardrails

[7.1 The Strict Lane](#feature-7-1) [7.2 The Never Rules](#feature-7-2) [7.3 Requires the MCP Data Server](#feature-7-3) [7.4 Out-of-Lane Routing](#feature-7-4)

---

## 1. Getting Started & Project Shape

### 1.1 Three Ways to Start

The skill can begin a plan from a written description, from a spreadsheet, or by mirroring an existing project.

#### What it does

Accepts three entry points: a plain-language description of the work, a spreadsheet of tasks or phases pasted into the conversation, or an instruction to mirror and improve a project that already exists in Klient PSA.

#### Who it's for

Project Managers and delivery leads who want to stand up a structured Salesforce project quickly without clicking through every form.

#### Why use it

You bring the content; the skill brings the structure. It turns scattered intent into a clean parent-and-task hierarchy in minutes.

#### How to Use It

1. Open a conversation in Claude Code or claude.ai with the skill active.
2. Choose your starting point: **describe** the project in words, **paste a spreadsheet** of tasks, or ask it to **mirror** an existing project.
3. Confirm the project name and the destination so the skill can resolve or create the right **Project (Krow__Project__c)** record.
4. Review the proposed structure before any records are written.

### 1.2 Choosing the Project Shape

The skill shapes a project as phased, agile, or a simple list, matched to how the team actually delivers.

#### What it does

Offers three shapes: phased and waterfall (parent-task phases with dependencies), agile (work grouped by a named sprint field with checklists), or a simple flat list of tasks.

#### Who it's for

Any team, regardless of methodology. The skill is project-type-agnostic and adapts to the delivery style you name.

#### Why use it

A plan that matches the team's real rhythm is easier to follow and reports more cleanly in Klient PSA.

#### How to Use It

1. Tell the skill how the team works, or let it ask.
2. Pick **phased** for milestone-driven delivery, **agile** for sprint-based delivery, or **simple list** for lightweight work.
3. The skill applies the matching structure as it builds the **Task (Krow__Task__c)** records.

### 1.3 Naming Style Preference

The skill either asks for your naming convention or matches the style already present in the source material.

#### What it does

Establishes a naming style up front. It can ask how you want phases and tasks named, or match the wording and casing of an existing project or spreadsheet.

#### Who it's for

Teams with naming standards, and PMs who want new plans to read consistently alongside existing work.

#### Why use it

Consistent naming keeps portfolios scannable and avoids a cleanup pass after the plan is built.

#### How to Use It

1. State your preference, for example "match the existing project" or "use Phase 1, Phase 2 naming".
2. If you do not state one, the skill asks before it commits names to records.

### 1.4 Resolve Before Create

The skill looks for existing records before creating new ones, so it never duplicates a project or task that already exists.

#### What it does

Runs **findProject** and **findTask** to resolve references before writing. If a matching record exists, the skill reuses it instead of creating a duplicate.

#### Who it's for

PMs working in busy orgs where similar project and task names are common.

#### Why use it

Resolve-before-create protects data quality and keeps reporting accurate by avoiding duplicate records.

#### How to Use It

1. Reference a project or task by name in the conversation.
2. The skill matches it; if found, it operates on the existing record; if not, it creates a new one only after confirming.

## 2. Building a Phased Plan

### 2.1 Parent-Task Hierarchy

Phases become parent tasks; work tasks and subtasks nest underneath them through the parent-task reference.

#### What it does

Models phases as parent tasks. Work tasks and subtasks are nested under a phase by setting the parent-task reference when each child task is created, producing a clean two- or three-level hierarchy.

#### Who it's for

PMs running milestone-driven or waterfall delivery who need a readable work breakdown structure.

#### Why use it

A parent-task hierarchy keeps phases, work, and detail organized and rolls up cleanly in Klient PSA views.

#### How to Use It

1. The skill creates each phase as a parent **Task (Krow__Task__c)** first.
2. It then creates work tasks parented to the phase, and subtasks parented to their work task.
3. The result is a nested hierarchy you can read top to bottom.

### 2.2 Filling Task Fields

The skill populates the fields that make a task plannable: name, description, status, dates, effort, billability, priority, and type.

#### What it does

Fills task fields such as name, description, status, schedule (a start date with a duration, or a due date), estimated hours, billable flag, priority, and task type, drawn from what you provide.

#### Who it's for

PMs who want tasks that are immediately usable for tracking, not empty shells.

#### Why use it

Complete fields mean the plan is ready to track and report on the moment it is created.

#### How to Use It

1. Provide the details you know; the skill maps them onto the right fields.
2. Schedule a task either with a **start date plus a duration** or with a **due date**.
3. Leave fields out and the skill asks rather than inventing values.

### 2.3 Dependencies

Tasks are linked finish-to-start through predecessor references, with an optional lag.

#### What it does

Creates finish-to-start dependencies by setting predecessor references (with an optional lag in days) on the successor task. The predecessor is always built first so the reference resolves.

#### Who it's for

PMs sequencing work where one task cannot start until another finishes.

#### Why use it

Dependencies turn a list of tasks into a real schedule with order and lead time.

#### How to Use It

1. Describe the sequence, for example "B starts after A finishes, plus two days".
2. The skill builds the predecessor task first, then sets the predecessor reference and any lag on the successor.

### 2.4 Milestones

Milestones mark significant points and are fed by a dependency from the task that achieves them.

#### What it does

Creates a milestone task with the milestone flag set, then feeds it with a dependency from the task that achieves it so the milestone lands at the right point in the schedule.

#### Who it's for

PMs and stakeholders who track delivery against key checkpoints.

#### Why use it

Milestones make progress visible at a glance and anchor reporting to meaningful events.

#### How to Use It

1. Name the milestone and the task that achieves it.
2. The skill creates the milestone task with the milestone flag.
3. It then sets a dependency from the achieving task so the milestone is fed correctly.

### 2.5 Order of Operations

The skill builds records in dependency-safe order so every reference resolves the first time.

#### What it does

Sequences record creation deliberately: the project first, then parent-task phases, then work tasks and subtasks, then dependencies and milestones. Predecessors and parents always exist before anything points to them.

#### Who it's for

Anyone relying on the plan to build correctly without orphaned links.

#### Why use it

Correct order means no broken references and no rework after the plan is generated.

#### How to Use It

1. Let the skill drive the build; it orders the writes for you.
2. Confirm the proposed structure, then let it create records project-first, parents before children, predecessors before successors.

## 3. Agile / Sprint Planning

### 3.1 Grouping by the Named Sprint Field

Agile work is grouped by a picklist-validated sprint field that uses real sprint names, not generic numbers.

#### What it does

Groups stories using the named sprint field. The skill validates values against the **Sprint (Krow__Sprint__c)** picklist on **Task (Krow__Task__c)** and uses the org's actual sprint names rather than 1, 2, or 3.

#### Who it's for

Agile and scrum teams planning by sprint.

#### Why use it

Picklist-validated, named sprints keep the plan aligned with how the org already labels its cadence.

#### How to Use It

1. Ask the skill to organize work by sprint.
2. It reads the valid sprint names from the **Sprint (Krow__Sprint__c)** picklist.
3. It assigns each story to a named sprint from that validated list.

#### Tips

- If a sprint name you expect is missing from the picklist, that is a configuration item for an admin, not something the skill invents.

### 3.2 Acceptance Criteria as Checklists

Acceptance criteria are captured as task checklists so each story carries its own done-definition.

#### What it does

Turns acceptance criteria into checklist items on a story, giving each story a clear, trackable definition of done.

#### Who it's for

Agile teams that hold stories to explicit acceptance criteria.

#### Why use it

Checklists keep the done-definition attached to the work, where the team can see and tick it off.

#### How to Use It

1. Provide the acceptance criteria for a story.
2. The skill adds them as checklist items.
3. Items are completed later as the work is verified.

## 4. Sections & Checklists

### 4.1 Task Sections vs Parent-Task Nesting

Choose flat grouping with task sections or hierarchical grouping with parent tasks, depending on how the work should read.

#### What it does

Offers two grouping styles. Task sections give a flat, labeled grouping; parent-task nesting gives a true hierarchy.

#### Who it's for

PMs deciding between a lightweight grouping and a structured breakdown.

#### Why use it

Sections are simpler for flat lists; parent-task nesting suits multi-level phased plans.

#### How to Use It

1. Tell the skill whether you want flat sections or a nested hierarchy.
2. For sections, it creates a section and assigns tasks to it; for nesting, it parents tasks under a phase.

### 4.2 Checklists on Tasks

Any task can carry a checklist for step-level tracking, separate from its subtasks.

#### What it does

Adds checklist items to a task and marks them done, giving lightweight step tracking without creating subtasks.

#### Who it's for

Anyone who wants a quick done-list inside a task.

#### Why use it

Checklists track small steps without cluttering the task hierarchy.

#### How to Use It

1. Ask the skill to add checklist items to a task.
2. As steps finish, it marks them off.

## 5. Insights Mode (Read-Only)

Insights mode reads and reports; it never changes data. All numbers come from existing Klient PSA records, primarily snapshot records.

### 5.1 Project Health

A read-only health summary for a single project: RAG status, percent complete, performance indices, and a budget flag.

#### What it does

Reports a project's health: a RAG (red, amber, green) status, percent complete, the schedule, cost, and resource performance indices, and a budget flag.

#### Who it's for

PMs and sponsors who want a fast, accurate status without opening the project.

#### Why use it

One question returns a trustworthy health picture drawn from real snapshot data.

#### How to Use It

1. Ask for a project's health by name.
2. The skill reads the latest snapshot and returns RAG, percent complete, indices, and budget flag.

### 5.2 PM Portfolio

A read-only roll-up across the projects a manager owns.

#### What it does

Summarizes a project manager's portfolio, reporting health and status across the projects they own so the whole book of work is visible at once.

#### Who it's for

PMs and PMO leads managing several projects in parallel.

#### Why use it

A portfolio view surfaces which projects need attention without checking each one separately.

#### How to Use It

1. Ask for your portfolio or a named manager's portfolio.
2. The skill reads the relevant snapshots and returns a per-project summary.

### 5.3 Attention Items

A read-only list of tasks that need action: overdue, blocked, or high priority.

#### What it does

Surfaces attention items, the tasks that are overdue, blocked, or flagged high priority, so nothing important is missed.

#### Who it's for

PMs triaging where to focus next.

#### Why use it

It pulls the at-risk work to the top so the team acts on the right items first.

#### How to Use It

1. Ask what needs attention on a project or across your portfolio.
2. The skill returns overdue, blocked, and high-priority tasks.

### 5.4 Week Ahead

A read-only look at what is due in the next seven days.

#### What it does

Lists the tasks due within the next seven days so the team can plan the coming week.

#### Who it's for

PMs and team members planning their week.

#### Why use it

A clear seven-day horizon keeps short-term delivery on track.

#### How to Use It

1. Ask for the week ahead on a project or across your work.
2. The skill returns tasks due in the next seven days.

### 5.5 Brief (Morning / Night)

A read-only narrative briefing tuned for the start or end of the day.

#### What it does

Produces a morning or night brief, a short narrative that combines what is due, what needs attention, and current health into a quick read.

#### Who it's for

PMs who want a daily start-of-day or end-of-day summary.

#### Why use it

A single brief replaces several separate status checks.

#### How to Use It

1. Ask for a morning brief or a night brief.
2. The skill reads the relevant records and returns the briefing.

### 5.6 Resource Brief

A read-only briefing centered on a resource, drawn from resource snapshots.

#### What it does

Reports on a resource, reading from snapshot records of Snap Type Resource to summarize that person's relevant work and indices.

#### Who it's for

Resource managers and PMs checking on an individual's workload.

#### Why use it

A resource-centered read complements the project view without changing any assignment.

#### How to Use It

1. Ask for a brief on a named resource.
2. The skill reads the latest resource snapshot and returns the summary.

#### Tips

- This is read-only. Changing a resource's assignments or schedule is out of lane and routes to the resourcing lane.

### 5.7 How Indices Are Read

Performance indices come from snapshot records, never from fabrication, and the reporting window is always named.

#### What it does

Reads the schedule, cost, and resource performance indices from **Snapshot (Krow__Snap__c)** records of Snap Type Project or Resource. The skill takes the latest snapshot, reads the index across its six windows, never fabricates an index, and always names the window it is quoting.

#### Who it's for

PMs and analysts who need indices they can trust and trace.

#### Why use it

Sourcing every index from a real snapshot and naming the window keeps reporting honest and auditable.

#### How to Use It

1. Ask for an index such as schedule, cost, or resource performance.
2. The skill reads the latest **Snapshot (Krow__Snap__c)** record for the project or resource.
3. It reports the value and states which of the six windows it comes from.

#### Tips

- If no snapshot exists, the skill says so rather than estimating an index.
- Indices are always quoted with their window named, so a bare index is never reported without context.

## 6. QA Hand-off

### 6.1 Hand a Finished Task to QA

Move a completed task to the org's QA status and write what QA needs into the task's Next Step field.

#### What it does

Hands a finished task to QA by moving it to the org's QA status and recording what QA needs to do in the **Next Step (Krow__Next_Step__c)** field, and optionally the **Description (Krow__Description__c)** field.

#### Who it's for

Developers and PMs passing completed work into a QA stage.

#### Why use it

A consistent hand-off gives QA the status and the instructions they need in one move.

#### How to Use It

1. Ask the skill to hand a task to QA.
2. Because a status such as "Ready for QA" is not an out-of-the-box Klient status, the skill reads the status picklist first to find the org's real QA status.
3. It sets that status and writes the QA instructions into **Next Step (Krow__Next_Step__c)**, optionally adding detail to **Description (Krow__Description__c)**.

#### Tips

- The skill never assumes the QA status name; it always reads the picklist to use the value your org actually configured.

## 7. Lane Discipline & Guardrails

### 7.1 The Strict Lane

The skill stays inside planning work and declines everything outside it.

#### What it does

Operates in a strict planning lane. In-lane: creating and updating projects and tasks, phases, dependencies, milestones, sprints, and checklists, plus read-only insights. Out-of-lane: assigning resources, setting schedules, logging time, recording expenses, invoicing, and deleting.

#### Who it's for

Teams that want an AI-powered skill whose scope is clear and predictable.

#### Why use it

A tight lane keeps the skill safe to use and easy to trust.

#### How to Use It

1. Stay within planning and read-only requests for the fastest results.
2. If you ask for something out of lane, the skill explains the boundary and points you to the right place.

### 7.2 The Never Rules

Four hard rules the skill will not break.

#### What it does

Enforces four never rules: never delete; never set ownership or formula and rollup fields; never assign resources, schedule hours, or log time; and never invent project content.

#### Who it's for

Admins and PMs who need confidence that automated planning will not damage data.

#### Why use it

The never rules protect ownership, calculated fields, and data integrity, and keep the plan grounded in what you actually provided.

#### How to Use It

1. Trust that the skill will refuse a delete or an owner change rather than perform it.
2. Provide the content yourself; the skill structures it but never fabricates project detail.

#### Tips

- Formula and rollup fields are calculated by Salesforce; the skill reads them but never writes them.

### 7.3 Requires the MCP Data Server

The skill is inert without the Klient MCP Data server connected.

#### What it does

Drives all of its actions through the Klient MCP Data server. Without that server connected, the skill cannot read or write any Klient PSA data.

#### Who it's for

Anyone setting up the skill for the first time.

#### Why use it

The server is the bridge to Salesforce; it must be in place before the skill can do anything.

#### How to Use It

1. Install and connect the **Klient MCP Data server** from the Customer Community My Products page.
2. Confirm the connection, then ask the skill to plan or report on a project.

### 7.4 Out-of-Lane Routing

Requests outside the planning lane are routed to the right place instead of being attempted.

#### What it does

Routes out-of-lane requests to where they belong: resourcing goes to the resourcing lane, time tracking goes to the time lane, and anything that does not fit falls back to the customer success contact.

#### Who it's for

Users who reach the edge of the skill's scope and need a clear next step.

#### Why use it

Routing keeps work moving without the skill overstepping its boundaries.

#### How to Use It

1. Ask the skill anything; if it is out of lane, it tells you where to go.
2. Send resourcing work to the resourcing lane and time work to the time lane; use the customer success fallback for anything else.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Three Ways to Start | Getting Started & Project Shape | Begin a plan from a description, spreadsheet, or existing project |
| 1.2 | Choosing the Project Shape | Getting Started & Project Shape | Shape the plan as phased, agile, or a simple list |
| 1.3 | Naming Style Preference | Getting Started & Project Shape | Ask for or match a naming convention |
| 1.4 | Resolve Before Create | Getting Started & Project Shape | Find existing records to avoid duplicates |
| 2.1 | Parent-Task Hierarchy | Building a Phased Plan | Nest work and subtasks under phase parent tasks |
| 2.2 | Filling Task Fields | Building a Phased Plan | Populate name, dates, effort, billability, priority, type |
| 2.3 | Dependencies | Building a Phased Plan | Link tasks finish-to-start with optional lag |
| 2.4 | Milestones | Building a Phased Plan | Mark key points fed by a dependency |
| 2.5 | Order of Operations | Building a Phased Plan | Build records in dependency-safe order |
| 3.1 | Grouping by the Named Sprint Field | Agile / Sprint Planning | Group stories by picklist-validated named sprints |
| 3.2 | Acceptance Criteria as Checklists | Agile / Sprint Planning | Capture a story's done-definition as checklist items |
| 4.1 | Task Sections vs Parent-Task Nesting | Sections & Checklists | Choose flat grouping or hierarchical nesting |
| 4.2 | Checklists on Tasks | Sections & Checklists | Track steps within a task without subtasks |
| 5.1 | Project Health | Insights Mode (Read-Only) | Read RAG, percent complete, indices, budget flag |
| 5.2 | PM Portfolio | Insights Mode (Read-Only) | Roll up health across a manager's projects |
| 5.3 | Attention Items | Insights Mode (Read-Only) | Surface overdue, blocked, and high-priority tasks |
| 5.4 | Week Ahead | Insights Mode (Read-Only) | List tasks due in the next seven days |
| 5.5 | Brief (Morning / Night) | Insights Mode (Read-Only) | Get a narrative start-of-day or end-of-day summary |
| 5.6 | Resource Brief | Insights Mode (Read-Only) | Report on a resource from resource snapshots |
| 5.7 | How Indices Are Read | Insights Mode (Read-Only) | Source indices from snapshots with a named window |
| 6.1 | Hand a Finished Task to QA | QA Hand-off | Move to QA status and write the Next Step field |
| 7.1 | The Strict Lane | Lane Discipline & Guardrails | Stay within planning and read-only work |
| 7.2 | The Never Rules | Lane Discipline & Guardrails | Never delete, own, assign, schedule, log, or invent |
| 7.3 | Requires the MCP Data Server | Lane Discipline & Guardrails | Connect the MCP Data server before use |
| 7.4 | Out-of-Lane Routing | Lane Discipline & Guardrails | Route resourcing, time, and other work elsewhere |

**Total Features: 24**
