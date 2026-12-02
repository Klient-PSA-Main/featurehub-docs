---
title: "Klient 39.412 - Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kAC4CAM"
keywords: ""
---

# Klient 39.412 - Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kAC4CAM)*

---

# **Klient 39.412 Release Notes**

# Table of Contents

### [**Release Notes**](#Release_Notes)
[**Improvements**](#Improvements)

- [Project Gantt](#Project_Gantt)
- [Mass Timesheet Approval](#Mass_Timesheet_Approval)
- [Calendar Events](#Calendar_Events)
- [Standard Dashboard](#Standard_Dashboard)
- [Other](#Other)

### [**Bug Fixes**](#Bug_Fixes)
[**Known Issues**](#Installation_URLs)
[**Installation URL**](#Installation_URLs)

---

# [Release Notes]

Good (great, amazing even) things come in small packages! In version 39.412, we continue to refine the Assignment view in Project Gantt with dynamic field labels and performance improvements. Timesheet Approvers rejoice! Select-All is finally here. We’re also thrilled to bolster calendar events to support multiple Assignees, and deliver a new dashboard to help bring visibility to Timesheet Splits and associated revenue. As a public service announcement, bugs were squashed in the making of this release.

# [Improvements]

## [Project Gantt]

- We improved performance of the Assignment UI during initial page load and while performing various actions in the Assignment UI interface such as adding and updating hours, creating Project Assignments, moving columns, etc.
- Field labels in the Project Assignment header and Scheduled Revenue column are now handled dynamically, supporting Field label changes.
- Double-click and in-line editing were re-introduced to all Gantt Views. A double-click on the field opens for edit; and, when you click away from the field/cell on the grid, Klient saves the new value without pressing Enter.
- Challenges creating a Task using the new Task Placeholder in the Gantt are resolved.

## [Mass Timesheet Approval]

Gone are the days of selecting individual User rows for Approval! Now you can “select all” on the viewable page in Timesheet Approval to truly mass update/approve/reject/dominate Timesheets in your queue.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9m&feoid=00N1P00000A2Spm&refid=0EM4z000000lzuI)

## [Calendar Events]

Organizations leveraging Calendar Events will notice additional improvements around create and edit actions:

- Events are created for the Task Owner *and *individual Assignees (Project Resource with a Task Assignment) when **Create Event** is checked/enabled on the Task. This way, all Project Resources have a view on their assigned Tasks from the Calendar, rather than only the Owner. Anticipate multiple events - one for each Project Resource assigned to the Task.
- **Assigned To** now gets updated on the Calendar Event when Resource assignment(s) change on the Project Task.
- Now you can create Calendar Events on Task update when you check/enable **Create Event.**

## [Standard Dashboard]

Drumroll please....the **Klient - Timesheet Splits Validation **Dashboard is available as part of the Klient managed package! The Dashboard is intended to help you get a view on Timesheet Splits and associated Revenue for a specified period. You’ll find it in the **Klient Dashboard** folder to share as needed; and, these source Reports are stored in the **Krow Reports** folder:

- Klient - Uninvoiced Timesheet Splits
- Klient - Billable Timesheet Splits
- Klient - Resources Timesheet Splits

![image (6).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9m&feoid=00N1P00000A2Spm&refid=0EM4z000000m0Yc)

## [Other (but equally thoughtful) Changes]

- We updated the Description (viewable in Setup, Object Manager) on Klient Task field **Schedule All Resources **to more accurately describe the behavior. If you didn’t know, when you enable/check Schedule All Resources during Task creation, Klient distributes the value of Estimated Hours evenly across all Resources. Any assignment after creation needs to be manually scheduled. Here’s an example with Schedule All Resources checked:

  - Task Estimated Hours = 100.00

    - Resource/Task Assignment One = 25.00
    - Resource/Task Assignment Two = 25.00
    - Resource/Task Assignment Three = 25.00
    - Resource/Task Assignment Four = 25.00

  - Later, if another Resource is added:

    - Resource/Task Assignment Five = 0.00 (until manually set)

- You’ll see the Project Account auto-populate on the Survey Response record when Survey Responses are created. This was a gap in previous versions which impacted organizations leveraging Survey Scheduler.
- Enhancements to code improve Resource Utilization processing to ensure the job doesn’t fail due to limits on record deletion count. This is important because Klient deletes an existing record and creates a new record with the most up-to-date information during the Resource Utilization Process. So, these improvements mitigate deletion limits and lower the risk of duplicate Resource Utilization records that can sometimes occur when the the job hits the limit and the existing record doesn’t get deleted.
- The Jira Integration now uses the Jira User AccountIdfor sync instead of the Jira User Key, resolving issues with Klient - Jira updates.
- The Project Board now shows actual values, up to two decimal places, instead of rounding to the nearest whole integer.
- The Resource Planner Day view summary roll-up now shows values to two decimal places instead of rounding to the nearest whole integer, alleviating inflation of values.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9m&feoid=00N1P00000A2Spm&refid=0EM4z000000lzuS)

# [Bug Fixes]

- The Timesheet Detail is created with the default Billable setting (ON/OFF) specified on the Task irrespective of the entry source location, i.e. from the Quick Time Entry utility on the Project record page, or Account record page.
- Issue with saving timesheet from ‘Copy from Schedule’ on My Timesheets is resolved - copy away!
- When Tasks are set to “Completed” in My Work, Due Date View, the page properly loads for subsequent action. This resolves the blank page issue reported and you no longer need to refresh.
- The Project column on the Invoice PDF Statement of Expenses table was corrected so that the Project Name doesn’t repeat.
- Invoice Fixed Fee Items with Fixed-Fee Billing Method are now automatically “Included” on the Invoice.

# [Known Issues]

There are a few issues on our radar that we’re targeting for fix in future releases:

- Updates to the Bill Rate from the Assignment UI can result in inconsistent values. We recommend you update Bill Rate(s) on the Rate Card (or directly on the Project Assignment if a Rate Card isn’t assigned).
- Assignment UI WBS grid and the right side table are not editable when the Subtotals option is selected

# [Installation URL]

Production: [https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaE6](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaE6)
Sandbox: [https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaE6](https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaE6)
