---
title: "Remove Unworked Scheduled Hours"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3OCAW"
keywords: "remove unworked hours, clean up schedule, remove past unassigned hours, free up scheduled hours, readjust schedule, remove unused hours task, unworked hours date range, schedule tab remove hours, reclaim scheduled hours, remove leftover hours, align schedule with logged hours, logged hours greater than scheduled, not aligned, unassigned resource"
---

# Remove Unworked Scheduled Hours

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3OCAW)*

---

##### Table Of Contents

- [Overview](#YcaACAkz8bX)
- [Prerequisites](#YcaACAk1H2T)

  - [Required Version](#YcaACA0V2gw)
  - [User Permissions](#YcaACAsYNQI)
  - [Existing Data](#YcaACAIPPfC)

- [Navigation](#YcaACAddtEv)

  - [For a Specific Project Resource](#YcaACACh9V8)
  - [For All Project Resources](#YcaACAhFym9)

- [Related Articles](#YcaACA8neUK)

---

# Remove Unworked Scheduled Hours

# Overview

Scheduling hours on Task Assignments is a great way to plan your projects. However, in reality, the actual time spent on a task does not always match your initial estimate.

​

The **Remove Unworked Scheduled Hours** tool was designed to help you readjust your scheduled hours over the course of a project. In just a few clicks, project managers can remove past unworked hours from the schedule, making them available for future assignments.

​

This feature is available at the Klient Task level, either for a specific resource or for all assigned resources, within a given date range.

# Prerequisites

## Required Version

This feature is available as of Klient version 47.0.1.

## User Permissions

To remove unworked scheduled hours, Users need to be added to one of the following Permission Set Groups:

- Klient Admin
- Klient User
- Klient User No Currency

## Existing Data

In order to use this feature, you will need the following data in your Klient system:

- A **Klient Project** of which you are the **Owner**, with related **Klient Tasks**
- Hours assigned to **Project Resources** for those Klient Tasks
- **Worked hours** logged against the Klient Tasks on the assigned Project Resources’ Timesheets

# Navigation

You can remove unworked scheduled hours from the Project Workspace:

1. On the desired Klient Project page, click the **Workspace** button in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HySSj&d=%2Fa%2FN3000001Gndh%2FvpiVtP7rkIoElZpi0kANBYuedNettIq_9jczyVJIlXg&asPdf=false)

1. Click the green **pencil icon** next to the desired Klient Task row.
2. In the **Task Side Panel**, go to the **Schedule** tab.

# Remove Unworked Scheduled Hours

From the **Schedule** tab, there are two ways to remove unworked scheduled hours for a given Klient Task:

- **Individually** for a specific Project Resource
- For **all Project Resources** assigned to the Klient Task

## For a Specific Project Resource

> **Note:** Only the **Project Owner** can remove unworked scheduled hours.

​

Under **Assigned Resources**, locate the desired Project Resource, then click on the dropdown icon and select **Remove Unworked Hrs** in the corresponding row:

![2024-07-22_16-32-28 (1) (2).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000DphR&feoid=00N1P00000A2Spm&refid=0EMN300000BCyOf)

In the popup window, define the **date range** for which unworked scheduled hours should be removed. By default, the date range is from the first day of the task assignment to the last day of the previous calendar week.

​

When you click **Save**:

- The system looks through every **Task Assignment Schedule** record related to the Project Resource within the date range.
- For each Task Assignment Schedule, **daily Scheduled Hours** are reduced to match the actual Hours logged in the Project Resource’s Timesheets.

  - Actual logged hours include **Saved**, **Submitted,** and **Approved** Timesheet Splits.
  - For example, if a resource was scheduled for 8 hours but only logged 4 hours, the scheduled hours for that day are adjusted down to 4 hours.

- If actual logged hours are greater than the Scheduled Hours, the scheduled hours for that day are raised to the logged hours.

  - For example, if a resource was scheduled for 4 hours but logged 8 hours, the scheduled hours for that day are adjusted up to 8 hours.

​

> **Note: **The Task Side Panel does not automatically refresh after the removal of unworked scheduled hours. To view the updated values for **Assigned Hours** and **% effort**, close and reopen the Task Side Panel.

​

## For All Project Resources

> **Note:** Only the **Project Owner** can remove unworked scheduled hours.

​

In the header of the **Assigned Resources** section, click the **Remove hours** icon:

![Screenshot 2024-09-17 231609.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HyNL7&d=%2Fa%2FN3000001GSXe%2FA1CquiNsFjDN5iyILrM2huhCXwJ9PxckIiCyfv58H1Q&asPdf=false)

In the popup window, define the **date range** for which unworked scheduled hours should be removed. By default, the date range is from the first day of the earliest task assignment to the last day of the previous calendar week.

​

When you click **Save**:

- The system looks through every related Task Assignment Schedule record within the date range related to this Klient Task.
- For each Task Assignment Schedule, **daily Scheduled Hours** are reduced to match the actual Hours logged in the corresponding Project Resources’ Timesheets.

  - Actual logged hours include **Saved**, **Submitted** and **Approved** Timesheet Splits.
  - For example, if a resource was scheduled for 8 hours but only logged 4 hours, the scheduled hours for that day are adjusted down to 4 hours.

- If actual logged hours are greater than the Scheduled Hours, the scheduled hours for that day are raised to the logged hours.

  - For example, if a resource was scheduled for 4 hours but logged 8 hours, the scheduled hours for that day are adjusted up to 8 hours.

​

> **Note:** Only Project Resources assigned to the Klient Task are aligned. If someone logged time on the task without a **Task Assignment** on it, their hours are not added to the schedule, and the task’s logged hours stay higher than its scheduled hours. To include them, assign those resources to the task, then align again for the same date range.

# Related Articles

[Scheduling Mode - % Actual Workday](https://krowsoftware.my.site.com/customer/s/article/Scheduling-Modes)

[Task Side Panel Overview](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview)
