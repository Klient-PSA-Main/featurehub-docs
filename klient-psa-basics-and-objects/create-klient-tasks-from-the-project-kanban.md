---
title: "Create Klient Tasks from the Project Kanban"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3iCAG"
keywords: "add task from kanban, create task kanban board, quick add task, new task kanban column, add task to board, kanban task creation, edit delete task kanban, drag task kanban, quick add bar"
---

# Create Klient Tasks from the Project Kanban

> The Kanban is a visual tool that helps you track the progress of your project with intuitive click-and-drag functionalities. In this article, you will find out how to add Klient Tasks directly from the Project Kanban.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3iCAG)*

---

##### Table Of Contents

- [Overview](#GBHACAed55m)
- [Prerequisites](#GBHACAWVUCK)

  - [Required Version](#GBHACA6xyRD)
  - [User Permissions](#GBHACA7EzQP)
  - [Existing Data](#GBHACAuKduh)

- [Navigate to the Project Kanban](#GBHACAsRZjy)
- [Create Klient Tasks](#GBHACArd0oI)

  - [Add a Klient Task from the Quick Add Bar](#GBHACAK2DhB)
  - [Add a Klient Task from the Kanban Columns](#GBHACAgS85I)

- [Edit a Klient Task](#GBHACAlkSkO)
- [Delete a Klient Task](#GBHACAvFDXA)
- [Related Articles](#GBHACAvH43B)

---

# Create Klient Tasks from the Project Kanban

# Overview

Because there are different types of projects, Klient offers you different ways to manage them. This gives you and your team members the flexibility to choose the tools that maximize your efficiency.

Previously, we went through the basics of Klient Tasks and how to create them from the Project Workspace. Now let’s have a look at the **Project Kanban**, another useful Klient interface that helps you track the progress of your Klient Tasks.

For example, in a website design Klient Project, your team’s Designer could display all the design-related Klient Tasks in the Kanban and group them by Status. They could then use the Kanban as a to-do list, dragging each task from one column to the next as the work progresses.

In this article, you will learn how to use the Project Kanban to add Klient Tasks to your existing Klient Project.

# Prerequisites

## Required Version

This feature is available as of Klient version 39.2.

## User Permissions

To create a Klient Task, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

## Existing Data

In order to use the Project Kanban, you will need access to at least one active Klient Project.

# Navigate to the Project Kanban

The Project Kanban is available from any **Klient Project detailed page**. To open a project, simply type its name in the search bar or select it from a Klient Projects list view. Then, click the **Kanban** button in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2dKf&d=%2Fa%2FN3000001IIqj%2FjqGur3z7PhmHUZHnhs2ywy4ljdIwpx4SX6WYTEWJCQI&asPdf=false)

# Create Klient Tasks

When you open the Kanban, the project’s existing tasks (if any) will display in the following layout:

![Screenshot 2024-08-01 114908.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2dMH&d=%2Fa%2FN3000001IIsL%2Fd0w5IYpldROeoBx6yuBHw_TBOBz1OSOiBdIeyTW44A4&asPdf=false)

By default, Klient Tasks are grouped in columns representing task statuses. You can pick a different grouping option in the **Group By** menu. Any picklist field of the Klient Task object can be used for the Kanban columns.

There are two ways to add a Klient Tak to the Kanban: from the **Quick Add bar** and with the **+ icon** at the top of each column.

## Add a Klient Task from the Quick Add Bar

The **Quick Add bar** is located in the top left corner of the Kanban interface. Type in a Task name and press `Enter` to create a new task that will be automatically added to the Kanban.

![Screenshot 2024-08-01 115343.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2dNt&d=%2Fa%2FN3000001IItx%2FBJmEDy5rHlJ2mfx2YDIMB3oIdFUBVfFe0pPZoDvmaP4&asPdf=false)

​

The Klient Task will appear in the column corresponding to the default value for the selected grouping option. Typically, this means tasks will be added to the **Not Started** column if the Kanban is grouped by Task Status. If there is no default value for the selected grouping field, the task will appear in the **None** column.

Klient Tasks created from the Quick Add bar will be mostly empty, although the project parameters and your organization settings may populate default values on new Klient tasks, such as the Scheduling Mode. The task Start Date, Duration and Due Date, however, will be empty and need to be manually filled after task creation for optimal results.

​

## Add a Klient Task from the Kanban Columns

You can also create a Klient Task directly into the desired column by clicking the **+ icon** in the column header or at the bottom of the column in existing tasks:

![Screenshot 2024-08-01 120440.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2dPV&d=%2Fa%2FN3000001IIvZ%2Fguvsui5L5_Rfn6mprYzXUKPhuqxZLuQC2Di_eXrZEAE&asPdf=false)

This will launch the **Create Task** popup:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2dR7&d=%2Fa%2FN3000001IIxB%2Fw3dsqDhCoxpSrmhRGN1peK95AdR_neyiZ6nyI_2woUE&asPdf=false)

​

While the **Task Name** is the only mandatory field, you can fill any other fields that are relevant for your Klient Task:

- **Task Name:** Give your Klient Task a meaningful name that will help users identify it across the platform.
- **Assign to:** Type the name of the Project Resource who is accountable for the completion of the task.
- **Start Date:** Specify the date on which the task is expected to start.

  - If no value is entered, the current date will be set as Start Date.

- **Due Date:** Specify the date on which the task is expected to be completed.
- **Description:** Enter some information to help Users understand the nature and scope of the task.
- **Status:** By default, this field is set to **Not Started**.

  - If the Kanban uses Status as a grouping option, the selected value will correspond to the column header you clicked to create the Klient Task. In this case, selecting a different value will move the Klient Task to a different column.

- **Task Rate:** Enter the hourly rate charged to the client for this Klient Task. Hours logged against a billable task with a Task Rate will be billed at this specific Task Rate, regardless of the resource who works on the task and their role.

  - If no value is entered, the Bill Rate will be based on the Bill Rate defined on the Project Assignment of the Project Resource who logs time. The Project Assignment Bill Rate itself can come from the Project Rate Card associated with the Klient Project, if any, of the Project Resource default Bill Rate.

- **Role:** Enter the Role required to perform the Klient Task. In large teams, this can help you search for and assign the right Project Resource.
- **Duration:** Indicate how long the work on the Klient Task is expected to take, in days. By default, weekends are excluded from this calculation.

  - If you specify a **Start Date** and a **Due Date** for this Klient Task, the difference between those two dates will be set as the Duration and will override your input.

- **Billable:** If you check this box, the Klient Task will be billed to the Account associated with the Klient Project.
- **Estimated Hours:** Enter the number of work hours the task is expected to take to complete. This will come in useful when creating Task Assignments.
- **Milestone:** Check this box if you want to mark this Klient Task as a Milestone Task.

  - For more details, read our help article about [Milestone Tasks](https://krowsoftware.my.site.com/customer/s/article/Milestone-Tasks).

- **Milestone Payment:** Enter the amount to be billed to the customer once the Milestone Task is completed.

  - This field will not be taken into account if the **Milestone** box is unchecked.

- **Scheduling Mode: **Select the Scheduling Mode that will be used when assigning resources to the task.

  - If no value is selected, the Default Scheduling Mode from the Klient Project will be used.
  - To learn more about [Scheduling Modes](https://krowsoftware.my.site.com/customer/s/article/Scheduling-Modes).

When you are ready, click **Save** at the bottom of the popup window to create the Klient Task.

Once created, a new Task card will appear in the selected column of the Kanban:

![Screenshot 2024-08-01 121215.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2YUg&d=%2Fa%2FN3000001IIyn%2F0Z1k1t_eFZcI8euAAVbHCa6WGW83YROUScjMW_kirD8&asPdf=false)

> **Note:** The order of the Task cards in the Kanban depends on the option selected in the **Sort By** menu. This means that newly created Klient Tasks might not always appear at the top of the column. If you have difficulty locating a Klient Task, type its name in the **Find **search bar.

# Edit a Klient Task

All the fields you fill in upon creation and many other Klient Task fields are editable, provided that you have the appropriate user permissions. The easiest way to edit a Klient Task from the Kanban is to click one of the two icons in the bottom right corner of the Task Card:

![Screenshot 2024-08-01 135536.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2YRh&d=%2Fa%2FN3000001IJ0P%2Fy7tGJ1szixIDK_F9CzLn6ndDNjhpPkqXWexNSVWZ.AM&asPdf=false)

- The **View in Salesforce icon** opens the standard Klient Task record page.
- The **Pencil Icon** opens the **Task Side Panel**, where you can view and edit the Klient Task’s details and perform other actions. To learn more, read our [Task Side Panel Overview](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview) help article.
- The** Move Task Icon **opens a modal popup that shows the task tree hierarchy to move the task. The selected task will be the parent of the current Task.
- The **Task Time Icon** opens the Time tab in the **Task Side Panel** to log Time.

# Delete a Klient Task

To delete a task, simply click the **Pencil Icon** on the desired Task Card, then click the **trash can icon** in the navigation bar of the Task Side Panel.

![2024-08-01_14-52-21.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2dSj&d=%2Fa%2FN3000001IJ21%2FNRgDXIXs.PN8ZX.7p.A4nm.YkdReYANa0BY1pdge40w&asPdf=false)

> **Note:** You cannot delete a Klient Task if one or more Timesheet entries have been logged against it. Only the Project Owner and Task Owner have the ability to delete a task.

# Related Articles

[Create Klient Tasks from the Project Workspace](https://krowsoftware.my.site.com/customer/s/article/Create-Klient-Tasks-from-the-Project-Workspace)

[Klient Task - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Task-Object)

[Project Kanban Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Kanban-Overview)
