---
title: "MCP Data1 - Feature Spotlight"
type: "Feature Spotlight"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS6HKAW"
keywords: "MCP for Salesforce PSA, MCP Data1, Klient PSA MCP, run your projects by talking to your AI, AI project management Salesforce, MCP client for Salesforce, headless Salesforce AI copilot, Model Context Protocol Salesforce, Agentforce PSA, log time and assign resources with AI"
---

# MCP Data1 - Feature Spotlight

> MCP Data1 is the MCP for Salesforce PSA that lets you run Klient PSA projects, tasks, resourcing and time — and now clone template projects and read back messaging transcripts — by talking to your AI assistant.

*Feature Spotlight · [MCP Data1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS6HKAW)*

---

Klient Feature Spotlight

# MCP Data1: Run Your Projects by Talking to Your AI

MCP Data1 is the MCP for Salesforce PSA that lets you run Klient PSA projects, tasks, resourcing and time directly from your AI assistant.

Published on June 22, 2026

On This Page

- [What Is MCP Data1?](#what-is-mcp-data1)
- [Why Your AI Needs MCP Data1](#why-mcp-data1)
- [What MCP Data1 Can Do](#what-it-can-do)
- [MCP Compatibility](#mcp-compatibility)
- [Built to Be Safe](#built-to-be-safe)
- [MCP Data1 vs Klient AI Agents](#vs-klient-agents)

MCP Data1 is a Model Context Protocol server for Klient PSA, designed for project managers, resource managers and delivery teams that need to run their projects by talking to their AI assistant instead of clicking through screens. It connects your AI assistant to live Klient PSA data so you describe what you want, and the work happens in Salesforce.

The problem it solves is simple to state. Your AI can read Salesforce, but it cannot run your PSA. A generic Salesforce AI connection can look up records, yet it does not understand the Klient PSA data model, so it gets project operations wrong or performs them in an unsafe order.

MCP Data1 closes that gap. It carries the Klient PSA data model inside it, including status cascades, creation-order rules and field protections, so you express the intent and the server runs the operation correctly against your real project data.

## What Is MCP Data1? The MCP for Salesforce PSA

MCP Data1 is a Model Context Protocol server that links AI assistants such as Claude, Cursor or any MCP client to your live Klient PSA data in Salesforce. Model Context Protocol is the open standard that lets an AI assistant talk to an outside system in a structured, reliable way.

Because the Klient PSA rules live inside MCP Data1, the AI does not have to guess how a project, task or assignment should be built. You stay in the AI chat you already use, and your projects stay in Salesforce where they belong.

## Why Your AI Needs MCP Data1 to Run Klient PSA

Reading data and running a PSA are two very different things. Knowing a project exists is easy. Knowing the order in which a section, task and assignment must be created, and which fields must never be touched, is the hard part, and it is exactly what MCP Data1 handles for you.

### It understands the data model, not just the records

MCP Data1 knows the relationships between projects, tasks, checklists, sections, resources and time. It applies the same status cascades and creation-order rules your team relies on, so the result matches how Klient PSA is meant to work.

### It keeps humans in the lead

MCP Data1 is attended and headless. It works alongside a person inside their AI chat, with no separate chatbot screen to open. You lead the conversation, and MCP Data1 delivers the result into the project.

### How a request becomes a safe change in Salesforce

A typical request flows through a clear, predictable sequence:

1. **You describe the intent** — Ask in plain language, for example to create a task or check a project's health.
2. **MCP Data1 reads the model** — It maps your request onto the Klient PSA structure and the correct order of operations.
3. **It proposes the change** — For any write, it shows you exactly what it is about to do.
4. **You confirm** — Your assistant waits for your go-ahead, and the server refuses any write that has not declared itself — so nothing is saved as a side effect of a question.
5. **It runs under your login** — The operation executes in Salesforce with your permissions, sharing rules and audit trail applied.

## What MCP Data1 Can Do in Klient PSA

MCP Data1 offers 34 operations spanning the full delivery workflow, so you can move from planning to tracking without leaving your AI assistant.

### Projects, tasks and structure

Create and update projects, build out tasks, add sections and checklists, and organize the work breakdown by describing what you need. The server respects the structure rules so the project is built correctly the first time.

### Spin up a whole project from a template

Stand up a repeatable engagement in a single request. MCP Data1 can clone a Klient PSA template project's full task hierarchy and checklists into a brand-new or existing project, so a kickoff that used to mean rebuilding the same structure by hand now happens from one sentence. The clone runs in the background in two stages, tasks first and checklists just after, leaving you free to keep working.

### Resources and resourcing

Add resources, assign people to projects and tasks, and set or adjust weekly schedules through conversation. Capacity planning becomes something you can do in the same place you discuss the work.

### Time tracking and project health

Log and update time entries, and ask for a project's health to see status, percent complete and overdue tasks at a glance. The information you need to steer delivery comes back as a direct answer.

### Read back any messaging conversation

MCP Data1 reaches beyond projects and time into your support and agent conversations. Pull the full transcript of any Enhanced Messaging session — a human Live Agent chat, an Agentforce exchange, or any bot or agent conversation — straight into your AI assistant by its session Id or conversation UUID. Ask your AI to summarize what happened, spot the follow-ups, or surface the themes, all without leaving the chat.

### The Full Tool List (34 Tools)

Every operation is a single, predictable action. Here is the full set, grouped by area:

#### Projects (6)

- `findProject` — Resolve a project by Id, exact, or partial name
- `listProjects` — List projects by filter (mine, modified within N days, status, account)
- `getProjectHealth` — Status, percent complete, tasks by status, overdue count
- `createProject` — Create on an account (resolves names, validates status, refuses duplicates)
- `updateProject` — Status, dates, budget, billable, archived
- `cloneTemplateProject` — Clone a template project's full task hierarchy and checklists into a new or existing project (runs async via the Krow clone API)

#### Tasks (6)

- `findTask` — Resolve a task by Id or name, optionally within a project
- `listTasks` — List tasks (open by default, closed statuses excluded)
- `createTask` — Create a task or subtask, with dependencies wired in one call
- `updateTask` — Update fields; status changes cascade to assignments
- `completeTask` — Complete the task and close its assignments
- `linkTasks` — Finish-to-start dependency with lag days

#### Checklists (2)

- `addTaskChecklist` — Add ordered checklist items to a task
- `completeChecklistItem` — Check off an item by its text (no record Id needed)

#### Sections (2)

- `createTaskSection` — Create a named grouping on a project (the kind the Gantt reads; for delivery phases prefer parent tasks)
- `addTaskToSection` — Place a task into a section with its order

#### Resources (2)

- `createResource` — Create a Project Resource (person record); resolves a user
- `updateResource` — Update a resource (name, active flag, default rates)

#### Resourcing (6)

- `assignResourceToProject` — Assign a person to a project
- `assignResourceToTask` — Assign to a task; auto-creates the project assignment if missing
- `setWeeklySchedule` — Create a week of planned hours on an assignment
- `updateProjectAssignment` — Update a project assignment (status, dates, rates, notes)
- `updateTaskAssignment` — Update a task assignment (status, dates, rates, estimated hours, hold)
- `updateWeeklySchedule` — Edit the hours of an existing scheduled week

#### Time (2)

- `addTimeEntry` — Add a time entry on a task for a day; the weekly timesheet is created automatically
- `updateTimeEntry` — Edit an existing entry by Id

#### Messaging (1)

- `getMessagingSessionTranscript` — Pull the full transcript of any Enhanced Messaging conversation (Live Agent, Agentforce, or any bot/agent) by MessagingSession Id or Conversation UUID

#### General (6)

- `queryRecords` — Read-only query within the allowlisted objects
- `getRecord` — Get a single record by Id
- `createSObject` — Generic create within the safe object scope (ownership and the protected calculated fields rejected)
- `updateSObject` — Generic update within the safe object scope
- `getPicklistValues` — Live picklist values from the org
- `describeKlientObject` — Object schema plus Klient field traps and status mappings

#### Identity (1)

- `getCurrentUser` — Who am I: the signed-in user, their timesheet Project Resource, and that resource's work schedule (per-weekday standard hours and target utilisation)

**Not one of them can delete** — there is no delete operation anywhere in MCP Data1.

## MCP Compatibility: Which AI Products Can Connect to MCP Data1

MCP Data1 is a standard Model Context Protocol server, so it works with any MCP-compatible client. Compatibility differs by **product**, not just by company — a vendor's coding tool or CLI often supports MCP while its standard web chat does not. Gemini is the classic example: the standard Gemini web app does not natively support MCP, but you can connect MCP Data1 through the Gemini CLI, Gemini Code Assist in VS Code, Antigravity, or Android Studio.

**New in 1.3.0 — one connector for a whole Claude organization.** On Claude Team or Enterprise, you host MCP Data1 in your own Google Cloud and an Owner adds it once. Every member then connects with their own Salesforce login, in claude.ai, Claude Desktop and Claude Code — nothing to install on anyone's machine. See Track B of the MCP Data1 Admin Guide.

| Company | Product | MCP Support |
| --- | --- | --- |
| Anthropic (Claude) | Claude Code (CLI) | ✓ Yes |
| Claude Cowork | ✓ Yes |  |
| Claude web (claude.ai) | ✓ Yes |  |
| OpenAI (ChatGPT) | ChatGPT web & desktop — Developer Mode | ✓ Yes |
| Agents SDK / API | ✓ Yes |  |
| Google (Gemini) | Gemini CLI (also Code Assist, Antigravity, Android Studio) | ✓ Yes |
| Gemini web app (gemini.google.com) | ✗ No |  |
| Mistral | Le Chat — Connectors (all plans) & API | ✓ Yes |
| Microsoft / GitHub | GitHub Copilot (VS Code, VS 2026), Copilot Studio | ✓ Yes |
| Cursor | Cursor IDE | ✓ Yes |
| Windsurf | Windsurf IDE | ✓ Yes |
| Zed | Zed editor (`context_servers`) | ✓ Yes |
| Meta (Llama) | Llama Stack / API (self-built agents) | ⏺ Dev only |

Last updated: June 25, 2026. The MCP ecosystem moves quickly and vendor support changes frequently — this table is a best-effort snapshot and may not be fully accurate or complete. Always check the AI product's own documentation for current MCP support before connecting MCP Data1.

## Built to Be Safe in Your Salesforce Org

#### Runs under your own login

Every action executes with your Salesforce user, so existing permissions and sharing rules are enforced. The standard audit trail captures what changed, just as it would for any user.

#### No delete operations, ever

MCP Data1 has no ability to delete records anywhere in Klient PSA. Your data cannot be removed through it, by accident or otherwise.

#### Nothing is written by accident

A write is refused outright unless the call declares that it means to write, so a question stays a question. Your assistant shows you the change and waits for your go-ahead before it saves. Record ownership stays out of reach, and so do the calculated fields finance relies on — schedule bill and cost rates and amounts, weekly schedule totals.

## MCP Data1 vs Klient AI Agents

Klient offers two ways for AI to act on your projects, and they suit different moments. MCP Data1 is the copilot you drive in real time, while the Klient AI agents work on their own in the background.

#### Klient AI Agents

Unattended workers that act on their own:

1. Run in the background
2. Handle defined jobs without a person present
3. Act on the same projects and tasks

Best when the work should happen automatically, without someone leading each step.

#### With MCP Data1

An attended, headless copilot you drive in real time:

1. You lead from your AI chat
2. MCP Data1 proposes, you confirm
3. The change lands in Salesforce

Best when a person is steering and wants the project updated as the conversation happens.

### What Changes

Instead of switching between your AI assistant and Klient PSA screens, you run the project from one place: the conversation. You describe the outcome, and MCP Data1 carries the data model so the result is correct and safe.

Adoption is straightforward because there is no new chatbot to learn. MCP Data1 plugs into the AI assistant your team already uses, and it is offered as a one-time, per-company license rather than a recurring subscription.

The result is a faster, calmer way to manage delivery. Project managers and resource managers spend less time clicking and more time deciding, with the confidence that every change was theirs to approve and every rule was respected.

### Related Documentation

- [MCP Data1 — Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=mcp-data1-quick-start)
- [MCP Data1 — Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=mcp-data1-admin-guide)
- [MCP Data1 — Feature Reference](https://krowsoftware.my.site.com/featurehub/article?urlName=mcp-data1-feature-reference)

### Learn It

- [MCP Data1 — eLearning course](https://krowsoftware.my.site.com/featurehub/elearning?urlName=mcp-data1-elearning)
- [SKILL Project1 — the planning skill](https://krowsoftware.my.site.com/featurehub/elearning?urlName=skill-project1-elearning)
- [SKILL Time1 — the time-tracking skill](https://krowsoftware.my.site.com/featurehub/elearning?urlName=skill-time1-elearning)

MCP Data1 Feature Spotlight — Klient PSA
