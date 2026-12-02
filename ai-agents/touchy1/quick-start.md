---
title: "TOUCHY1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "TOUCHY1"
category: "AI Agents"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZsXKAW"
keywords: "TOUCHY1, customer success AI agent, Agentforce for customer success, AI meeting prep, meeting follow-up email, transcript to action items, meeting reminder email, Klient PSA AI copilot, CSM copilot, Agentforce employee agent, quick start, getting started with TOUCHY1, chat panel on Klient Task"
---

# TOUCHY1 - Quick Start Guide

> Get started with TOUCHY1: meeting prep, follow-ups from transcripts, reminders, and chat-driven project and task management — create, assign, and bulk-update.

*Quick Start Guide · [TOUCHY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZsXKAW)*

---

Quick Start Guide

# TOUCHY1

TOUCHY1 is Klient PSA's internal Agentforce "Customer Success copilot" for Customer Success Managers. It lives on your Klient Task record page — and on the TOUCHY1 agent's own resource record when a call covers several projects — and in a few minutes you can have it build a meeting prep brief, turn a meeting transcript into a customer follow-up email plus action items, draft a meeting reminder, and update your projects and tasks just by chatting. TOUCHY1 drafts and reasons; it never sends an email, posts to Chatter, or writes a record without your explicit confirmation, and it can only do what you can do. This guide walks you through finding TOUCHY1 and running its five most common tasks.

### In This Guide

- [1. Before You Start](#task1)
- [2. Find TOUCHY1](#task2)
- [3. Generate a Meeting Prep Brief](#task3)
- [4. Turn a Transcript into a Follow-up Email & Action Items](#task4)
- [5. Sync Action Items into Project Tasks](#task5)
- [6. Draft a Meeting Reminder Email](#task6)
- [7. Manage Projects and Tasks by Chatting](#task7)
- [8. Quick Reference](#reference)
- [9. Pro Tips](#protips)

---

## 1. Before You Start

### Confirm Your Access

- You have **both** permission sets assigned — **TOUCHY** and **Access Agentforce Default Agent** — on top of your base Klient PSA access.
- The TOUCHY1 chat panel has been added to your Klient Task record page.
- For meeting reminder emails, your Google or Microsoft calendar is connected in Klient PSA.

If any of these are missing, contact your Salesforce administrator — all three are set up in the TOUCHY1 Admin Guide.

## 2. Find TOUCHY1

### Open the Chat Panel on a Klient Task

1. Open any **Klient Task** record.
2. The TOUCHY1 chat panel (`touchy1AgentChat`) sits on the record page.
3. The chat panel always shows two base quick-action pills — **Meeting Prep** and **Send Reminder Email** — plus a free-text box where you can type a request and press Enter to send.
4. When a transcript or notes file is attached to the task, three more pills appear: **Meeting Minutes**, **Action Items**, and **Send Follow Up Email**.

![TOUCHY1 chat panel on a Klient Task showing Meeting Prep and Send Reminder Email quick actions with an attached meeting transcript listed under Meeting Transcripts](https://klient.com/wp-content/uploads/2026/07/touchy1-chat-panel-with-transcript-1.png)

### Or Work Without a Record: Standalone Mode

When a call covers several projects, pinning the conversation to one task or project is the wrong shape. Use standalone mode instead.

1. Open the **TOUCHY1 agent's own Project Resource record** — the resource named **Touchy** your administrator registered.
2. Use the chat there. It works exactly as it does on a Task, but with no task or project scope.
3. Upload the transcript to that record; one file can cover every project discussed on the call.
4. Because there is no record to read from, TOUCHY1 asks which project or account to use before it writes anything — answer in the chat and it carries on.

## 3. Generate a Meeting Prep Brief

### Walk Into Your Customer Call Prepared

1. On the Klient Task, click the **Meeting Prep** pill in the chat panel. You can also type *Meeting prep for [Account]* in the free-text box.
2. Read the brief TOUCHY1 returns. It covers an **Account Overview** (employees and key contacts), **Insights & Recommended Actions** (a Risk Level plus 3–5 next steps), **Project Status** (milestones and overdue tasks), and **Recent Activity** from the account's Chatter feed.
3. Want the support case history too? Ask for it — *include the case history* — or have your administrator make it the default in the Agent Instructions field. Case counts are not shown unless asked for.
4. Use the brief to walk into your customer call prepared.

![TOUCHY1 meeting prep brief showing an account overview plus insights and recommended actions with a risk level](https://klient.com/wp-content/uploads/2026/07/touchy1-meeting-prep-brief-insights-1.png)

## 4. Turn a Transcript into a Follow-up Email & Action Items

### Draft the Follow-up Without Rewriting Your Notes

1. Attach the meeting transcript or notes file to the Klient Task. The transcript pills now appear in the chat panel.
2. Pick the file from the transcript pills, then click **Action Items** (or **Meeting Minutes**).
3. Review what TOUCHY1 produces. **Meeting Minutes** come back as four sections — **Summary**, **Decisions**, **Next Steps** (a table of Owner, Type, Action, Details), and **Details** — alongside the **Follow-up Email**. If your source is in French, the follow-up email comes back in French while the internal sections stay in English.
4. Need the Customer Success sections — Account Snapshot, Risks & Issues, Call Attendance & Roles, CRM Next Step? Ask for any of them by name, or have them set as your default in the Agent Instructions field.
5. If the call covered several projects, say so or let the transcript show it: TOUCHY1 tracks which project each next step belongs to and groups the Details bullets by project.
6. Ask TOUCHY1 to revise if needed — for example *make the tone warmer* or *add a bullet about X*.
7. When you're ready, review the draft in the Email Composer via the **Show in Email Composer** badge, then edit the To/Cc/Subject/Body and click **Send**. TOUCHY1 sends nothing until you confirm.

![TOUCHY1 chat panel with a meeting transcript selected showing Meeting Minutes, Action Items and Send Follow Up Email options](https://klient.com/wp-content/uploads/2026/07/touchy1-transcript-generate-options-1.png) ![TOUCHY1 meeting minutes output showing an account snapshot with what is working well and what is not working well](https://klient.com/wp-content/uploads/2026/07/touchy1-meeting-minutes-account-snapshot-1.png) ![TOUCHY1 action items output showing a to-dos table with each action, its owner and its due date](https://klient.com/wp-content/uploads/2026/07/touchy1-action-items-todos-table-1.png) ![TOUCHY1 follow-up email open in the email composer with recipients, subject and body drafted from a call transcript](https://klient.com/wp-content/uploads/2026/07/touchy1-followup-email-composer-1.png)

## 5. Sync Action Items into Project Tasks

### Turn To-Dos into Real Work

1. After generating action items from a transcript (step 4), tell TOUCHY1 *sync action items* in the chat.
2. TOUCHY1 turns the Next Steps into project tasks and subtasks one at a time, asking you to confirm each one and asking who to assign each item to.
3. Working standalone, or from a call that covered several projects? TOUCHY1 establishes the target project first — each item goes to the project it belongs to, and it asks about any item it cannot place.
4. Confirm each item and provide the assignee. TOUCHY1 creates the tasks; it updates existing records and never deletes.

## 6. Draft a Meeting Reminder Email

### Remind Attendees Before the Call

1. In the chat panel, click the **Send Reminder Email** pill.
2. Paste the meeting link (Google Meet, Teams, Zoom, Webex, Outlook, or Calendar). This requires your Google or Microsoft calendar connected in Klient PSA.
3. TOUCHY1 fetches the attendees and agenda from your connected calendar and drafts a short reminder.
4. To review and send, open the draft via the **Show in Email Composer** badge, edit the To/Cc/Subject/Body, and click **Send**.

![TOUCHY1 meeting reminder email in the email composer with attendees pulled from the connected calendar](https://klient.com/wp-content/uploads/2026/07/touchy1-meeting-reminder-email-composer-1.png)

## 7. Manage Projects and Tasks by Chatting

### Change Records in Plain Language

1. In the free-text box, type a plain request such as *set this task's status to In Progress*, *change priority to High*, *extend the due date to Friday*, or *update the 2nd task's status to Completed*.
2. TOUCHY1 speaks in field labels, not API names, and confirms the change before applying it. If a request is ambiguous, it pauses and asks you to choose.
3. Confirm, and TOUCHY1 updates the existing record. It updates records but never deletes them, and it respects your field-level security.

### Update Many Tasks at Once

1. Describe the set in your own words: *mark all overdue tasks complete*, *set every task on the Website project to In Progress*, or *close out the remaining tasks*.
2. Your words set the scope — *every task* means every open task, while *all overdue tasks* touches only tasks past their due date. Name the project to be precise; the project you name always wins over the page you are on, and with no page to fall back on TOUCHY1 asks which project you mean rather than guessing.
3. Confirm, and TOUCHY1 reports how many tasks changed and lists them.

### Find the Right Project

1. Ask by account: *show me the projects for Acme* lists every project on that account.
2. Partial names work in any order — *Smile Manufacturing* finds "Smile - Manufacturing & Commissioning".
3. Archived projects are left out unless you ask for them.

### Assign People to Tasks and Projects

1. Type *assign Design Review to Alex and Priya* to put one or several people on a task — say *add* to keep the current assignees, or *reassign* to hand the task over.
2. Type *add Casey to the Website project as QA Lead* to put someone on the project team with a role. Naming a role for someone already on the team updates their role.

### Create a Project

1. Type *create a project called Q3 Onboarding for Acme with tasks Kickoff and Data Review*.
2. TOUCHY1 confirms before creating, then replies with clickable links to the new project and each created task. You can name the team and assignees in the same request.

## 8. Quick Reference

#### Base Quick Actions

Meeting Prep and Send Reminder Email are always available in the chat panel, with or without an attached file.

#### Transcript Quick Actions

Attach a transcript or notes file and three more pills appear: Meeting Minutes, Action Items, and Send Follow Up Email.

#### Confirmation Before Every Write

Nothing is sent, posted, or saved until you explicitly confirm. TOUCHY1 drafts and asks.

#### Task or Standalone

On a Klient Task, that record is the context. On the TOUCHY1 agent resource record there is no scope — TOUCHY1 asks which project or account to use before writing.

| Action | How |
| --- | --- |
| Build a meeting prep brief | Click **Meeting Prep**, or type *Meeting prep for [Account]* |
| Draft a follow-up email | Attach the transcript, then click **Action Items** or **Send Follow Up Email** |
| Create tasks from a meeting | Type *sync action items* after generating action items |
| Draft a reminder | Click **Send Reminder Email**, then paste the meeting link |
| Update a record | Type the change in plain language, then confirm |
| Update many tasks at once | Type *set every task on [project] to [status]*, then confirm |
| Assign or reassign people | Type *assign [task] to [names]* or *add [name] to [project] as [role]* |
| Work across several projects | Open the TOUCHY1 agent resource record and chat there |
| List an account's projects | Type *show me the projects for [account]* |
| Create a project | Type *create a project called [name] for [account]*, then confirm |
| Review before sending | Click the **Show in Email Composer** badge |
| Send a message | Press Enter |

## 9. Pro Tips

- Use the **Agent Instructions** field on the Task (Details tab), the Project (Configuration tab), or the TOUCHY1 agent resource to set tone, your sign-off name, and account-specific guidance. TOUCHY1 uses the first level that has rules — Task first, then Project, then the agent resource — and never combines them. On Task and Project, wrap your rules in a `TOUCHY1: { ... }` block.
- Agent Instructions also set the shape of your meeting minutes, whether support case data appears, and which field TOUCHY1 writes when you change a single task's status. See [2. Writing Agent Instructions](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZxNKAW#instructions) in the TOUCHY1 Admin Guide.
- You can always ask TOUCHY1 to revise content before sending — for example to adjust tone or add a point — and nothing is sent, posted, or saved until you explicitly confirm.
