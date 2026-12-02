---
title: "Quick Time Entry Component - eLearning"
type: "eLearning"
feature: "Quick Time Entry Component"
category: "Time & Expense"
published: "2026-10-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PdVKAU"
keywords: "quick time entry, elearning, training, course, time tracking, timer, Klient PSA"
---

# Quick Time Entry Component - eLearning

> Interactive course on Quick Time Entry: the entry form and field sets, the built-in timer with pause and resume, managing a task's time from the Time tab, placement and typeahead options, and the five business rules that

*eLearning · [Quick Time Entry Component](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PdVKAU)*

---

Quick Time Entry is the fastest way to record time in Klient PSA. It is a compact form you can drop almost anywhere — the home page, the utility bar, a task record — plus a built-in stopwatch for timing work as it happens rather than reconstructing it on Friday.

It also enforces the rules that keep time data clean, which is why it sometimes refuses to let you pick a project. This course covers both halves.

## In this course you'll learn

- What each field on the form is for
- How the timer works, including why Play is sometimes greyed out
- How to manage a task's time entries from the Time tab
- Where the component can be placed, and how search behaves
- The five rules that stop you logging time — and what each one means

## The Form

The widget is short by design. Most entries are three fields and a save.

![The Quick Time Entry component showing its Account, Project, Task, Role, Billable, Hours, Date, Notes and Milestone fields alongside the built-in timer.](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-widget-all-fields.png)

- **Account** and **Project** — narrow to the work. Project is the field the business rules police.
- **Task** — the specific work item.
- **Milestone** — where your organization tracks time against milestones.
- **Role** — the role you are billing under.
- **Billable** — a checkbox, and worth a deliberate glance rather than a habit. It is what decides whether this time reaches an invoice.
- **Hours** and **Date** — how much, and when.
- **Notes** — context, which becomes valuable the moment a client questions a line on a bill.

Your organization can add its own fields through the **Timesheet Detail Fieldset (Krow__Timesheet_Detail_Fieldset)** field set on the **Timesheet Detail (Krow__Timesheet_Detail__c)** object, the same one My Timesheets uses, so if your form has more on it than a colleague's in another org, that is why.

## The Built-In Timer

Rather than estimating afterwards, you can time the work as you do it. The timer displays elapsed time as it runs, in hours, minutes and seconds.

![The Quick Time Entry timer running, showing elapsed time in HH:MM:SS with Play, Pause and Stop buttons.](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-timer-running.png)

#### Why Play is sometimes disabled

The **Play** button stays disabled until you have selected a **Project** — and a **Task** too, if your settings require one.

That is deliberate. A running timer with nowhere to put the result is worse than no timer, so the component makes you choose the destination before it starts counting.

#### Pause and resume

**Pause** stops the clock; **Resume** picks it up from where it left off. Paused time is excluded, so the total reflects actual work rather than wall-clock elapsed time.

This is what makes the timer usable in a real day full of interruptions.

#### Stop and save

Stopping converts the elapsed time into a time entry against the project and task you chose at the start.

#### It survives navigation

Timer state persists, so moving around Salesforce does not silently lose a running timer. Combined with the utility bar placement, that makes it practical to leave running all morning.

## Managing a Task's Time

On a task's **Time** tab you get the full picture rather than a single entry form.

### The table

Every time entry for the task is listed. **Click any column header** — Date, Resource, Role, Hours or Notes — to sort ascending or descending. Sorting by Hours is the quickest way to spot an entry that looks wrong; sorting by Date finds the most recent.

![The Task Side Panel Time tab showing a table of time entries with Date, Resource, Role, Hours and Notes columns.](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-f5-time-entry-table-scaled.png)

### Adding and editing

![The Add or Edit time entry modal on the Task Side Panel, with form fields for Hours, Date, Resource, Role and Notes.](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-f6-add-edit-time-entry.png)

**Add New Time** opens a modal with Hours, Date, Resource, Role, Billable and Notes. Editing an existing entry opens the same modal with the current values pre-filled, so you are correcting rather than retyping. Entries can also be deleted.

### The summaries that matter

Beneath the table, the tab totals the task several ways:

- **Scheduled vs Logged** — the headline comparison: was this task as big as we thought?
- **By Resource** — who has spent the time.
- **By Role** — what mix of roles delivered it, which is where margin problems show up.
- **Task Estimated Hours** and **Total Time** — the baseline and the actual.

Reading By Role against Scheduled vs Logged is the fast way to see whether a task ran over because it took longer, or because more expensive people did it.

## Where It Lives, and How Search Behaves

The component can be placed in four places, and the right one depends on how you work:

![The Quick Time Entry widget open from the Salesforce console utility bar at the bottom of the screen, available from anywhere.](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-f8-utility-bar.png)

- **Klient Home Page** — the default landing spot.
- **Utility bar** — always available, from anywhere in Salesforce. The best home for the timer.
- **Task record page** — log directly against the task you are looking at.
- **Global action** — reachable from the publisher menu.

### Typeahead or picklist

A setting controls how Project and Task selection behaves. With **project typeahead enabled** you type to search — much better in an org with hundreds of projects. With it disabled, both appear as dropdown picklists, which suits a short list.

If selecting a project feels slow, this setting is usually the reason.

## The Rules That Stop You

Quick Time Entry enforces governance at the point of entry rather than letting bad data in and cleaning it up later. When it refuses, it is one of these.

#### You need a project assignment — and a role on it

To log time against a project you must have a **project assignment** *and* a **project role** on that assignment. Both. Without them the project does not appear in your list at all.

This is the most common "I cannot find my project" cause, and it is fixed by the project manager adding you properly — not by anything you can do in the form.

#### The task must belong to the project

A task has to be linked to the project you selected. This prevents time landing on a task that belongs somewhere else entirely.

#### Not on template projects

Template projects exist to be copied, not worked on. Attempting to log time against one produces: *"You cannot enter time on a Template Project."*

#### Not on archived projects

Archived projects are excluded from the project selection entirely, so you will not see them rather than being told off after the fact.

#### Closed periods and approved timesheets

A **close time entry** flag can close a period to further logging, and a **timesheet approval lock** protects time that has already been approved.

Both exist to stop history changing underneath finance after the numbers have been used. If you genuinely need to correct approved time, that is a conversation with whoever owns the approval, not something to work around.

A consultant says a project does not appear in their Quick Time Entry project list. What is the most likely cause?

- Project typeahead is disabled
- They lack a project assignment, a project role on it, or both
- The task has not been linked to the project
- Their timesheet for the week has been approved

Logging time requires a project assignment *and* a project role on that assignment. Without both, the project is filtered out of the selection entirely. The fix belongs to whoever manages the project's resources — there is nothing the consultant can change in the form.

The timer's Play button is greyed out. Why?

- No Project is selected yet — and a Task too, if settings require one
- A timer is already running elsewhere in Salesforce
- The Billable checkbox has not been set
- Notes are required before timing can start

The timer refuses to start until it knows where the time will go. It is a deliberate guard — a running timer with no destination produces time you then have to place from memory.

If you pause the timer for an hour, that hour is included in the saved time entry.

- True
- False

False. Resume continues from where the timer stopped and paused time is excluded, so the total reflects actual work rather than wall-clock elapsed time. That is what makes the timer trustworthy across an interrupted day.

You try to log time and are told "You cannot enter time on a Template Project." What happened?

- The project has been archived
- The selected project is a template — templates exist to be copied, not worked on
- Your timesheet is locked by approval
- You do not have a role on the project

Template projects are blocked with that specific message. Archived projects behave differently — they are removed from the selection list, so you never get the chance to pick one.

On a task's Time tab, which summaries help you understand why a task ran over? Select all that apply.

- Scheduled vs Logged
- By Role
- By Resource
- Task Estimated Hours against Total Time
- The Billable checkbox on the entry form

Scheduled vs Logged tells you *whether* it overran; By Role and By Resource tell you *who* delivered it, which is where margin damage shows up. A task can run to plan on hours and still hurt if the wrong mix of roles did the work.
