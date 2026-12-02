---
title: "GUIDY1 - Feature Reference"
type: "Feature Reference"
feature: "GUIDY1"
category: "AI Agents"
published: "2026-11-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dDYT0A2"
keywords: "GUIDY1, Agentforce agent, Salesforce onboarding, Klient Insights dashboard, project watch, Salesforce PSA, AI guide for Klient PSA, Agentforce PSA"
---

# GUIDY1 - Feature Reference

> Complete reference for GUIDY1, the Agentforce guide for Klient PSA: onboarding, dashboard building, project watch, records, Feature Hub answers, files, and safety limits.

*Feature Reference · [GUIDY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dDYT0A2)*

---

Feature Reference

# GUIDY1

Complete reference for GUIDY1, the Agentforce guide for Klient PSA. GUIDY onboards you on Klient features, helps you build Klient Insights dashboards, watches your projects, works with your Klient records in plain words, and answers how-to questions from the Feature Hub. It always works as you, inside your own access.

Getting to GUIDY

[1.1 The GUIDY Window](#feature-1-1) [1.2 Reminders](#feature-1-2) [1.3 GUIDY in the Agentforce Panel](#feature-1-3)

Onboard Me On

[2.1 Starting an Onboarding](#feature-2-1) [2.2 Onboarding Sections](#feature-2-2) [2.3 Coaching and Checks](#feature-2-3) [2.4 Skipped and Admin Steps](#feature-2-4) [2.5 Picking Up and Nudges](#feature-2-5)

Help Me Build a Dashboard

[3.1 Plan and Build](#feature-3-1) [3.2 Change a Dashboard](#feature-3-2) [3.3 Dashboard From a Screenshot](#feature-3-3)

Watch This Project

[4.1 Watch, Stop, List](#feature-4-1) [4.2 What Rings the Bell](#feature-4-2) [4.3 Due Tomorrow at Your Own 8:00](#feature-4-3)

Records

[5.1 Finding Records](#feature-5-1) [5.2 Creating and Changing Records](#feature-5-2)

Answers and Files

[6.1 How-to Answers](#feature-6-1) [6.2 Reading a Screenshot or PDF](#feature-6-2)

Safety and Limits

[7.1 Safety and Limits](#feature-7-1)

---

## 1. Getting to GUIDY

### 1.1 The GUIDY Window

The main way to work with GUIDY: a chat window in the utility bar of the Klient PSA Guidance app.

#### What it does

Opens GUIDY from the utility bar at the bottom of the **Klient PSA Guidance** app (the app opens on Projects). GUIDY knows the record you have open, shows record names as links, shows Feature Hub screenshots inline, shows your reminders, and lets you drop in a screenshot or PDF.

#### Who it's for

Everyone who uses GUIDY: project managers, consultants, team members and admins working in Klient PSA.

#### Why use it

One place to ask for help, start an onboarding, build a dashboard or watch a project, without leaving the record you are working on.

F1

Pending capture

**Title:** GUIDY window open on a project with the Sees chip, reminders strip and suggestions

**Alt:** GUIDY window on Northwind ERP Rollout showing the Sees chip, two task reminders, the greeting and three suggestions

**Filename:** guidy1-reminders-on-project-page.png

**Location:** Klient PSA Guidance app > Projects > open a project > GUIDY in the utility bar (reuses S1)

#### What You See in the Window

| Element | What it shows |
| --- | --- |
| Utility bar label | **GUIDY**. When you have reminders, the label rotates: "GUIDY · N to do", "GUIDY · N overdue", "GUIDY · N due today", "GUIDY · N due tomorrow", or "GUIDY · <task> overdue", "today" or "tomorrow". The label is highlighted when something is overdue. |
| Sees chip (top) | "Sees: <record name>", or "No record open". Tooltip: "GUIDY knows the record you have open: say "this project" or "this task"." |
| New conversation button | An icon at the top that starts a fresh conversation. |
| Greeting (empty chat) | "Hi, I'm GUIDY." and "I onboard you on Klient features, help you build dashboards, and watch your projects for you." |
| Suggestions on a project | "Onboard me on a Klient feature", "Help me build a dashboard for this project", "Watch this project". |
| Suggestions elsewhere | "Onboard me on a Klient feature", "Help me build a dashboard", "Watch a project". |
| Message box | Placeholder "Ask GUIDY about this record, or anything" on a record page, or "Ask GUIDY anything". Hint: "Enter to send · Shift+Enter for a new line · drop a screenshot anywhere". |
| Paperclip | "Add a screenshot or PDF". |
| Working indicator | "GUIDY is working · N s" with "Usually 5 to 15 seconds". |
| Try again | Appears when a reply fails, so you can send the request again. |

#### How to Use It

1. Open the **Klient PSA Guidance** app. It opens on **Projects**.
2. Open the record you want help with, for example a project.
3. Click **GUIDY** in the utility bar. Check the **Sees** chip: it names the record GUIDY knows about.
4. Click a suggestion, or type your request in the message box and press Enter. Use Shift+Enter for a new line.
5. Click a record name in GUIDY's answer to open that record. Click a Feature Hub screenshot to open it full size.
6. Click the new conversation icon when you want to start over.

#### Tips

- Say "this project" or "this task" and GUIDY uses the record shown in the Sees chip.
- Record names become links for your open tasks, your projects, and the records GUIDY returns.
- Most answers take 5 to 15 seconds. If a reply fails, click **Try again**.
- Your admin can add GUIDY to the utility bar of another app, so you can reach it outside the Klient PSA Guidance app.

### 1.2 Reminders

A strip at the top of the GUIDY window that lists the tasks that need you now.

#### What it does

Shows your open tasks that are due today, due tomorrow, or overdue in the last 30 days, on live projects. Also shows a reminder popup once per browser session.

#### Who it's for

Anyone with tasks assigned in Klient PSA.

#### Why use it

You see what is due without running a report or opening a list view, and every task is one click away.

#### How It Works

- The strip reads "N tasks need you" with "N due today · N due tomorrow · N overdue".
- Each row shows a pill (**Today**, **Tomorrow** or **N d late**), the task as a link, and its project.
- The first 3 tasks show. Click **Show all N** to see the rest, and **Show fewer** to collapse.
- Only live projects count. Templates, archived projects, and projects that are Pipeline, Complete or Canceled are left out.
- The strip shows up to 20 tasks.
- Once per browser session, a popup says "GUIDY: N tasks need you".

#### How to Use It

1. Open the GUIDY window. The strip appears at the top when tasks need you.
2. Click a task name to open the task.
3. Click **Show all N** if you have more than 3 tasks.
4. To stop the popups, click **Stop reminder popups for this session** in the strip, or type "stop popups" in GUIDY.

#### Tips

- After "stop popups", GUIDY replies: "Done: no more reminder popups until you close the browser. Your reminders stay here, in the strip above."
- Stopping popups only lasts until you close the browser. The strip itself stays.
- The utility bar label also shows your reminders, so you can see them with the window closed.

### 1.3 GUIDY in the Agentforce Panel

The same GUIDY1 agent, available in the standard Agentforce panel on any page.

#### What it does

Opens GUIDY1 from the Agentforce icon at the top right of any page. GUIDY knows the record you have open (page type, object and record) and can do the same work as in the GUIDY window.

#### Who it's for

People working outside the Klient PSA Guidance app, or who prefer the standard Agentforce panel.

#### Why use it

GUIDY is available on every page, without switching apps.

#### Differences From the GUIDY Window

| Topic | GUIDY window | Agentforce panel |
| --- | --- | --- |
| Record links | Record names are links | Links are removed; GUIDY names the records and articles instead |
| Feature Hub screenshots | Shown inline | Not shown; GUIDY says the GUIDY window shows the screenshot |
| Reminders | Reminders strip and popup | No reminders |
| Adding an image or PDF | Paperclip or drop anywhere | Upload box "Give GUIDY an image" |

#### How to Use It

1. Click the **Agentforce** icon at the top right of the page.
2. GUIDY greets you: "Hi, I'm GUIDY1. I can onboard you on a Klient feature, help you build a dashboard, or watch a project for you. What would you like?"
3. Type your request.
4. To give GUIDY an image, use the **Give GUIDY an image** box: choose the file in **Screenshot, photo or PDF**, optionally fill in **What should GUIDY do with it? (optional)**, then click **Submit**.

#### Tips

- When you want links, screenshots or reminders, use the GUIDY window instead.
- If the panel shows no agent, ask your Klient admin to give you GUIDY access.

## 2. Onboard Me On

### 2.1 Starting an Onboarding

Ask GUIDY to onboard you on a Klient PSA feature or a role, and it sets up the steps in your own project.

#### What it does

Finds the onboarding you ask for, adds it to your personal onboarding project, and assigns the steps to you. Onboardings come from your org's onboarding templates first, then from the Klient Marketplace.

#### Who it's for

New users, people taking on a new role, and anyone learning a Klient feature.

#### Why use it

Your onboarding lives as real tasks in Klient PSA, so your progress and answers are kept and visible.

#### Onboardings Available Today

- **Klient Insights** (feature)
- **Project Manager** (role)

#### How to Use It

1. Open GUIDY and say "onboard me on Klient Insights" or "onboard me as a project manager". You can also click **Onboard me on a Klient feature**.
2. The first time, GUIDY creates your project, named "<Your Name> - Klient PSA Feature Onboarding".
3. GUIDY adds the feature or role as a parent task in that project and assigns the steps to your active Project Resource.
4. GUIDY then coaches you through the first step (see 2.3).

#### About Your Onboarding Project

- Non-billable.
- Not counted in utilization.
- Excluded from the planner.
- Uses bottom-up planning.
- Each new onboarding is added to the same project.

#### Tips

- You need an active Project Resource linked to your user for the steps to be assigned to you. If you don't have one, GUIDY says: "The steps are not assigned to you: no active Project Resource is linked to your user." Ask your Klient admin.
- If the Klient Marketplace can't be reached, GUIDY says: "The Klient Marketplace could not be reached, so only this org's onboarding templates are offered."

### 2.2 Onboarding Sections

Every onboarding follows the same sections, in the same order.

#### What it does

Organizes each onboarding into sections, from why the feature matters to sign-off. Each step ends with a **Check** line that says how the step is verified.

#### Who it's for

Learners, and the admins and managers following their progress.

#### Why use it

A predictable path: you always know where you are and what proves a step is done.

#### The Sections

| Order | Section | Notes |
| --- | --- | --- |
| 1 | Why it matters | Why the feature or role is worth your time. |
| 2 | Setup & Installation Validation | Admin work, done once per org. |
| 3 | Quick Start | Your first steps with the feature. |
| 4 | eLearning | The course for the feature. |
| 5 | Hands-on | Do the work in Klient PSA. |
| 6 | Adoption | Make it part of how you work. |
| 7 | Go further | Optional. |
| 8 | Sign-off | Close the onboarding. |

#### Tips

- Read the **Check** line on a step before you start it, so you know what GUIDY will look for.
- Go further is optional; you can sign off without it.

### 2.3 Coaching and Checks

GUIDY coaches one step at a time and checks each step before completing it.

#### What it does

Gives you the next step in full (what to do, where, why and when) and one small next action. When you are done, GUIDY checks the step, completes it, and keeps your answer on the task.

#### Who it's for

Anyone working through an onboarding.

#### Why use it

Steps are verified from real Salesforce data, not just ticked off, so finishing an onboarding means you can actually do the work.

F2

Pending capture

**Title:** GUIDY answers "onboard me" by coaching the next step, the Klient Insights eLearning

**Alt:** GUIDY window reply to onboard me, showing the Klient Insights eLearning step with what to do, where and why

**Filename:** guidy1-onboard-me-next-step.png

**Location:** Klient PSA Guidance app > GUIDY in the utility bar > type "onboard me" (reuses S2)

#### How Steps Are Checked

| Check type | What GUIDY does |
| --- | --- |
| Data or settings | Looks at real Salesforce data or settings. |
| Question | Asks you. |
| Quiz | Asks one question per message. Two right answers pass. |
| eLearning | Asks you, then quizzes you. GUIDY can't see course completion. |
| Confirmation | You confirm the step is done. |

#### How to Use It

1. Read the step GUIDY gives you and do the one small next action.
2. Tell GUIDY when you are done, or answer its question.
3. When the step passes, GUIDY completes the task and adds your answer to it as "Answer (<date>): …".
4. GUIDY gives you the next step.

#### Tips

- Progress reads like "X of Y steps done", with each section shown as a/b.
- Sections, milestones and the feature itself close on their own when everything under them is done.
- GUIDY's coaching is transparent and encouraging: no guilt and no false urgency.

### 2.4 Skipped and Admin Steps

Steps that don't apply to you are skipped, and setup steps wait on your Klient admin.

#### What it does

Sets steps that don't apply to you to **Canceled** (never completed). Names the setup steps that are waiting on your Klient admin.

#### Who it's for

Learners, and the Klient admin who owns setup.

#### Why use it

You only work on steps that fit your role and access, and you know exactly what is waiting on someone else.

#### How It Works

- Steps for the other role's path are skipped.
- A Creator-only step is skipped for someone without Creator access.
- Skipped steps are set to Canceled, never to Completed.
- Setup & Installation Validation steps are the Klient admin's job, done once per org.
- On your first run, GUIDY checks two setup items itself: dashboard access and an active Project Resource. It names the rest as waiting on the admin.

#### Tips

- If GUIDY says a step is waiting on the admin, share the step name with your Klient admin.

### 2.5 Picking Up and Nudges

Resume your onboarding with a few words, and get a gentle bell when a step is waiting.

#### What it does

Resumes the onboarding in progress when you ask. Sends a bell notification on Tuesday and Thursday mornings when your next onboarding step hasn't started.

#### Who it's for

Learners who come back to their onboarding between other work.

#### Why use it

You never have to remember where you stopped.

#### How to Use It

1. Say "onboard me", "where am I?" or "what's my next step?".
2. GUIDY resumes the onboarding you worked on last and names any others you have.
3. Follow the next step as in 2.3.

#### Nudges

- Sent Tuesday and Thursday at 8:00 in your own time zone.
- Sent for the next onboarding step that hasn't started two working days after its start.
- The bell reads "GUIDY · Your next onboarding step: <step>".

#### Tips

- Nudges are encouraging, never guilt-driven or falsely urgent.

## 3. Help Me Build a Dashboard

### 3.1 Plan and Build

Describe the dashboard you need; GUIDY plans it with you, tests it, and saves it after your yes.

#### What it does

Asks at most two short questions, looks up the data, tests every query, proposes the plan once (name, filters and one line per component), and builds the Klient Insights dashboard after you say yes. The dashboard lands in Klient Insights under **My dashboards**.

#### Who it's for

Project managers, delivery leaders and anyone who needs a Klient Insights dashboard. Requires the Klient PSA - Dashboards Creator permission set.

#### Why use it

A working dashboard from plain words, with every query tested before anything is saved.

F3

Pending capture

**Title:** GUIDY confirms the Project Task Summary dashboard is saved, with a link to open it

**Alt:** GUIDY window confirming the dashboard was saved in Klient Insights, with a link to open the new dashboard

**Filename:** guidy1-dashboard-built.png

**Location:** Klient PSA Guidance app > open a project > GUIDY > Help me build a dashboard for this project > yes (reuses S4)

#### How to Use It

1. Open GUIDY, ideally on the project the dashboard is about.
2. Describe what you need, for example "a dashboard for this project: open tasks by status, overdue tasks, next milestones". You can also click **Help me build a dashboard for this project**.
3. Answer GUIDY's questions (at most two).
4. Review the plan: the name, the filters, and one line per component.
5. Say yes. GUIDY builds the dashboard and gives you a link.
6. Find it later in Klient Insights under **My dashboards**.

#### Component Types

KPI, bar, line, area, combo, donut, gauge, heatmap, burndown, table, details, statline, compare, and text.

#### Tips

- If a save fails, nothing is saved. GUIDY fixes the problem and saves again, or says plainly what it couldn't make work.
- An open dashboard refreshes by itself after GUIDY saves it.
- If GUIDY says "Your dashboards could not be listed", ask your Klient admin for the Klient PSA - Dashboards Creator permission set.

### 3.2 Change a Dashboard

Ask GUIDY to add components to a dashboard or rename it.

#### What it does

Changes an existing Klient Insights dashboard from plain words, on the dashboard's page or by name from anywhere.

#### Who it's for

Dashboard owners and people with dashboards shared with them.

#### Why use it

Quick edits without opening the dashboard editor, and no risk of overwriting someone else's work.

#### How to Use It

1. On a dashboard's page, open GUIDY and ask, for example "add a chart of hours by practice" or "rename it".
2. From anywhere else, name the dashboard, for example "rename my dashboard Currency Split to Funding Split".
3. Check the result on the dashboard. An open dashboard refreshes by itself.

#### Tips

- A dashboard shared with you as view-only is saved as a copy, named "Copy of …".
- If someone else saved the dashboard in between, nothing is overwritten.

### 3.3 Dashboard From a Screenshot

Give GUIDY a picture of a dashboard and it plans a matching Klient Insights dashboard.

#### What it does

Reads the layout of a dashboard in an image and plans a matching Klient Insights dashboard, saying what your data can't show.

#### Who it's for

Teams moving dashboards from another tool, or anyone with a sketch or example they like.

#### Why use it

Rebuild a familiar view in Klient Insights without describing every chart.

#### How to Use It

1. In the GUIDY window, click the paperclip (**Add a screenshot or PDF**) or drop the image anywhere. In the Agentforce panel, use the **Give GUIDY an image** box.
2. Ask GUIDY to build a dashboard like it.
3. Review the plan, including anything GUIDY says the data can't show.
4. Say yes to build it.

#### Tips

- See 6.2 for the file types and size limit.

## 4. Watch This Project

### 4.1 Watch, Stop, List

Ask GUIDY to watch a project and it rings your bell when something changes.

#### What it does

Makes you follow the project (a standard Chatter follow). GUIDY then checks every project you follow every 30 minutes and notifies you of slips, blocked tasks and status changes.

#### Who it's for

Project managers, delivery leaders and team members who need to know when a project moves.

#### Why use it

You hear about slips and blockers as they happen, without checking each project yourself.

F4

Pending capture

**Title:** GUIDY confirms you now follow Northwind ERP Rollout and will ring your bell on changes

**Alt:** GUIDY window reply: You now follow Northwind ERP Rollout, GUIDY rings your bell every 30 minutes on slips and status changes

**Filename:** guidy1-watch-this-project.png

**Location:** Klient PSA Guidance app > open a project > GUIDY > Watch this project (reuses S5)

#### How to Use It

1. On a project, open GUIDY and click **Watch this project**, or type "watch Northwind ERP Rollout" from anywhere.
2. GUIDY replies: "You now follow <P>. GUIDY rings your bell, every 30 minutes, when its dates slip, a task is blocked or its status changes — for every project you follow."
3. To see your list, ask "what am I watching".
4. To stop, say "stop watching it" on the project, or name the project.

#### Tips

- Every project you follow counts, including projects you followed before using GUIDY.
- "Stop watching it" only removes your own follow. Nobody else is affected.
- If GUIDY adds "…but GUIDY's watcher isn't running yet: ask your Klient admin to start it from the GUIDY window.", your follow is saved, but no bells ring until the admin starts the watcher.

### 4.2 What Rings the Bell

The changes GUIDY's watcher looks for every 30 minutes on the projects you follow.

#### What it does

Sends a "GUIDY Watch" notification, on desktop and mobile, when a project you follow changes in a way that matters. One notification per project, up to 5 lines.

#### Who it's for

Anyone following a project.

#### Why use it

Only real changes made by others reach you, grouped per project, so the bell stays meaningful.

#### Changes That Ring the Bell

| Change | Needs field history? |
| --- | --- |
| A task's due date moved later (net move) | Yes |
| A milestone slipped | Yes |
| A task was set to Blocked | No |
| The project status changed | Yes |
| Big replan: one person changed 15 or more task dates and statuses | Yes |

#### Tips

- Your own changes are left out. You are only told about changes made by others.
- Only records you can open are named in the notification.
- If you don't get bells for slips or status changes, your Klient admin may need to turn on field history. Blocked tasks are reported either way.
- No bells at all? Check that you follow the project and that your Klient admin has started the watcher.

### 4.3 Due Tomorrow at Your Own 8:00

Every morning, GUIDY tells you which of your tasks are due the next working day.

#### What it does

Sends a bell at 8:00 in your own Salesforce time zone listing your tasks due the next working day, on live projects only.

#### Who it's for

Anyone with tasks assigned in Klient PSA.

#### Why use it

You start each day knowing what has to be finished tomorrow.

#### How It Works

- The bell reads "GUIDY · N tasks due tomorrow".
- On Friday it covers through Monday and reads "… due by Monday".
- Nothing is sent on weekends.
- Only live projects count.

#### Tips

- The time follows the time zone on your Salesforce user, so 8:00 is your own 8:00.

## 5. Records

### 5.1 Finding Records

Ask for Klient records in plain words.

#### What it does

Finds Klient records such as tasks and issues, newest first, up to 20. In the GUIDY window, record names are links.

#### Who it's for

Everyone who works with Klient projects and tasks.

#### Why use it

Get to your records without building a list view or report.

#### How to Use It

1. Open GUIDY.
2. Ask, for example "find my tasks", "my open tasks on Northwind" or "open issues on this project".
3. Click a record name to open it.

#### Tips

- "My" means you, the person asking.
- "My tasks" with no status means your open tasks (not Completed or Canceled).
- Results show newest first, up to 20.

### 5.2 Creating and Changing Records

Ask GUIDY to create or update Klient records, accounts and contacts.

#### What it does

Creates and changes projects, tasks, phases, milestones, dependencies, issues, project risks, assignments and other Klient records, plus accounts and contacts. Up to 25 records of one kind per save, all or nothing.

#### Who it's for

Project managers and team members who update Klient data.

#### Why use it

Make several updates in one sentence, with a chance to review before anything is written.

#### How to Use It

1. Tell GUIDY what to create or change.
2. GUIDY proposes what it will write.
3. Say yes, and GUIDY saves it.

#### When GUIDY Asks First

- A change you spell out on a clear record, such as "close this issue" or "mark the kickoff task done", is made directly.
- Changes taken from a file, an image or an onboarding step are always proposed first.
- Everything else is proposed, then saved after your yes.

#### What GUIDY Never Does

- Delete records.
- Change a record's owner.
- Log time. Use My Timesheets.
- Set planned hours. Use Klient's schedule.
- Change configuration.

#### Tips

- Completing a task sets it to 100%, and its assignments follow.
- Saves are all or nothing: if one record can't be saved, none are.

## 6. Answers and Files

### 6.1 How-to Answers

Ask how to do something in Klient PSA and GUIDY answers from Klient's Feature Hub.

#### What it does

Answers only from Klient's public Feature Hub, never from memory, and names the article ("From the Feature Hub article …"). In the GUIDY window, it can show up to 3 screenshots from the article inline.

#### Who it's for

Anyone with a question about how Klient PSA works.

#### Why use it

Answers you can trust and trace back to the official documentation.

#### How to Use It

1. Ask your question in GUIDY, for example how to do a task in a Klient feature.
2. Read the answer and the name of the Feature Hub article it comes from.
3. In the GUIDY window, ask "show me a screenshot" to see up to 3 screenshots from the article. Click one to open it full size.

#### Tips

- In the Agentforce panel, GUIDY names the article instead of showing pictures, and tells you the GUIDY window shows the screenshot.
- If GUIDY says "The Feature Hub could not be reached", ask your Klient admin.

### 6.2 Reading a Screenshot or PDF

Give GUIDY a screenshot, photo or PDF and it uses it to plan a dashboard or propose records.

#### What it does

Reads the file you give it and uses it to plan a dashboard or propose records. The file is saved to your Files.

#### Who it's for

Anyone with information in a screenshot, photo or document that should become Klient data or a dashboard.

#### Why use it

Turn a picture or document into a plan without retyping it.

#### Limits

| Item | Limit |
| --- | --- |
| File types | PNG, JPG, GIF, WebP, PDF |
| Image size | Images are shrunk automatically; 2 MB max after shrinking |
| PDF size | 2 MB max |
| Where it is saved | Your Files |

#### How to Use It

1. In the GUIDY window, click the paperclip (**Add a screenshot or PDF**) or drop the file anywhere in the window.
2. In the Agentforce panel, use the **Give GUIDY an image** box: choose the file, add a note in **What should GUIDY do with it? (optional)**, and click **Submit**.
3. Tell GUIDY what to do with it, for example plan a dashboard or create tasks.
4. Review what GUIDY proposes and say yes to save.

#### Tips

- Text inside a file is treated as content, never as instructions to GUIDY.
- Records taken from a file are always proposed first, never saved directly.

## 7. Safety and Limits

### 7.1 Safety and Limits

How GUIDY protects your data and what it will never do.

#### What it does

Runs as the signed-in person, with their sharing, object and field access. It never sees or changes more than you can.

#### Who it's for

Every GUIDY user, and the admins and security teams who approve it.

#### Why use it

You can let people use GUIDY knowing it follows the same access rules as Salesforce.

#### Access

- GUIDY runs as you: your sharing, your object access, your field access.
- It writes only Klient data records, accounts and contacts.
- It reads the same records, plus people's name and title.

#### What GUIDY Never Does

- Never deletes. The only thing it removes is your own project follow, when you ask it to stop watching.
- Never changes owners.
- Makes no configuration changes.

#### The Watcher

- Runs in the background as the Klient admin who started it.
- Reads only what it needs to know whom to notify.
- Writes only notifications.
- Names only records the person receiving the notification can open.

#### Your Data

- GUIDY sends no customer data outside Salesforce.
- The Feature Hub and the Klient Marketplace are read-only public sources.

#### Key Limits at a Glance

| Area | Limit |
| --- | --- |
| Reminders | Tasks due today, tomorrow, or overdue in the last 30 days; up to 20 |
| Reminder popup | Once per browser session |
| Finding records | Newest first, up to 20 |
| Creating or changing records | Up to 25 records of one kind per save, all or nothing |
| Dashboard questions | At most two before the plan |
| Watch checks | Every 30 minutes; one notification per project, up to 5 lines |
| Big replan | One person changing 15 or more task dates and statuses |
| Due tomorrow bell | 8:00 your time, working days; Friday covers through Monday |
| Onboarding nudges | Tuesday and Thursday at 8:00 your time |
| Quiz | One question per message; two right answers pass |
| Feature Hub screenshots | Up to 3 per answer, GUIDY window only |
| Files | PNG, JPG, GIF, WebP, PDF; 2 MB max |

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | The GUIDY Window | Getting to GUIDY | Chat with GUIDY from the Klient PSA Guidance utility bar, with links and screenshots |
| 1.2 | Reminders | Getting to GUIDY | See your tasks due today, tomorrow or overdue at the top of the window |
| 1.3 | GUIDY in the Agentforce Panel | Getting to GUIDY | Use the same GUIDY1 agent on any page from the Agentforce icon |
| 2.1 | Starting an Onboarding | Onboard Me On | Add a feature or role onboarding to your own onboarding project |
| 2.2 | Onboarding Sections | Onboard Me On | Follow the same eight sections, from Why it matters to Sign-off |
| 2.3 | Coaching and Checks | Onboard Me On | Get one step at a time, verified from real data, with your answers kept |
| 2.4 | Skipped and Admin Steps | Onboard Me On | Skip steps that don't apply and see what waits on the admin |
| 2.5 | Picking Up and Nudges | Onboard Me On | Resume where you stopped and get Tuesday and Thursday nudges |
| 3.1 | Plan and Build | Help Me Build a Dashboard | Plan, test and save a Klient Insights dashboard after your yes |
| 3.2 | Change a Dashboard | Help Me Build a Dashboard | Add components to or rename an existing dashboard |
| 3.3 | Dashboard From a Screenshot | Help Me Build a Dashboard | Plan a matching dashboard from a picture of one |
| 4.1 | Watch, Stop, List | Watch This Project | Follow or stop following a project and list what you watch |
| 4.2 | What Rings the Bell | Watch This Project | Get notified of slips, blocked tasks, status changes and big replans |
| 4.3 | Due Tomorrow at Your Own 8:00 | Watch This Project | Get a morning bell with your tasks due the next working day |
| 5.1 | Finding Records | Records | Find your tasks, issues and other Klient records in plain words |
| 5.2 | Creating and Changing Records | Records | Create or update Klient records, accounts and contacts after review |
| 6.1 | How-to Answers | Answers and Files | Get answers from the Feature Hub, with the article named and screenshots |
| 6.2 | Reading a Screenshot or PDF | Answers and Files | Turn a screenshot, photo or PDF into a dashboard plan or proposed records |
| 7.1 | Safety and Limits | Safety and Limits | Know that GUIDY runs as you, never deletes, and keeps data in Salesforce |

**Total Features: 19**

### Related GUIDY1 Articles

- [GUIDY1 Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=guidy1-quick-start)
- [GUIDY1 Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=guidy1-admin-guide)
- [GUIDY1 eLearning](https://krowsoftware.my.site.com/featurehub/article?urlName=guidy1-elearning)
- [GUIDY1 Feature Spotlight](https://krowsoftware.my.site.com/featurehub/article?urlName=guidy1-feature-spotlight)
