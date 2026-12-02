---
title: "TOUCHY1 - Feature Reference"
type: "Feature Reference"
feature: "TOUCHY1"
category: "AI Agents"
published: "2026-11-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZu9KAG"
keywords: "TOUCHY1, customer success AI agent, Agentforce for customer success, AI meeting prep, meeting follow-up email, transcript to action items, meeting reminder email, create project by chat, assign project resources, bulk update tasks, task reassignment, multiple assignees, agent instructions, Klient PSA AI copilot, CSM copilot, Agentforce employee agent, agent topics and actions, agent script, write paths, user mode FLS, agent governance"
---

# TOUCHY1 - Feature Reference

> Complete feature reference for TOUCHY1, the Klient PSA Agentforce Customer Success copilot: 8 topics, 20 actions, surfaces, data model, picklists, configuration, and governance.

*Feature Reference · [TOUCHY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZu9KAG)*

---

Feature Reference

# TOUCHY1

Comprehensive documentation for all TOUCHY1 capabilities organized by category.

Agent Overview

[1.1 Identity](#feature-1-1) [1.2 Architecture](#feature-1-2) [1.3 Surfaces](#feature-1-3) [1.4 Data Model](#feature-1-4) [1.5 Account and Project Resolution](#feature-1-5)

Capabilities

[2.1 Meeting Prep Brief](#feature-2-1) [2.2 Action Items from Transcript](#feature-2-2) [2.3 Meeting Reminder Email](#feature-2-3) [2.4 Project Management](#feature-2-4) [2.5 Task Management](#feature-2-5) [2.6 Execute Actions](#feature-2-6) [2.7 Project Creation](#feature-2-7) [2.8 Conversation](#feature-2-8) [2.9 Standalone Mode](#feature-2-9)

Reference Tables

[3.1 Actions](#feature-3-1) [3.2 Picklist Values](#feature-3-2) [3.3 Configuration Fields](#feature-3-3)

Security and Governance

[4.1 FLS and User Mode](#feature-4-1) [4.2 The 11 Write Paths](#feature-4-2) [4.3 Confirmation Model](#feature-4-3) [4.4 PII Handling](#feature-4-4) [4.5 No Escalation](#feature-4-5)

---

## 1. Agent Overview

TOUCHY1 is Klient PSA's internal Agentforce Customer Success copilot — an AI assistant built for Customer Success Managers (CSMs) who run customer touchpoints inside Klient PSA. It prepares CSMs for meetings, turns raw meeting transcripts into customer-ready follow-ups and internal notes, drafts reminder emails from calendar invites, creates projects with their tasks and team, assigns Project Resources, updates project and task records by spoken field labels — one at a time or many tasks in a single bulk update — and executes a tightly controlled set of write actions on content the CSM has already reviewed. Its persona is concise and no-nonsense, with a colleague tone.

TOUCHY1 is an Internal Copilot (type `AgentforceEmployeeAgent`) and never hands off to a human: `canEscalate` is false on every topic. It is an Agent Script agent built in Agentforce Builder, where a router hands each message to one of its eight topics; it operates in English (`en_US`), and has rich content enabled.

### 1.1 Identity

#### What it does

Defines TOUCHY1 as an Agent Script agent of type Agentforce Employee Agent, built in Agentforce Builder from Klient's TOUCHY1 Agent Script, with English (`en_US`) and namespace `KPSA002`.

#### Who it's for

Salesforce admins and implementation consultants deploying, renaming or troubleshooting the agent.

#### Why use it

Both the Agent Name and Developer Name must be exactly **TOUCHY1** — the Klient PSA chat component resolves the agent by that literal name, so a rename silently breaks the panel.

- **Agent API name:** `TOUCHY1` — both the Agent Name and Developer Name must be exactly this, because the Klient PSA chat component resolves the agent by that literal name.
- **Agent definition:** Klient's [TOUCHY1 Agent Script](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068JR00000zGaNl&d=%2Fa%2FJR000005nIde%2FLiozc2wbwrur4lde_PEaxcBKVm1CofLtyR2EvPNmf0c&asPdf=false) (a file you download), which your admin pastes into the agent in Agentforce Builder. Everything specific to TOUCHY1 — its topics (subagents), actions, and instructions — is in that script; the package does not install the agent itself. See Step 4 of the TOUCHY1 Admin Guide.
- **Type:** `AgentforceEmployeeAgent` / Internal Copilot
- **Planner:** Agent Script router — each message goes to one of the eight topics
- **Language:** English (`en_US`), rich content enabled
- **Namespace:** `KPSA002`
- **Escalation:** none — `canEscalate=false` on all topics

### 1.2 Architecture

TOUCHY1 is 1 agent organized into 8 topics (called subagents in Agentforce Builder), backed by 20 live actions, with a router that hands each message to one topic. The topics are: Meeting Prep Brief, Action Items from Transcript, Meeting Reminder Email, Project Management, Task Management, Execute Actions, Project Creation, and Conversation.

#### 1 Agent

A single Agentforce Employee Agent, built in Agentforce Builder from Klient's Agent Script by your own admin.

#### 8 Topics

Meeting Prep, Action Items, Reminder Email, Project Management, Task Management, Execute Actions, Project Creation, Conversation.

#### 20 Actions

Nine read actions and eleven write actions, every write gated behind explicit confirmation.

#### 11 Write Paths

The complete set of ways TOUCHY1 can change data — enumerated in section 4.2.

### 1.3 Surfaces

#### What it does

Exposes two surfaces: the `touchy1AgentChat` LWC on the Klient Task record page, and the Email Composer modal for reviewing drafts before they send. The same chat runs on the TOUCHY1 agent's own Project Resource record, where it has no task or project scope.

#### Who it's for

CSMs working a customer touchpoint from the Task record, and anyone whose call spans several projects at once.

#### Why use it

Everything happens in one place. Meeting Prep and Send Reminder Email are always available; the transcript pills appear only once a file is attached.

- **`touchy1AgentChat` LWC** — embedded on the Klient Task (`Krow__Task__c`) record page. It offers quick-start pills: **Meeting Prep** and **Send Reminder Email**; and transcript pills: **Meeting Minutes**, **Action Items**, and **Send Follow Up Email**.
- **Record scope** — on a Task, the record on the page is the scope. On the TOUCHY1 agent's own Project Resource record there is no task or project scope at all: see [2.9 Standalone Mode](#feature-2-9).
- **Email Composer modal** — for follow-up and reminder drafts before they are sent.

![TOUCHY1 chat panel on a Klient Task showing Meeting Prep and Send Reminder Email quick actions with an attached meeting transcript listed under Meeting Transcripts](https://klient.com/wp-content/uploads/2026/07/touchy1-chat-panel-with-transcript-1.png)

### 1.4 Data Model

#### What it does

Reads and writes six Klient PSA `Krow__*` objects plus standard Account, Contact and Case.

#### Who it's for

Admins reviewing data access before assigning the permission sets.

#### Why use it

The access footprint is explicit and auditable — you can see exactly which objects the agent can touch.

TOUCHY1 reads and writes the Klient PSA (`Krow__*`) data model plus standard objects: `Krow__Task__c`, `Krow__Project__c`, `Krow__Task_Assignment__c`, `Krow__Project_Assignment__c`, `Krow__Project_Resources__c`, and standard `Account`, `Contact`, and `Case`. It also reads the Account's Chatter feed for the Meeting Prep Recent Activity section, and posts call summaries to that feed.

### 1.5 Account and Project Resolution

#### What it does

Resolves which account and which project a request is about, in one fixed order, and reports ambiguity instead of choosing.

#### Who it's for

Anyone relying on a brief or an update to be about the right customer and the right engagement.

#### Why use it

The order is deterministic, so the same request always resolves the same way, and a stale account on a task can no longer send a brief to the wrong customer.

**Account resolution order.** The first of these that yields an account wins:

- an `accountId` given in the request;
- the account on the task;
- the account on the task's project;
- the project's own account (`Krow__Account__c`);
- the account on the project's earliest task;
- the account name, matched last.

Klient PSA stamps a task's account from its project when the task is created, but does not re-stamp it if the project is later re-pointed to another account, so an old task can carry an account its project no longer has. Reading the project's own account, and reading tasks in a defined order rather than taking whichever one happens to come back first, is what keeps the answer correct and repeatable. A task with no account at all is normal — resolution walks to its project instead of failing.

**Name matching.** When an account or project is identified by name, an exact match is preferred; special characters in the name are handled literally rather than as search wildcards. If several records match, TOUCHY1 lists the candidates and asks which one you mean instead of taking the first.

**Project resolution.** A project you name always beats the record page you are on. When a message names more than one project, every named project is in scope rather than only the closest match. Where no project can be established — and standalone mode has none by definition — TOUCHY1 asks which project to use. A name appearing in a transcript (an org name, a sandbox, a version, a release code) is not a project until a lookup returns a real record, and is never used as one.

**Task resolution.** A task you name is matched by its exact name, on the page's project first and then across the org, so a task on another project or a question asked with no page open still reaches the right task. A name only counts where a task name goes in the sentence ("the task X", "the X task"), and a one-word name counts when the message says task or asks for a task field such as due date or status; a name that matches no task is never swapped for a similar one. When two tasks share the name, TOUCHY1 lists them with their parent task and due date and changes nothing until you pick one.

**Closed and overdue.** Task status values counted as closed are **Completed** and **Canceled**, matching the Klient PSA picklist. Canceled tasks are therefore not reported as open, and not reported as overdue once their due date has passed.

## 2. Capabilities

### 2.1 Meeting Prep Brief

#### What it does

Runs three read-only functions together — `GetAccountOverview`, `GetProjectStatus`, `GetAccountActivity` — to assemble a structured pre-meeting brief.

#### Who it's for

CSMs preparing for a customer touchpoint who need context without digging.

#### Why use it

Sections render in a fixed order, including an agent-reasoned Risk Level of Low, Medium or High plus 3–5 numbered next steps that name contacts by role.

**Topic:** `Touchpoint_Meeting_Prep_Plugin`. **Functions:** `GetAccountOverview`, `GetProjectStatus`, `GetAccountActivity` (all read-only, run together). `GetCaseInsights` is called only when support case data is asked for.

Produces a structured pre-meeting brief for a customer touchpoint. It accepts any one of: `taskId`, `projectId`, `accountId`, or `accountName`, and resolves the account from whichever is given using the order in [1.5 Account and Project Resolution](#feature-1-5). The functions are read-only and run together.

The brief renders sections in this exact order:

- **Account Overview** — employee count and key contacts.
- **Insights & Recommended Actions** (agent-reasoned) — a Risk Level of Low, Medium, or High with a one-sentence justification, followed by 3–5 numbered next steps that reference contacts by name and role.
- **Project Status** — project dates, a milestones table, and an overdue-tasks table. The entire section is omitted when there is no active project.
- **Recent Activity** — the account's Chatter feed. The ten most recent posts and comments are displayed, and the full feed also informs the agent's risk and next-step reasoning.

**Support case data is opt-in.** The brief carries no case counts and no Case Insights section unless you ask for them. Ask in chat ("include the case history"), or make it the standing default in the **Agent Instructions** field. Case volume is still available to the agent's own reasoning; it is simply not printed unprompted.

**Risk logic:** an overdue task named like "Signature", "Payment", or "Contract" ⇒ High; any other overdue task ⇒ Medium; no overdue tasks ⇒ Low. Canceled tasks are excluded from the overdue set. Case volume is not a risk driver in the printed brief unless case data has been asked for.

![TOUCHY1 meeting prep brief showing an account overview plus insights and recommended actions with a risk level](https://klient.com/wp-content/uploads/2026/07/touchy1-meeting-prep-brief-insights-1.png)

### 2.2 Action Items from Transcript

#### What it does

Turns a TEXT/TXT transcript or meeting-notes file attached to a record into Meeting Minutes — Summary, Decisions, Next Steps, Details — plus a follow-up email.

#### Who it's for

CSMs writing up a call who would otherwise reconstruct it from memory.

#### Why use it

It detects whether the file is a raw transcript or structured minutes on its own, and keeps one canonical Next Steps list per meeting. A French source produces a French follow-up email while every internal section stays in English.

**Topic:** `Touchpoint_ActionItems_Plugin`. **Functions:** `Generate_Action_Items_from_Transcript`, `GetMeetingContacts`.

Reads a TEXT/TXT transcript or meeting-notes file and turns it into structured output. The file can be attached to a Task (passed as `taskId`, by Id or by task name) or, in standalone mode, to the TOUCHY1 agent's own Project Resource record (passed as `recordId`). Binary Word and PDF files are not supported. The function detects whether the file is a raw transcript or already-structured minutes from the file's opening.

**Meeting Minutes — the default four sections, in this order:**

- **Summary** — a short neutral recap of what the meeting was and the ground it covered. When the call spanned several projects, they are named here.
- **Decisions** — one line per decision actually settled on the call, with who made or confirmed it. A preference or a discussion is not a decision, and when nothing was decided the section says so rather than being padded.
- **Next Steps** — the single canonical committed-work list, rendered as an HTML table with exactly four columns: **Owner**, **Type** (Internal or External, by who owns the item), **Action**, **Details**. Only explicit commitments become rows; a need or an idea does not. The same rows are reused verbatim wherever the list is shown again, and the older *To-Dos* and *Action Items* names both refer to this section.
- **Details** — one bullet per topic discussed, holding the technical substance: requirements, results, defects, design decisions, constraints, and open questions. Bullets are grouped by project when the call covered several.

**On request:** the **Follow-up Email**, and the Customer Success sections — **Account Snapshot** (What's Working / What's Not), **Risks & Issues**, **Call Attendance & Roles**, and **CRM Next Step**. Ask for any of them by name, or make them part of your default shape through the **Agent Instructions** field. Call Attendance & Roles uses standardized role labels (Decision Maker, Executive Sponsor, Admin, Power User, End User, Finance, Operations, IT) and matches attendees against the account's real Contact roster via `GetMeetingContacts`, so names and roles come from Salesforce Contacts rather than from guesses in the transcript.

**Several projects on one call:** TOUCHY1 tracks which project each decision and each next step belongs to, and keeps that out of the table — attribution is used at sync time, so each item is created on the project it actually belongs to. When it genuinely cannot place an item, it asks rather than guessing. A capability menu is always offered after the Next Steps table, including in standalone mode, where it states up front that it will ask which project, account, or task to use before writing anything.

**Language rule:** if the source transcript is in French, the Follow-up Email is written in French while all internal sections remain in English; otherwise everything is in English. No language mixing occurs beyond this rule.

This function generates or revises content only — it never writes data. Invoke it via the pills, or by saying "Generate plan for task [TASK] and file name [FILE]". You can also request a single section, e.g. "generate ONLY the Follow-up Email section" or "generate Decisions".

![TOUCHY1 action items output showing a to-dos table with each action, its owner and its due date](https://klient.com/wp-content/uploads/2026/07/touchy1-action-items-todos-table-1.png) ![TOUCHY1 follow-up email open in the email composer with recipients, subject and body drafted from a call transcript](https://klient.com/wp-content/uploads/2026/07/touchy1-followup-email-composer-1.png)

### 2.3 Meeting Reminder Email

#### What it does

Takes a meeting URL and pulls attendees, subject, start time and agenda from the connected Google or Microsoft calendar, then drafts a reminder under 180 words.

#### Who it's for

CSMs trying to cut no-shows without copy-pasting invite details.

#### Why use it

Attendees come from the calendar rather than manual entry. A connected calendar is required — without one the function errors and no draft is produced.

**Topic:** `Touchpoint_Reminder_Email_Plugin`. **Function:** `GetMeetingAttendees`.

Given a meeting URL — Google Meet, Teams, Zoom, Webex, Outlook, or Calendar (full invite text is also accepted) — it fetches the attendees, subject, start time, and agenda from the user's connected Google or Microsoft calendar via Klient's managed calendar integration. A connected calendar is required: if none is connected, the function returns an error and no draft is produced.

The drafted reminder:

- is under 180 words;
- references the subject and the local date and time;
- includes no join link in the body;
- uses a 📅 date line and a 📋 prep line;
- ends with a generic sign-off (the Email Composer appends the signature).

![TOUCHY1 meeting reminder email in the email composer with attendees pulled from the connected calendar](https://klient.com/wp-content/uploads/2026/07/touchy1-meeting-reminder-email-composer-1.png)

### 2.4 Project Management

#### What it does

Updates existing Projects and Project Assignments by spoken field labels rather than API names, and assigns Project Resources to the project team with the right role.

#### Who it's for

CSMs and project managers keeping project records and the project team current by talking.

#### Why use it

It never deletes records, and it halts with `needsUserInput` on ambiguity so the project, field, picklist value, or role is never guessed.

**Topic:** `Touchpoint_Project_Management`. **Functions:** `Klient_Update_Project`, `Update_Project_Assignment`, `Assign_Project_Resource`, `Query_Lookup_Record`.

Updates existing Projects and Project Assignments by spoken field labels (not API names) — a single field or several at once. It never deletes records. It resolves a project by name; on a Project record page the current project is used automatically, but a project the user names always takes precedence over the record page. With no record page and no project named — standalone mode — it asks which project to use rather than acting on an assumed one.

**A person's rate on a project.** A bill rate or cost rate the user sets for a person *on a project* is changed on that person's Project Assignment with Update Project Assignment. It only changes people already on the project and never adds anyone. Klient PSA then moves that person's task assignments on the project to the new rate, and it also resets every other person's task-level rates on the project to their own project rate. TOUCHY1 records those other task-level rates before the change and puts them back within a minute or two; the reply names the people whose rates are kept.

**Assign Project Resources:** "add Casey to the Website project as QA Lead" assigns one or more human Project Resources to the project team in a single request. The role comes from record-level agent guidance first, then from the role the user names, and otherwise from each resource's own default role. Naming a role for someone already on the team updates their role instead of duplicating the assignment. The confirmation includes a clickable link to the project.

For lookup fields (e.g., setting an owner or role by name), it first runs Query Lookup Record to resolve the name to an ID. On ambiguity it returns `needsUserInput` and asks you to choose the project, field, or picklist value; the question comes first and each candidate is returned with its own project Id.

**Finding a project:** a project search can be narrowed to a parent account, and leaving the search name empty then lists every project on that account. Archived projects are left out unless you ask for them. Your words are matched in any order and anywhere in the name, so "Smile Manufacturing" finds "Smile - Manufacturing & Commissioning"; a search term with nothing searchable in it matches nothing rather than everything.

**Questions about a project.** A question about one of the project's own fields — "what is this project's end date?" — reads that field; a question that names a field without a new value is answered with its current value and nothing is written. "Status" of a project means Project Status. When a task due date falls after the project end date, the reply says that Klient will push out the project end date and the project assignment end dates.

**Picklists:** Project Status = Not Started, Pipeline, In Progress, At Risk, Complete, Canceled; Priority = Low, Normal, High, Urgent; Health = Green, Amber, Red.

### 2.5 Task Management

#### What it does

Creates and updates Tasks, assigns and reassigns the people on them, updates many tasks in one bulk request, and lists a project's tasks on request.

#### Who it's for

CSMs maintaining the work plan between calls.

#### Why use it

Understands positional references against the last listed set — "update the 2nd task". Rich-text fields accept markdown, converted to HTML. Bulk updates of many tasks happen in a single call instead of one update per task.

**Topic:** `Touchpoint_Task_Management`. **Functions:** `Klient_Update_Task`, `Create_Klient_Task`, `Bulk_Update_Tasks`, `Update_Task_Assignment`, `Get_Project_Tasks`, `Query_Lookup_Record`.

Creates and updates Tasks and Task Assignments, and lists a project's tasks. It supports positional references against the last listed set ("update the 2nd task", "update the last task"). When the user names a project ("the Design task on the Website project"), the task search is scoped to that project. Rich-text task fields (Description, Details, Proposed Solution) accept markdown, which is converted to HTML.

**Assigning people:** a task can be assigned to one or several human Project Resources in the same request ("assign Design Review to Alex and Priya"). The verb decides the intent: "add" keeps the existing assignees and adds new ones, while "reassign" or "move it to" transfers ownership. The result states whether ownership actually moved.

**Your own status field:** if your org tracks task status in a custom field, name it once in the **Agent Instructions** field with the directive `task status field: Delivery_Status__c` — an API name or the label as it appears on the page layout both resolve, and field-level security is enforced either way. The override applies to single-task updates. Bulk status changes, the status TOUCHY1 displays when it lists tasks, and the open / overdue / closed sets all continue to read the packaged `Krow__Status__c`, and TOUCHY1 says so rather than reporting a bulk run as having written your custom field. If the named field cannot be resolved, or the user has no access to it, TOUCHY1 asks instead of quietly falling back to the standard field.

**Bulk updates:** when the user targets a set of tasks — "mark all overdue tasks complete", "set every task on this project to In Progress", "close out the remaining tasks" — **Bulk Update Tasks** changes them in a single call. The scope comes from the user's own words: phrases like "every task" or "the remaining tasks" update all open top-level tasks, while "all overdue tasks" keeps the scope to open tasks past their due date (the default when no scope is stated). Subtasks are included only when asked. A project the user names always beats the project on the current record page; a large update driven only by page context pauses for confirmation before anything is written, and with no page context at all the target project is asked for before any task changes. The result reports how many tasks changed and lists them.

![TOUCHY1 chat panel showing a bulk update confirmation with the count of tasks updated and each task listed with its new status](https://klient.com/wp-content/uploads/2026/08/touchy1-bulk-update-tasks-result-1.png)

**Questions about a task.** "What is the status of the task X?" is answered with the current value; a field named without a new value is never written, and clearing a field takes an explicit request. Lookups show the related record's name.

**Listing a named project's tasks.** "List the tasks on project X" finds the project by name, also with no record page open; when the project cannot be found TOUCHY1 says so instead of reporting no tasks.

**Dates and subtasks Klient changes.** When a date falls on a weekend and the task does not include weekends, the reply says Klient will move it to a working day and reports the date actually saved. Adding the first subtask under a task makes Klient work out the parent's status and percent complete from its subtasks; the confirmation says so.

**Picklists:** Task Status = Not Started, Scheduled, In Progress, Blocked, Priority, Completed, Canceled; Priority = Low, Normal, High; Health = Green, Amber, Red.

### 2.6 Execute Actions

#### What it does

Performs approved actions on content already generated: send the follow-up email, post a summary to Chatter, save content into a task field, or sync To-Dos into project tasks.

#### Who it's for

CSMs closing the loop in the minutes after a call ends.

#### Why use it

Activates only on explicit commands such as "send the email" or "sync action items". The sync asks one item at a time and requires you to name the assignee.

**Topic:** `Touchpoint_Execute_Actions_Plugin`. **Functions:** `SendFollowUpEmail`, `PostToChatter`, `UpdateTaskField`, `Create_Klient_Task`, `Klient_Update_Task`, `Get_Project_Tasks`.

Performs only user-approved actions on content that has already been generated:

- **Send Follow-up Email** — sends to customer-side attendees / account contacts, with optional CC.
- **Post to Chatter** — posts to the linked Account's feed, or to the task's own feed when you say *on this task*. Text you typed is posted as written; meeting notes such as minutes or a call summary are marked with ☎️.
- **Update Task Field** — saves content into a specified task field.
- **Sync next steps → project tasks** — for each item, semantically matches it to an existing task to UPDATE, or CREATEs a new task/subtask via Create Klient Task. It asks one item at a time and requires you to confirm and to name the assignee / Project Resource.

This topic activates only on explicit commands: "send the email", "post to chatter", "save to task", "sync action items".

**Without a record page:** in standalone mode the target project is established *before* anything is synced. A project named in a transcript is only accepted once a lookup returns a real project record, and where a call covered several projects each item is created on the project it belongs to — TOUCHY1 asks about any item it cannot place.

### 2.7 Project Creation

#### What it does

Creates a new Project in Klient PSA — optionally linked to an Account, with its first tasks and its project team created in the same request.

#### Who it's for

CSMs and project managers spinning up follow-on work — an onboarding, a renewal workstream, a remediation plan — without leaving the chat.

#### Why use it

One request produces the project, its tasks, its team, and a confirmation with clickable links to every record created.

**Topic:** `Touchy_Create_Project`. **Function:** `Create_Project`.

Creates a new project from a plain-language request — "create a project called Q3 Onboarding for Acme". The account link comes from an account the user names first, then from the task on the current page, or is omitted for an internal project; a named account that matches nothing is reported, never replaced by the page's customer. In the same request the user can:

- **Create the first tasks** — listed task names become tasks under the new project, and each task can name one or several assignees.
- **Add the project team** — named Project Resources are added as team members with the role the user gives, or their own default role.

The confirmation renders clickable links to the new project and to each created task, along with any warnings — for example when an account name matched more than one Account. This topic only creates projects: updating an existing project belongs to Project Management, and creating a task on an existing project belongs to Task Management.

![TOUCHY1 chat panel confirming a created project, listing the new tasks and team members with links to each record](https://klient.com/wp-content/uploads/2026/08/touchy1-create-project-confirmation.png)

### 2.8 Conversation

#### What it does

Handles conversational turns that carry no actionable request — greetings, thanks, sign-offs, identity questions, and "what can you do?".

#### Who it's for

Anyone chatting with TOUCHY1 outside a specific task or request.

#### Why use it

Small talk and capability questions get a direct answer without any function call — no records are read or changed.

**Topic:** `Touchpoint_Conversation_Plugin`. **Functions:** none.

Answers greetings, thanks, identity questions, and capability questions, and gracefully declines requests that fall outside TOUCHY1's capabilities by explaining what it can do instead. This topic calls no functions and changes no records.

### 2.9 Standalone Mode

#### What it does

Runs TOUCHY1 with no task or project scope, from the chat on the TOUCHY1 agent's own Project Resource record.

#### Who it's for

Project managers and CSMs whose call covers several projects, where pinning the conversation to one record would be wrong.

#### Why use it

One transcript can cover the whole call, and each next step is still created on the project it belongs to.

**Where it lives.** Open the TOUCHY1 agent's own Project Resource record — the one with **AI Agent** checked and **Agent Developer Name** set to TOUCHY1 — and use the chat there. The same chat on a Klient Task keeps that task as its scope; only the agent's resource record runs unscoped.

**Transcripts.** Upload the transcript to that resource record through the same uploader used on a Task. A single file can cover every project discussed on the call.

**How scope is established.** There is no record to read, so TOUCHY1 works from what you say and what the transcript shows, and asks when it cannot tell. Concretely: a bulk status change is never applied to a guessed project; project creation and project or task updates ask which project or account to use; and the sync step asks for the target project before writing. A string in a transcript is not a project until a lookup returns one.

**Instructions.** The **Agent Instructions** field on that resource record supplies the defaults for standalone work, written as plain text with no `TOUCHY1: { ... }` wrapper — see [3.3 Configuration Fields](#feature-3-3) and [2. Writing Agent Instructions](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZxNKAW#instructions) in the TOUCHY1 Admin Guide.

**What is unchanged.** Every write is still confirmation-gated, nothing is ever deleted, and the capability menu is always offered — in standalone mode it states that TOUCHY1 will ask which project, account, or task to use before writing anything.

## 3. Reference Tables

### 3.1 Actions (20 live)

| Action | Topic | Type | Description |
| --- | --- | --- | --- |
| `GetAccountOverview` | Meeting Prep Brief | Read | Pulls account employee count and key contacts. Case volume is returned for the agent's reasoning and is not printed unless asked for. |
| `GetProjectStatus` | Meeting Prep Brief | Read | Returns project dates, milestones, and overdue tasks. |
| `GetCaseInsights` | Meeting Prep Brief | Read | Returns open vs. closed case counts for the account. Called only when support case data is asked for. |
| `GetAccountActivity` | Meeting Prep Brief | Read | Returns the account's Chatter feed for the Recent Activity section and risk reasoning. |
| `Generate_Action_Items_from_Transcript` | Action Items from Transcript | Read | Turns an attached TXT transcript/minutes into Meeting Minutes (Summary, Decisions, Next Steps, Details), plus the follow-up email and the on-request sections. Takes `taskId` for a task, or `recordId` for the agent resource record in standalone mode. |
| `GetMeetingContacts` | Action Items from Transcript | Read | Returns the account's customer-side Contact roster to ground attendee names and roles. |
| `GetMeetingAttendees` | Meeting Reminder Email | Read | Fetches attendees, subject, time, and agenda from the connected calendar. |
| `Klient_Update_Project` | Project Management | Write | Updates fields on an existing Project by label. |
| `Assign_Project_Resource` | Project Management | Write | Assigns one or more Project Resources to a project's team, with role resolution. |
| `Update_Project_Assignment` | Project Management | Write | Changes the bill or cost rate on a person's Project Assignment; other people's task-level rates on the project are kept. |
| `Create_Project` | Project Creation | Write | Creates a project, optionally with its first tasks and project team, linked to an Account. |
| `Bulk_Update_Tasks` | Task Management | Write | Sets the status on many tasks under one project in a single call, scoped by the user's own words. |
| `Update_Task_Assignment` | Task Management | Write | Updates fields on an existing Task Assignment — rates, hours, dates, role, status, hold. |
| `Query_Lookup_Record` | Project & Task Management | Read | Resolves a name to a record ID for lookup-field updates. |
| `Klient_Update_Task` | Task Management / Execute Actions | Write | Updates fields on an existing Task by label; assigns or reassigns one or several Project Resources. |
| `Get_Project_Tasks` | Task Management / Execute Actions | Read | Lists a project's tasks (supports positional references). |
| `SendFollowUpEmail` | Execute Actions | Write | Sends an approved follow-up email to customer contacts (optional CC). |
| `PostToChatter` | Execute Actions | Write | Posts to the Account's Chatter feed, or to the task's feed when asked; meeting notes get a ☎️ marker. |
| `UpdateTaskField` | Execute Actions | Write | Saves generated content into a specified task field. |
| `Create_Klient_Task` | Execute Actions | Write | Creates a new task/subtask when syncing action items. |
| Email Composer send | LWC / Email Composer modal | Write | Sends the drafted follow-up or reminder email from the composer. |

### 3.2 Picklist Values

| Object / Field | Values |
| --- | --- |
| Project — Status | Not Started, Pipeline, In Progress, At Risk, Complete, Canceled |
| Project — Priority | Low, Normal, High, Urgent |
| Project — Health | Green, Amber, Red |
| Task — Status | Not Started, Scheduled, In Progress, Blocked, Priority, Completed, Canceled |
| Task — Priority | Low, Normal, High |
| Task — Health | Green, Amber, Red |

### 3.3 Configuration Fields

| Field (API name) | Object | Where to find it | Purpose |
| --- | --- | --- | --- |
| Agent Instructions (`Krow__Agent_Instructions__c`) | `Krow__Task__c` | Task **Details** tab | Rules for a single meeting or one-off. Checked first. |
| Agent Instructions (`Krow__Agent_Instructions__c`) | `Krow__Project__c` | Project **Configuration** tab | Rules for the whole engagement — every task in the project. |
| Agent Instructions (`Krow__Agent_Instructions__c`) | `Krow__Project_Resources__c` | **AI Agent** section of the TOUCHY1 resource | Global defaults that apply everywhere unless a Task or Project has rules. |
| AI Agent (`Krow__AI_Agent__c`) | `Krow__Project_Resources__c` | **AI Agent** section | Marks a Project Resource as an AI agent. |
| Agent Developer Name (`Krow__Agent_Developer_Name__c`) | `Krow__Project_Resources__c` | **AI Agent** section | The bound agent's DeveloperName — must contain `TOUCHY1`. |

**Note:** every field in this table carries the `Krow__` namespace because it is part of Klient PSA itself — the TOUCHY1 package contains no fields of its own. The Agent Instructions field exists in three places — the Task, the Project, and the Project Resource — and all three ship with Klient PSA. The TOUCHY1 permission set only grants access to these fields; it does not add them.

**One agent resource only:** create exactly one Project Resource for the agent — named **Touchy**, with **AI Agent** checked and **Agent Developer Name** set to `TOUCHY1`. TOUCHY1 reads its global defaults from that single resource; if more than one active TOUCHY1 resource exists, it is ambiguous which one's instructions apply.

**Which rules apply:** TOUCHY1 checks the Task first, then the Project, then its own agent resource, and uses the FIRST place that has rules for it — rules are never combined across levels. On the shared Task and Project fields, wrap the rules in a `TOUCHY1: { ... }` block so other agents' rules are kept separate; an empty block counts as no rules, so TOUCHY1 moves on to the next level. On the agent's own resource, plain text is expected — no wrapper. The meeting reminder email drafted from a calendar link is the one flow that does not apply Agent Instructions.

For a full usage guide — where to write rules, tested examples, and what instructions cannot do — see [**2. Writing Agent Instructions**](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZxNKAW#instructions) in the TOUCHY1 Admin Guide.

## 4. Security and Governance

### 4.1 FLS and User Mode

#### What it does

Enforces field-level security and runs in user mode on every read and every write.

#### Who it's for

Security reviewers and admins assessing what the agent can reach.

#### Why use it

It can only touch what the logged-in CSM already can. Two additive permission sets grant access, and neither grants object-level CRUD nor tab and app visibility.

TOUCHY1 enforces field-level security (FLS) and runs in user mode on every read and write. It can only access or modify what the logged-in CSM is permitted to — it never escalates the running user's privileges, and it never escalates the conversation to a human.

Access is granted by two permission sets, both additive on top of the user's existing Klient PSA access: **TOUCHY** (`KPSA002__TOUCHY`), which grants the AI Agent fields on the Project Resource and the Apex classes behind the agent's actions, and **Access Agentforce Default Agent**, the standard Salesforce permission set that grants access to the activated agent itself. Neither grants object-level CRUD or tab and app visibility.

### 4.2 The 11 Write Paths

#### What it does

Enumerates the only eleven write paths that exist anywhere in the agent.

#### Who it's for

Security reviewers auditing the blast radius of agent-driven writes.

#### Why use it

The list is exhaustive, and TOUCHY1 never deletes a record — creation and updates only.

There are exactly 11 write paths in the entire agent:

- Create Project
- Create Task
- Assign Project Resource
- Update Project
- Update Task
- Bulk Update Tasks
- Update Task Assignment
- Update Task Field
- Post to Chatter
- Send Follow-up Email
- Email Composer send

TOUCHY1 never deletes a record. Creation and updates only.

### 4.3 Confirmation Model

#### What it does

Requires explicit confirmation before any write reaches the database.

#### Who it's for

Anyone assessing the risk of letting an agent modify PSA records.

#### Why use it

Smart updates halt on ambiguity by returning `needsUserInput`, and the action-item sync confirms one item at a time.

No write occurs without explicit confirmation. The Execute Actions topic activates only on explicit commands, and smart-update actions halt on ambiguity — returning `needsUserInput` so the CSM can choose the project, field, or picklist value before anything is saved. The action-item sync confirms one item at a time and requires the CSM to name the assignee / Project Resource. Bulk task updates add a second gate: a large update whose project came only from the current record page pauses and asks for confirmation before any task is written.

### 4.4 PII Handling

Sensitive data — transcript text, contacts, account names, and generated briefs — is treated as PII. It is used for the agent's reasoning but is not echoed back raw.

### 4.5 No Escalation

`canEscalate` is false on every topic; TOUCHY1 never hands a conversation off to a human agent.

## Quick Reference Index

| # | Sub-Feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Identity | Agent Overview | Confirm agent API name, Agent Script, router, and namespace |
| 1.2 | Architecture | Agent Overview | Understand the 1 agent / 8 topics / 20 actions structure |
| 1.3 | Surfaces | Agent Overview | Find where TOUCHY1 appears: the Task page, the agent resource record, Email Composer |
| 1.4 | Data Model | Agent Overview | See which Klient PSA and standard objects TOUCHY1 touches |
| 1.5 | Account and Project Resolution | Agent Overview | Know how the account and the project for a request are resolved |
| 2.1 | Meeting Prep Brief | Capabilities | Generate a pre-meeting brief with Risk Level and next steps |
| 2.2 | Action Items from Transcript | Capabilities | Turn an attached TXT transcript into Meeting Minutes and a follow-up email |
| 2.3 | Meeting Reminder Email | Capabilities | Draft a reminder from a meeting URL and connected calendar |
| 2.4 | Project Management | Capabilities | Update Projects and Project Assignments by field label |
| 2.5 | Task Management | Capabilities | Update Tasks and Task Assignments, list a project's tasks |
| 2.6 | Execute Actions | Capabilities | Send email, post to Chatter, save to a field, sync action items |
| 2.7 | Project Creation | Capabilities | Create a project with its tasks and team from one request |
| 2.8 | Conversation | Capabilities | Greetings, identity, and capability questions — no records touched |
| 2.9 | Standalone Mode | Capabilities | Work across several projects with no task or project on the page |
| 3.1 | Actions (20 live) | Reference Tables | Look up any action, its topic, and whether it reads or writes |
| 3.2 | Picklist Values | Reference Tables | Check the valid Status, Priority, and Health values |
| 3.3 | Configuration Fields | Reference Tables | Configure instruction layering and the AI agent Project Resource |
| 4.1 | FLS and User Mode | Security and Governance | Confirm the agent cannot exceed the running user's permissions |
| 4.2 | The 11 Write Paths | Security and Governance | Enumerate every way TOUCHY1 can change data |
| 4.3 | Confirmation Model | Security and Governance | Understand when the agent pauses and asks before writing |
| 4.4 | PII Handling | Security and Governance | Know how transcript and contact data is treated |
| 4.5 | No Escalation | Security and Governance | Confirm TOUCHY1 never hands off to a human |
