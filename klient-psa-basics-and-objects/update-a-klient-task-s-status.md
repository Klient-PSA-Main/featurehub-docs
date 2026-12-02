---
title: "Update a Klient Task’s Status"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxGXCA0"
keywords: "change a task status, mark task complete, set task to in progress, update task progress, task workflow status, move task on kanban, task status not updating, complete a task, task done, change status in workspace, task progress tracking, who can change task status, parent task Not Started updates children, subtasks reset to Not Started, task status reset"
---

# Update a Klient Task’s Status

> Use the Status field of your Klient Tasks to make sure your team has visibility on the project’s progress.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxGXCA0)*

---

##### Table Of Contents

- [Overview](#FPYACAGJrGm)
- [Prerequisites](#FPYACAHZJMg)

  - [Required Version](#FPYACA9GTvU)
  - [User Permissions](#FPYACAe5MEn)
  - [Custom Settings](#CustomSettings)
  - [Existing Data](#FPYACAep2Kk)

- [Update the Task Status](#FPYACACCk5y)

  - [From the Project Workspace](#FPYACA1mboH)
  - [From the Project Kanban](#FPYACAg1TnP)
  - [Automatic Status Updates](#FPYACA67GoZ)

    - [Logging Hours](#FPYACA0wXhI)
    - [Enable Task Completion from Checklists](#FPYACAG1MbR)
    - [Parent Tasks and Subtasks](#FPYACA45D4t)

  - [Advanced features](#FPYACAirLI0)

- [Related Articles](#FPYACADjbL8)

---

# Update a Klient Task’s Status

# Overview

One of the many benefits of Klient is that it allows your team to work better together. Thanks to projects and assignments, you always know who is working on what, and which task should be tackled next.

The Klient Task’s **Status** field plays an important role in this regard. When you update the Status of a task, you are informing your team that a new stage has been reached in the task’s progression and that actions might be required.

In this article, we will look at the Status field of Klient Tasks and how you can update it to keep your team informed.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To update the Status field of a Klient Task, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

##

## []Custom Settings

The following Klient Trigger Setting has an impact on some automations that affect the Status of Klient Tasks:

- **Disable Task Auto-Completion:** If checked, completing a parent task does not automatically set its subtasks as Completed.

##
Existing Data

To view and update a Klient Task, you will need the following data in your Klient system:

- At least one active **Klient Project**
- At least one **Klient Task** within that project
- A **Project Resource** linked to your user profile andassigned to that Klient Task.

#
Update the Task Status

> **Note:** The elements presented in this article reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

​

The Status of a Klient Task can be updated manually. The easiest ways to do this are from the **Workspace** or the **Kanban**.

## From the Project Workspace

1. On the desired Klient Project details page, click the **Workspace** button in the toolbar.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdNiK&d=%2Fa%2F4z000000Luis%2FKCWyd5uPAsY.Cvl1AtJIsUILj9IwXsNyoX6dAKTc82I&asPdf=false)

1. If the Status column is not visible in the Workspace, **right-click** anywhere in the grid, then under **Show columns**, check **Status** to add it.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdNiP&d=%2Fa%2F4z000000Luix%2FfQXk0BaaeHs31FY8VeZG4.iQ7SQxwf.8_TrvMtSjeVk&asPdf=false)

​

1. In the desired Task row, double-click the **Status** cell.
2. Select a value in the drop-down menu, then click anywhere on the screen or press the **Enter** key to save your changes.

> **Note:** Only the Task Owner or the related project’s Owner can change a Klient Task’s status to **Completed**.

##
From the Project Kanban

1. On the desired Klient Project details page, click the Kanban button in the toolbar.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdNiU&d=%2Fa%2F4z000000Luj2%2FNysTo_FBNGX7gBd3FImlQdeLns5tDhCiVwUInlV9XGo&asPdf=false)

1. Make sure that the grouping option selected in the Group By menu is **Status**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdNiZ&d=%2Fa%2F4z000000Luj7%2FqKPBxgI_vf2GR56___IQa4A0HGffeki1IV89zEceVJo&asPdf=false)

1. Locate the desired Task Card, then click and drag it into the appropriate Status column.

![User-added image](https://krowsoftware.file.force.com/sfc/dist/version/renditionDownload?rendition=ORIGINAL_Gif&versionId=0684z00000RdNsT&operationContext=DELIVERY&contentId=05T4z00001LLunN&page=0&d=/a/4z000000LujH/8zz5VSXoxgrHnjSyM4wBSMOWi23pKEfLwpqS43xLqAs&oid=00D1a000000ZDhf&dpt=null&viewId=)

> **Note:** Only the Task Owner or the related project’s Owner can change a Klient Task’s status to **Completed**.

##
Automatic Status Updates

Some actions you perform in Klient can also affect the Status of Klient Tasks.

### Logging Hours

A Klient Task marked as **Not Started** automatically updates to **In Progress** when hours are logged against it in a Timesheet.

### Enable Task Completion from Checklists

A **Checklist** is a to-do list for everything that needs to be done to complete the task. You can create one from the Checklist tab of the Task Side Panel, and check off list items as you complete them.

The **Enable Task Completion from Checklists** box is checked by default for Klient Tasks. When it is checked, the task is automatically marked as **Completed** once all the items in the list are checked. Then, if you add a new checklist item after the task is marked as Completed, the Task Status will revert back to **In Progress** until all items are checked again.

### Parent Tasks and Subtasks

A parent task marked as **Not Started** automatically updates to **In Progress** when the status of at least one of its subtasks is set to **In Progress**.

By default, when a parent task is set to **Completed**, all of its subtasks are automatically set to Completed as well. Inversely, the parent task’s Status automatically changes to Completed if all its subtasks are manually set to Completed.

A system administrator can check the **Klient Trigger** custom setting **Disable Task Auto-Completion** if they do not want subtasks to complete automatically when their parent’s Status is set to Completed. However, parent tasks will still be marked as Completed once all their subtasks are complete.

When a parent task is set back to **Not Started**, every task below it (its subtasks, and their own subtasks at every level) is set back to Not Started as well, and their **% Complete** goes back to 0. Subtasks that are already **Completed** keep their status. The **Disable Task Auto-Completion** setting does not change this.

The same thing happens when a parent task’s **% Complete** drops to 0, because that moves the parent itself to Not Started.

**Tip:** If a whole branch of a project suddenly shows Not Started, look at the top task of that branch first. The change made to that one task is what reset the tasks below it.

## Advanced features

Your organization’s System Administrator can add values to the Status picklist of the Klient Task object as required. For more information, see [Update the Picklist Values of a Field](https://krowsoftware.my.site.com/customer/s/article/Update-the-Picklist-Values-of-a-Field).

​

# Related Articles

[Task Side Panel Overview](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview)
[Project Workspace Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview)
[Project Kanban Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Kanban-Overview)
[Klient Task - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Task-Object)
