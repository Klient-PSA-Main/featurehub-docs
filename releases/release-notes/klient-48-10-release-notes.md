---
title: "Klient 48.10 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QxhKAE"
keywords: ""
---

# Klient 48.10 Release Notes

> This new Klient version includes the ability to drag and drop multiple tasks in the Project workspace, new tooltips on the resource planner as well a certain number of fixes and small improvements. Review the details bel

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QxhKAE)*

---

Released on: 15 December 2023

# Drag and Drop Multiple Tasks in the Workspace

Save time while organizing your project thanks to this small but mighty enhancement to our **Project Workspace**!

You can now **move multiple tasks** at once in the hierarchy of the project by using the **drag and drop** feature of the Workspace grid. Simply hold the SHIFT key to select consecutive tasks, or the CTRL key for non-consecutive tasks, then move the tasks at the desired location.

![User-added image](https://krowsoftware.file.force.com/sfc/dist/version/renditionDownload?rendition=ORIGINAL_Gif&versionId=068N3000003S8df&operationContext=DELIVERY&contentId=05TN3000004Mt5q&page=0&d=/a/N30000002jKP/31NN7mOPOM63pB7oHji_lnEvi_3qPL3XgL3YchsLzLI&oid=00D1a000000ZDhf&dpt=null&viewId=)

While moving tasks, hovering over a collapsed folder automatically expands the subtasks so you can place your selection exactly where it needs to be.

To learn more about this feature, read [Workspace Grid View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Grid-View).

# Customizable Tooltips in the Resource Planner

The **Resource Planner** is more customizable than ever, thanks to two new field sets that define the content of the **information tooltip** for project and task assignments.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000003HKAL&d=%2Fa%2FN30000002aPB%2FP4Y.NZNXPfEscznZGMKMOn6tHygFpKanCyVdcfraoWQ&asPdf=false)

From the **Project Assignment** object, you can edit the **Resource Planner PA Tooltip Fields** field set to determine which fields are displayed when you click on the "i" icon of a Project Assignment row. You can do the same thing for Task Assignment rows by editing the **Resource Planner TA Tooltip Fields** field set of the **Task Assignment** object.

Along with these, we added a tooltip for **Time-Off & Holiday** rows that indicates either the type and duration of the Time Off, or the name and date of the Holiday.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000004WX8H&d=%2Fa%2FN30000003pxF%2FUQNqxxkMWVemQoy1vdhddxycKVoPAZnjo1rCKArOJ.g&asPdf=false)

Read [Edit a Klient Object Field Set](https://klient.force.com/customer/s/article/Edit-a-Klient-Object-Field-Set) to learn more about customizing field sets for your environment.

# Kanban Performance Improvements

In order to improve their loading speed and overall performance, we made the following changes to our **Global Kanban** and **Project Kanban** interfaces:

- When the selected **Group By** value is a lookup field, columns only appear in the Kanban if the corresponding field value is used for at least one task card.

  - ***Note: A larger number of displayed columns may still impede the Kanban's performance. You can use filters to narrow down the number of columns and speed up loading times.*

- To optimize performance, a maximum of **5,000 task cards** can display on the Kanban. You can use filters to narrow down the number of cards matching the defined criteria.
- The Kanban no longer **auto-reloads** when you perform an action such as moving a task card or opening and closing the Task Side Panel. As a result, the view state does not reset and you can keep working more efficiently.

# Operation Fix It - v48.10

We are constantly improving our product and fixing issues found by our developers or communicated to our customer success team. Starting with Klient version 46 and continuing up to version 48, we are doing a correction blitz in our systems. This is the list of fixes brought to you with this release.

## Bill Rate of Split Assignments - C00008783

When a new Task Assignment is created using the **Split Task Assignment** tool, the corresponding Project Assignment's **Bill Rate** is now defined based on the original Project Assignment's Bill Rate, as opposed to the Project Rate Card. This is to prevent discrepancies in cases where the initial Project Assignment's Bill Rate is edited after its creation.

## Time Comment Date on Timesheet Approval - C00010212

We applied a fix to ensure that, when Project Resources log hours in their timesheet, the **Time Comments** appear under the correct date in the **Timesheet Approval** interface, including when the **Klient Configuration** custom setting **Week Start Date** is different from the default value (Monday).

## Disable Project Workspace Export in Assignment View - C00010334

The **Export** button of the Project Workspace is now disabled in **Assignment view**, because this feature is currently not supported. You can still export the Workspace by switching to **Grid**, **Timeline** or **Gantt** view.

## Maintain Kanban View State After Canceled Preset Action - C00010347

The Global and Project Kanban no longer refresh after you select **Save As** or **Rename** from the Preset menu, then click **Cancel**. As a result, unsaved changes remain visible on the interface.

## Edit Start Date and Due Date of Same-Day Tasks - C00010354

The system no longer raises an error when a user attempts to set the **Start Date** and **Due Date** of a Klient Task on the same day from the **Task Side Panel**.

## Rich Text Formatting in Project Status Report - C00010359

The formatting of rich text fields such as **Note** now displays as expected in the **Project Status Report**.

## Fixed Hierarchy of Organization-Wide and Profile-Specific Custom Settings - C00010370

We fixed an issue that was causing Organization-Wide custom settings to override profile and user settings when their value is left blank. The profile-specific settings now always have priority over the organization's defaults.

## Workspace Pencil Icon Disabled During Task Creation - C00010373

To prevent system errors, when you create a new Klient Task in the Project Workspace, the **green pencil icon** – which opens the **Task Side Panel** – is now disabled until the task creation process is complete.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000004Wmte&d=%2Fa%2FN30000003pyr%2FYNJSIhnF3PwbB34JcE8MHTwMLVN9ht9m7xtOEu67KVc&asPdf=false)

## Wrap Text on Kanban Cards - C00010382

We fixed the layout of **Kanban cards** so that fields containing **URLs** and **long text** now wrap inside the card instead of displaying on a single line.﻿

## Hide Templates from TAS Component in My Timesheets - C00010428

Task Assignments related to Klient Projects marked as **Project Templates** or **Task Templates** are now hidden from the **TAS Component** on **My Timesheets**.

## Picklists Fields with --None-- Value Now Visible in Kanban - C00010444

We fixed a display issue in the **Kanban** that caused picklist fields to disappear from the task card when the **--None--** value is selected (no value). Those fields now remain visible and editable directly on the task card.

## Update Proposal Start Date from Related Project - C00010520

When using the **Import from Project** or **Refresh from Project** buttons on a **Proposal** record linked to a Klient Project, the **Start Date** and **End Date** of the proposal are now adjusted to reflect the related Klient Project's values.

## Inconsistent Project Assignment Dates on Resource Planner - C00010639

For clarity purposes, we added an error message when a user attempts to create a **Project Assignment** from the **Resource Planner**, but fails because the specified **Start Date** that is later than the **End Date**.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
