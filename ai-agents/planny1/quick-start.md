---
title: "PLANNY1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-10-07"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACW9KAO"
keywords: "PLANNY1 quick start, Agentforce project manager, morning brief, attention items, week ahead, create project by chatting, close out tasks, reassign task, Klient PSA, Salesforce Agentforce agent"
---

# PLANNY1 - Quick Start Guide

*Quick Start Guide · [PLANNY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACW9KAO)*

---

Quick Start Guide

# PLANNY1

PLANNY1 is your AI-powered project management assistant built on Salesforce Agentforce. It delivers ranked portfolio briefs, surfaces project risks, answers questions about your tasks and projects in plain language, saves a whole plan you already have in a single request, and creates, updates and sequences project work on request, directly inside Klient PSA or from your Slack channel.

### In This Guide

- [1. Access PLANNY1](#task1)
- [2. Get Your Morning Brief](#task2)
- [3. Drill Into a Project](#task3)
- [4. Check Your Week Ahead](#task4)
- [5. Create a Project and Its First Tasks](#task-create)
- [6. Paste a Plan You Already Have](#task-paste)
- [7. Ask About Tasks by Any Field](#task-ask)
- [8. Update, Close Out and Hand Over Work](#task-update)
- [9. Chain Tasks and Set Dependencies](#task-depend)
- [10. Use PLANNY1 from Slack](#task5)
- [11. Quick Reference](#reference)
- [12. Troubleshooting](#troubleshooting)

---

## 1. Access PLANNY1

### Open the PLANNY1 Chat Interface

1. Open the App page, Home page, or a Project or Task record page where your admin has placed the PLANNY1 component.
2. The welcome screen displays four starter chips: **Morning Brief**, **Night Recap**, **Week Ahead**, and **Priority List**.
3. Type a question in the message box or click a starter chip to begin your first conversation.
4. New to PLANNY1? Say *Hi* or ask *What can you do?* for an overview of what it can help you with.
5. To see the rules behind each brief — when a task gets named, how the counts are built, what the metrics line means — click the **How the briefs work** link under the starter chips, or the help button in the chat header once a conversation has started.

![PLANNY 1 Agentforce agent welcome screen showing four suggested starter chips for project managers in Klient PSA](https://klient.com/wp-content/uploads/2026/07/planny1-welcome-screen-agentforce-chat-interface-1-scaled.png)

## 2. Get Your Morning Brief

### See Your Full Portfolio Ranked by Urgency

1. From the PLANNY1 welcome screen, click the **Morning Brief** starter chip, or type: *Give me my morning brief*
2. PLANNY1 returns your full portfolio ranked by urgency, highlighting projects that need immediate attention.
3. Each project entry includes a summary of open risks, overdue tasks, and health indicators derived from your Klient PSA data.
4. If a task you expected is missing, open **How the briefs work** and read the Morning Brief tab. Overdue work is named only once it is more than 30 days late, so recent slippage shows in the counts rather than as a named task.

## 3. Drill Into a Project

### Get Ranked Attention Items for a Specific Project

1. From the morning brief response or at any time, type: *What needs attention on [project name]?*
2. PLANNY1 returns a ranked list of attention items for that project, with specific next actions suggested for each item.
3. To see the same ranking across everything you run, name no project at all: *What should I fix first?* The list comes back grouped by project.
4. You can follow up with additional questions in the same conversation to dig deeper into any item.

**Tip:** Attention items are the subset of work that needs action. If you want the whole task list instead, ask for it directly: *Show me the tasks on [project name]*.

**Tip:** To see only the tasks in one state, ask for them by name: *Which tasks on [project name] are blocked?* lists just the blocked tasks, and the same works for tasks in progress or high priority. *What's blocking [project name]?* still gives you the attention list.

## 4. Check Your Week Ahead

### See Tasks Due Across All Projects

1. Click the **Week Ahead** starter chip, or type: *What's due this week?*
2. PLANNY1 displays tasks due across all your projects in the next 7 days, organized by project.
3. Tasks with blocking relationships are flagged so you can prioritize unblocking work first.

**Tip:** The week ahead shows one downstream task per blocker. Ask for *my week* instead to see every task waiting on your work, each with how soon it is due.

**Tip:** Asking which tasks are due soonest on a named project is a different question, and it is answered from that project's own tasks sorted by due date, overdue work included — not from the seven-day window. See section 7.

## 5. Create a Project and Its First Tasks

### Set Up New Work in One Request

1. Describe everything you want in a single message, including the tasks and who they are for: *Create a project called Northwind Rollout for Acme, starting 2026-09-01, with tasks Design, Build and QA, all assigned to Ana Ruiz*
2. PLANNY1 creates the project, its tasks and its team together, then confirms with a clickable link to every record it created.
3. Click through the links to check the result.
4. To add more work afterwards, just keep going: *Add a task called Security Review, due 2026-09-15*. PLANNY1 stays on the project it just created, so you do not need to name it again.

Q2

Pending capture

**Title:** Creating a project, its tasks and its team in a single request

**Alt:** PLANNY 1 confirming a just-created Klient PSA project with clickable links to the project and each task

**Filename:** planny1-create-project-confirmation-record-links.png

**Location:** PLANNY1 chat, on any App or Home page carrying the klientPlannyAgent component

**Tip:** Put the tasks in the same message as the project. Asking for the project first and the tasks afterwards works, but naming them together is what guarantees they land on the project you just made.

**Tip:** When you add several tasks at once without naming a project, PLANNY1 asks which project they belong to before it writes anything. Name the project in the request to skip the question: *Add tasks Train, Launch and Review to Northwind Rollout*.

**Tip:** In *Add a task called X to Y*, Y is the project, whatever X is called. To add a subtask instead, say *under*: *Add a task called Wiring under Build*.

**Tip:** A date, version or quarter that is part of the name stays in the name: *Create a project called Sprint 2026-10-05* creates a project named Sprint 2026-10-05. Only a date you call the start, as in *starting 1 November*, sets the Start Date.

**Tip:** Structure belongs in the same message too. Say *each phase with one subtask* or *each task following the previous one* when you create the project, and PLANNY1 builds the nesting and the sequence as it goes — see section 9.

**Tip:** If you are not sure who is available to take the work, ask first: *Who is on my projects?* PLANNY1 lists the real names rather than guessing at them.

**Tip:** Already have the plan written down somewhere? Do not retype it. Paste it — see section 6.

## 6. Paste a Plan You Already Have

### Turn an Existing Schedule Into Real Tasks in One Request

1. Copy the plan from wherever it lives — a project-plan export, a spreadsheet, a work-breakdown list — and paste it straight into the PLANNY1 chat, naming the project it belongs to: *Add these tasks to Northwind Rollout: [paste]*
2. PLANNY1 reads the structure out of the paste: indentation and work-breakdown numbering become parent and child tasks, and predecessor references between rows become real dependencies.
3. PLANNY1 writes the plan as soon as you ask — there is no confirmation step. Every task, its nesting, its fields, its assignments and its dependencies go in a **single transaction**, and the reply reports what it saved.
4. Read the counts in the reply. PLANNY1 reports separately how many tasks it **created**, **changed**, **re-parented**, **sequenced** and **assigned**. These describe what the database did, so they are the check on the result — not the prose around them.

**Good to know:** Name the project in the request. With no project named, PLANNY1 asks which one the plan belongs to. You do not have to type the name exactly as it is stored — *acme manufacturing* finds *Acme - Manufacturing & Commissioning*, words in any order — but a name that is not exact gets a list of the projects it matches for you to choose from, because PLANNY1 writes a plan only to an exactly named project.

**Good to know:** Everything is validated before anything is written. A plan with a problem in it changes nothing at all, rather than leaving half of it saved and half missing.

**Good to know:** PLANNY1 tells you what it could not keep. A row whose assignee matches nobody in your org is named as unassigned rather than guessed at. A row carrying a duration but no start date is reported as lost, because Klient works out duration from the span between the dates — a duration with nothing to anchor it stores as zero however faithfully it was written.

**Limits:** The chat box accepts up to **32,000 characters** and one save writes up to **200 tasks**. Split a larger schedule into parts. If the reported created count is lower than the number of rows you pasted, check against these two limits first.

**Tip:** Status and percent complete are not carried across from a paste. If your source marked rows complete, set them afterwards in the same conversation: *mark the first eight tasks complete on that project*.

**Tip:** If PLANNY1 refuses your plan as a linear parent chain, the rows each sit inside the previous one — that is a sequence written as a hierarchy, and nesting it would silently rewrite the dates of everything above. Describe it as a chain instead: *each one following the previous*.

## 7. Ask About Tasks by Any Field

### Get Answers From the Task Data, Not From a List

1. Ask the question the way you would ask a colleague: *What was the most recently created task on Northwind Rollout?*, *Which tasks are due soonest?*, *Show me open tasks over 20 estimated hours*.
2. Name the order and the condition in the same breath when you want them: *Tasks created in the last 7 days, sorted by estimated hours descending*.
3. Ask for extra columns by the label they carry on your own layout — custom fields included: *Show me the tasks with their priority and estimated hours*.
4. Read the **recent activity** line. Every task answer names the newest task and the most recently changed one, whatever you sorted by.

**Good to know:** When several tasks share the top position — created in the same moment, due on the same date — PLANNY1 says so outright rather than presenting one of them as the winner. An unsorted list tells you it is in name order, so you never have to guess whether an order means anything.

**Good to know:** Every task carries its created and last modified time to the second, in your own time zone, so you can check the answer rather than take it on trust.

**Tip:** If PLANNY1 refuses a field you are sure exists, use the label exactly as it reads on the task layout. The refusal lists the closest real field names — pick from those rather than retrying the same wording.

**Tip:** Conditions use the same wording as the Agent Instructions your administrator writes, so a question and a rule that say the same thing select the same tasks.

## 8. Update, Close Out and Hand Over Work

### Change Work Without Leaving the Conversation

1. **Change any field** by naming it the way it reads on the record page: *Set the end date on Northwind Rollout to 2026-12-15*, or *Change the priority on Design to High*. Your own custom fields work the same way.
2. **Set a project's status**: *Set the status of Northwind Rollout to At Risk* sets the project's **Project Status** field.
3. **Push work out** by an amount rather than to a date: *Push Design out by a week*. PLANNY1 moves the date the task holds now — its Due Date when you name no field — not a date counted from today, and applies the change without asking you for the new date. *Move it back 2 days* and *slip it a month* work the same way, and so does a project date: *Push the end date on Northwind Rollout out a month*.
4. **Close out a whole set of tasks at once** rather than one at a time: *Close all overdue tasks on Northwind Rollout*. Name the project in the request and PLANNY1 makes the change straight away, reporting how many tasks it changed.
5. **Hand work over** when someone else picks it up: *Reassign Design to Ben*. Ben becomes the owner and the previous owner stays on as a collaborator.
6. **Add someone to a project**: *Assign Ana to Northwind Rollout* puts Ana on the project only. Add *and all its tasks* to put her on every open task as well.
7. **Take someone off work** they are no longer doing: *Take Ana off Design* for one task, or *Take Ana off Northwind Rollout* for the project and everything in it.

**Tip:** Refer to what you can see. After PLANNY1 lists tasks, *mark the first three complete* works on that list, and *mark the 3rd one done* works on that row.

**Good to know:** PLANNY1 makes the change when you ask, tells you which record it changed, and never deletes a project or a task. If you ask it to delete one it will say so plainly and offer to hand the work over instead. Removing a dependency is the one thing it does remove, and that takes away only the link between two tasks — both tasks stay exactly as they were. Every change is recorded against your name in Salesforce, because PLANNY1 acts on your behalf.

## 9. Chain Tasks and Set Dependencies

### Say Which Work Waits for What

1. **Make one task wait for another**, however you would say it out loud: *Make Raise walls depend on Pour foundation*, *Raise walls cannot start until Pour foundation is done*, or *Pour foundation blocks Raise walls*. All three describe the same dependency.
2. **Read the confirmation.** PLANNY1 names both sides in words: *Raise walls now waits for Pour foundation (finish-to-start).* Direction is the one thing you cannot check at a glance on the record, because a dependency pointing the wrong way looks perfectly correct there.
3. **Ask for a different relationship** when finish-to-start is not what you mean: start-to-start for work that begins together, finish-to-finish for work that must end together, start-to-finish for the rare reverse case. Add a delay in the same sentence: *Raise walls starts three days after Pour foundation finishes*.
4. **Chain a run of work as you create it**: *Create a project called Northwind Rollout with tasks Design, Build and QA, each one following the previous*. The tasks and the dependencies between them are built in a single request.
5. **Nest subtasks in the same breath**: *Create a project with 10 phases, each with one subtask, and chain the subtasks in order*. The phases hold the structure and the subtasks form the chain.
6. **Remove one** when the plan changes: *Remove the dependency between Pour foundation and Raise walls*. Name the two tasks in the same order as the dependency you want gone.

**Tip:** Ask for a dependency, not a field. A task carries a **Predecessor** field that exists only to display names, and writing to it creates no dependency at all. PLANNY1 tells you so rather than filling it in.

**Tip:** A pasted plan carries its dependencies with it — see section 6. You do not need to set them one by one afterwards.

**Good to know:** PLANNY1 refuses a task that depends on itself, a negative delay, a dependency type it does not recognise, and a dependency that would loop back onto work already upstream. Each refusal explains what was wrong and confirms that nothing changed. Asking twice for a dependency that already exists changes nothing and says so, rather than creating a second one.

## 10. Use PLANNY1 from Slack

### Get Answers and Scheduled Briefs in Slack

1. In your configured Slack channel, type a project question such as: *What's overdue on my projects?*
2. PLANNY1 processes your question and returns a response directly in the same Slack channel.
3. Scheduled briefs, such as your morning brief, are also delivered automatically to your Slack channel.
4. Contact your admin if the Slack channel is not yet set up for your team.

## 11. Quick Reference

#### Starter Chips

Four quick-start buttons on the welcome screen to get your brief, recap, week ahead, or priority list with one click.

#### How the Briefs Work

A help panel with one tab per starter chip, pairing the rules that shape each brief with a sample of the output they produce.

#### Paste a Plan

Paste an existing schedule and PLANNY1 saves every task, its nesting and its dependencies in one call, then reports what the database actually did.

#### Context-Aware

Open PLANNY1 on a Project or Task record page and it automatically focuses on that record in its responses.

#### Slack Integration

Receive scheduled briefs and ask on-demand questions directly from your Slack channel.

#### Clear History

Use the Clear History button in the chat header to start a fresh conversation at any time.

| Action | How |
| --- | --- |
| Get morning brief | Click **Morning Brief** starter or type *Give me my morning brief* |
| See the rules behind a brief | Click **How the briefs work** under the starter chips, or the help button in the chat header |
| Check a project | Type *What needs attention on [project name]?* |
| Rank everything you run | Type *What should I fix first?* with no project named |
| List tasks in one state | Type *Which tasks on [project name] are blocked?* |
| See week ahead | Click **Week Ahead** starter or type *What's due this week?* |
| Create a project with tasks | Type *Create a project called [name] for [account] with tasks [a, b, c] assigned to [person]* |
| Save a whole plan you already have | Paste it: *Add these tasks to [project name]: [paste]* |
| Create nested subtasks | Type *Create a project with [n] phases, each with one subtask* |
| Find the newest task | Type *What was the most recently created task on [project name]?* |
| Sort or filter tasks | Type *Tasks created in the last 7 days sorted by [field] descending* |
| Set a dependency | Type *Make [task] depend on [task]* |
| Chain tasks in order | Add *each one following the previous* to the create request |
| Remove a dependency | Type *Remove the dependency between [task] and [task]* |
| Change a field | Type *Set the [field] on [record] to [value]* |
| Set a project's status | Type *Set the status of [project name] to At Risk* |
| Push a task out | Type *Push [task] out by a week* |
| Close out overdue work | Type *Close all overdue tasks on [project name]* |
| Hand a task over | Type *Reassign [task] to [person]* |
| Add someone to a project | Type *Assign [person] to [project name]*, adding *and all its tasks* to put them on every open task |
| Check whether your view is limited | Type *Is your view restricted?* |
| Clear chat | Click **Clear History** in the chat header |
| Send message | Press Enter (Shift+Enter for a new line) |

## 12. Troubleshooting

### Common Issues

#### Issue: "PLANNY1 hasn't been configured in your org" message

**Cause:** PLANNY1 could not check that it is available to you, which typically means your admin has not assigned you the Klient_PLANNY_1 permission set.

**Solution:**

1. Contact your Salesforce admin to assign you the Klient_PLANNY_1 permission set.

#### Issue: "Error communicating with PLANNY…" after you send a message

**Cause:** The PLANNY1_NB agent is not active, or the chat's Agent API Name does not match it.

**Solution:**

1. Ask your admin to check that PLANNY1_NB is published and active, and that the chat component's Agent API Name is set to PLANNY1_NB.

#### Issue: A pasted plan came back with fewer tasks than you pasted

**Cause:** The chat box accepts up to 32,000 characters and stops accepting a paste at that point without warning, and one save writes at most 200 tasks.

**Solution:**

1. Compare the reported created count against the number of rows you pasted.
2. Split a longer schedule into parts and paste them one at a time.

#### Issue: Pasted tasks are all Not Started at 0% although the source said Complete

**Cause:** Status and percent complete are not carried across from a paste.

**Solution:**

1. Set them afterwards in the same conversation, for example *mark the first eight tasks complete on that project*.

#### Issue: Durations from a pasted plan did not survive

**Cause:** Klient works out a task's duration from the span between its start and end dates, so a row with a duration and no start date stores zero.

**Solution:**

1. Include start dates in the paste, or set the dates afterwards and the duration follows.
2. PLANNY1 reports these rows as lost, so check that list against your source.

#### Issue: A task question gives a different answer when you ask again

**Cause:** No sort was asked for, so the list came back in name order.

**Solution:**

1. Ask for the order explicitly, for example *sorted by created date descending*.
2. Read the recent activity line in the reply — it names the newest and most recently changed task whatever the sort, and says so when several tie.

#### Issue: PLANNY1 refuses a sort or filter field you know exists

**Cause:** The field was not named the way it reads on your task layout.

**Solution:**

1. Use the label exactly as it appears on the layout.
2. The refusal lists the closest real field names — choose from those rather than retrying the same wording.

#### Issue: SPI/CPI metrics not appearing in briefs

**Cause:** Klient PSA Snap metrics are not scheduled, or no Snap records exist for your projects.

**Solution:**

1. Ask your admin to enable Scheduled Snap in Klient PSA. PLANNY1 still delivers task-based briefs without Snap data.

#### Issue: PLANNY1 cannot find a project or task you named

**Cause:** The name does not match, or your administrator has limited which records PLANNY1 is allowed to work with. Projects your administrator has hidden from PLANNY1 stay hidden.

**Solution:**

1. Ask for your portfolio and pick the name from the list PLANNY1 returns, rather than retyping it.
2. You do not need the exact name: PLANNY1 finds a project by its words in any order, so *acme manufacturing* finds *Acme - Manufacturing & Commissioning*. When a name matches several projects, PLANNY1 lists them and asks which one you mean.
3. If the record still does not appear, ask PLANNY1 *Is your view restricted?* It tells you whether Agent Instructions limit what it shows. If they do, ask your administrator whether PLANNY1 has been scoped to a subset of projects.

#### Issue: A change you asked for does not seem to have happened

**Cause:** PLANNY1 asked a question you have not answered yet, so nothing was written.

**Solution:**

1. Check whether its last message was a question rather than a confirmation, and answer it.
2. For example, PLANNY1 asks which project when you add several tasks or paste a plan without naming one, and when the project name you gave is not exact it lists the projects it matches for you to choose from. Answer with the project and the change goes ahead.
3. A completed change always reports what it changed and how many records were affected. If you did not see that, the change did not run.

#### Issue: PLANNY1 says you do not have permission to remove task dependencies

**Cause:** Removing a dependency requires delete access to task dependency records, which is granted separately from the PLANNY1 permission set.

**Solution:**

1. Ask your administrator for delete access to task dependency records.
2. Creating and changing dependencies is unaffected, so you can still point the dependency at the right pair of tasks in the meantime.

#### Issue: An overdue task is missing from the morning brief

**Cause:** The brief names overdue work only once it is more than 30 days late, and lists at most 5 named tasks per project.

**Solution:**

1. Open **How the briefs work** and read the Morning Brief tab, which sets out the full rule and shows a sample.
2. Ask for the project directly — *What needs attention on [project name]?* — to see items that fall below the naming threshold.
