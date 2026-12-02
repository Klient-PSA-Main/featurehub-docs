---
title: "Tailoring Klient, Part 1: Time, Time Off & Expenses - eLearning"
type: "eLearning"
feature: "Tailoring Klient, Part 1: Time, Time Off & Expenses"
category: "eLearning Courses"
published: "2026-12-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eewP0AQ"
keywords: ""
---

# Tailoring Klient, Part 1: Time, Time Off & Expenses - eLearning

> Admin course: set up timesheets, approval processes, time off and expenses in Klient PSA so they match how your teams work.

*eLearning · [Tailoring Klient, Part 1: Time, Time Off & Expenses](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eewP0AQ)*

---

Your users log time, request time off and file expenses. You decide how those screens behave: what a week looks like, who may enter time for whom, what people can log on, who approves what, and what happens when someone clicks Submit by mistake. This course walks through those decisions in the order you make them when you set up a new organization: time first, then time off, then expenses.

💡 This is Part 1 of the Tailoring Klient series for administrators. Take [Admin Foundations - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=admin-foundations-elearning) first: it covers users, resources and work schedules, which everything here builds on. Part 2, Settings & Screens, follows this course.

## In this course you'll learn

- Where time, time-off and expense settings live, and which level wins
- How weekly timesheets are stored, and what happens in a week that crosses a month end
- Who can enter time for whom, what they can log on, and what each entry must carry
- How a week starts: Copy From Schedule, with or without hours
- How to connect Outlook calendars to My Timesheets
- How to choose approvers and build the approval processes for time, time off and expenses
- How to lock submitted time and still let people recall their own, and when to approve by splits
- How to set up time-off types that match your HR system, and expense types with the right defaults

Each lesson ends with a link to the full article behind it. You will find them all again in Additional Resources at the end.

## What you will tailor, and where

Every setting in this course serves a chain of people. Follow one week through Klient PSA:

- **Jenny (consultant) logs her week** on My Timesheets and submits it on Friday.
- **Roxanne (project manager) approves it.** She is notified, checks the hours on her project and approves them.
- **Timothy (finance) invoices the customer** from the approved billable time, and reimburses Jenny's approved expenses.
- **Max (delivery manager) plans with the same numbers:** approved time off reduces Jenny's capacity in the Resource Planner.

Your job is to make that chain run without anyone calling you. The settings come from four places:

- ⚙️ **Klient Timesheet Configuration** (Setup > Custom Settings > Klient Timesheet Configuration > Manage) controls My Timesheets and the Mobile Timesheet. It is a hierarchy setting: an org default, then a record per profile, then a record per user. The most specific record wins.
- ⚙️ **Klient Configuration** holds the org-wide time settings: Week Start Day, the month-end split and approval by splits. It has one record for the whole organization, so these choices apply to everyone.
- ⚙️ **Klient User Configuration** holds who time off and expenses are shared with. Part 2 covers the rest of it.
- ⚙️ **Salesforce approval processes** (Setup > Approval Processes) decide who approves. Klient PSA does not ship one; you build one for timesheets, one for time off and one for expenses.

The screenshot below shows the Manage page of Klient Timesheet Configuration. Click any image in this course to enlarge it.

![Setup Custom Settings page for Klient Timesheet Configuration showing the Edit and Delete buttons for the Default Organization Level Value section, and below it the list of hierarchy records with the New button: one Profile record (Contract Manager) and one User record (Roxanne Green)](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s1-custom-setting-hierarchy.png)

The org default at the top applies to everyone; each profile or user record below it overrides it for those people.

💡 A new profile or user record does not copy the org default values. Its fields start at their own defaults, so review every field when you create one, or a setting you switched on for the org quietly turns off for those people.

📌 [Klient Timesheet Configuration Custom Setting](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-timesheet-configuration-custom-setting)

*A real use case: the admin sets the org default for everyone, adds one profile record for contractors who must log against assigned tasks only, and one user record for the office manager who enters time for the whole team.*

## Shape the week: weekly timesheets

With the settings located, start with the unit everything else hangs on: the week. Klient PSA stores time by week, and three choices decide what a week looks like.

- **Week Start Day** (Klient Configuration): Sunday or Monday. When it is empty, Klient PSA uses Monday. It is a system-wide change, project resource work schedules need adjusting to match, and it is best tested in a sandbox before you change it in production.
- **Enable Project Based Timesheet** (Klient Timesheet Configuration): checked, a resource gets one timesheet per project per week. Unchecked, a resource gets one timesheet per week for all projects. It is recommended when the project owner approves time, because only a timesheet linked to a project can be shared with that project's owner.
- **Exclude Timesheet Weekends** (Klient Timesheet Configuration): hides Saturday and Sunday on My Timesheets and the Mobile Timesheet.

Inside a timesheet, each row on My Timesheets is a **Timesheet Detail** (a project and task for the week), and each day of that row is a **Timesheet Split**. You will meet splits again in the lesson on approval by splits.

![Timesheet record T00002286 for Jenny Red on the Northwind Traders - Salesforce Implementation project, week of 9/21/2026 to 9/27/2026, with Project Owner Roxanne Green and Approval Status Approved, the Timesheet Details related list with two task rows and the Timesheet Splits related list with five daily lines](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s2-project-based-timesheet-record-scaled.png)

One project-based timesheet: one project, one week, its rows (Timesheet Details) and its days (Timesheet Splits).

📌 [Why can't project owners see all the Timesheets related to their projects?](https://krowsoftware.my.site.com/featurehub/article?urlName=Why-can-t-project-owners-see-all-the-Timesheets-related-to-their-project)

*A real use case: a company paid on the 15th and the last day of the month asked for timesheets by pay period. Klient PSA timesheets are weekly, so the team agreed to enter time weekly and submit everything before each pay period closes.*

## Weeks that cross a month end

Most weeks sit inside one month. The ones that don't need a decision, especially for teams that report or close by calendar month. The setting is **Enable Timesheet Split By Month** in Klient Configuration, so it is on or off for the whole organization.

- **Off:** one timesheet for the whole week, from Week Start Date to six days later.
- **On:** when the week crosses a month end, Klient PSA ends the timesheet on the last day of the month and creates a second one from the 1st of the next month to the end of the week. Each saved row on My Timesheets then belongs to one month, and the other month's days have no input box on that row.

For example, with weeks starting Monday, time entered on Thursday 30 October 2025 lands in the week of 27 October to 2 November. With the split on, one timesheet covers 27 to 31 October and a second covers 1 to 2 November.

![My Timesheets for the week of 11/30/2026 to 12/6/2026 with Enable Timesheet Split By Month on: one Northwind Traders - SAP Business One Implementation row holds only Monday 11/30 and a second row for the same project and task holds Tuesday 12/1 to Friday 12/4, with the week navigator and the Add Row button visible](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s3-month-end-split-rows-scaled.png)

The first row holds the month-end days; the new month's days go on a second row for the same project and task.

**The gotcha.** A row saved with only month-end days stays a row for that month, so nobody can type the new month's days on it. Users must click **Add Row**, pick the same project and task, and enter only the new month's days. If you also uncheck **Allow New Time Entry After Submit**, Add Row disappears once the month-end rows are submitted or approved, and the first days of the new month cannot be entered at all. Keep it checked when the split is on.

Two more things to know: a timesheet created already Submitted or Approved (by an import, for example) is not split, and approved time off that crosses a month end is split the same way on the timesheet.

📌 [How do I enter time for the first days of a new month when the month-end row is already approved?](https://krowsoftware.my.site.com/featurehub/article?urlName=enter-time-new-month-after-month-end-approved)

*A real use case: finance closes the books on the last day of each month and wants every hour in the right month. The admin turns the split on, keeps Allow New Time Entry After Submit checked, and tells consultants: on the first of the month, add a new row.*

## Decide who enters time for whom

Now that the week is shaped, decide whose week each person can open. By default, everyone logs only their own time. Three checkboxes in Klient Timesheet Configuration add people to the Resource picklist at the top of My Timesheets:

- 👥 **Enable Team Picklist**: the user's direct reports, meaning the resources whose Salesforce user has this user in the Manager field (not the people who report to them).
- 📁 **Enable Project Manager Picklist**: everyone with a Project Assignment on a project this user owns. This list can include resources without a Salesforce user, such as subcontractors.
- 🌐 **Enable Resource Picklist**: every active resource. Turn it on alone: if Team or Project Manager is also on, the list narrows to those.

Team and Project Manager can be combined: the user then sees their direct reports, plus everyone on their projects, plus themselves. With none of the three on, the picklist shows only the user's own name and is greyed out. In every case, a resource appears only when **Active** and **Timesheet User** are checked on their Project Resource record.

💡 The Resource filter on the Timesheet Approval tab follows the Team and Project Manager settings too. A user's own name stays hidden there unless Allow Timesheet Self Approval is checked.

📌 [How do I control the resources that are visible in the picklist on My Timesheets?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-do-I-control-the-resources-that-are-visible-in-the-picklist-on-My-Timesheets)

*A real use case: an office manager files time for field staff who rarely sit at a computer. Rather than make her an admin, the admin creates a user-level record of Klient Timesheet Configuration for her alone, with Enable Resource Picklist checked.*

## Decide what people can log time on

With the people settled, decide which projects and tasks they see in the Project/Task list. My Timesheets offers a project when the user has an open Project Assignment on it. Three tools tighten or widen that.

#### Assigned tasks only, or any task

**Display Assigned Tasks Only** (Klient Timesheet Configuration) shows only the tasks the user is assigned to, as owner or contributor. Off, every task of their projects is offered.

- **Who uses it:** organizations where PMs plan at task level and want time on the task it was planned for.
- **Watch for:** meetings, stand-ups and admin work need somewhere to go. Give them a task in an internal project, or use a Global Project.

#### Global projects

Check **Global Project** on a project to offer it to every timesheet user on My Timesheets, with no Project Assignment needed. Display Assigned Tasks Only does not apply to it: everyone sees all its tasks.

- **Who uses it:** everyone, for shared internal time such as Internal Meetings or Training.
- **Watch for:** users can log on a Global Project they cannot open, because Klient Projects are private by default. Assign them, or add sharing rules on Klient Project and Klient Task. To limit a task to some people, move it to a regular project.

#### Close Time Entry

Check **Close Time Entry** on a project and it is no longer offered for time entry anywhere: My Timesheets, the Mobile Timesheet and Task Time. The same checkbox exists on a Project Assignment and on a Task Assignment, to close one person or one task.

- **Who uses it:** the PM or admin, when a project ends or a new contract code replaces it.
- **Watch for:** time already logged on the old project stays there. Move it in bulk on the Mass Timesheet Operations tab.

![Configuration section of a Klient Project record showing Global Project checked and Close Time Entry unchecked, alongside Project Type Internal, Archived, Include in Utilization and the other project configuration fields](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s5-global-project-close-time-entry-scaled.png)

Global Project and Close Time Entry are checkboxes on the project record.

📌 [Can I limit some tasks in a Global Project to specific people?](https://krowsoftware.my.site.com/featurehub/article?urlName=restrict-global-project-tasks-per-user)

*A real use case: when a customer's new contract started under a new project code, staff kept logging on the old one. The PM checked Close Time Entry on the old project and moved the stray hours with Mass Timesheet Operations.*

## Decide what each entry carries

Once people can reach the right tasks, decide what a time entry must say. Two decisions come up in every implementation.

#### Multiple project roles

**Enable Multiple Project Roles** adds a Project Role column to My Timesheets. The roles offered come from the person's Task Assignments on the selected task (from their Project Assignments on the project only when they have no task assignment with a role there), and the bill rate follows the role.

- **Turn it on** only when people really hold more than one role on a project, for example a consultant who is also the project manager. It is one checkbox and can be changed later.
- **Without it**, a person with two assignments on the same task gets "You have assignments for multiple roles associated with this Klient Task" and the row does not save.
- **With it**, the first role in the list is filled in, so users should check it before saving.

#### Notes required or not

Two settings decide notes on My Timesheets and the Mobile Timesheet:

- **Notes Required**: a note is required on each time entry.
- **Disable Notes**: the notes icons disappear, on My Timesheets, the Mobile Timesheet, the Time tab of the Task Side Panel and Quick Time Entry.
- **Neither:** notes are available but optional. This is the usual choice: mandatory notes cost a lot of time for people who work on many things in a day.

![My Timesheets with Enable Multiple Project Roles on: the Project Role dropdown of a new row for the Sales Process & Opportunity Design task is open and lists Engagement Lead and Project Manager, while the saved rows above show the notes icon next to each day's hours](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s6-multiple-project-roles-scaled.png)

The Project Role column appears only when Enable Multiple Project Roles is on.

📌 [Why do I get "You have assignments for multiple roles" on My Timesheets?](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-multiple-roles-error)

*A real use case: a project lead bills some hours as Project Manager and some as Solution Architect. With Enable Multiple Project Roles on, she picks the role per row and each hour is billed at the right rate.*

## Decide how a week starts

With entries defined, decide what users see on Monday morning. Two buttons on My Timesheets fill a week in one click: **Copy From Schedule** adds a row for each task the user is scheduled on that week, and **Copy From Previous Week** repeats last week's rows.

One setting, **Copy Time Entries** in Klient Timesheet Configuration, decides whether the hours come too:

- **Unchecked** (the default): both buttons add the rows with 0 hours. Users type what they actually worked.
- **Checked:** Copy From Schedule also copies the hours scheduled on each day (from Task Assignment Schedules, not Project Assignment Schedules), and Copy From Previous Week copies last week's hours.

Like every Klient Timesheet Configuration field, it can be set for the org, a profile or a user, but not per team.

![My Timesheets for the week of 12/7/2026 right after Copy From Schedule with Copy Time Entries off: unsaved yellow rows added for the scheduled tasks under Billable and Non-Billable groups, each row total at 0.00, with the Add Row, Copy From Previous Week and Copy From Schedule buttons below](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s7-copy-from-schedule-scaled.png)

With Copy Time Entries unchecked, Copy From Schedule adds the rows and leaves the hours to the user.

💡 Leave Copy Time Entries off unless your schedules are exact. Actual hours rarely match the plan, and prefilled hours can be submitted without anyone checking them. To clean up a plan, do not reach for Align Sch with Logged on the Task Side Panel as a comparison tool: it deletes unworked scheduled hours in the range you pick, and it cannot be undone.

📌 [Why does Copy From Schedule add rows but no hours?](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-copy-from-schedule-no-hours)

*A real use case: a team worried that people would submit scheduled hours they never worked. The admin left Copy Time Entries off, so Monday starts with the right rows and empty cells.*

## Connect Outlook calendars

The last time-entry decision is the calendar. Users who live in meetings can turn calendar events into timesheet rows from the Calendar panel of My Timesheets. You do the set-up once; each user then connects their own calendar.

### Your part, once

- In Setup > Security > Remote Site Settings, create two active remote sites for Microsoft: **Microsoft** with https://login.microsoftonline.com and **Microsoft_APIS** with https://graph.microsoft.com. (Google Calendar needs its own two.)
- In Setup > Session Settings, check **Use Lightning Web Security for Lightning web components and Aura components**. It applies to every component in the org, not only Klient PSA.
- Test with one real user before telling everyone.

### Each user's part

- On My Timesheets, open the Calendar panel, click the gear icon, then **+ Add**, choose **Microsoft Office 365**, click Next and sign in.
- Klient PSA asks only to read calendar events and the user's name and email. It cannot change, create or delete events.

![Setup Remote Site Settings list showing all remote sites, including the active Microsoft site for https://login.microsoftonline.com and the active Microsoft_APIS site for https://graph.microsoft.com](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s8-remote-site-settings-microsoft.png)

The two remote sites Outlook needs, both active.

⚙️ [My Timesheets Calendar - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-calendar-admin-guide)

*A real use case: consultants spend most of the day in customer meetings. After the admin adds the remote sites, each consultant connects Outlook once and adds meetings to the timesheet from the calendar instead of retyping them.*

## Decide who approves

Time entry is ready; now decide what happens after Submit. Approval processes are standard Salesforce, and Klient PSA needs one for each of three objects. Without them:

- 🕐 **Timesheets:** managers are not notified that hours wait for them, so reporting and billing slip.
- 🌴 **Time off:** users get an error when they submit, and time off only reduces capacity once it is approved.
- 💰 **Expenses:** users get an error when they submit an expense report.

Build all three before go-live, even for a feature you will only switch on later. Each process picks its approver in one of these ways:

- **The project owner** (timesheets and expenses): Related User > Project Owner.
- **The submitter's manager** (all three): the Manager field on the Salesforce user record (Setup > Users). Project Resource records have no Manager field, so fill it on every user before go-live.
- **One named user** (all three), for example someone in finance.

With several approvers, choose whether the first response decides or everyone must approve. You can also build several processes with different entry criteria, for example one per profile.

![Setup Approval Processes page with Manage Approval Processes For set to Timesheet, the Create New Approval Process button, the active Timesheet - Billable Projects process and the inactive Timesheet 1-step process](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s9-approval-processes-list.png)

Pick the object first: one process for Timesheet, one for Time Off, one for Expense.

### Practice: who should approve?

#### "Our PMs know whether the hours on their project are right."

Timesheets go to the **project owner**. Check **Enable Project Based Timesheet** so each timesheet belongs to one project, and **Share Timesheet with Project Manager** so the owner can see it.

#### "Line managers sign off their team's whole week."

Timesheets go to the **manager**. Check **Share Timesheet with Manager** and fill the Manager field on every user.

#### "Time off is between the person and their manager, whatever project they are on."

Time off goes to the **manager**, which is how most organizations do it. Keep **Share Time-Off with Manager** checked in Klient User Configuration.

#### "Finance checks every expense, project or not."

Expenses go to **one named user** in finance. If you chose the project owner instead, expenses with no project skip that process, so you would need a second process for internal expenses.

📌 [Approval Processes Overview](https://krowsoftware.my.site.com/featurehub/article?urlName=Approval-Processes-Overview)

*A real use case: a services firm sends billable time to PMs, time off to line managers and every expense to one person in finance: three processes, three different approvers, all built in the sandbox before go-live.*

## Set up time approval

With the approver chosen, build the timesheet process in Setup > Approval Processes.

- **Create it:** in Manage Approval Processes For, select **Timesheet**, click Create New Approval Process > Jump Start Wizard, name it, and pick the **Timesheet Approval** email template from the Krow PSA folder.
- **Select the approver** you chose in the previous lesson, then save.
- **Email alerts:** under Final Approval Actions, add an email alert with the **Timesheet Approved** template to the record creator; under Final Rejection Actions, one with **Timesheet Rejected**.
- **Status update:** add a field update that sets **Approval Status** to Approved on approval and Rejected on rejection.
- **Activate** it. It runs only for timesheets submitted after activation.

Then check four Klient Timesheet Configuration settings:

- **Disable Time Approval** must be unchecked, or the Submit button disappears.
- **Share Timesheet with Manager** and **Share Timesheet with Project Manager**: timesheets are private, so the approver needs one of these. Sharing is granted, with edit access, when the timesheet is submitted, to the user's manager and that manager's delegated approver, or to the project owner (project-based timesheets only).
- **Custom Validation Flow** (optional): the API name of an autolaunched flow that runs on Submit and can block it with your own message, for example to require a minimum number of hours per day.

![Approval process detail for the active Timesheet - Billable Projects process: two approval steps (Project Manager routed to the project owner, then Manager), Final Approval Actions with a Record Lock and the Approved Timesheet field update, and Final Rejection Actions with a Record Lock and the Notify email about rejection email alert](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s10-timesheet-approval-process-actions.png)

An active timesheet process: each outcome has its own actions, here a field update on approval and an email alert on rejection.

💡 Not every outcome needs an email. Many teams keep only the rejection alert, so people hear about the timesheets they must fix and their inbox stays quiet otherwise.

📌 [Configure a Timesheet Approval Process](https://krowsoftware.my.site.com/featurehub/article?urlName=Configure-a-Timesheet-Approval-Process)

*A real use case: a line manager goes on holiday mid-month. Her delegated approver, set on her user record, also receives her team's submitted timesheets, so approvals keep moving while she is away.*

## Lock on submit, recall your own

Once time can be submitted, decide what people can still change. When a timesheet is submitted, its rows become read-only on My Timesheets until it is approved, rejected or recalled. The approver sees exactly what was submitted. Three settings shape the rest:

- ↩️ **Enable Timesheet Recall** (unchecked by default): adds a Recall button once a timesheet is submitted. Recall cancels the approval request and clears the status, so the user can fix the week and submit again, without you. It works only while the timesheet is Submitted, not once it is Approved.
- ➕ **Allow New Time Entry After Submit** (checked by default): unchecked, once every row of a week is Submitted or Approved, My Timesheets hides Add Row, both Copy buttons, Save and Submit for that week. Quick Time Entry does not check this setting.
- ✏️ **Assigned Approver Can Edit Record**: lets the approver edit the timesheet during approval. Leave it off unless approvers are expected to correct time themselves.

There is no unapprove button. To reopen an approved timesheet, a System Administrator (or a user with one of the Klient admin permission sets) clears its Approval Status; this fails if any of its time is already invoiced.

![My Timesheets for the week of 8/10/2026 with Enable Timesheet Recall on: approved and saved billable rows, a Helio Manufacturing - Data Migration row read-only with Submitted status, and the Recall button next to Submit](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s11-submitted-week-recall-scaled.png)

A submitted week is read-only; with Enable Timesheet Recall on, its owner can pull it back.

📌 [Is there a way to 'unsubmit' or 'unapprove' a timesheet?](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-approval-unapprove-unsubmit-timesheet)

*A real use case: Jenny clicks Submit when she meant Save, with Friday still empty. With recall on, she recalls the week, adds Friday and submits again. Nobody files a ticket.*

## Special case: approval by splits

By default an approver approves a whole timesheet: one project and one week, or one week for all projects. Some approvers want to approve day by day, for example to approve four good days and send one back. That is approval by splits, and it takes two checkboxes in Klient Configuration:

- **Enable Split Approval Process**: users see their rejected splits on My Timesheets, with a button to resubmit them.
- **Mass Timesheet Approval By Split**: the Timesheet Approval tab lists each split on its own line instead of whole timesheets.

What changes, and what doesn't:

- 🟢 Approvers approve or reject individual days.
- 🟡 The timesheet stays Submitted until every split with hours is approved, then becomes Approved on its own.
- 🔴 Routing does not change. The approval process still runs on the timesheet, so all its splits go to the same approver. To send different projects to different approvers, use Enable Project Based Timesheet instead.
- 🔴 The standard email alerts fire only at timesheet level. To tell users that one split was rejected, build your own flow.

![Timesheet Approval tab with Mass Timesheet Approval By Split on, filtered on Jenny Red for 8/17/2026 to 8/23/2026: one card per project listing one line per day with Date, Hours, Task, Billable and Status Submitted, and the Approval status Approved control with the Submit button at the bottom](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s12-timesheet-approval-by-split-scaled.png)

With Mass Timesheet Approval By Split on, each day is its own line: tick the lines, choose the decision in Approval status at the bottom and click Submit.

💡 Add the Time Off Type field to the MassTimeSheetSplitFieldSet field set so approvers can spot the time-off lines among the days.

📌 [What is the difference between Timesheet-level and Timesheet Split-level approval?](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-vs-split-level-approval)

*A real use case: Roxanne approves Jenny's week but finds Wednesday logged on the wrong task. With approval by splits she approves four days and rejects Wednesday; Jenny fixes and resubmits that one day.*

## Set up time off: types that match HR

Time is done; time off comes next, starting with its types. Two pieces must agree exactly:

- **The Type picklist on Time Off** (Setup > Object Manager > Time Off > Type). It is what users pick. Vacation and Sick are delivered; add your own.
- **Time Off Type records** (the Time Off Type tab, or the Time Off Types step of the onboarding wizard). Each carries **Include in Utilization**, checked by default.

Klient PSA links the two by name, not by lookup: a Time Off Type Name must match the picklist value's API name exactly.

- 🟢 **No Time Off Type records at all:** all approved time off counts in utilization.
- 🟡 **Some records exist:** only time off whose type matches a record with Include in Utilization checked counts.
- 🔴 **A picklist value with no matching record:** that time off is left out of utilization.

![Values section of the Time Off Type picklist field in Object Manager listing Vacation, Sick and Parental Leave with their API names](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s13-time-off-type-values.png)

Each picklist value's API name must equal a Time Off Type Name.

💡 If time off comes from an HR or payroll system, create the same types in Klient PSA, decide which system is the master before you build the integration, and create the records already approved so planners see them. Klient PSA does not track leave balances; keep those in HR.

📌 [Set Up the Time Off Type Picklist](https://krowsoftware.my.site.com/featurehub/article?urlName=How-to-setup-Time-Off-Types)

*A real use case: HR uses Parental Leave and Statutory Holiday. The admin adds both values to the Type picklist and creates two Time Off Type records with the same names, so imported time off lands in the right type and counts as intended.*

## Set up time-off approval

With the types in place, build the time-off process the same way as the timesheet one: in Manage Approval Processes For, select **Time Off**, use the Jump Start Wizard with the **Time Off Approval** template, select the approver, add the **Time Off Approved** and **Time Off Rejected** email alerts and the Approval Status field updates, then activate.

Then check **Share Time-Off with Manager** in Klient User Configuration (checked by default): time off is private, and this shares a submitted request, with edit access, with the resource's manager and delegated approver.

What happens to a request along the way:

- 💾 **Saved:** Klient PSA creates one Time-Off Split per working day, from the resource's work schedule and holidays.
- ✅ **Approved:** the time off reduces capacity in the Resource Planner and task scheduling, counts in utilization, and adds PTO lines to the timesheet (when Include PTO on Timesheets is checked, the default). With **Auto-submit TS on TO Approval** on (the default), a week that is all time off submits itself.
- 🔒 **Approved and locked:** resource, dates, hours and type can no longer change. To change it, set Approval Status to Recalled, edit, and submit again.

![Approved Time Off record TO-57 for Roxanne Green, Vacation from 8/24/2026 to 8/26/2026, 24.00 hours, Approval Status Approved, with the Time-Off Splits related list showing one 8.00 hour line per day](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s14-approved-time-off-splits-scaled.png)

An approved request and its daily splits: the splits were created on save, approval made them count.

💡 Send users an email on both approval and rejection of time off: unlike a timesheet, people plan their life around the answer.

📌 [Configure a Time Off Approval Process](https://krowsoftware.my.site.com/featurehub/article?urlName=Configure-a-Time-Off-Approval-Process)

*A real use case: Jenny requests three days of vacation. While it is Submitted, Max still sees her as available; the moment her manager approves it, the planner shows the gap and her timesheet shows the three PTO lines.*

## Set up expense types: billable and reimbursable defaults

Time off is done; expenses come last, starting with their types. An Expense Type decides how a line behaves the moment a user picks it, so users only choose a type and type an amount. Set these on each type:

- **Billable Default:** Billable checks Billable? on the line, Not Billable unchecks it, blank leaves it alone.
- **Default to Reimbursable:** checked, Reimbursable? is checked on the line. Only reimbursable lines go to QuickBooks and Xero as the resource's bill or claim.
- **Receipt Required** (checked by default): the line cannot be saved from the entry screens without a receipt. Uncheck it for per diems or mileage.
- **Limit:** the highest amount allowed on one line of this type.
- **Active:** only active types can be picked.

Users can still change Billable? and Reimbursable? on a line; the type only sets the starting value.

![Expense Type record Airfare showing Active checked, Billable Default Billable, Default to Reimbursable checked, Receipt Required checked and an empty Limit field](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s15-expense-type-airfare-scaled.png)

Airfare: billable and reimbursable by default, receipt required.

- ✈️ **Airfare:** billable and reimbursable.
- 🎁 **Donations:** not billable, reimbursable.

📌 [Expense Type](https://krowsoftware.my.site.com/featurehub/article?urlName=expense-type-object-reference)

*A real use case: during set-up, the admin walks through the expense list with finance once, sets the defaults per type, and consultants stop asking which boxes to tick.*

## Set up expense approval

With the types ready, build the last process: in Manage Approval Processes For, select **Expense**, use the Jump Start Wizard with the **Expense Approval** template, select the approver, add the **Expense Approved** and **Expense Rejected** email alerts and the Approval Status field updates, then activate.

- **Project owner as approver:** expenses with no project do not enter that process. Add a second process for internal expenses.
- **Sharing:** expenses are private. Each expense is shared with its project owner, and with the manager when **Share Expense with Manager** is checked in Klient User Configuration. **Share Expense with Project Manager** gives the project owner edit access. Both are checked by default.
- **Recall:** recall is part of the approval process. **Allow Submitters to recall Approval Requests** lets users pull back a report they submitted too soon; unchecking it removes recall for everyone.
- **On approval**, the report's amounts are added to the project's Expense Cost and, when an accounting integration is on, the expense is posted to it.

![Step 6 Specify Initial Submitters of the approval process wizard for Expenses, with Expense Owner as the allowed submitter and the Allow submitters to recall approval requests checkbox checked](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s16-expense-approval-recall-setting.png)

Recall for expenses is a checkbox in the approval process itself.

📌 [Configure an Expense Approval Process](https://krowsoftware.my.site.com/featurehub/article?urlName=Configure-an-Expense-Approval-Process)

*A real use case: finance approves every expense, users may recall a report they submitted too soon, and everyone is notified on approval and on rejection. Approvers edit an expense only as a last resort; they send it back instead.*

## Best practices

What separates organizations whose time, time off and expenses just work from the ones that call support every month end? Mostly decisions taken once, before go-live.

#### Build all three approval processes before go-live

Timesheets, time off and expenses, even if one of them will only be used later. Without them, managers are not notified and users get errors on submit.

#### Fill the Manager field on every user

It drives manager approval, the Team picklist and sharing with managers. Project Resource records have no Manager field; it lives on the Salesforce user.

#### Lock on submit, and let people recall their own

Submitted time is read-only. Check **Enable Timesheet Recall** so a wrong click on Submit is fixed by the user, not by you.

#### Email the outcomes people must act on

Rejected timesheets always; approved timesheets only if your teams want it. Time-off and expense decisions on both outcomes.

#### Leave Copy Time Entries off

Copy From Schedule still adds the right rows; people type what they actually worked.

#### Delegate time entry to named people, not admin rights

Use a user-level record of Klient Timesheet Configuration with the right picklist setting for the one person who enters time for others.

#### Give internal time a home

Meetings, training and admin go in an internal, non-billable project (a Global Project if everyone uses it), so non-billable effort shows up instead of disappearing.

#### Close time entry when a project ends

Check **Close Time Entry** on the old project the day a replacement starts, and keep Mass Timesheet Operations for moving mistakes.

#### Decide notes on purpose

Available but optional is the usual choice. Make them required only if your invoices or audits need them.

#### Match time-off types to HR, letter for letter

Picklist API name = Time Off Type Name. Decide which system is the master before any integration.

#### Set expense type defaults during set-up

Billable Default, Default to Reimbursable and Receipt Required per type, agreed with finance once.

#### Review every field of a new profile or user record

Custom setting records do not copy the org default. A blank Custom Validation Flow on a user record, for example, means the flow does not run for that user.

#### Test org-wide time settings in a sandbox

Week Start Day and Enable Timesheet Split By Month change every timesheet in the organization. Try them with a real month-end week first.

![Edit page of the Klient Timesheet Configuration org default from Copy Time Entries (unchecked) to Share Timesheet with Manager (checked), including Enable Timesheet Recall checked and Notes Required unchecked](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-time-time-off-expenses-s17-timesheet-configuration-edit.png)

A typical org default: recall on, Copy Time Entries off, notes optional.

## FAQ

#### I added a new time-off type, but users can't pick it, or it doesn't count in utilization. What did I miss?

Users pick from the **Type** picklist on Time Off, so the value must be added there (Setup > Object Manager > Time Off > Type). For utilization, a Time Off Type record must exist with exactly the same name as the picklist value's API name, with Include in Utilization checked.

#### I need to enter time for my team, but only my own name shows in the picklist on My Timesheets.

None of the three picklist settings is on for you. Ask your admin to check Enable Team Picklist, Enable Project Manager Picklist or Enable Resource Picklist on Klient Timesheet Configuration for you. People you expect must also have Active and Timesheet User checked on their Project Resource.

#### Our project managers can't see the timesheets on their projects.

Check **Share Timesheet with Project Manager** and **Enable Project Based Timesheet**: only a timesheet linked to a project is shared with its owner, and only when it is submitted. Check profile and user records too, not just the org default. For timesheets submitted earlier, click Manage Sharing on the timesheet or Recalculate Sharing on the project.

#### Can I stop people submitting a week that breaks our rules, like fewer than 40 hours?

Yes. **Min Total Hours** and **Max Total Hours** on Klient Timesheet Configuration cover totals. For anything else, put the API name of an autolaunched flow in **Custom Validation Flow**; it returns validated and timesheetErrorMessage to block the submission with your own message.

#### How do I stop users recalling their expense reports?

Edit the Expense approval process and uncheck **Allow Submitters to recall Approval Requests**. It removes recall for everyone.

#### Users can log time on a Global Project but get an access error when they open it.

A Global Project is offered on My Timesheets without an assignment, but the record is still private. Assign the people who need to open it, or add sharing rules on Klient Project and Klient Task.

#### My users get an error when they submit time off or an expense report.

There is no active approval process for that object. Build and activate one in Setup > Approval Processes.

#### I clicked Submit instead of Save. How do I fix my timesheet?

Click **Recall**, fix it and submit again. If there is no Recall button, Enable Timesheet Recall is off for you: ask the approver to reject the week instead.

#### I'm getting "You have assignments for multiple roles associated with this Klient Task" on My Timesheets.

You hold two assignments on that task, usually one per role. Turn on **Enable Multiple Project Roles** so users pick the role, or close the extra assignment for time entry.

#### It's the 1st of the month and I can't type hours for today on my row.

Enable Timesheet Split By Month is on and that row belongs to last month. Click **Add Row**, choose the same project and task, and enter only the new month's days.

#### Copy From Schedule adds rows but no hours. Is it broken?

No: Copy Time Entries is unchecked, which is the recommended setting. Check it (org, profile or user) only if you want the scheduled hours copied too.

#### I need to change time off that is already approved.

Set its Approval Status to Recalled and save; Klient PSA removes the PTO lines. Change the dates, hours or type, then submit it again.

#### My Outlook meetings stopped showing on My Timesheets.

In the Calendar panel, open the gear, click Remove on the Outlook card, then + Add > Microsoft Office 365 again (or Re Auth if the card shows Auth Error). Only your own connection is removed; time already added stays.

#### Can approval by splits send different days or projects to different approvers?

No. The approval process runs on the timesheet, so all its splits go to the same approver. Use Enable Project Based Timesheet to route by project.

#### Can Klient PSA track leave balances and carry-over?

No, Time Off has no balance fields. Keep balances in your HR system.

## Additional Resources

Every resource linked in the lessons, plus a few more. Have a question this course didn't answer? Ask your Klient consultant, or chat with KLARA, the Klient assistant, on the [Feature Hub Support page](https://krowsoftware.my.site.com/featurehub/support).

🎓 eLearning📌 Knowledge article⚙️ Admin only

### Related courses

- 🎓 [Admin Foundations - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=admin-foundations-elearning) (take it before this course)
- 🎓 [Understanding Approval Processes - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=understanding-approvals-elearning)
- 🎓 [Logging Your Time - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=logging-your-time-elearning)
- 🎓 [Logging Your Expenses - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=logging-your-expenses-elearning)
- 🎓 [My Timesheets Calendar - eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=my-timesheets-calendar-elearning)

### Settings and set-up

- 📌 [Klient Timesheet Configuration Custom Setting](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-timesheet-configuration-custom-setting)
- ⚙️ [My Timesheets - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-admin-guide)
- ⚙️ [Timesheet Approval - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-approval-admin-guide)
- ⚙️ [My Timesheets Calendar - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-calendar-admin-guide)
- 📌 [Approval Processes Overview](https://krowsoftware.my.site.com/featurehub/article?urlName=Approval-Processes-Overview)
- 📌 [Configure a Timesheet Approval Process](https://krowsoftware.my.site.com/featurehub/article?urlName=Configure-a-Timesheet-Approval-Process)
- 📌 [Configure a Time Off Approval Process](https://krowsoftware.my.site.com/featurehub/article?urlName=Configure-a-Time-Off-Approval-Process)
- 📌 [Configure an Expense Approval Process](https://krowsoftware.my.site.com/featurehub/article?urlName=Configure-an-Expense-Approval-Process)
- 📌 [Timesheet Validation Flow](https://krowsoftware.my.site.com/featurehub/article?urlName=Timesheet-Validation-Flow)
- 📌 [Set Up the Time Off Type Picklist](https://krowsoftware.my.site.com/featurehub/article?urlName=How-to-setup-Time-Off-Types)
- 📌 [Time Off Type](https://krowsoftware.my.site.com/featurehub/article?urlName=time-off-types-object-reference)
- 📌 [Time Off](https://krowsoftware.my.site.com/featurehub/article?urlName=time-off-object-reference)
- 📌 [Expense Type](https://krowsoftware.my.site.com/featurehub/article?urlName=expense-type-object-reference)
- 📌 [Expense](https://krowsoftware.my.site.com/featurehub/article?urlName=expense-object-reference)
- 📌 [Mass Timesheet Operations - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-feature-reference)

### Answers

- 📌 [Why can't project owners see all the Timesheets related to their projects?](https://krowsoftware.my.site.com/featurehub/article?urlName=Why-can-t-project-owners-see-all-the-Timesheets-related-to-their-project)
- 📌 [How do I enter time for the first days of a new month when the month-end row is already approved?](https://krowsoftware.my.site.com/featurehub/article?urlName=enter-time-new-month-after-month-end-approved)
- 📌 [How do I control the resources that are visible in the picklist on My Timesheets?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-do-I-control-the-resources-that-are-visible-in-the-picklist-on-My-Timesheets)
- 📌 [Can I limit some tasks in a Global Project to specific people?](https://krowsoftware.my.site.com/featurehub/article?urlName=restrict-global-project-tasks-per-user)
- 📌 [Why am I unable to access a Global Project that I can see on My Timesheets?](https://krowsoftware.my.site.com/featurehub/article?urlName=Why-am-I-unable-to-access-a-Global-Project-that-I-can-see-on-My-Timesheets)
- 📌 [Why do I get "You have assignments for multiple roles" on My Timesheets?](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-multiple-roles-error)
- 📌 [Why does Copy From Schedule add rows but no hours?](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-copy-from-schedule-no-hours)
- 📌 [How do I align scheduled hours with actual logged hours in the Task Side Panel?](https://krowsoftware.my.site.com/featurehub/article?urlName=task-side-panel-align-scheduled-logged)
- 📌 [Can I stop users from adding time to a week after they submit it?](https://krowsoftware.my.site.com/featurehub/article?urlName=stop-adding-time-after-timesheet-submitted)
- 📌 [Is there a way to 'unsubmit' or 'unapprove' a timesheet?](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-approval-unapprove-unsubmit-timesheet)
- 📌 [What is the difference between Timesheet-level and Timesheet Split-level approval?](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-vs-split-level-approval)
- 📌 [How do I change or cancel an approved Time Off in Klient PSA?](https://krowsoftware.my.site.com/featurehub/article?urlName=change-or-cancel-approved-time-off)
- 📌 [How do I remove the Recall status from the Expense approval process?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-do-I-remove-the-Recall-status-from-the-Expense-approval-process)
- 📌 [Why can't I add time from my Outlook calendar on My Timesheets anymore?](https://krowsoftware.my.site.com/featurehub/article?urlName=cannot-add-time-from-outlook-calendar)

You are building the timesheet approval process. Put the steps in order.

- In Setup > Approval Processes, select Timesheet in Manage Approval Processes For
- Start the Jump Start Wizard, name the process and pick the Timesheet Approval template
- Select the approver
- Add the approved and rejected email alerts
- Add the Approval Status field updates
- Activate the process

Pick the object, create the process with its template and approver, add what happens on each outcome, then activate. It runs only for timesheets submitted after activation.

Roxanne owns the project and should approve the time logged on it. Which settings does she need? Select all that apply.

- A timesheet approval process whose approver is the project owner
- Enable Project Based Timesheet
- Share Timesheet with Project Manager
- Copy Time Entries

Only a timesheet linked to one project can go to that project's owner and be shared with them. Copy Time Entries is about prefilling hours, not approval.

Jenny often clicks Submit when she means Save. What lets her fix it herself?

- Allow New Time Entry After Submit
- Enable Timesheet Recall
- Assigned Approver Can Edit Record
- Disable Time Approval

Recall cancels the approval request and clears the status, so Jenny can edit and submit again without anyone's help.

Max should be able to enter time for his direct reports, and only them. Which setting do you check for Max?

- Enable Team Picklist
- Enable Project Manager Picklist
- Enable Resource Picklist

The Team picklist lists the resources whose Salesforce user has Max in the Manager field. The Project Manager picklist lists people on his projects; the Resource picklist lists everyone.

Your organization turns on Enable Timesheet Split By Month. What should you tell users and admins? Select all that apply.

- A week that crosses a month end is stored as two timesheets
- On the 1st of the month, add a new row for the same project and task for the new month's days
- Keep Allow New Time Entry After Submit checked, or the new month's days may become impossible to enter
- Each user can turn the split on or off for themselves

The split lives in Klient Configuration and applies to the whole organization. Each row belongs to one month, so the new month needs its own row, and Add Row must stay available.

HR sends Parental Leave requests into Klient PSA, but they never count in utilization. Other Time Off Type records already exist. What fixes it?

- Uncheck Include PTO on Timesheets
- Create a Time Off Type named exactly like the Parental Leave picklist value, with Include in Utilization checked
- Approve the requests twice
- Turn on Enable Timesheet Split By Month

Once any Time Off Type record exists, only types with a matching record (by name) and Include in Utilization checked count.

Finance wants airfare to be billable and reimbursable without users ticking anything. Where do you set that?

- On the Airfare Expense Type: Billable Default = Billable and Default to Reimbursable checked
- In the Expense approval process
- In Klient Timesheet Configuration

The Expense Type sets the starting value of Billable? and Reimbursable? on each line; users can still change it.

A new contract replaces an old project code, but people keep logging on the old project. What do you do?

- Delete the old project
- Check Close Time Entry on the old project, and move stray time with Mass Timesheet Operations
- Turn on Display Assigned Tasks Only

Close Time Entry removes the project from every time-entry screen while keeping its history; Mass Timesheet Operations moves time already logged.

With approval by splits, different days of the same timesheet can go to different approvers.

- True
- False

The approval process runs on the timesheet, so all its splits go to the same approver. Splits change what is approved, not who approves.

What do you, the admin, do once so users can connect Outlook to My Timesheets? Select all that apply.

- Create the two Microsoft remote site settings
- Turn on Lightning Web Security in Session Settings
- Connect every user's calendar for them

You add the remote sites and Lightning Web Security; each user then connects their own calendar with + Add.

Match each Klient Timesheet Configuration setting to what it does.

- Copy Time EntriesCopy From Schedule also copies the scheduled hours
- Display Assigned Tasks OnlyOnly tasks the user is assigned to are offered
- Notes RequiredEach time entry needs a note
- Enable Multiple Project RolesA Project Role column appears on My Timesheets

Four of the decisions from this course, each one checkbox, each settable for the org, a profile or a user.
