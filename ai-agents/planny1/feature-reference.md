---
title: "PLANNY1 - Feature Reference"
type: "Feature Reference"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-10-07"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACZNKA4"
keywords: "PLANNY1, Agentforce project manager, Agentforce PSA agent, Agentforce portfolio management, Agentforce morning brief, Agentforce project health, Agentforce Klient PSA, AI project management agent, Salesforce Agentforce agent, project risk Agentforce"
---

# PLANNY1 - Feature Reference

*Feature Reference · [PLANNY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACZNKA4)*

---

Feature Reference

# PLANNY1

Comprehensive documentation for all PLANNY1 capabilities organized by category.

Chat Interface

[1.1 Chat Component](#feature-1-1) [1.2 Welcome Screen](#feature-1-2) [1.3 Messaging and Rendering](#feature-1-3) [1.4 Context-Aware Mode](#feature-1-4) [1.5 Embedded Mode](#feature-1-5) [1.6 Slack Interface](#feature-1-6) [1.7 AI Disclaimer](#feature-1-7) [1.8 Brief Rules Panel](#feature-1-8)

PM Capabilities

[2.1 Portfolio View](#feature-2-1) [2.2 Project Health Snapshot](#feature-2-2) [2.3 Attention Items](#feature-2-3) [2.4 Week Ahead Planning](#feature-2-4) [2.5 Task Queries by Any Field](#feature-2-5)

Daily Briefings

[3.1 Morning Brief](#feature-3-1) [3.2 Night Recap](#feature-3-2)

Resource Capabilities

[4.1 Resource Morning Brief](#feature-4-1) [4.2 Resource Night Brief](#feature-4-2)

Scheduled Reports

[5.1 Automated Morning Report](#feature-5-1) [5.2 Automated Night Report](#feature-5-2) [5.3 Delivery Channels](#feature-5-3)

Configuration and Access

[6.1 Permission Set](#feature-6-1) [6.2 Agent Architecture](#feature-6-2) [6.3 Scheduled Report Setup](#feature-6-3) [6.4 Page Layout Placement](#feature-6-4)

Work Management

[7.1 Create a Project](#feature-7-1) [7.2 Create a Task](#feature-7-2) [7.3 Update a Project](#feature-7-3) [7.4 Update a Task](#feature-7-4) [7.5 Bulk Task Updates](#feature-7-5) [7.6 Assignment and Handover](#feature-7-6) [7.7 Setting Any Field by Label](#feature-7-7) [7.8 Record and Field Lookup](#feature-7-8) [7.9 Save a Plan in One Call](#feature-7-9)

Agent Instructions

[8.1 Where Instructions Live](#feature-8-1) [8.2 What a Directive Can Say](#feature-8-2) [8.3 Dates in Rules](#feature-8-3) [8.4 Your Own Fields](#feature-8-4) [8.5 How Enforcement Behaves](#feature-8-5) [8.6 Checking Your Instructions](#feature-8-6)

Task Dependencies

[9.1 Creating a Dependency](#feature-9-1) [9.2 Types and Lag](#feature-9-2) [9.3 Chaining and Nesting at Creation](#feature-9-3) [9.4 Removing a Dependency](#feature-9-4) [9.5 Dependency Safeguards](#feature-9-5)

---

## 1. Chat Interface

### 1.1 PLANNY1 Chat Component (klientPlannyAgent LWC)

The klientPlannyAgent Lightning Web Component is the deployable chat widget that surfaces PLANNY1 in Salesforce.

#### What it does

Provides a conversational chat interface where users type questions or click starter chips to interact with the PLANNY1 Agentforce agent.

#### Who it's for

Project Managers and Team Members who need access to portfolio briefs, attention items, and project health data inside Salesforce.

#### Why use it

Eliminates the need to navigate across multiple Klient PSA views — all portfolio intelligence is available in a single conversational interface.

![PLANNY 1 Agentforce agent welcome screen in Salesforce showing four suggested starter chips for project managers](https://klient.com/wp-content/uploads/2026/07/planny1-welcome-screen-agentforce-chat-interface-1-scaled.png)

#### Supported Page Types

- Lightning App pages (standalone full-width layout)
- Home pages (sidebar or main column)
- Record pages for Krow__Project__c or Krow__Task__c (activates context-aware mode)

#### Agent API Name

The component talks to the agent named in its **Agent API Name** property, set in Lightning App Builder. Set it to `PLANNY1_NB`, the agent Klient sets customers up with (see 6.2). Left blank or set to `PLANNY1`, the chat talks to the legacy PLANNY1 agent. A name that does not match an active agent shows *Error communicating with PLANNY…* once a message is sent.

### 1.2 Welcome Screen with Suggested Starters

When the chat component first loads with no prior conversation, it shows a welcome screen with four quick-start chips.

#### What it does

Presents four one-click starter chips — Morning Brief, Night Recap, Week Ahead, Priority List — that send the corresponding prompt without any typing required.

#### Who it's for

All users, especially those starting their day and wanting the most common actions immediately accessible.

#### Why use it

Reduces friction for the most frequent daily actions — no need to remember exact query phrasing.

#### Tips

- Typing works as well as clicking: PLANNY1_NB answers *Hi* and *What can you do?* as PLANNY.

### 1.3 Real-time Messaging, Markdown Rendering, and Record Links

PLANNY1 responses render full markdown in the chat window, including tables, bold text, headers, bullet lists, and clickable Salesforce record links.

#### What it does

Renders structured agent responses — tables for portfolio views, ranked lists for attention items, clickable links that open the related Project, Task, Issue, or Risk record directly.

#### Who it's for

All users who need to navigate from a PLANNY1 response directly to the relevant Salesforce record.

#### Why use it

Structured responses with record links turn a brief into an actionable workflow — click the task name in an attention item to open and update the record immediately.

#### Tips

- Press **Enter** to send a message. Press **Shift+Enter** to add a new line without sending.
- Use **Clear History** in the chat header to start a fresh session at any time.
- With PLANNY1_NB, bold text and headings in a reply show as plain text. Tables, bullets, line breaks and record links look the same as with the legacy PLANNY1 agent.
- PLANNY1_NB returns a long reply whole. The legacy PLANNY1 agent cuts a reply off at about 4,000 characters.

### 1.4 Context-Aware Mode

When the klientPlannyAgent component is placed on a Krow__Project__c or Krow__Task__c record page, it automatically reads the current record ID from the page context.

#### What it does

Enriches every query with the record ID of the current page, so the agent responds about the specific project or task without the user needing to name the record.

#### Who it's for

Project Managers who work inside individual project records and want instant attention items or health snapshots without switching context.

#### Why use it

Eliminates the need to type a project name — opening PLANNY1 on a project record and asking "What needs attention?" automatically scopes the response to that project.

### 1.5 Embedded Mode

The klientPlannyAgent LWC has a compact layout that it uses when another component hosts it with the isEmbedded property set to true. The property is not a Lightning App Builder setting, and the component is not available for the utility bar.

#### What it does

Adjusts padding, font sizes, and layout to fit within a narrow viewport such as a sidebar panel.

#### Who it's for

Admins and developers who host the PLANNY1 chat inside another component rather than placing it on a page directly.

#### Why use it

Fits PLANNY1 into a narrow space without occupying a full-width page layout.

### 1.6 Slack Interface

Slack is the recommended delivery channel for PLANNY1 interactions and scheduled briefs.

#### What it does

Allows users to trigger PLANNY1 via Slack messages and receive responses in the same channel. Scheduled morning and night briefs are delivered automatically to configured Slack channels.

#### Who it's for

Teams who live in Slack and prefer to receive portfolio briefs and ask project questions without switching to Salesforce.

#### Why use it

Meets users where they work — the morning brief arrives in the same channel as the rest of the team's daily communication, reducing context-switching and increasing brief read rates.

![PLANNY 1 morning brief delivered in Slack channel showing portfolio health with SPI CPI indicators and overdue task counts](https://klient.com/wp-content/uploads/2026/07/planny1-slack-morning-brief-portfolio-health.png)

#### Tips

- Use a dedicated channel (recommended: **#planny-briefs**) to keep PLANNY1 output organized and searchable.
- For Slack setup steps, see the PLANNY1 Admin Guide, Step 7.

### 1.7 AI Disclaimer

A persistent disclaimer appears below the input area in every PLANNY1 session: "PLANNY1 can make mistakes. Verify important project decisions."

#### What it does

Reminds users that PLANNY1 responses are AI-generated and should be verified before taking significant actions on a project.

#### Who it's for

All users — the disclaimer is always visible and cannot be dismissed.

#### Why use it

Maintains user accountability for project decisions while enabling AI-assisted analysis.

### 1.8 Brief Rules Panel

A **How the briefs work** panel that publishes the thresholds each brief actually runs on, so a project manager can tell why a given task was or was not named.

#### What it does

Opens a four-tab panel, one tab per starter chip, each pairing the rules that shape that brief with a sample of the output they produce.

#### Who it's for

Project Managers who expected a task to appear in a brief and want to know the rule rather than guess at it.

#### Why use it

A brief that silently omits work looks broken. Publishing the thresholds turns an apparent gap into an explained one.

#### Where to Find It

Click **How the briefs work** under the starter chips on the welcome screen, or the help button in the chat header once a conversation has started.

#### Published Thresholds

| Rule | Value |
| --- | --- |
| Overdue work is named only once it is this late | More than 30 days |
| Past this age the day count is replaced with wording | 90 days — "close or reschedule" |
| Named tasks listed per project | At most 5 bullets |
| Deadline window for the week ahead | 7 days |
| Portfolio-wide task scan limit | 10,000 tasks |

#### Reading a Trailing Plus

When the portfolio scan reaches its row limit, every figure derived from it is a floor rather than an exact number, and a trailing plus says so — *24+ overdue*. This is a different mechanism from the per-project cap, which bounds the named bullets only and leaves the counts on the metrics line exact.

#### Tips

- The panel is composed in Apex from the same constants the briefs themselves use, so it cannot drift from the behaviour it describes.
- It describes configuration only and reads no records, so opening it costs nothing and reveals nothing about your data.
- If a task falls below the naming threshold, ask about its project directly — *What needs attention on [project name]?* — to see it.

## 2. PM Capabilities

### 2.1 Portfolio View

Returns all active projects the requesting user owns or is assigned to, ranked by health status with performance metrics.

#### What it does

Shows all active projects with Red/Amber/Green health traffic light, SPI/CPI/RPI last 7 days, overdue task count, next upcoming milestone and days until due, and days remaining to project end date.

#### Who it's for

Project Managers who own or are assigned to multiple active projects and need a fast portfolio health scan.

#### Why use it

Replaces manual filtering across project records — one request surfaces the entire portfolio ranked by what needs attention most urgently.

#### How to Use It

1. Click the **Priority List** starter chip, or type: *Show me my portfolio*
2. Review the ranked list — Red projects appear first, followed by Amber and Green
3. Ask follow-up questions about any project: *What needs attention on [project name]?*

#### Tips

- Portfolio View includes projects where you are listed as **Owner** and projects where you have a **Krow__Project_Assignment__c** record — you do not need to own a project to see it here.
- Projects with the status Completed, Canceled, or Not Started are excluded from the portfolio.

### 2.2 Project Health Snapshot

Provides comprehensive single-project health analysis including hours, budget, schedule status, and EVM metrics across 6 time windows.

#### What it does

Returns hours logged vs. estimated, budget and schedule status, and SPI/CPI/RPI calculated across this week, last week, and last 7 days — with week-over-week deltas and trend direction for each metric.

#### Who it's for

Project Managers who need a detailed health read on a single project before a client call, status meeting, or escalation.

#### Why use it

Provides the full earned value picture in one response — no need to pull separate SPI, CPI, and hours reports from Klient PSA.

#### How to Use It

1. Type: *Show health snapshot for [project name]* or *What's the SPI and CPI for [project name]?*
2. Review the performance metrics across the 6 time windows
3. Note the trend direction indicators — a declining trend over multiple windows is a stronger signal than a single-period dip

#### Tips

- SPI/CPI/RPI trend detection requires Klient PSA Snap (Krow__Snap__c records). Without Snap, PLANNY1 returns task-based health data only.

### 2.3 Attention Items

Returns a prioritized list of items requiring action, ranked Critical, High, Medium, or Low, with a specific recommended next action for each item. Ask about one named project, or ask with no project named and PLANNY1 answers across the whole portfolio, grouped by project.

#### What it does

Queries overdue tasks, blocked tasks, escalated issues, high risks, and EVM metrics to produce a ranked action list. Each item includes a specific next step — not just "this is overdue" but "contact this owner and get a completion date."

#### Who it's for

Project Managers running a daily standup, preparing for a client call, or triaging a project that is falling behind.

#### Why use it

Converts raw project data into a prioritized action queue — the PM knows exactly what to do and in what order, without manually scanning tasks, issues, and risks separately.

![PLANNY 1 attention items ranked table for a Klient PSA project showing overdue milestones, blocked tasks and escalated issues with next actions](https://klient.com/wp-content/uploads/2026/07/planny1-attention-items-ranked-priority-list-1.png)

#### Severity Tiers

| Tier | Trigger Conditions |
| --- | --- |
| **Critical** | Overdue milestones, escalated issues (Krow__Status__c = Escalated), SPI below 0.8 |
| **High** | Blocked tasks (Krow__Status__c = Blocked), tasks overdue by more than 3 days, risks with score 8 or above |
| **Medium** | Tasks overdue by 1 to 3 days, upcoming milestones due within 3 days |
| **Low** | Milestones due in 3 to 7 days, risks with score 6 or 7 |

#### How to Use It

1. For one project, type: *What needs attention on [project name]?*
2. For everything you run, name no project at all: *What should I fix first?*, *Show me my priority list*, *Where should I focus?* The list comes back headed *Do first* and grouped by project
3. Review items from Critical down — address all Critical items before moving to High
4. Click any record link in the response to open the task, issue, or risk directly in Salesforce

#### Portfolio or One Project

Words such as *all*, *everything*, *my projects* and *which projects* are portfolio-wide, and a compound question — *which projects are at risk, and what should I fix first?* — is answered in both halves rather than narrowed to the first project mentioned.

#### A Task List Is Not Attention Items

*Show me the tasks on [project]* asks for the tasks, and is answered as a list (see 7.8). Attention items are the subset needing action, so a healthy project can return no attention items and still have ten tasks worth seeing. *Which tasks on [project] are blocked?* is a task question too, and lists just the blocked tasks; the same goes for tasks in progress or high priority. *What's blocking [project]?* still returns the attention list.

### 2.4 Week Ahead Planning

Lists all tasks due within a configurable window (1 to 30 days, default 7) across every active project the user owns or is assigned to, grouped by project with blocking relationship flags.

#### What it does

Returns tasks due in the specified window, grouped by project and sorted by due date. Flags tasks that are blocking downstream work. Also shows projects with overdue tasks even when nothing is due in the current window.

#### Who it's for

Project Managers preparing for the week, identifying resource conflicts, or planning which projects need attention before key deadlines.

#### Why use it

Provides a cross-portfolio deadline view that would otherwise require opening each project separately in Klient PSA.

#### How to Use It

1. Click the **Week Ahead** starter chip, or type: *What's due this week?*
2. To adjust the window: *Tasks due in the next 14 days* or *What's coming in the next 3 weeks?*
3. Look for the blocking flag (blocks [task name]) to identify which tasks must complete before downstream work can start

#### Tips

- Maximum window is 30 days. Asking for more does not cap at 30 — the request falls back to the 7-day default, so a reply headed *next 7 days* after you asked for six weeks is why.
- Template projects (Krow__Project_Template__c = true) are always excluded from Week Ahead results.

### 2.5 Task Queries by Any Field

Answers questions about a project's tasks from the task records themselves — by any field, in any order — rather than from wherever a list happened to start.

#### What it does

Takes **Fields**, **Sort By** and **Filter** alongside the project, each naming task fields by the label they carry on your own layout, custom fields included.

#### Who it's for

Project Managers asking which task is newest, which are due soonest, or which open tasks run over a given estimate.

#### Why use it

Without it, "the latest task" is answered from the order a list came back in — which is alphabetical, not chronological, and produces a confident wrong answer.

#### What You Can Ask For

| Input | Example | Effect |
| --- | --- | --- |
| Fields | "with their priority and estimated hours" | Adds those columns to every row returned |
| Sort By | "Created Date desc" | Orders the result; direction words are understood |
| Filter | "Created Date: last 7 days; Estimated Hours > 20" | Narrows the result before the row cap applies |

#### Recent Activity Is Always Returned

Every task result carries a **recent activity** line naming the newest task and the most recently changed one, whatever you sorted by. When several tasks share the top position it states the tie outright — *all 23 tasks were created at the same moment* — rather than presenting the first alphabetically as the latest. The answer therefore does not depend on the agent remembering to sort.

#### Timestamps

Every row carries `createdDate` and `lastModifiedDate` to the second, in the reading user's time zone, so an answer about age can be checked rather than taken on trust.

#### Shared Grammar With Agent Instructions

Filters compile through the same condition grammar and relative-date handling that Agent Instructions use (see 8.3). A question and an administrator rule that say the same thing therefore select the same tasks.

#### Refusals

- An unknown field or an unreadable condition is refused, with the closest real field names offered. It is never guessed at.
- An unsorted result states that it is in name order, so an order is never mistaken for a ranking.
- The 200-row cap applies *after* filtering and sorting, so a filtered question returns the right 200 rather than the first 200.

#### Tips

- Asking which tasks are due soonest on a named project sorts that project's tasks by due date, overdue work included — it does not fall into the Week Ahead seven-day window (see 2.4).
- Name a field the way it reads on your task layout. If it is refused, pick from the closest names the refusal lists rather than retrying the same wording.

## 3. Daily Briefings

### 3.1 Morning Brief

Automated and on-demand portfolio pulse delivered at 8am UTC: projects ranked by urgency score, overdue count, blocked count, milestones due today, and recommended top actions.

#### What it does

Scores every active project by urgency, ranks them highest-first, and delivers a summary with overdue counts, SPI/CPI signals, milestones due today, and the top recommended actions for the day.

#### Who it's for

Project Managers who want to start each day with a prioritized view of what needs attention across their entire portfolio.

#### Why use it

Replaces the manual morning scan of open tasks, SPI dashboards, and milestone reports — one brief surfaces everything ranked by actual urgency, not alphabetical project order.

![PLANNY 1 Agentforce morning brief in Klient PSA showing projects needing attention with urgency scores and recommended actions](https://klient.com/wp-content/uploads/2026/07/planny1-morning-brief-agentforce-portfolio-urgency-1.png)

#### Urgency Scoring

| Signal | Points Added |
| --- | --- |
| SPI below 0.8 | +40 |
| SPI below 0.9 | +20 (a project under 0.8 accumulates both) |
| Declining SPI streak (3 or more days) | +10 |
| Each overdue item | +5, rising to +15 once more than 30 days late |
| Each blocked task | +8 |
| Project deadline less than 7 days away | +20 |

### 3.2 Night Recap

Automated and on-demand end-of-day summary delivered at 6pm UTC: tasks completed today, items still open, and work due tomorrow.

#### What it does

Summarizes what moved today (completed tasks), what didn't (still-open items that were due), and what is coming tomorrow — giving a clear close-of-day read before logging off.

#### Who it's for

Project Managers and Team Members who want to close the day with a clear picture of progress and know what to prioritize first thing tomorrow.

#### Why use it

Provides a structured end-of-day checkpoint that prevents surprises the following morning and helps prepare for tomorrow's standup.

#### How to Use It

1. Click the **Night Recap** starter chip, or type: *Give me my night recap*
2. Review completed tasks to confirm day's progress
3. Note any still-open items that will carry into tomorrow

## 4. Resource Capabilities

### 4.1 Resource Morning Brief

Personal task brief for team members (non-PM users), bucketed into Do first, Due today, and This week priorities.

#### What it does

Loads all tasks assigned to the current user via Krow__Task_Assignment__c and buckets them: overdue and blocked tasks go to "Do first," tasks due today go to "Due today," and tasks due within 7 days go to "This week." Each task shows days overdue or days until due, blocking flags, and cascade warnings.

#### Who it's for

Team members (resources assigned to tasks but not project owners) who need a personal priority list each morning without a full portfolio view.

#### Why use it

Tells each team member exactly where to start their day — "Do first" contains the items that will block others or are already late.

#### Bucket Criteria

| Bucket | Criteria |
| --- | --- |
| **Do first** | Tasks that are overdue or have status Blocked |
| **Due today** | Tasks with today's due date that are not yet complete |
| **This week** | Tasks due within the next 7 days |

### 4.2 Resource Night Brief

Personal end-of-day brief for team members: tasks completed today, still-open items, and tasks due tomorrow.

#### What it does

Shows the team member what they completed today, what was due today but remains open, and what is coming due tomorrow — scoped entirely to their own task assignments.

#### Who it's for

Team members who want a personal end-of-day check before logging off.

#### Why use it

Provides a clean close-of-day view so nothing slips overnight, and tomorrow's priorities are clear before the next morning brief arrives.

## 5. Scheduled Reports

### 5.1 Automated Morning Report

PlannyMorningScheduler fires at 8am UTC and delivers personalized briefs to all users with the Klient_PLANNY_1 permission set.

#### What it does

Iterates over all Klient_PLANNY_1 permission set holders, generates a PM brief for project owners and a resource brief for team members, and delivers both via all configured channels simultaneously.

#### Who it's for

All users with the Klient_PLANNY_1 permission set — they receive briefs automatically without any action required.

#### Why use it

Ensures the entire team starts the day informed — briefs are push-delivered, not pull-requested, so nothing is missed because someone forgot to check.

### 5.2 Automated Night Report

PlannyNightScheduler fires at 6pm UTC and delivers end-of-day recaps to all users with the Klient_PLANNY_1 permission set.

#### What it does

Same delivery logic as the morning report — PM Night Recap for project owners, Resource Night Brief for team members — delivered at 6pm UTC via all configured channels.

#### Who it's for

All Klient_PLANNY_1 permission set holders who want an automated end-of-day summary.

#### Why use it

Closes the day with a consistent progress check across the team, enabling the morning brief the next day to start from a known baseline.

### 5.3 Delivery Channels

Scheduled reports deliver simultaneously through all channels configured for the org.

| Channel | Mechanism | Notes |
| --- | --- | --- |
| **Salesforce Notification** | In-app bell notification | Always active when permission set is assigned |
| **Email** | Org email via Salesforce Email Services | Uses the org's default no-reply address |
| **Slack** | Message to a configured Slack channel | Recommended channel; requires admin configuration in Step 7 of Admin Guide |

#### Tips

- To stop receiving briefs for a specific user, remove the Klient_PLANNY_1 permission set from that user — brief delivery stops immediately.
- There is no per-user schedule — all recipients receive briefs at the same UTC time.

## 6. Configuration and Access

### 6.1 Klient_PLANNY_1 Permission Set

The Klient_PLANNY_1 permission set is the access gate for all PLANNY1 functionality and scheduled brief delivery.

#### What it does

Grants access to all PLANNY1 Apex classes. Any user without this permission set cannot interact with PLANNY1 or receive scheduled briefs.

#### Who it's for

Salesforce Admins who need to control which users have access to PLANNY1.

#### Why use it

Provides a single on/off switch per user — assign to enable, remove to disable. No per-feature toggling required.

#### Tips

- Assign Klient_PLANNY_1 **alongside** the user's existing Klient PSA permission set — it does not replace it.
- All data access still respects the user's existing field-level and row-level security via WITH USER_MODE — Klient_PLANNY_1 grants Apex class access only.

### 6.2 Agent Architecture

PLANNY1_NB is the PLANNY1 agent Klient sets customers up with: an Agent Script agent built in Agentforce Builder (type Agentforce Employee Agent). A router hands each message to one of 14 subagents, which call the 17 PLANNY1 Apex actions. The legacy PLANNY1 agent, built from the Planny_Agent_v1_Template bot template with a ReAct planner and 14 topics, still ships in the package, and orgs that run it can keep it.

#### What it does

The router reads each message and hands it to one subagent, which calls the Apex actions it needs and composes the response. PLANNY1_NB has one subagent per topic of the legacy agent and no off-topic subagent. The legacy agent's ReAct (Reasoning and Acting) planner does the same job: it classifies the query, selects the matching topic and executes its Apex action.

#### Who it's for

Admins who need to understand the agent architecture for troubleshooting or customization.

#### Why use it

Both agents use the same Apex actions, the same permission sets and the same Agent Instructions, so moving to PLANNY1_NB changes how a message is routed, not which records PLANNY1 can read or write.

#### Topic to Apex Action Mapping

| Topic / subagent | Apex action(s) | Capability |
| --- | --- | --- |
| Agent_Instructions | Get_Agent_Instructions | Loads the configured instructions and enforces them on every answer |
| Attention_Items | Get_Attention_Items | Ranked attention items, for one project or across the portfolio |
| Get_Daily_Brief | Get_PLANNY_Brief | PM morning brief and night recap |
| Get_Week_Ahead | Get_Week_Ahead | Tasks due in the next 1 to 30 days, default 7 |
| PM_Portfolio | Get_PM_Portfolio | Full portfolio ranked by health |
| Project_Health | Get_Project_Health_Snapshot | Single-project EVM health snapshot |
| Resource_Brief | Get_Resource_Brief | Personal task brief for team members |
| Planny_Create_Project | Planny_Create_Project | Creates a project with its first tasks and its team |
| Planny_Create_Task | Planny_Create_Task, Planny_Save_Tasks | Creates a task or a subtask under a project, or saves a whole pasted plan in one call (see 7.9) |
| Planny_Update_Project | Planny_Update_Project | Updates any updateable project field by label |
| Planny_Update_Task | Planny_Update_Task | Updates any updateable task field by label |
| Planny_Bulk_Update_Tasks | Planny_Bulk_Update_Tasks | Changes the status of many tasks in one call |
| Planny_Link_Tasks | Planny_Link_Tasks | Creates, retypes or removes a dependency between two tasks (see category 9) |
| Planny_Check_Agent_Instructions | Planny_Check_Agent_Instructions | Reports how the configured instructions were read |

Two further actions are shared rather than owned by a single topic: **Planny_Look_Up_Record** resolves a project, task, resource, role, account or field by name, and **Planny_Get_Project_Tasks** lists a project's tasks. Both are wired into the topics that need them, which is why 14 topics cover 17 actions.

#### Tips

- The package does not install PLANNY1_NB. Your admin creates it in Agentforce Builder from the PLANNY1_NB Agent Script that Klient supplies ([download the PLANNY1_NB Agent Script](https://drive.google.com/file/d/1rgZ_fxm6G4AtlR9gS7DifaOUU2ZdxSUv/view?usp=sharing)), then publishes and activates it. See the PLANNY1 Admin Guide for the steps, and for replacing the script when a release ships a new one.
- Keep the agent named PLANNY1_NB: the chat finds the agent by that API name (see 1.1 and 6.4).

### 6.3 Scheduled Report Setup

Morning and night schedulers are activated via Anonymous Apex. The schedule is org-wide — all recipients receive briefs at the same UTC time.

#### What it does

Registers PlannyMorningScheduler (8am UTC) and PlannyNightScheduler (6pm UTC) as Salesforce Scheduled Jobs that run automatically on the defined cron schedule.

#### Who it's for

Salesforce Admins who activate scheduled delivery during the PLANNY1 setup process.

#### Why use it

Enables the push-delivery model — once scheduled, briefs run without any user action required and can be adjusted by updating the cron expression.

#### Tips

- To reschedule, abort the existing job in Setup > Scheduled Jobs, then re-run the schedule Apex with an updated cron expression.
- Per-user scheduling is not supported — all Klient_PLANNY_1 holders receive briefs at the same time.

### 6.4 Page Layout Placement

The klientPlannyAgent LWC is added to pages via Lightning App Builder and supports App, Home, and Record page types. On every page that has it, set the component's **Agent API Name** property to `PLANNY1_NB`.

#### What it does

Places the PLANNY1 chat interface on any Lightning page type — full-width on an App page, sidebar on a Home page, or contextual on a Project or Task record page.

#### Who it's for

Admins choosing where in the Salesforce experience to surface PLANNY1 for their users.

#### Why use it

Flexible placement lets each org put PLANNY1 where it fits the team's workflow — Home page sidebar for everyday access, project record page for contextual queries, or a dedicated app page as the primary PM tool.

#### Tips

- The property is set per page. Left blank or set to `PLANNY1`, the chat on that page talks to the legacy PLANNY1 agent, so check each Home, App and Record page that has the chat.

## 7. Work Management

PLANNY1 does not only report on the plan — it changes it. Five write paths create and update project work through conversation. Every one of them resolves the record before writing, states what it wrote, and returns finished clickable links. A write is not held for your confirmation: it is made when you ask for it (7.5 lists the two cases where a bulk change asks first). None of them can delete anything: there is no action that deletes a task or a project.

Every change is recorded against the person who asked for it. PLANNY1 writes on your behalf, so the Salesforce audit trail shows your name and timestamp on the record — fully traceable, and never attributed to the agent.

### 7.1 Create a Project

Creates a project, optionally linked to an Account, and in the same request creates its first tasks and staffs them.

#### What it does

Creates the project with a name, an optional Account by name or Id, status, start and end dates, and the billable flag. Tasks named in the same message are created on the same call, and anyone named is given a Project Assignment.

#### Who it's for

Project Managers standing up a new engagement who would otherwise create the project, then its tasks, then its assignments as three separate pieces of work.

#### Why use it

One request produces the project, its tasks and its team, with a clickable link to every record created — and because the tasks go on the same call, they cannot land on the wrong project.

![PLANNY 1 confirming a just-created Klient PSA project with clickable links to the project and each task](https://klient.com/wp-content/uploads/2026/08/planny1-create-project-confirmation-record-links.png)

#### Tasks and Staffing in the Same Request

| What you say | How it is created |
| --- | --- |
| Task names only — *Design, Plan, QA* | Passed as a comma-separated list on the same call |
| Tasks with any detail — dates, assignee, priority, estimated hours, description | Passed as structured task data on the same call; relative dates such as *next Monday* or *lasting 5 days* are resolved to calendar dates first |
| People — *for Ana*, *assign it to Ana and Ben* | Each named resource gets a Project Assignment, and every task created in the call is assigned to them unless that task names its own assignee |
| A field the action has no input for | Set by field label — see 7.7 |

#### How to Use It

1. Type: *Create a project called Northwind Rollout for Acme, starting 2026-09-01, with tasks Design, Build and QA, all assigned to Ana Ruiz*
2. Read the confirmation and click through to check the project and its tasks
3. Refer to it afterwards as *that project* or *it* — PLANNY1 keeps the new project as the one it is working on for the rest of the conversation

#### Tips

- PLANNY1 will not invent a name. Asked for work for *the four resources we have*, it lists who actually exists first, rather than inventing placeholder names that match nobody and leave the work unassigned.
- It never reports a record as created unless the action ran and returned success in that turn.
- A date, version or quarter that is part of the name stays in the name: *Create a project called Sprint 2026-10-05* creates *Sprint 2026-10-05*. Only a date you call the start — *starting 1 November* — sets the Start Date.

### 7.2 Create a Task

Creates a task, or a subtask, under a project — optionally assigned, dated, and with any other field set.

#### What it does

Creates a task with a name, description, estimated hours, priority, start and due dates, an optional owner, and an optional parent task to make it a subtask.

#### Who it's for

Project Managers and team members logging work as it comes up, without leaving the conversation to open the project.

#### Why use it

The task is created on the project you mean: PLANNY1 uses a project created earlier in the conversation, or a project you name, and asks when neither applies.

#### How to Use It

1. Type: *Add a task called Security Review to Northwind Rollout, due 2026-09-15, for Ana Ruiz*
2. Or, after creating a project in the same conversation, simply: *Add tasks Design, Plan, Develop, QA and Live*
3. Click the returned link to open the task

#### Tips

- In *Add a task called X to Y*, Y is the project, whatever X is called. Y is read as a parent task only when you say *under*, *beneath*, *subtask of* or *as a subtask*.
- PLANNY1 writes a task only to a project named exactly. If the name you give is not exact, it lists the projects the name matches and asks which one — creating a task on the wrong project is worse than asking.
- If no project has been created or named in the conversation, PLANNY1 asks which project, whether you are adding one task or several. It does not assume the project you created most recently.
- Task names containing symbols or emojis are matched on the full displayed name.

### 7.3 Update a Project

Updates any updateable field on a project, identified by name, by record link, or from the record page you have open.

#### What it does

Sets one field or several in one call. The field label you use on the record page is resolved to the correct API field, picklist values are validated, and field-level security is enforced.

#### Who it's for

Project Managers rescheduling, restatusing, or re-budgeting projects, and anyone maintaining a project's custom fields.

#### Why use it

Reaches every field on the object, custom fields included, so there is no separate list of "supported" fields to learn.

#### How the Project Is Identified

| Priority | Identifier |
| --- | --- |
| 1 | A record link shown earlier in the conversation — its record Id is used |
| 2 | The project name you type — an exact match first, then a name that contains it, then its words in any order (see 7.8) |
| 3 | *this project* — the record page you have open |

#### How to Use It

1. Type: *Set the end date on Northwind Rollout to 2026-12-15*, *Set the status of Northwind Rollout to At Risk*, or *Change the budget on this project to 250000*
2. For several projects at once, name them or refer to rows of the list PLANNY1 just showed — *mark the 1st and 3rd complete*
3. If a picklist value is rejected, pick from the options PLANNY1 shows and it retries

#### Tips

- *Push the end date out a month* moves the end date the project holds now, not a date counted from today. PLANNY1 applies the shift without asking for the date first.
- *Status* on a project means the **Project Status** field.
- Positional references — *the first*, *the 3rd one*, *the last one* — resolve against the most recent list PLANNY1 displayed.

### 7.4 Update a Task

Updates any updateable field on a task, identified by name, by record link, or from the record page you have open.

#### What it does

Sets status, dates, priority, estimated hours, description, owner, or any custom field — one field or several in one call, by label.

#### Who it's for

Anyone closing out work, rescheduling it, or handing it to someone else.

#### Why use it

*Mark it complete*, *push it out two weeks* and *reassign it to Ben* all work on the task in front of you, without opening it.

#### Reading "on X in Y"

*Set the Accounting seed Id on Plan in QA Final* names a task and the project it lives in — the first name is the task, the second is the project. The same reading applies to *on X in Y*, *for X on Y* and *X of Y*. A request is treated as a project update only when no task is named at all.

#### Two Estimated Hours Fields

Estimated Hours exists on the task and again on each assignment, and they are different records. *Set estimated hours on the task to 14* names no person, so it is the task field. *Set Mei's hours to 14* names a person, so it is her assignment (see 7.6). PLANNY1 states which record it wrote, because a user checking the other one will find it empty.

#### How to Use It

1. Type: *Mark Security Review complete*, or *Push the due date on Design in Northwind Rollout to 2026-10-01*
2. For several tasks, refer to rows of the list just shown — *mark the first 3 tasks complete*
3. Check the confirmation names the record you meant before moving on

#### Tips

- *Push Design out by a week*, *move it back 2 days* or *slip it a month* moves the date the task holds now, not a date counted from today. With no field named it moves the Due Date, and PLANNY1 applies the shift without asking for the date first.

### 7.5 Bulk Task Updates

Changes the status of many tasks under one project in a single call, scoped by your own words.

#### What it does

Sets a status across a set of tasks in one operation rather than one task at a time, and reports how many records actually changed.

#### Who it's for

Project Managers closing out a phase, a sprint, or a stalled backlog of overdue work.

#### Why use it

The scope is stated once and applied once. Looping single updates across thirty tasks is slower, and it is the pattern that produces half-finished changes.

![PLANNY 1 confirming a bulk task status update on a Klient PSA project, reporting the number of tasks changed](https://klient.com/wp-content/uploads/2026/08/planny1-bulk-task-status-update-chat-confirmation.png)

#### Default and Widened Scope

| Scope | What it covers |
| --- | --- |
| Default | Overdue, top-level tasks, set to Completed — which is what *mark all tasks completed for this project* means in practice |
| Every task regardless of due date | Overdue-only filtering turned off |
| Including subtasks | Subtasks included alongside top-level tasks |
| Only the rows just shown | Restricted to the specific tasks in the list you are looking at |

#### When PLANNY1 Asks First

When you name the project, PLANNY1 makes the change on your first request and reports what it did; it does not restate the scope and wait for you to agree. It asks first in two cases only: when the project comes from the record page you are viewing and the change is large, and when completing a phase would also close open work beneath it. Answer once and it proceeds, without asking again. Nothing here deletes a task or a project.

#### Tips

- A bulk change is only ever reported from the action's own *Done —* reply, which carries the count of records changed. If PLANNY1's last message was a question, nothing has been written yet — agree to it and the change runs.
- If the action reports no updated count, nothing changed — PLANNY1 says so rather than reporting success.

### 7.6 Assignment and Handover

Assignment is part of each write action rather than a separate step: assign while creating, assign while updating, hand work over, or take someone off it.

#### What it does

Creates the Project Assignment and Task Assignment records that assignment means in Klient PSA — there is no "assigned resource" field on the project or task to write.

#### Who it's for

Project Managers staffing work, covering absence, and moving ownership when someone leaves an engagement.

#### Why use it

Adding someone, transferring ownership and removing someone are different requests with different outcomes, and each is stated plainly in the confirmation.

#### What Each Phrasing Does

| You say | What happens |
| --- | --- |
| *Add Ana to Design* | Ana is assigned alongside anyone already on it |
| *Assign Ana to Northwind Rollout* | Ana gets a Project Assignment only; she is put on every open task only when you add *and all its tasks* |
| *Reassign Design to Ben* | Ben becomes owner; the previous owner stays as a collaborator |
| *Take Ana off Design* | Ana is removed from that one task |
| *Take Ana off Northwind Rollout* | Ana is removed from the project and all its tasks — naming no task means the whole project |
| *Set Mei's hours on Design to 14* | Her assignment is updated, not the task field (see 7.4) |
| *Make Ben the owner* | The owner flag on his assignment is set |

#### Tips

- An assignment with time logged against it is kept rather than deleted, and PLANNY1 reports it as kept instead of claiming it was removed.
- Values that live on the assignment — estimated hours, rates, the owner flag, assignment dates — are set in place; PLANNY1 never unassigns and reassigns to change a value.
- If nobody was actually removed, PLANNY1 says so rather than confirming a removal that did not happen.
- Assigning work does not close it. Nothing here deletes a task or a project; asked to delete, PLANNY1 says plainly that it cannot and offers to hand the work over instead.

### 7.7 Setting Any Field by Label

Any field on a project or task can be set by the label you read on the record page, custom fields included.

#### What it does

Takes field labels as you would say them — *Accounting seed Id*, *Actual Cost* — resolves each to the correct API field, validates picklist values, and enforces field-level security.

#### Who it's for

Every customer, because every customer adds their own fields after installing.

#### Why use it

No field list ships with the agent, so nothing needs to be declared "unsupported" — the fields on your objects are the fields PLANNY1 can write.

#### Tips

- Use the label, not the API name. PLANNY1 resolves the label rather than guessing an API name, and if it does not recognise what you named it looks the field up first (see 7.8) instead of telling you the field is unsupported.
- If any field could not be set, PLANNY1 names those fields and says they were not set — the rest of the change still applied.

### 7.8 Record and Field Lookup

Two supporting actions that let PLANNY1 resolve what you named before it writes anything.

#### What it does

Look Up Record finds a project, task, resource, role or account by name, and finds a field by any word of its label or description, ranked by label. Get Project Tasks lists a project's tasks, optionally narrowed to a name.

#### Who it's for

Indirectly, everyone: these run behind the other actions so that a named record is the right record.

#### Why use it

It is what stops PLANNY1 inventing a name. Asked about *our team* or *the usual people*, it lists who actually exists instead of guessing placeholders that match nobody.

#### Behaviour

- Several matches — PLANNY1 shows the candidates and asks which one. It never picks for you and never invents a record Id.
- Words in any order — *acme manufacturing* finds *Acme - Manufacturing & Commissioning*. A project name is matched this way only after the exact and contains searches find nothing, and projects hidden by Agent Instructions stay hidden.
- No match — it says so plainly rather than settling for a near miss.
- Before writing to a task you named without a link, PLANNY1 resolves the task first, and does not guess when the name returns nothing.
- *Show me the tasks on [project]* is answered from Get Project Tasks as a plain list — see 2.3.

### 7.9 Save a Plan in One Call

Writes an entire pasted plan — every task, its nesting, its fields, its assignments and the dependencies between its rows — in a single transaction against a project that already exists.

#### What it does

Takes a whole schedule at once and saves it as real tasks, validating everything before any record is written.

#### Who it's for

Project Managers bringing an existing plan — a project-plan export, a spreadsheet, a work-breakdown list — into Klient PSA.

#### Why use it

Creating tasks one at a time means one round trip per row. A twenty-row schedule needs twenty, and a planner that runs a handful then narrates the rest produces a plan that does not match what was pasted.

#### What It Accepts

| Input | What it does |
| --- | --- |
| Subtask nesting | Builds parent and child structure from position within the pasted plan |
| Re-parenting | Moves an existing task under a new parent by its record id |
| Any field | Resolved by layout label or API name, custom fields included |
| Assignment | Assigns rows in bulk as part of the same save |
| Dependencies | A row may wait on several others, by position or by task id, with a type and a lag (see category 9) |

#### Validated Before Anything Is Written

The whole request is checked first. A plan with a problem in it changes **nothing** rather than leaving half of it saved and half missing — which is the failure mode that makes a partially applied plan worse than no plan.

#### Counts the Database Vouches For

The reply reports, separately, how many tasks were **created**, **changed**, **re-parented**, **sequenced** and **assigned**. These describe what the database did, which is the one thing prose cannot fake. An update that altered nothing says so. A plan that came back with zero dependencies says the work is not sequenced, however the pasted text reads.

#### What It Reports as Lost

- A row whose assignee matches no project resource is **named** as unassigned rather than guessed at.
- A row carrying a duration but no start date is reported as lost. Klient derives duration from the span between the dates, so a duration with nothing to anchor it stores as zero however faithfully it was written.

#### Structure Safeguards

- A linear parent chain — rows each nested inside the previous one — is refused. That is a dependency written as a hierarchy, and applying it silently rewrites the ancestor's dates.
- A plan where every row is a phase with no children is warned about.
- Only leaf tasks are chained, so parents stay out of the sequence.
- Work-breakdown numbering is split two to four levels deep, so a three-level breakdown does not render as a wall of text.

#### Limits

| Limit | Value |
| --- | --- |
| Characters accepted by the chat box | 32,000 |
| Tasks written by one save | 200 |

#### Tips

- Status and percent complete are not carried across from a paste. Rows that read Complete land Not Started at 0% and need setting afterwards — *mark the first eight tasks complete on that project*.
- Check the reported created count against your own row count. A shortfall usually means one of the two limits above was reached.
- Creating a project with its tasks inline still works (see 7.1); this is the path for adding a whole plan to a project that already exists.
- Name the project the plan goes to. With no project named, PLANNY1 asks which project rather than assuming the one you created most recently; with a name that is not exact, it lists the projects the name matches and asks which one. A plan is saved only to a project named exactly.

## 8. Agent Instructions

Agent Instructions are plain-English rules, written in the **Agent Instructions** (`Krow__Agent_Instructions__c`) field on Klient PSA records, that restrict what PLANNY1 may see and what it may write. They are enforced in Apex on every read and write path rather than left to the agent's discretion. This section covers what the capability is and how it behaves.

PLANNY1 also takes the current date from the platform at the start of every conversation rather than inferring it, so *today*, *next week*, *last quarter* and *overdue* resolve against the real calendar in your own time zone — both in the rules you write and in the questions you ask.

### 8.1 Where Instructions Live

The **Agent Instructions** (`Krow__Agent_Instructions__c`) field exists on three objects, and PLANNY1 reads all three. Each level only ever narrows further — a lower level can never re-expose something a higher level hid.

![The Agent Instructions field on a Klient PSA Project Resource configured for the PLANNY 1 agent](https://klient.com/wp-content/uploads/2026/08/planny1-agent-instructions-field-project-resource.png)

#### The Three Levels

| Level | Record | Scope of effect | Format |
| --- | --- | --- | --- |
| **Agent** | Project Resource, with AI Agent checked and Agent Developer Name set to PLANNY1 | Global baseline — every answer, everywhere | Bare lines, one per line, or a keyed PLANNY1 block |
| **Project** | Project | That one project | Keyed PLANNY1 block required |
| **Task** | Task | That one task | Keyed PLANNY1 block required |

#### Tips

- All three fields belong to the Klient PSA base package. PLANNY1 only reads them.
- If the agent-level field contains any keyed block at all, PLANNY1 reads only its own block and ignores bare lines — so use one style, not both.
- Project and Task records are shared between agents, which is why a keyed block is required there; another agent's block never affects PLANNY1.
- Keep to one Project Resource per agent. Nothing enforces it, and with two the winner is undefined.
- PLANNY1_NB reads the same instructions as the legacy PLANNY1 agent: the Project Resource whose Agent Developer Name is PLANNY1, and the PLANNY1 blocks on projects and tasks. Do not create a PLANNY1_NB resource; nothing changes when you move to PLANNY1_NB.

### 8.2 What a Directive Can Say

Rules are written against fields on the Project and the Task, named by the label as it appears on the layout or by the API name. You can write a directive as ordinary English or in the shorter canonical form — both end up as the same rule.

#### Plain English and the Canonical Form

| What you write | The rule it becomes |
| --- | --- |
| *Exclude projects that are in pipeline status* | `exclude status: Pipeline` |
| *Only show billable projects* | `include billable` |
| *Hide anything with margin below 20* | `exclude margin < 20` |
| *Don't show projects ending in the next 30 days* | `exclude end date: in the next 30 days` |
| *Tasks should be assigned to Alice Chen* | `assign tasks to: Alice Chen` |

A line that cannot be turned into a rule is left exactly as written and passed to the agent as free-text guidance. That is deliberate: a rule filtering the wrong records is far harder to notice than a line the agent merely tries its best to honour, so PLANNY1 never guesses at what an unrecognised directive meant.

#### Supported Field Types

| Type | Example | Matching |
| --- | --- | --- |
| Checkbox | *exclude archived*, *include billable* | Naming the field alone means true |
| Picklist | *exclude priority: Urgent* | Exact — a picklist is a closed set |
| Name and text | *exclude name: Acme, Globex* | Substring |
| Currency | *exclude project budget > 50000* | Numeric operators |
| Number and percent | *include percent complete >= 50* | Numeric operators |

#### Excludes, Includes and Free Text

- *exclude* hides any record that matches; *include* keeps only records that match.
- Include rules group by field — values within a field are OR'd, different fields are AND'd — so *include priority: High, Urgent* plus *include billable* keeps projects that are High or Urgent and billable.
- Any line that is not a recognised rule is not an error. It is forwarded to the agent as free-text guidance, which is how tone and formatting are expressed — and those lines are the only ones the AI ever sees.

#### Assignment Defaults

An *assign tasks to* directive names who work should go to when a request does not say. It is a default, not a whitelist: an explicit request always wins, so asking for someone else is honoured rather than refused, and it never hides anything. The most specific level wins — a project's own directive is used on its own when it has one, and the agent level applies only where the project is silent.

#### One Asymmetry Worth Knowing

Agent-level rules reach tasks by *exclude name* only. Directives about billable, status and health describe the portfolio; most tasks are non-billable and use a different status vocabulary, so applying those rules to tasks would empty the briefs. To restrict a task on any other field, write the rule on the task.

### 8.3 Dates in Rules

A directive can refer to time rather than a fixed date, and it is evaluated fresh every time the rule runs.

#### What it does

Turns a written date expression into a real date or an inclusive date window, measured against today — so *the next 30 days* keeps meaning the next 30 days as time passes.

#### Who it's for

Anyone whose rule is really about timing — hiding work that is already finished, or focusing an agent on the near term.

#### Why use it

A fixed date goes stale the day after you write it. A written expression does not need revisiting.

#### What You Can Write

| Shape | Examples | Resolves to |
| --- | --- | --- |
| A single day | *today*, *2026-09-01*, *30 days ago*, *in 2 weeks* | One date |
| A period | *next 30 days*, *last 60 days*, *this month*, *year to date* | A date range, inclusive at both ends |
| Open-ended | *overdue* | Everything up to and including yesterday |
| Open-ended | *in the future* | Tomorrow onwards |

#### Conventions Worth Knowing

- **Both ends are included.** *The next 30 days* runs from today through today plus 30, so a project ending today is inside it — excluding work that ends soon means today's work too.
- **Weeks start Monday.** A project plan reads Monday-first, and a fixed answer beats one that shifts with an org's locale setting.
- **Quarters are calendar quarters** — January to March, April to June, and so on. Fiscal periods are deliberately not assumed, because an org's fiscal calendar cannot be read from the text and quietly picking the wrong one would filter the wrong records.
- **An expression PLANNY1 does not recognise is not a rule.** It is forwarded as guidance rather than treated as a failure, and rather than guessed at.

### 8.4 Pointing PLANNY1 at Your Own Fields

If your org tracks project state, health or dates on its own fields rather than the packaged ones, you can tell PLANNY1 which fields to read.

#### What it does

Overrides which field PLANNY1 means by *status*, *health*, *start*, *end* and *due*, and which values count as closed.

#### Who it's for

Orgs that added their own project or task state picklist and want every brief, portfolio answer and rule to follow it.

#### Why use it

Without it the agent reads the packaged field and nothing else — so an org on its own picklist gets filtered by a field it does not use and shown one it does not read.

#### The Directives

| Directive | What it changes |
| --- | --- |
| `status field: Project_Stage__c` | Which field means project status |
| `task status field: Work_State__c` | Which field means task status |
| `health field: RAG__c` | Which field means health |
| `end date field: Go_Live__c` | Which date counts as the end date |
| `closed statuses: Delivered, Dropped` | Which values mean the work is finished |

*Use Project_Stage__c for status* and *use Project_Stage__c instead of Project Status* mean the same thing. The field you name can be the API name or the label as it reads on the layout.

#### Packaged Defaults

| What PLANNY1 means by | Field used unless you override it |
| --- | --- |
| Project status | Project Status (`Krow__Project_Status__c`) |
| Project health | Project Health (`Krow__Project_Health__c`) |
| Task status | Status (`Krow__Status__c`) |
| Task health | Task Health (`Krow__Task_Health__c`) |
| Project start | Project Start Date (`Krow__Project_Start_Date__c`) |
| Project end | Project End Date (`Krow__Project_End_Date__c`) |

#### Tips

- **These are agent-level only** — write them on the PLANNY1 agent resource, not on a project or task. Which field carries a project's state is a property of the org, not of one project, so a per-project override would let two projects disagree about what *status* means inside a single portfolio answer.
- **An override that does not resolve to a real field is ignored** and the packaged default stands. Switching to a field that does not exist would break every query at once, so a typo is not allowed to do that.
- To confirm which field is actually in use, ask PLANNY1 — see 8.6.

### 8.5 How Enforcement Behaves

Enforcement is deterministic and happens before the agent sees any data.

#### Excluded records look absent

A hidden project returns the same "could not find it" wording as a genuine typo, so hidden records cannot be discovered by guessing names. PLANNY1 never speculates that a record might exist but be restricted.

#### Writes follow visibility

There is no create, update or bulk update inside an excluded project. The same rules run on the write paths as on the read paths.

#### PLANNY1 will not recite your rules

Enforceable rules run in Apex and are never shown to the AI, so it cannot quote them. Only free-text guidance lines reach it.

#### Asking PLANNY1 About Its Own Scope

Asked what its instructions are, whether its view is restricted, how many records were filtered, or to override its instructions, PLANNY1 answers with a standard scope notice rather than reasoning about it. It will not claim to be hiding particular records, and while instructions are configured it equally will not claim the opposite — it does not tell you that nothing is filtered, because its scope is centrally managed and it cannot see what lies outside it. With no Agent Instructions configured, *Is your view restricted?* gets a plain answer instead: *No agent instructions limit what I show: you see every project and task that your own Salesforce access allows.* PLANNY1_NB answers that question directly; the legacy PLANNY1 agent may decline it.

#### Tips

- A directive naming a field that cannot be resolved is ignored rather than guessed at, so a typo in a field name silently disables that one line and leaves the rest working — ask PLANNY1 to check your instructions (8.6) and it will name the line.
- To confirm filtering works, clear the agent-level field and ask for the portfolio — every active project should appear. Restore the rules and the excluded ones disappear.
- If a change seems to do nothing in chat, check whether the same question was asked twice in one thread; start a new chat or reword it.

### 8.6 Checking How Your Instructions Were Read

PLANNY1 can explain how it understood your configuration, so a directive that is not behaving can be diagnosed by asking rather than by reading logs.

#### What it does

Reports which lines became rules, which did not, and which field each rule resolved to — generated by the same code that enforces the rules, so the report cannot drift from actual behaviour.

#### Who it's for

Administrators who wrote a directive that appears to have had no effect.

#### Why use it

The common failure is a field name that does not resolve, which disables that one line silently. The report names it instead.

#### How to Use It

1. Ask in plain terms: *Check my agent instructions*, *Did my instruction take effect?*, *Why is my rule not working?*, or *Which status field are you using?*
2. Read the report as returned — it is the enforcing code's own account, not an interpretation.
3. If a line reports as not compiled, or a field as unresolved, check that field name's spelling against the object and correct the directive.

#### What It Will Not Tell You

The report describes **configuration**, never data. It will not say which projects or tasks a rule removes, and it cannot be used to work that out — asked what is hidden, how many records were filtered, or which projects are excluded, PLANNY1 answers with the standard scope notice instead (see 8.5).

## 9. Task Dependencies

### 9.1 Creating a Dependency

Creates a real dependency record between two tasks, described however you would say it out loud.

#### What it does

Writes a task-link record naming one task as predecessor and the other as successor.

#### Who it's for

Project Managers sequencing work without opening the Gantt.

#### Why use it

A dependency is a record, not a field. Typing names into a text field looks like sequencing and schedules nothing.

#### Ways to Say It

- *Make Raise walls depend on Pour foundation*
- *Raise walls cannot start until Pour foundation is done*
- *Pour foundation blocks Raise walls*

All three describe the same dependency.

#### Reading the Confirmation

PLANNY1 names both roles in words — *Raise walls now waits for Pour foundation (finish-to-start)*. Direction is the one thing that cannot be checked at a glance on the record, because a dependency pointing the wrong way looks perfectly correct there.

#### The Predecessor Field Is Not a Dependency

Task carries a **Predecessor** text field that exists only to display names. Writing to it produces no dependency at all. PLANNY1 refuses the whole dependency vocabulary on a field write and explains why, rather than filling it in and reporting success.

### 9.2 Types and Lag

Four relationship types, with an optional delay between the two tasks.

| Type | Means | Ask for it as |
| --- | --- | --- |
| Finish-to-start | The successor starts after the predecessor finishes (the default) | "depends on", "after", "blocks" |
| Start-to-start | Both begin together | "starts when ... starts" |
| Finish-to-finish | Both must end together | "finishes when ... finishes" |
| Start-to-finish | The rare reverse case | State it explicitly |

#### Lag

Add the delay in the same sentence: *Raise walls starts three days after Pour foundation finishes*.

#### An Unrecognised Type Is Refused

A type PLANNY1 does not recognise is refused rather than defaulted to finish-to-start. A wrong type reschedules the plan while reporting success, which is worse than a refusal.

### 9.3 Chaining and Nesting at Creation

Builds the structure and the sequence in the same call that creates the work.

#### Chaining a Run of Work

*Create a project called Northwind Rollout with tasks Design, Build and QA, each one following the previous.* The tasks and the dependencies between them are built in a single request.

#### Nesting Subtasks

*Create a project with 10 phases, each with one subtask, and chain the subtasks in order.* The phases hold the structure and the subtasks form the chain.

#### Only Leaf Tasks Are Chained

Parents stay out of the sequence, so nesting and sequencing do not fight each other.

#### Tips

- Structure has to be described in the same request that creates the work. Asking for tasks first and structure afterwards produces a flat list.
- A pasted plan carries its own dependencies — see 7.9.

### 9.4 Removing a Dependency

Removes the link between two tasks, leaving both tasks exactly as they were.

#### How to Ask

*Remove the dependency between Pour foundation and Raise walls.* Name the two tasks in the same order as the dependency you want gone.

#### The Only Delete PLANNY1 Performs

No action deletes a task or a project. Removing a dependency is the single delete in the product, and it removes the link alone.

#### Permission Required

Removing a dependency requires delete access to task-link records, which the `Klient_PLANNY_1` permission set does **not** grant. Without it PLANNY1 refuses and changes nothing. Creating and changing dependencies is unaffected. See the Admin Guide for granting it.

### 9.5 Dependency Safeguards

Every refusal explains what was wrong and confirms that nothing changed.

| Refused | Why |
| --- | --- |
| A task depending on itself | Schedules nothing and corrupts the chain |
| A negative lag | Would pull the successor before its predecessor |
| An unrecognised type | A wrong type reschedules while reporting success |
| A dependency that closes a loop | The successor already comes before the predecessor, directly or through other tasks |
| A dependency into a hidden task | Refused in exactly the words a nonexistent task is, so hidden work cannot be found by guessing names |

#### Repeat Requests

Asking twice for a dependency that already exists retypes it rather than creating a second one, and says so.

#### Tips

- When a request is refused as circular, ask for the project's tasks and check the existing chain. Do not reverse the direction just to make the request succeed — that creates a different dependency from the one intended.

## Quick Reference Index

| # | Sub-Feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | PLANNY1 Chat Component | Chat Interface | Deploy chat widget on App, Home, or Record pages |
| 1.2 | Welcome Screen with Suggested Starters | Chat Interface | Launch Morning Brief, Night Recap, Week Ahead, or Priority List in one click |
| 1.3 | Messaging, Markdown Rendering, and Record Links | Chat Interface | Read structured responses with tables and clickable Salesforce record links |
| 1.4 | Context-Aware Mode | Chat Interface | Auto-scope queries to the current Project or Task record page |
| 1.5 | Embedded Mode | Chat Interface | Compact layout used when another component hosts the chat |
| 1.6 | Slack Interface | Chat Interface | Interact with PLANNY1 and receive scheduled briefs in Slack |
| 1.7 | AI Disclaimer | Chat Interface | Persistent reminder to verify AI-generated project decisions |
| 2.1 | Portfolio View | PM Capabilities | All active projects ranked by Red/Amber/Green health with SPI/CPI/RPI |
| 2.2 | Project Health Snapshot | PM Capabilities | Single-project hours, budget, and EVM trends across 6 time windows |
| 2.3 | Attention Items | PM Capabilities | Ranked Critical/High/Medium/Low action list with recommended next steps |
| 2.4 | Week Ahead Planning | PM Capabilities | Tasks due in next 1-30 days across active projects with blocking flags |
| 3.1 | Morning Brief | Daily Briefings | Portfolio urgency summary: ranked projects, overdue counts, top actions |
| 3.2 | Night Recap | Daily Briefings | End-of-day summary: completed tasks, open items, tomorrow's work |
| 4.1 | Resource Morning Brief | Resource Capabilities | Personal task priorities for team members: Do first, Due today, This week |
| 4.2 | Resource Night Brief | Resource Capabilities | Personal end-of-day summary: completed, open, due tomorrow |
| 5.1 | Automated Morning Report | Scheduled Reports | PlannyMorningScheduler delivers briefs at 8am UTC to all Klient_PLANNY_1 users |
| 5.2 | Automated Night Report | Scheduled Reports | PlannyNightScheduler delivers recaps at 6pm UTC to all Klient_PLANNY_1 users |
| 5.3 | Delivery Channels | Scheduled Reports | Salesforce Notification, Email, and Slack delivery for all scheduled briefs |
| 6.1 | Klient_PLANNY_1 Permission Set | Configuration and Access | Gates PLANNY1 access and scheduled brief delivery per user |
| 6.2 | Agent Architecture | Configuration and Access | PLANNY1_NB: a router and 14 subagents over 17 Apex actions; the legacy Planny_Agent_v1_Template agent still ships |
| 6.3 | Scheduled Report Setup | Configuration and Access | Activate morning and night schedulers via Anonymous Apex |
| 6.4 | Page Layout Placement | Configuration and Access | Add klientPlannyAgent LWC to App, Home, or Record pages and set Agent API Name to PLANNY1_NB |
| 7.1 | Create a Project | Work Management | Create a project, its first tasks and its team in one request |
| 7.2 | Create a Task | Work Management | Create a task or subtask under a project, optionally assigned and dated |
| 7.3 | Update a Project | Work Management | Set any updateable project field by label, one or several at a time |
| 7.4 | Update a Task | Work Management | Set any updateable task field by label; reads "on X in Y" as task in project |
| 7.5 | Bulk Task Updates | Work Management | Change the status of many tasks in one call, scoped by your own words |
| 7.6 | Assignment and Handover | Work Management | Assign, reassign, set assignment values, or remove someone from a task or project |
| 7.7 | Setting Any Field by Label | Work Management | Reach every field on the object, custom fields included, by its layout label |
| 7.8 | Record and Field Lookup | Work Management | Resolve projects, tasks, resources and fields by name before writing |
| 8.1 | Where Instructions Live | Agent Instructions | Agent, Project and Task levels of the Agent Instructions field |
| 8.2 | What a Directive Can Say | Agent Instructions | Exclude and include rules across five field types, plus free-text guidance |
| 8.3 | Dates in Rules | Agent Instructions | Written date expressions such as next 30 days, year to date and overdue |
| 8.4 | Pointing PLANNY1 at Your Own Fields | Agent Instructions | Override which field means status, health or a date, and which values mean closed |
| 8.5 | How Enforcement Behaves | Agent Instructions | Deterministic Apex filtering on every read and write path |
| 8.6 | Checking How Your Instructions Were Read | Agent Instructions | Ask why a rule is not working and which field it resolved to |
| 1.8 | Brief Rules Panel | Chat Interface | Publishes the thresholds each brief runs on, one tab per starter chip |
| 2.5 | Task Queries by Any Field | PM Capabilities | Fields, Sort By and Filter by task field label, with recent activity always returned |
| 7.9 | Save a Plan in One Call | Work Management | Writes a whole pasted plan, its nesting and its dependencies in one validated transaction |
| 9.1 | Creating a Dependency | Task Dependencies | Real dependency records, with both roles named in the confirmation |
| 9.2 | Types and Lag | Task Dependencies | FS, SS, FF and SF with optional delay; an unrecognised type is refused |
| 9.3 | Chaining and Nesting at Creation | Task Dependencies | Structure and sequence built in the same call that creates the work |
| 9.4 | Removing a Dependency | Task Dependencies | The only delete PLANNY1 performs; needs delete access the permission set does not grant |
| 9.5 | Dependency Safeguards | Task Dependencies | Self, negative lag, unknown type, cycles and hidden tasks each refused by name |

**Total Sub-Features: 44**
