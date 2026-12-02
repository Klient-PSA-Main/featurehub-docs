---
title: "Create Klient Tasks from the Project Workspace"
type: "Help Article"
feature: ""
category: ""
published: "2025-07-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3dCAG"
keywords: "create tasks, add task, create and assign tasks, assign tasks, new task, subtasks, divide project into tasks, task creation"
---

# Create Klient Tasks from the Project Workspace

> Explore the Project Workspace, a Klient proprietary interface, and use it to divide your project into tasks and subtasks.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3dCAG)*

---

##### Table Of Contents

- [Overview](#eBcACAP91Du)
- [Prerequisites](#eBcACAXNmeF)

  - [Required Version](#eBcACAPV03k)
  - [User Permissions](#eBcACAw0q6Q)
  - [Existing Data](#eBcACACjYIu)

- [Navigate to the Project Workspace](#eBcACAfBxci)
- [Create Klient Tasks](#eBcACAOWGir)

  - [Parent Tasks and Subtasks](#eBcACA3lEzm)

- [Edit a Klient Task](#eBcACA6E50Z)
- [Delete a Klient Task](#eBcACAiwMk3)
- [Related Articles](#eBcACAbAiTv)

---

# Create Klient Tasks from the Project Workspace

# Overview

The best way to manage large projects is to break them down into smaller parts. For example, if you have a project to design a new website for a client, you would divide it in smaller pieces such as designing the layout, writing the content, programming the backend, and so on, and having different team members assigned to each piece based on their skills and availability.

In Klient, these smaller pieces are called **Klient Tasks**. They are linked to a Klient Project and represent specific actions to be performed to complete the project. You can create as many Klient Tasks as you want within a Klient Project. You can even create multiple levels of task groupings to represent the various deliverables and action items within a group of related tasks, or to group tasks into project phases, for example.

In the example above, you might create a Klient Project named **New Website** and add a Klient Task called **Layout Design**. Then, you could create subtasks of that Klient Task for things like **Build a Site Map**, **Design the Navigation Menu**, **Create a Home Page Mock-Up**, and so on.

You can add Klient Tasks to the Klient Project you created using the **Project Workspace**, one of Klient’s property interfaces. It is specifically designed to create and manage complex project structures that include task dependencies.

Read on to find out how to view your Klient Project in the Workspace and create Klient Tasks from that interface.

# Prerequisites

## **Required Version**

This feature is available as of Klient version 40.

## **User Permissions**

To create a Klient Task, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

## **Existing Data**

In order to use the Project Workspace, you will need access to at least one active Klient Project.

# Navigate to the Project Workspace

The **Project Workspace** is a highly customizable interface that allows you to manage your Klient Project’s tasks and track their progress. With its intuitive click-and-drag design, you can easily organize your work the way you like it without navigating through multiple screens.

The Project Workspace is available from any **Klient Project detailed page**. To open a project, simply type its name in the search bar or select it from a Klient Projects list view. Then, click the **Workspace** button in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000II3LL&d=%2Fa%2FN3000001PGDv%2Fw7NHxZ0gni9GnY1fllkuEiVrnTbdZZKuVsvmcSkcYrc&asPdf=false)

The Project Workspace displays the data that resides in records linked to your project, such as Klient Tasks. This means that if you create, delete or edit tasks from the Workspace, the changes will be saved to these records and reflected everywhere in your system.

> **Note:** When you make a change on the Workspace, make sure to wait until the green checkmark icon appears in the top left corner before changing anything else. Any edits made before a prior edit is confirmed might not save properly.

![image.png](https://klient.quip.com/-/blob/dUeAAAjpI3l/bjyP-GANUKg-bbjS0sYOMQ)

# Create Klient Tasks

There are three ways to create a new Klient Task from the Workspace:

1. Click the large **+ icon** in the grid header.
2. Click the + icon next to the Project row to create a new task at the bottom, or on the task row to create a sibling task immediately after it with the WBS adjusting automatically.
3. Double-click the blue row labeled **Create a new Task** at the bottom of the grid.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IIJbK&d=%2Fa%2FN3000001PHeb%2Fx.DL8Z8gZsWFDvC3MyTvfkUcl3pICbHNk7Owr7J9t2o&asPdf=false)

You can also click on a Klient Task to highlight it and use the following keyboard shortcuts:

- Press **Shift + Enter** to create a Klient Task on the same level as the highlighted Task.
- Press **Ctrl + Enter** to create a subtask for the highlighted Task. *(We will talk about subtasks later in this article.)*

You can then directly type in a name for the Klient Task, press **Enter** to save it. Use those keyboard shortcuts again to add more tasks effortlessly.

Whichever method you choose, a new Task row will appear in your Klient Project’s structure. Click and drag the row anywhere in the grid to move the Klient Task:

![142222F0-1888-48A8-8291-EFD052C70CB4.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000II0le&d=%2Fa%2FN3000001PHgD%2FWbudYuS.sycU93crw85b6HRjB4OZnRYt7PWB8g99cqE&asPdf=false)

Repeat this process to create as many Klient Tasks as you need.

## **Parent Tasks and Subtasks**

In the Workspace, Klient Tasks are presented as a set of cascading folders and subfolders representing the hierarchy of tasks and subtasks. The Klient Project, in the top row, is the root folder. All the other elements in the grid are your Klient Tasks. This hierarchy also forms what is commonly called the project’s **Work Breakdown Structure** (WBS), indicated in the leftmost column of the Workspace.

Parent tasks and subtasks are key elements of the Workspace. They help you visually organize your Klient Project. If a Klient Task has subtasks, you will see a **folder icon** and a **+** or **-** symbol next to its name. Click the symbol to expand or collapse the folder and view or hide the subtasks it contains. Subtasks with no further subtasks have a **file icon** and cannot be expanded or collapsed.

Parent tasks and subtasks are both Klient Tasks. It is only the location of the task in the WBS that makes it a parent task, a subtask, or neither. Parent tasks, however, do have specific behaviors in the Workspace:

- You cannot manually set the **Start Date**, **Due Date**, or **Duration** of parent tasks. These fields are automatically driven by the dates and duration of the subtasks.
- If you change the status of a parent task to **Completed**, all of its subtasks are also automatically marked as completed.
- You cannot create relationships (predecessors) between parent tasks.

A parent task also has values in multiple fields that sum up numbers from their subtasks, such as **Total Estimated Hours from Subtasks**.

# Edit a Klient Task

When you create a Klient Task, you might notice that some fields are already populated. By default, a new task starts on the project Start Date and has a 1-day duration. Also, if the Klient Project is billable, it is automatically marked as Billable. Other project parameters and organization settings may set default values on new Klient Tasks such as its Scheduling Mode.

Wherever the data comes from, you can always edit it directly in the Klient Task, provided that you have the appropriate user permissions. To edit a Klient Task, simply click the pencil icon on the left of the task’s name:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IIAbG&d=%2Fa%2FN3000001PHhp%2Fw2jBw4Fz46jCIYyVXZUzddOwA1XzTj2ue69B6UrHa2U&asPdf=false)

This will open the Task Side Panel, where you can view and edit the Klient Task’s details and perform other actions. To learn more, read our [Task Side Panel Overview](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview) help article.

# Delete a Klient Task

To delete a Klient Task, simply click on the corresponding row to highlight it, and then either click the **Delete Tasks **option in the Actions Context Menu in the Workspace toolbar or right-click and delete the selected task(s) or press **Delete** on your keyboard.

![image](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IIHOE&d=%2Fa%2FN3000001PHjR%2FD38VooebjXNQKVHY.0Y8RfxtOtHh2eqrMqQnhMnY6l4&asPdf=false)

!

> **Note:** You cannot delete a Klient Task if one or more Timesheet entries have been logged against it. Only the Project Owner and Task Owner have the ability to delete a task.

# Related Articles

[Create Klient Tasks from the Project Kanban](https://krowsoftware.my.site.com/customer/s/article/Create-Klient-Tasks-from-the-Project-Kanban)

[Klient Task - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Task-Object)

[Project Workspace Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview)
