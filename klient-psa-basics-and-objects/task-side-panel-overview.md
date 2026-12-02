---
title: "Task Side Panel Overview"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKTuCAO"
keywords: "task side panel, edit task without leaving page, task panel tabs, schedule tab, checklist tab, time tab task, spend tab, subtask tab, task popup, task details panel, quick edit task, hide task panel tabs, side panel keyboard shortcuts"
---

# Task Side Panel Overview

> Learn more about the different tabs of the Task Side Panel and how they can help you manage your Klient Tasks more efficiently.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKTuCAO)*

---

##### Table Of Contents

- [Overview](#VGNACAejD4v)
- [Prerequisites](#VGNACAi88zv)

  - [Required Version](#VGNACA1Eakm)
  - [User Permissions](#VGNACA7EX3w)
  - [Custom Settings](#VGNACAP9MUT)
  - [Existing Data](#VGNACAcyQng)

- [How to Access](#VGNACAuHp9u)

  - [Project Workspace](#VGNACAp8IrF)
  - [Global and Project Kanban](#VGNACAQvAzK)
  - [Resource Planner and Project Resource Plan](#VGNACAG4Y1e)

- [Task Side Panel Tabs](#VGNACAG8lF1)

  - [Details Tab](#VGNACA4dtXH)
  - [Predecessor Tab](#VGNACAxg5Hk)
  - [Schedule Tab](#VGNACASAVYu)
  - [Repeat Tab](#VGNACAo8r66)
  - [Notes Tab](#VGNACAgEUoU)
  - [Files Tab](#VGNACApHEAH)
  - [Checklist Tab](#VGNACAtP57E)
  - [Spend Tab](#VGNACACOd2Z)
  - [Subtask Tab](#VGNACAdr19r)
  - [Time Tab](#VGNACAK2VVb)

- [Keyboard Shortcuts](#VGNACAhnhvw)
- [Related Articles](#VGNACAddrbP)

---

# Task Side Panel Overview

# Overview

The **Task Side Panel** is a Klient component that allows you to review and edit a Klient Task’s details without leaving the page you are currently viewing.

It can be launched from Klient interfaces and opens as popup over the current page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HvNsb&d=%2Fa%2FN3000001FHCr%2FLaqay4_mAAtK6o0aPC4tTjhouKmjSydgaO4qlxn2Z9M&asPdf=false)

The Task Side Panel has multiple tabs where you can view the Klient Task’s details and financial information, schedule assignments, manage the checklist, create time entries, and more.

# Prerequisites

## Required Version

This feature is available as of Klient version 40.

## User Permissions

The Task Side Panel is accessible to users in all 5 default Klient Permission Set groups.

## [Custom Settings]

System Administrators can personalize the Task Side Panel for their organization by editing the **Klient User Configuration** Custom Settings below :

- **Default Side Task Panel to Time Tab:** Displays the **Time** tab by default when opening the Task Side Panel.
- **Default Side Task Panel to Schedule Tab:** Displays the **Schedule** tab by default when opening the Task Side Panel.
- **Disable Chatter Tab in Side Task Panel:** Hides the **Chatter** tab from the Task Side Panel.
- **Disable Checklist Tab in Side Task Panel:** Hides the **Checklist** tab from the Task Side Panel.
- **Disable Detail Tab in Side Task Panel:** Hides the **Details** tab from the Task Side Panel.
- **Disable Files Tab in Side Task Panel:** Hides the **Files** tab from the Task Side Panel.

  - ***Note:** the Files tab is only visible when accessing the Task Side Panel from the Kanban.*

- **Disable Notes Tab in Side Task Panel:** Hides the **Notes** tab from the Task Side Panel.
- **Disable Predecessor Tab in Side Task Panel:** Hides the **Predecessor** tab from the Task Side Panel.

  - ***Note:** the Predecessor tab is only visible when accessing the Task Side Panel from the Kanban.*

- **Disable Repeat Tab in Side Task Panel:** Hides the **Repeat** tab from the Task Side Panel.
- **Disable Spend Tab in Side Task Panel:** Hides the **Spend** tab from the Task Side Panel.
- **Disable Schedule Tab in Side Task Panel:** Hides the **Schedule** tab from the Task Side Panel.
- **Disable Subtask Tab in Side Task Panel:** Hides the **Sub-Task** tab from the Task Side Panel.
- **Disable Time Tab in Side Task Panel:** Hides the **Time** tab from the Task Side Panel.

​The following **Timesheet Configuration** Custom Setting can also modify the appearance of Task Side Panel:

- **Disable Task Time Entry:** Hides the **Time **tab from the Task Side Panel.

​The following field sets of the **Klient Task** object can be edited to control the contents of the Task Side Panel:

- **Sub-Task Details:** Defines the content of the Task Side Panel **Sub-Task** tab.
- **Task Detail:** Defines the content of the Task Side Panel **Details** tab.
- **Task Financials:** Defines the content of the Task Side Panel **Spend **tab.

## Existing Data

In order to view the Task Side Panel, you will need access to at least one Klient Project.

# How to Access

The Task Side Panel is accessible from the following Klient interfaces:

- Project Workspace
- Project Kanban
- Global Kanban
- Resource Planner (light version, only shows Details and Schedule tabs)
- Project Resource Plan (light version, only shows Details and Schedule tabs)

## Project Workspace

To open the Task Side Panel from the Workspace, simply click the **green pencil icon** next to any Klient Task:

![image (4).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HvYCr&d=%2Fa%2FN3000001FHET%2F4_QmHvNNiKqjbUqeIQ.8LBiE6a.w10p6.0JlB4Et5qA&asPdf=false)

​

You can also double-click any row in Chart view to open the corresponding Klient Task Side Panel.

## Global and Project Kanban

From any Task card in the Kanban, click the **pencil icon** to open the Task Side Panel.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HvNB7&d=%2Fa%2FN3000001FH82%2FUAfDvSXTKNRlauxmuLmQ2e2A1yRbNq.vJ_RG2dXn6GQ&asPdf=false)

​

​

## Resource Planner and Project Resource Plan

In the Resource Planner and project-level Resource Plan, the Task Side Panel is only available from the **Scheduled **view.

​

Here is how to open it:

1. Click the **cog icon** in the top view options and select the **Scheduled** view.
2. Click the **+ icon** next to a Project Resource to display their assignments.

  - In the Project Resource Plan, this will directly expand the list of tasks to which the resource is assigned.
  - In the Resource Planner, this will expand the list of Klient Projects the resource is assigned to. Click the **+ icon** to further expand the list and show the tasks to which the resource is assigned within this project.

3. Click the **pencil icon** next to a Klient Task to view it in the Task Side Panel.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HvUNm&d=%2Fa%2FN3000001FHG5%2FWirxQExHM93PBcQSQWxEw4GVTkcuedSnRu0QzfWpFgc&asPdf=false)

​

# Task Side Panel Tabs

Click on the tabs at the top of the Task Side Panel to navigate between the different views and Klient Task data. Each tab gives you access to specific information and options.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HvXOt&d=%2Fa%2FN3000001FHHh%2FfZ3BMaL7YyW54rg7lttLKjybSw.N98yGKc79Z7iV88U&asPdf=false)

> **Note:** Depending on the custom settings defined by your System Administrator, you may not see all the tabs described below in your Klient environment. See the [Custom Settings](#CustomSettings) above for more information.

## Details Tab

In this tab, you can view and update the Klient Task’s basic information such as its name, description, due date, status, priority, and more. Make sure to click **Save **or **Save & Close** at the top or bottom of the page after making any changes.

## Predecessor Tab

This tab is only available when you open the Task Side panel from the **Workspace**. It allows you to create dependency relationships between this Klient Task and other tasks in the Klient Project. The dependencies defined here are represented as orange lines that connect tasks together in the **Workspace Chart**. These relationships can also be added, updated and deleted directly in the Workspace Chart.

​

To add a Predecessor to a task:

1. Click **Add Row** at the bottom of the list.
2. Select the **Task **on which this task is dependent.
3. Select the relationship **Type**.
4. Indicate a **Lag** duration, in days, between the two tasks (optional).
5. Click the **Save** button next to the row you just created.

For more information on task dependencies, read our Help article about the [Workspace Chart View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Timeline-View).

## Schedule Tab

The Schedule tab lists existing Task Assignments. It also lets you assign additional Project Resources or teams to the selected task, and modify the details of the existing assignments:

![2024-07-22_15-05-37 (1) (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMDb&feoid=00N1P00000A2Spm&refid=0EMN300000BCxHJ)

- The **Owner** checkbox indicates which Project Resource is the Klient Task Owner. Check the box next to a different Project Resource to change the Task Owner.
- The **Role** is typically pulled from the resource’s Project Assignment. This will define the Bill Rate used when the resource logs time on that task.

  - A Project Resource can have more than one Project Assignment if they have multiple roles (typically with different Bill Rates) on a project. Click the role shown here to set a different one for Project Resources who have multiple Project Assignments.

- Click the **Start Date** or **End Date** fields to edit the dates of a resource’s assignment.

  - The default values are the Klient Task’s Start Date and Due date, but you can pick different dates manually for each Project Resource by double-clicking the date you want to change.
  - The **Klient Task**’s Start Date and Due Date will automatically adjust based on the earliest Task Assignment Start Date and the latest Task Assignment End Date. This means that if you change the date range of an assignment, it might affect the Start Date or Due Date of the Klient Task.

- You can enter values under **Hours** and **%** to schedule working hours for each Project Resource.

  - To enter a value, click the field, type the desired number and press **Enter**.
  - If you make a Task Assignment based on percentage, the hours will be calculated based on the Project Resource’s Work Schedule in the defined date range.
  - If you make a Task Assignment based on hours, the percentage will be calculated based on the Project Resource’s Work Schedule for the defined date range.

- Check the **Hold** box to add a visual indicator in the Resource Planner that the Task Assignment is on hold. The Project Resource will still be able to log time against the Klient Task, and scheduled hours marked as On Hold are still included in overall calculations.
- Click the Dropdown icon

  - Select **Edit Schedule** to open the Task Assignment Schedule details in a popup window.
  - Select **Assignment Split** to split a Task Assignment if you want to assign it to a different Project Resource for only a part of its duration. To learn more read [Split Task Assignments](https://krowsoftware.my.site.com/customer/s/article/Split-Task-Assignments)
  - Select **Remove Unworked Hrs **to readjust your scheduled hours over the Task. To learn more read [Remove Unworked Scheduled Hours](https://krowsoftware.my.site.com/customer/s/article/Remove-Unworked-Scheduled-Hours)

- Click on the **Notify by email** icon to send an email notification regarding the task assignment to the task assignment owners. Email can be sent one or multiple times. A **copy of the email** is automatically logged in the **activity **against the Project and Task.
- Click the **X icon** next to a Task Assignment to delete it. You cannot delete a Task Assignment if the Project Resource is marked as Owner. You must switch ownership to a different Project Resource before deleting the assignment.

Type the name of a Project Resource or a team in the **Add Resource** bar to create a new assignment. If you select a team, Klient will create a new Task Assignment for each active team member who is not already assigned to the task.

Under **Available Resource**, you can browse the list of resources or search by team, role, skill or availability status. Click the **+** next to a resource or a team to create a Task Assignment for them.

Click on **Time & Actuals** to expand that section and see a breakdown of scheduled and logged hours for each Project Resource assigned to the task.

## Repeat Tab

The Repeat tab allows you to quickly create recurring tasks for ongoing work such as maintenance or reporting. Select a frequency, a start date, and an end date, and the system will automatically create tasks with the same settings as the original one, including task assignments, but with different start and due dates.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HvXYY&d=%2Fa%2FN3000001FHKv%2Fn4D2rtUhPu4bfCf4c6Z30wy9F1Zc.JnTViQ4jcwhbpQ&asPdf=false)

​

## Notes Tab

Here, you can add a note about the Klient Task. The notes, listed in order of creation, will be visible to all Users who have access to the Klient Task.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HvRco&d=%2Fa%2FN3000001FHMX%2Frna7h7U02V0.8Ww2vQSS4A.oxFg4_6QEMGTY45I8fO0&asPdf=false)

Click the **cog icon** to edit a note, or the **trash can icon** to delete it.

> **Note:** In order to view Notes on the Klient Task page itself, you must add the **Notes & Attachments** related list to the **Klient Task** page layout. [Click here](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions.

## Files Tab

The Files tab lists all files attached to the Klient Task. Click on the name of a file in the list to preview it, or click the **download icon** to save it on your computer.

You can also attach a new file by clicking **Upload Files** or by dragging and dropping a file in the upload area.

![uploads_image_vG6O1UCPhryYimQAHdFIBMqzw8u4oD_2EDF2AF5-A18C-49EC-9A46-20B31800C16D (4).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMDb&feoid=00N1P00000A2Spm&refid=0EMN300000BCyBl)

> **Note:** In order to view the Files attached to a Klient Task on the Klient Task page itself, you must add the **Files** related list to the **Klient Task** page layout. [Click here](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions.

## Checklist Tab

In the Checklist tab, you can create a to-do list for everything that pertains to this task, and check off list items as you complete them.

To add an item to the checklist, type any text in the **Add Checklist** field, then press the **Enter** key. You can add as many items as required. Drag and drop checklist items within a group to rearrange tasks. Use the **pencil icon** to edit a checklist item, and the **X icon** to delete it.

The checkbox on the left of any item can be used to indicate that the item is complete. This adds the name of the Project Resource who checked the box under **Completed By** with a timestamp. Toggle on **Hide Completed **button to hide the completed tasks.

​

![2024-08-12_18-02-31.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HvIeR&d=%2Fa%2FN3000001FHPl%2FuhGvcndYQ42r374n5ZJOoQ7jmWbLj13XpIAQKAZ_0ik&asPdf=false)

​

​If the Klient Task field **Enable Task Completion From Checklists** is checked, the Task will automatically be marked as Completed when all the items in the list are checked. Then, if you add a new checklist item after the task is marked as Completed, the Task Status will revert back to In Progress.

## Spend Tab

This tab presents data from the Klient Task related to Financials and Hours.

> **Note:** The information shown in the Spend tab is read-only. It will get updated automatically as time and expenses are logged against the Task.

## Subtask Tab

This tab contains a list of all subtasks of which the current Klient Task is a parent. Click the **New Sub Task** button to create a new Klient Task under this task.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HvYG5&d=%2Fa%2FN3000001FHRN%2FBT68h1qPdIUv8KKGUp4wGa.O2r46IOPSQxzoLN_Mpis&asPdf=false)

## Time Tab

The Time tab contains a list of all time entries logged against the Klient Task. Click the **cog icon** next to a specific row to view or edit its details, or the **X icon** to delete it.

You can add time entries to the task directly from this tab. Simply click the **Add New Time** button, enter all the requested information, then click **Save**.

Alternatively, you can use the Timer to easily monitor the time you spend on the Task. Just press the **Start** button when you begin your work. Pressing **Stop** will launch the **Add New Time** process and automatically fill the Hours field with the Timer’s value.

Time entries added from the Time tab will also be visible in My Timesheet.

​

> **Note:** You cannot have more than one timer running at a time. If you start a timer on Task A, later navigate to Task B and start the timer again, you will lose track of the time you worked on Task A. In other words, the timer’s data does not save automatically; you must fill and save the time entry form when you stop the timer in order to save the hours into your timesheet.

# Keyboard Shortcuts

Here is a summary of the keyboard shortcuts you can use to perform certain actions in the Task Side Panel.

| Keyboard Shortcut | Description |
| --- | --- |
| Ctrl + S | Save changes made in the Panel. |
| Ctrl + Shift + S | Save changes and close the Panel. |
| Escape | Close the Panel without saving. |
| Ctrl + Delete | Delete the Klient Task (a confirmation popup will appear) |

# Related Articles

[Project Workspace Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview)

[Global Kanban Overview](https://krowsoftware.my.site.com/customer/s/article/Global-Kanban-Overview)

[Project Kanban Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Kanban-Overview)

​
