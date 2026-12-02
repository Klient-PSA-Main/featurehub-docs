---
title: "Workspace Grid View"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Py8VCAS"
keywords: "grid view workspace, spreadsheet view tasks, editable columns tasks, cascading folders tasks, create task in grid, edit task grid, delete task grid, grid columns field set, task list view workspace, keyboard shortcuts grid, WBS field, WBS report, work breakdown structure report, WBS number field name"
---

# Workspace Grid View

> Learn how to navigate through your project using the Grid View of the Klient Project Workspace and Global Workspace.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Py8VCAS)*

---

##### Table Of Contents

- [Overview](#dfRACAGy6QH)

  - [Which Workspace Am I Using?](#dfRACApygyv)

- [Prerequisites](#dfRACAsaUls)

  - [Required Version](#dfRACAFMczI)
  - [Upgrade Considerations](#dfRACA4auht)
  - [User Permissions](#dfRACAu0lnR)
  - [Custom Settings and Field Sets](#dfRACAJ4C1c)
  - [Existing Data](#dfRACAAajgf)

- [How to Access](#dfRACAatcAW)

  - [From the Project Workspace](#dfRACAvnEmr)
  - [From the Global Workspace](#dfRACAd1AGT)

- [Navigation](#dfRACAL5xXl)

  - [Tasks and Subtasks](#dfRACAvpTyn)
  - [Grid Columns](#dfRACAbkee7)
  - [Task Actions](#dfRACAa6Kwv)

    - [Create a New Klient Task](#dfRACATJ6L0)
    - [Edit a Klient Task](#dfRACAD9pF6)
    - [Delete a Klient Task](#dfRACArUeTB)

  - [Keyboard Shortcuts](#dfRACAFlYva)

- [Related Articles](#dfRACAclDjA)

---

# Workspace Grid View

# Overview

*Starting in version 43.7 as a beta release and version 48.9 as a generally available feature, Klient has revamped its Workspace interfaces to bring you an enhanced experience and modernized features. This article describes the Grid view as featured in the new Workspace. To learn more about the legacy Workspace Grid view available on earlier Klient versions, read [Workspace Grid View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Grid-View-Legacy-Version) (Legacy Version).*

In Klient, the Workspace is an interface that gives you an overview of your tasks and the relationship between them. It is a highly customizable view with a click-and-drag design that makes it easy to organize your work the way you like it.

The Workspace offers different viewing modes, including the **Grid view**, where tasks and subtasks are presented as cascading folders with editable columns.

## **Which Workspace Am I Using?**

If you are not sure which version of the Workspace you are accessing in your Klient environment, simply look in the top left corner:

- The New Project Workspace features a **Back to Project** button next to the green checkmark, while the Legacy Project Workspace only has a green checkmark.
- The New Global Workspace uses the **drop-down layouts menu**, as opposed to the Legacy Global Workspace’s side-by-side buttons.

​

**New Workspace:**

![image.png](https://klient.quip.com/-/blob/FVMAAAYHDQa/pXmJFZW8QKFc2l6ie8GVpg) ![image.png](https://klient.quip.com/-/blob/FVMAAAYHDQa/tDvP73kVhNI5X5s9tyI_VA)

**Legacy Workspace:**

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9bh8&d=%2Fa%2FN3000001LaO5%2FATBTdNZhoZ8HWtoJWzxwMN.fkFD67GKcQRn3c5JaPSw&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9tcR&d=%2Fa%2FN3000001LaG2%2FHWhZePedj6g5McPjURbz3836pZ9EWWAN1EI96t83sQo&asPdf=false)

> **Note:** As of **Klient v48.9**, a warning message displays on the legacy interface to remind you that you are viewing a version of the Workspace that is no longer supported.

# Prerequisites

## **Required Version**

The New Workspace is available as a beta feature as of **Klient v43.7** and as a generally available feature starting with **Klient v48.9**.

## **Upgrade ConsiderationsKlient v43.7 and later (Beta setup):**

- System Administrators need to configure the new Workspace in their environment before it is available for use. To do so, follow the steps provided in [this help article](https://krowsoftware.my.site.com/customer/s/article/How-can-I-try-the-new-Project-Workspace).

**
Klient v48.9 and later (generally available feature):**

- If you had previously set up the new Workspace as part of the beta release, please note that the built-in Workspace buttons and tabs now redirect users to the new Workspace. You may remove any custom Workspace buttons added to your interface to avoid duplicates.
- If you are using the Workspace in a **Salesforce Community**, a system administrator must perform some edits to transition to the new Workspace. [Click here](https://krowsoftware.my.site.com/customer/s/article/How-do-I-upgrade-my-Community-with-the-New-Workspace) for detailed instructions.

## **User Permissions**

The Workspace Grid view is available to users in all default Klient Permission Set groups.

## **Custom Settings and Field Sets**

System Administrators can edit the **Klient User Configuration** Custom Setting below to personalize the Workspace Grid view for their organization:

- **Gantt Columns:** Defines the columns displayed by default in Grid view.

The following field set of the **Klient Task** object can be edited to control the contents of the Grid view:

- **Grid Columns: **Defines the Klient Task fields available as columns in Grid View.

The following field set of the **Klient Project** object can be edited to control the contents of the Grid view in the Global Workspace:

- **GWorkspace Project Columns: **Defines the Klient Project fields available as columns in the Global Workspace Grid View.

## **Existing Data**

- In order to use the Workspace Grid view from the **Project Workspace**, you need access to at least one Klient Project.
- If you use the **Project Workspace** to view a Klient Project without any related Klient Tasks, then the Workspace Grid View will display as empty.
- If you use the **Global Workspace** without access to any projects, or if those projects have no related Klient Tasks, then the Workspace Grid View will display as empty.

# How to Access

The Workspace Grid view is available in both the Project Workspace and the Global Workspace. Unless specified otherwise, the navigation tips given in this article will work in both Workspaces.

### **From the Project Workspace**

To open the Project Workspace, simply go to a Klient Project’s detailed page and click the **New Workspace** button in the project toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9kNr&d=%2Fa%2FN3000001LaXl%2FEFsQRJ0xwZy8eIEY1jjkyVUo6J2I4hhPdYA1oJHyV5g&asPdf=false)

Then, expand the **Views menu** and select **Grid **option:

![Untitled3535.png](https://klient.quip.com/-/blob/FVMAAAYHDQa/z5XY56A3TbdksZyDsLqQLQ)

### **From the Global Workspace**

To view the Global Workspace, select **New Global Workspace** in the App Launcher:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9mXk&d=%2Fa%2FN3000001LaeD%2FnFbjkqje0sPCK_SBbpt6drUVbcsui2DyhCOLoBrGWEw&asPdf=false)

Then, expand the Views menu and select **Grid**:

![image.png](https://klient.quip.com/-/blob/FVMAAAYHDQa/pH_-bH43rolvFwJ_vlIpSQ)

​

# Navigation

> **Note:** The elements presented in this section reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

## **Tasks and Subtasks**

In the Grid view, Klient Tasks are presented as a set of cascading folders and subfolders representing the hierarchy of tasks and subtasks.

- In the **Project Workspace**, the Klient Project is represented as the root folder.
- In the **Global Workspace**, all Klient Projects are displayed at the highest hierarchy level.

If a Klient Task has subtasks, you will see a **folder icon** and a **+** or **-** symbol next to its name. Click the symbol to expand or collapse the folder and view or hide the subtasks. Subtasks with no further subtasks have a **file icon** and cannot be expanded or collapsed.

![EEA57803-FBD1-4AEA-BE12-125F4520FB92.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9uAH&d=%2Fa%2FN3000001LahR%2FBdWL3_Z6xuxXAFBcqpADvjIr_n4sJ4YXIoMmRZaiFb8&asPdf=false)

To quickly organize the view within a specific folder, right-click on the desired parent Task and select the number of levels you wish to expand for that Task:

![85B93812-5117-496B-B215-BEA2D2032B94.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9rCQ&d=%2Fa%2FN3000001Lakf%2FmEm9EitCjVD5GwPVvw2GjVbQhnz8UBUmoQtXA6ShX8M&asPdf=false)

> **Note:** The Subtask menu is disabled when one or several filters are applied to the Workspace.

In the Project Workspace, you can also use the **Expand/Collapse All** toolbar button to quickly show or hide all subtasks:

![image.png](https://klient.quip.com/-/blob/FVMAAAYHDQa/fJqDh9Ow5EhXEQ6BAL4VNQ)

​

To move a Klient Task under a different parent task, to reorder tasks, or to convert a regular task into a parent task, simply click and drag the task to the desired location:

![142222F0-1888-48A8-8291-EFD052C70CB4.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9uF7&d=%2Fa%2FN3000001LauL%2FmSv5m1_ImdHl.LVKsIFM5BSxZEVAK5TcIU8Dj8aY5Eg&asPdf=false)

​

It is also possible to select multiple tasks with the Shift key, or the Control key for non-consecutive tasks, and move them all at once:

![7A294DE1-6FB1-4FFE-AA6C-79D8A66D1C98 (1).gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9uGj&d=%2Fa%2FN3000001LaxZ%2FCtXEz8Uw2FV7c0mtMcRXx4YPdkW8YH95U4xZIm8lNoQ&asPdf=false)

> **Note:** Moving a parent task will also move all of its subtasks, if any. However, moving a subtask does not automatically move its parent task.

You can also right-click a Klient Task and select **Move Task**, then choose the desired parent task in the popup window:

![NewGIF+(6)+(1)+(1) (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CSF3&feoid=00N1P00000A2Spm&refid=0EMN300000BHyiz)

The numbers in the **WBS (Work Breakdown Structure) column** update automatically, indicating that the Klient Task has been moved successfully.

The WBS number is not stored on the Klient Task record. The Workspace calculates it each time it opens, from each task's parent task and its position in the project, which is why it changes as soon as you move, indent or outdent a task. Because it is not a field, you cannot add WBS to a Salesforce report or list view, and it is not included in the Workspace CSV export. To see tasks in Workspace order in a report, sort by **Project Task Order** and add **Parent Task** to show the hierarchy.

> **Note: **Project Task Order can be blank on some projects, so check it is filled in before relying on it for sorting.

​

In the Project Workspace, use the **Indent Tasks** and **Outdent Tasks **options present in the Actions Context Menu or right-click menu to move a Klient Task up or down one level in the hierarchy:

![image.png](https://klient.quip.com/-/blob/FVMAAAYHDQa/AsQRX_tsGbdVqjX0WvqK6g)

!

## **Grid Columns**

There are different ways to customize the appearance of the Workspace Grid. You can add columns, remove them, and adjust their width to fit your screen.

In the Grid header, click and drag between columns to adjust their width and display more or less information, or right-click on a column header and select **Hide ‘[Column Name]’** to quickly remove a column from the Grid view.

![AD2FAEC3-A0D5-4D20-ACEB-AFCE00FE880E.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9bu2&d=%2Fa%2FN3000001Lb8r%2F9MsbmUfILZE4TLDPA29TRZsbYTXFmKqF_TMuWm4_FnY&asPdf=false)

Alternatively, you can hand-pick the columns you want to display. Additional options are available in the **Other Project Columns** and **Other Task Columns** menus:

![F0FB1BB0-C3F5-40F8-B74B-4B75FA9B6EBE (1).gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9pCG&d=%2Fa%2FN3000001LbC5%2FoxLYPF8uTlcVfeQErfTsLThlUROvVlvovVAyLHOE4tA&asPdf=false)

> **Note: **The columns available in the Show Columns menu correspond to the Klient Task fields added to the **Grid Columns** field set, as well as the Klient Project fields added to the **GWorkspace Project Columns** field set. [Click here](https://krowsoftware.my.site.com/customer/s/article/Edit-a-Klient-Object-Field-Set) to learn more about editing field sets.

## **Task Actions**

You can only take action on specific Klient Tasks from the Project Workspace. In the Global Workspace, all the information you see is read-only. However, you can click the **green pencil icon** next to a Klient Project to navigate to the Editable Project Workspace of that project. From there, simply click the **arrow icon** in the top left corner to go back to the Global Workspace.

![NewGIF+(7)+(1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CSF3&feoid=00N1P00000A2Spm&refid=0EMN300000BHyCk)

### **Create a New Klient Task**

There are three ways to create a new Klient Task from the Workspace:

- Click the large **+ icon** in the Grid header.
- Click the + icon next to the Project row to create a new task at the bottom, or on the task row to create a sibling task immediately after it with the WBS adjusting automatically.
- Double-click the blue row labeled **Create a new Task** at the bottom of the Grid.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9r7a&d=%2Fa%2FN3000001LbGv%2FyjVKJnhb6_ARKud52lEWqSDIN1Bl9dNfyoQEiLXNlXU&asPdf=false)

You can also create a new task using Shift+Enter, and a subtask/ child task using Ctrl+Enter.

### **Edit a Klient Task**

Editable fields such as the Task Name, Status, Due Date, etc. can be updated directly from the Grid. Simply double-click the desired field to update its value:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I9kUJ&d=%2Fa%2FN3000001LbIX%2F0fH3G3p4j7qOpRNFD3m95RYViOveoy2vWt75bP.ih84&asPdf=false)

> **Note:** When you edit a Klient Task directly within the Grid, make sure to wait until the **green checkmark** icon appears in the top left corner before changing anything else. Any edits made before a prior edit is confirmed might not save properly.

**
Rich Text fields **can also be edited directly from the Grid. Double-click the desired field to open the Rich Text editor popup. When an RTA field is updated using the popup, changes are auto-saved every 5 seconds.

!

To make further edits, you can use the icons on the left side of each Klient Task in the grid:

- Click the **new tab icon** to open the corresponding Klient Task in a new browser tab.
- Click the **pencil icon** to open the **Task Side Panel**, where you can view more information about the corresponding Klient Task. [Click here](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview) to learn more about the Task Side Panel.

### **Delete a Klient Task**

You can delete a Klient Task if it meets the following conditions:

- You are the **Task Owner**, or you have been added to the **Klient Admin** permission set group.
- No time has been logged against the task in Project Resources’ **Timesheets**.
- The **Invoiced** field of the task is not checked.

> **Note:** Deleting a Klient Task will delete all its subtasks, as well as their respective subtasks. In consequence, you may be unable to delete a Klient Task if one of the deleted subtasks does not meet the conditions above.

Select one or several Klient Tasks to delete them. There are three ways to delete tasks from the Workspace:

- Click the **Delete Tasks** option in the Actions Context Menu on the toolbar
- Select the task and press the **Delete** key on your keyboard
- Right-click the task and select the **DeleteTask(s)** option

!

> **Note:** If one or several of the selected Klient Tasks cannot be deleted, the remaining selected tasks will not be deleted either.

## **Keyboard Shortcuts**

Here is a summary of the keyboard shortcuts you can use to navigate and perform certain actions in the Workspace Grid.

| Windows | Mac | Description |
| --- | --- | --- |
| Up/Down/Left/Right arrows | Up/Down/Left/Right arrows | Select a different cell in the Grid. |
| Shift (hold) | Shift | Hold shift while clicking rows to select a range of consecutive Tasks. |
| Ctrl (hold) | Command | Hold shift while clicking individual rows to select multiple Tasks. |
| Shift + Right arrow | Shift + Right arrow | Indent the selected Task, bringing it lower in the project hierarchy. |
| Shift + Left arrow | Shift + Left arrow | Outdent the selected Task, bringing it higher in the project hierarchy. |
| Escape | Escape | - When in full screen mode, go back to normal view mode.<br>- When the rich text editor popup is open, close the popup. |
| Enter | Enter | Edit the selected cell. |
| Enter | Enter | When editing a cell, save changes to the selected field. |
| Delete | Fn + Delete | Delete the selected Task(s). |
| Shift + Enter | Shift + Enter | Create a Klient Task on the same level as the selected Task. |
| Ctrl + Enter | Command + Enter | Create a subtask for the selected Task. |
| Ctrl + S | Command + S | When the rich text editor popup is open, save changes. |
| Ctrl + Shift + S | Command + Shift + S | When the rich text editor popup is open, save changes and close the popup. |
| Ctrl + Delete | Command + Delete | When the rich text editor popup is open, delete the Task. |
| Ctrl + UP/Down arrow | Command + UP/Down arrow | To select/Deselect consecutive tasks. Allows to select multiple rows |
| [Shift] [Down arrow] | [Shift] [Down arrow] | Expand All Level |
| [Shift] [Up arrow] | [Shift] [Up arrow] | Collapse All Level |
| F11 | Control + Command + F | Toggle Browser full-screen |
| Windows + . key | Fn + E | To do emoji search |
| Hold Shift/Ctrl + Mouse Click & Drag | Hold Shift/Command + Mouse Click & Drag | To move Multiple Tasks Together in the Timeline section |

# Related Articles

[Project Workspace Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview)

[Global Workspace Overview](https://krowsoftware.my.site.com/customer/s/article/Global-Workspace-Overview)

[Workspace Assignment View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Assignment-View)

[Workspace Timeline View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Timeline-View)
