---
title: "TIMEY1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATYbKAO"
keywords: "Salesforce Timesheet, AI Timesheet Assistant"
---

# TIMEY1 - Quick Start Guide

> Get started with Timey, the AI timesheet assistant in Klient PSA: fill your week, change rows in your own words, log meetings, teach it your habits, create and update projects and tasks, and submit for approval — all fro

*Quick Start Guide · [TIMEY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATYbKAO)*

---

Quick Start Guide

# TIMEY1

TIMEY1 is your AI timesheet assistant inside Klient PSA. Chat with it to fill, review, and submit your timesheet in minutes. This guide walks you through filling your week, changing rows in your own words, logging meetings, fixing a single day, teaching TIMEY1 your habits, creating and updating the project work behind it, and submitting for approval.

### In This Guide

- [1. Getting Started](#getting-started)
- [2. Fill and Confirm Your Week](#fill-week)
- [3. Log Meetings from Your Calendar](#log-meetings)
- [4. Log or Fix a Single Entry](#log-entry)
- [5. Check Your Hours and Submit](#check-submit)
- [6. Teach TIMEY1 Your Habits](#your-habits)
- [7. Create and Update Project Work](#project-work)
- [8. Use TIMEY1 from Slack](#slack)
- [9. Quick Reference](#quick-reference)
- [10. Troubleshooting](#troubleshooting)

---

## 1. Getting Started

### Open TIMEY1

1. Open Klient PSA from the **App Launcher** (grid icon)
2. Find the **TIMEY1** chat where your administrator placed it — on your Home page, in the utility bar at the bottom of the screen, on its own app page, or on a Project or Timesheet record
3. Click to open the chat and start typing

TIMEY1 greets you with five starter buttons — **Fill my timesheet**, **How much have I logged?**, **Submit my timesheet**, **What's pending?**, and **What do you remember?** Click one, or type your own request. It works on the **current week** unless you name a different one.

**Write in English or French.** TIMEY1 detects the language of each message and replies in the same one, including relative days like *yesterday* and *hier*.

![TIMEY1 chat welcome screen in Klient PSA showing the agent icon, tagline and five starter buttons: Fill my timesheet, How much have I logged?, Submit my timesheet, What's pending? and What do you remember?, above the message box](https://klient.com/wp-content/uploads/2026/10/timey1-welcome-screen-five-starter-buttons.png)

## 2. Fill and Confirm Your Week

### Fill Your Week

1. Open the TIMEY1 chat
2. Click **Fill my timesheet**, or type it in your own words, such as **lets fill it for this week** (you can also say **fill today** or **fill last week**)
3. Review the preview TIMEY1 builds. It shows one row per project and task, with hours spread across the days of the week, a pre-filled note, and a **Source** column telling you where each row came from:

  - **Logged** — time you already saved earlier in the week
  - **Scheduled** — planned hours from your Klient PSA task assignment schedule
  - **Calendar** — meetings from your connected Google or Outlook calendar

**Nothing is saved yet**, and the total shows how much is new versus already logged. Meetings TIMEY1 could not match appear as numbered **⚠️ Not matched** rows in the same table and are left out of the total. Tell TIMEY1 which task each one goes on before you save, for example **put the design sync on Unplanned Meetings**. Scrolled away from the draft? Say **show in table** to see it again.

**If a calendar meeting overlaps hours you already logged on the same day**, TIMEY1 lists each clash and asks how to handle it — **keep** what is there, **replace** it with the calendar hours, or **add** them together. The default is **add**, so say "keep" or "replace" if that is not what you want.

![TIMEY1 chat showing a Fill my timesheet draft for the week of 30 Nov with three scheduled Northwind - CRM Rollout rows, a Daily Scrum calendar row, one Not matched meeting, a plain-English hint such as make Monday 3h on Data Migration, and the lines Hours by your rules and Skipped by your rules](https://klient.com/wp-content/uploads/2026/10/timey1-fill-my-timesheet-week-draft-rules.png)

### Adjust and Confirm

Say what to change the way you would say it to a colleague. Name a row by what is on it (the project, task, note or meeting), or by its number. Name the day by its weekday or date, or say **every day** or **both**:

1. Change any row in your own words. For example:

  - **make Monday 3 hours on GlobalMedia**
  - **drop the lunch row**, or **remove 8** to remove row 8
  - **make daily scrum 0.3 every day**
  - **move the standup to Reporting & Scheduling**
  - **add 'client call' as the note on Tuesday's Acme line**
  - **copy Monday to Wed and Thu**, or **Tue to Fri 2h**

2. A single clear change is made at once, and the reply says exactly what changed, with the value before and after.
3. You can put several changes in one message, for example **remove 8 and make daily scrum 0.3 every day. make row 4 1h for Monday**. TIMEY1 answers with one plan, *Here's what I'll do. Nothing is changed yet:*, with each change numbered. Reply **yes** for all of it, **no** for none, or pick: **only 1**, **all but 2**. A part TIMEY1 cannot place is listed as *Not done:* with the reason, and the rest goes ahead.
4. If more than one row fits what you said, TIMEY1 asks **Which one?** and lists them. If your words do not say which day, it names the days the row has hours on and asks you to say the day, or **both** or **all**. If a value is missing, it asks. It never guesses.
5. When the preview looks right, type **yes**, **confirm**, or **save it** to save your entries
6. Changed your mind? Type **cancel** and nothing is saved

**Draft rows and saved rows.** New rows in the draft change in the draft and wait for your yes. Rows marked **Logged** are already on your timesheet: change their hours, note or billable and TIMEY1 does it as asked and saves it in the background. The reply lists each change with *(saving)* and says your timesheet shows it in a minute. Removing or moving a saved row is shown to you first and happens only after you say **yes**.

**Undo.** Say **undo** to take back the last change TIMEY1 made to your rows, up to 30 minutes later. It goes back one step, and it covers lines already saved too: several saved lines are put back in the background and listed with *(saving)*. A line you changed again since is left alone, and TIMEY1 names it. Removing or moving a saved line cannot be undone, and TIMEY1 says so.

A full week saves in the background, so you can keep working. You get a Salesforce notification when it finishes.

## 3. Log Meetings from Your Calendar

### Turn Meetings into Time Entries

1. Type **show my meetings this week** or **show my meetings for today**. TIMEY1 lists each meeting with its day, time, duration, and which calendar it came from, and flags anything already on your timesheet.
2. Type **log my meetings** to log them. TIMEY1 matches each meeting to a project and task, fills the note from the meeting subject, and shows you a preview first.
3. Type **yes** to save.

**Step 1 is required, not just helpful.** TIMEY1 logs the meetings it last showed you, and only for about five minutes afterwards. Ask it to log them without that, or come back to it later, and it replies *No calendar events found. Please run "Show my meetings" first.* — ask for your meetings again and repeat the request.

Personal events are skipped and nothing is logged twice. **Correct a wrong match once and TIMEY1 learns it**, suggesting that project for the same meeting next time. The learned match follows your current sprint rather than one that has ended.

## 4. Log or Fix a Single Entry

### Log Time on One Day

1. Type something like **log 2h on [Project] yesterday**. Hours work in any common format — **3h**, **3.5**, **:45**, **1:30**, and **1,5** are all understood exactly as you type them.
2. If the project has more than one task you are assigned to, TIMEY1 asks which one you mean. Reply with the task name.
3. If your organisation requires a note, TIMEY1 asks for one. Whatever you send next is saved as the note, word for word.

**Name the day the way you would say it** — **Monday 28 Sep**, **last week** — and TIMEY1's reply names the real date the time goes on, so you can check it.

**By default TIMEY1 replaces the hours on that day.** To add to what is already there, include a word like **add**, **more**, or **also log** — for example **add 1h to Acme on Tuesday**.

If you mistype a task name, TIMEY1 suggests the closest match, preferring the project that runs on the date of the entry.

### Log Several Entries in One Message

1. Put them all in one message, for example **log 15 mins today on Tabaah > T1 and 30 mins on Lynx > Release Notes**
2. TIMEY1 lists the entries under *Here's the time I'll log. Nothing is saved yet*
3. If your organisation requires a note, TIMEY1 asks for each one in turn. Reply with the note, or say **skip** to leave that entry out. A reply counts as a note only right after TIMEY1 asked for one
4. Reply **yes** to log them all, **no** for none, or pick: **only 1**, **all but 2**

### Fix or Remove an Entry

1. Ask **How much have I logged?** or **show my timesheet** to see your week. Rows are numbered the same way as in a draft.
2. Say what to change, the same way you change a draft — **make Tuesday 3.25 hours on Acme**, or **add the note 'client call' on Monday**. Hours, notes and billable are changed as asked and saved in the background: the reply shows the before and after with *(saving)*, and your timesheet shows the change in a minute. Say **undo** to take it back.
3. To clear one day, set it to zero, for example **make Tuesday 0h on Acme**. A day is never deleted on its own: removing a day sets its hours to 0.
4. To remove a whole row, say **remove 3** (its row number) or **drop the Acme row**. TIMEY1 shows you the saved row first; say **yes** to remove it. This cannot be undone

Rows on a submitted week are locked. Time you log on a week already submitted is added as a new line next to the submitted one, as on the manual timesheet. Approved rows cannot be changed.

## 5. Check Your Hours and Submit

### Ask About Your Time

These questions change nothing — they only report back:

- **How much have I logged?** — your week, row by row, with the total
- **What's my utilization this month?** — billable versus non-billable against target, by project
- **Which timesheets am I missing?** — weeks with missing or unsubmitted time
- **What should I be working on?** — overdue, not yet logged, already logged

### Submit for Approval

1. Type **Submit my timesheet**, **submit it** or **submit this timesheet**, or name the week: **submit last week**
2. With no week named, TIMEY1 submits the week the chat is about: the week it last showed you, drafted or saved. If that is not clear, it asks *Which week should I submit: this week or last week?*
3. That request is your go-ahead: TIMEY1 submits the week in the same reply and tells you how many rows and hours went for approval
4. Want to check the week first? Add **preview first** — TIMEY1 shows the week and submits only after you say **yesA draft you have not saved is not submitted.** TIMEY1 tells you the draft for that week is not saved yet and asks you to say **save** first, then submit.

TIMEY1 submits the whole week, never single rows, and blocks a week already submitted or approved. If a week was rejected it reports the approver's comment. Approval routing is your normal Klient PSA workflow, unchanged.

## 6. Teach TIMEY1 Your Habits

### Save a Personal Rule

Tell TIMEY1 the habits it should follow every time, and you stop correcting the same rows each week.

1. Ask for a rule in your own words. Say the rule on its own, such as **always skip meetings whose title contains webinar** or **never log anything on Fridays**, or ask for one: **make it a rule**, **remember it**, **from now on**, **save that as a rule**
2. TIMEY1 shows the rule as it will save it and what it does. Several rules are numbered
3. Say **yes** to save, **no** to leave it, or pick some, such as **only 1** or **all but 2**. Nothing is saved until you confirm

**A rule is saved only when you ask for one.** Words like **always** or **usually** in a change to your open draft change that draft. TIMEY1 then offers the rule, asking whether you want the same for every week too: say **make it a rule** to save it. A message with row changes and a rule together gets one plan, and the rule you asked for is saved with that plan's yes. If TIMEY1 took a message the wrong way, say **no rule, timesheet** or **I meant my rules** and it redoes that message the way you meant it.

Your rules apply whenever TIMEY1 fills your week, logs your meetings, logs time or suggests work, and the reply says what a rule did — for example *Skipped by your rules: Gym (Mon, Wed)*. When you save, rules are checked again for the rows you did not place yourself; a row you put on a task by hand stays there. A rounding rule such as **round time to 15 minutes** applies to all your time, not to one task or meeting, and TIMEY1 says so.

### See, Change or Remove Your Rules

- Click **What do you remember?** to list your saved rules, numbered
- Ask **What rules can I set?** for examples
- Change or remove a rule by asking — **forget the gym rule**, **remove 3**, **change 5 to Sundays**. TIMEY1 shows the change and waits for your yes

Your rules are private to you, kept in your own private Salesforce File named **TIMEY Preferences - <name> (<Id>)**. They can only narrow what TIMEY1 does: a rule that goes against your organisation's timesheet settings or your administrator's instructions is refused, with the reason. Ask **What are the admin rules?** to see what applies. Rules are written in English for now.

![TIMEY1 chat answering What do you remember? with a numbered list of thirteen saved personal rules, such as Fill each workday to 8 hours, Skip all-day meetings and Skip meetings whose title contains lunch](https://klient.com/wp-content/uploads/2026/10/timey1-personal-rules-what-do-you-remember.png)

## 7. Create and Update Project Work

### Create a Project or Task

If the work you need to log time against does not exist yet, you can create it in the same conversation.

1. Type **create a project called [name]**, or name the client too — **set up a project called Onboarding for Acme Corp**
2. Add tasks in the same message and they are all created together — **create a project Rouge Phase 2 with 2 tasks: Discovery; Build**
3. Add a task to a project that already exists — **add a task called API Integration to project Rouge**, optionally with a due date and an assignee

A project you create this way puts you on the project team, so you can book time to it straight away. TIMEY1 replies with a link to the new record.

Klient PSA requires a role on a project assignment. TIMEY1 uses the role you name, or the one on your own resource record. If neither can be worked out, the project is still created but nobody is added to the team — TIMEY1 tells you so at the time, rather than leaving you to discover it when you try to log time.

### Update a Project or Task

Change any field by the name you see on the record page — your organisation's own custom fields included.

1. Type **mark project Apollo as complete**, or **change the due date on task Design Homepage to next Friday**
2. Change several things at once — **on task Backend Development set estimated hours to 20 and the due date to 2026-02-15**
3. Refer to a task by its position in a list TIMEY1 just showed you — **change the status of the 4th task to in progress**

If more than one project or task matches the name, or a value is not valid for that field, TIMEY1 shows you the options and asks rather than guessing. Opened from a Project or Task record page, **"this project"** and **"this task"** mean the record you are looking at.

**Some fields are Klient PSA's to decide, and TIMEY1 tells you what the record ended up with** rather than repeating back what you asked for. Clear a due date and Klient PSA puts one straight back; set a due date earlier than the task's start date and it is moved to the start date; ask for a task to be billable on a project that is not billable and it stays non-billable. In each case TIMEY1 names the value the task actually holds and says the change did not take.

### Estimated Hours or Time Worked

Right after TIMEY1 creates or changes a project or task, hours you mention without words like **log**, **worked**, **today** or **a day** could mean either. TIMEY1 asks *Do you mean estimated hours on these tasks, or time you worked?* and offers **Estimate** and **Log time**. Nothing is saved until you choose.

To set a task's **Estimated Hours** directly, say **estimate 8h on US12**. To log time, say **log 2h on US12 today**.

## 8. Use TIMEY1 from Slack

### Log and Check Time Without Leaving Slack

1. In Slack, message the TIMEY1 Agentforce app the same way you would in Klient PSA — *log 3h on Rouge Phase 2 yesterday*, or *how much have I logged this week?*
2. TIMEY1 replies in the same Slack thread, with the same preview-then-confirm step: reply **yes** to save, **cancel** to discard.
3. Contact your admin if TIMEY1 is not yet available in your Slack workspace.

**Two differences from the chat in Klient PSA.** Record names come back as plain text rather than clickable links, deliberately — opening a Salesforce link from Slack sends you through a browser login and interrupts what you were doing. And because Slack has no page context, TIMEY1 cannot resolve **"this project"** or **"this task"** there; name the record instead.

**Drafts work the same way.** Changing rows in your own words, plans with one yes, undo and your personal rules work in Slack as they do in Klient PSA. Meetings TIMEY1 could not match are numbered rows of the fill table, so you place them the same way before you save. Replies in Slack come as plain text.

The week your request lands in is worked out the same way in both: from your org's configured start day rather than assuming Monday.

## 9. Quick Reference

| Action | How |
| --- | --- |
| Fill your week | Type **Fill my timesheet** (or **fill today** / **fill last week**) |
| See the open draft again | Type **show in table** |
| Change a row | Say it — **make Monday 3 hours on GlobalMedia**, **drop the lunch row**, or **move the standup to Reporting & Scheduling** |
| Make several changes | Say them in one message, then reply **yes**, **no**, **only 1** or **all but 2** to the plan |
| Undo a row change | Type **undo** (the last change, within 30 minutes, saved lines included) |
| Save your entries | Type **yes**, **confirm**, or **save it** |
| Discard a draft | Type **cancel** |
| See your meetings | Type **show my meetings this week** |
| Log meetings | Show your meetings first, then type **log my meetings** or **log today's meetings** |
| Quick manual entry | Type **log 2h on [Project] yesterday** |
| Log several entries | Type **log 15 mins today on [Project] > [Task] and 30 mins on [Project] > [Task]**, answer each note, then **yes** |
| Clear one day | Type **make Tuesday 0h on [Project]** |
| Remove a row | Type **remove 3** or **drop the [Project] row**, then **yes** when TIMEY1 shows the saved row |
| Check your hours | Type **How much have I logged?** |
| Check utilization | Type **What's my utilization this month?** |
| Find missing weeks | Type **Which timesheets am I missing?** or **What's pending?** |
| Submit for approval | Type **Submit my timesheet** — the week the chat is about is submitted in one step, or TIMEY1 asks which week (add **preview first** to check it before it goes) |
| Save a personal rule | Say it as a rule — **from now on, skip my lunch meetings**, or **make it a rule** after a change — then **yes** |
| See or remove your rules | Click **What do you remember?**, then **forget the gym rule** or **remove 3** |
| Create a project | Type **create a project called [name]** |
| Create a task | Type **add a task called [name] to project [project]** |
| Update a project or task | Type **mark project [name] as complete** |
| Set estimated hours | Type **estimate 8h on [task]** |
| Start a fresh conversation | Click **Clear History** (this also discards any unsaved draft) |

## 10. Troubleshooting

### Common Issues

#### Issue: My calendar meetings aren't showing up in the draft

**Cause:** TIMEY1 reads from the Google or Outlook calendar you connected to Klient PSA, and that connection may not be set up yet.

**Solution:**

1. Confirm your Google or Outlook calendar is connected from your Klient PSA timesheet
2. Type **show my meetings this week** to check what TIMEY1 can see
3. If it still returns nothing, ask your administrator to verify the org's calendar setup

#### Issue: A row went to the wrong project

**Cause:** TIMEY1 made its best match, and it can be corrected before you save.

**Solution:**

1. Tell TIMEY1 where it goes — **move the standup to [Task]** — to reassign the row. Moving a row never renames the task or project itself
2. Review the updated preview, then type **yes** to save
3. TIMEY1 remembers the correction and will suggest that project next time

#### Issue: My draft disappeared before I confirmed it

**Cause:** An in-chat draft is held for 30 minutes from your last change while you review it. If you leave it longer, or click Clear History, it is discarded.

**Solution:**

1. Run the draft again — type **Fill my timesheet**
2. Confirm it while you are still in the conversation

#### Issue: A meeting, day or project I expected is missing from my draft

**Cause:** One of your personal rules may have left it out. The reply names what your rules skipped.

**Solution:**

1. Click **What do you remember?** to see your saved rules
2. Remove or change the rule by asking — for example **forget the lunch rule** — and say **yes**

#### Issue: I said "always" but no rule was saved

**Cause:** A rule is saved only when you ask for one. Words like **always** or **usually** in a change to your open draft change that draft, and TIMEY1 offers the rule instead of saving it.

**Solution:**

1. Say **make it a rule**
2. Check the rule TIMEY1 shows and say **yes**

#### Issue: TIMEY1 says it couldn't confirm a change, or a line was not saved

**Cause:** TIMEY1 only tells you what actually happened. If a save, submit, undo or rule cannot be confirmed, it says so instead of reporting it as done. A line the timesheet refuses to save is reported as not saved, with the reason.

**Solution:**

1. Read the reason in the reply and fix what it names, for example a missing note or a locked week
2. Ask **show my timesheet** to see what is saved, then repeat the change

#### Issue: TIMEY1 says my administrator's instructions exclude a project

**Cause:** Your administrator has set rules that keep TIMEY1 away from certain projects. This is a configuration choice, not a fault, and not something you can change from the chat.

**Solution:**

- Log that time in Klient PSA directly, or ask your Klient administrator to update the agent instructions
- Hours you already logged on that project are still reported in full — your totals and utilization stay correct
- You can still remove an entry on that project, and still submit a week that contains one

#### Issue: Every action says I don't have permission

**Cause:** Your user is missing the TIMEY Agent Permissions permission set, or it was assigned without your normal Klient PSA access.

**Solution:**

1. Ask your Salesforce administrator to confirm you have **TIMEY Agent Permissions** assigned *alongside* your usual Klient PSA permission sets
