---
title: "Global Kanban Overview"
type: "Help Article"
feature: ""
category: ""
published: "2026-02-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJMiCAO"
keywords: ""
---

# Global Kanban Overview

> This detailed overview will show you how to navigate on Klient's Global Kanban page.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJMiCAO)*

---

##### Table Of Contents

- [Overview](#NVJACAS45yI)
- [Prerequisites](#NVJACAv8kAs)

  - [Required Version](#NVJACA1y7DM)
  - [User Permissions](#NVJACAEdShx)
  - [Existing Data](#NVJACA4cm4b)
  - [Custom Settings and Field Sets](#NVJACAJtu88)

- [How to Access](#NVJACA2z08O)
- [Navigation](#NVJACANBiCw)

  - [View Options](#NVJACALTkc9)

    - [Quick Add bar](#NVJACAjvJuU)
    - [Group By](#NVJACAI9gMl)
    - [Sort By](#NVJACACyyNY)
    - [Sort Order](#NVJACAVWGto)
    - [Filter and Presets](#NVJACAsYFJG)
    - [Find Bar](#NVJACA5TbuL)
    - [Compact View](#NVJACAIMRI3)
    - [Hide Empty Columns](#NVJACAon4r4)

  - [Task Card](#NVJACA6C5p6)

    - [View Icons](#NVJACAYMjAO)

  - [How to Use](#NVJACApbY3Y)

    - [Create a Task](#NVJACAtdnVC)
    - [Move a Task](#NVJACARvkMG)
    - [Edit a Task](#NVJACAHaVDy)

  - [Related Articles](#NVJACAAivfI)

---

# Global Kanban Overview

# Overview

The **Global Kanban** was designed to help you visualize and track the progress of your team as a whole. It is a visual tool where you can group and organize all your tasks in an intuitive, click-and-drag interface. It combines the tasks of all the projects to which you have access, so you get an instant snapshot of your work and priorities.

You can create new tasks directly on the Kanban board, then group, sort and filter them based on your needs.

# Prerequisites

## **Required Version**

This feature is available as of Klient version 41.0.3.

## **User Permissions**

The Global Kanban is accessible to users in all default Klient Permission Set groups.

## **Existing Data**

  - If you do not have access to any **Klient Project**, or if the projects to which you have access do not have any related **Klient Tasks**, then the Global Kanban board will display as empty.

## **[Custom Settings and Field Sets]**

The following field sets of the **Klient Task** object can be edited to control the contents of the Global Kanban:

> **Note:** The names of some field sets vary based on the Klient version in which you made your initial installation. See the table below for details.

| Field Set Name | ​ | Description | Note |
| --- | --- | --- | --- |
| Klient v48.4.4 and prior | Klient v48.5 and later | ​ | ​ |
| Not available | Kanban Grouping Options | Determines the options available in the **Group By** view menu. | Only Picklist and Lookup fields can be used as grouping options for the Kanban. Other field types added to this field set will not appear in the Group By menu. |
| Project Task Board Add | Kanban New Task Form Fields | Determines the fields available in the form when creating a new Klient Task from the Kanban. | ​ |
| Project Task Board-Sortfields | Kanban Sorting Fields | Determines the options available in the **Sort By** view menu. | Only Date fields can be used as sort options for the Kanban. Other field types added to this field set will not appear in the Sort By menu. |
| Global Task Board Fields | Global Kanban Card Fields | Determines which fields appear on each card of the Global Kanban. | Only fields with a set value are displayed on Kanban Cards. |

# How to Access

The Global Kanban is accessible from the **Klient PM** app. Simply select this app in the App Launcher, then click **Global Kanban** in the navigation menu.

![image.png](https://klient.quip.com/-/blob/ecMAAAwRSsn/igkDP2DBZt43T4u6mtiS5g)

​![image.png](https://klient.quip.com/-/blob/ecMAAAwRSsn/ZS9Cx3iriaom36hQZimrDg)

# Navigation

> **Note:** The elements presented in this section reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

When you open the Global Kanban, all your projects’ existing Tasks will display in the following layout:

![Screenshot 2024-08-02 161010.png](https://klient.quip.com/-/blob/ecMAAAwRSsn/AfTRdpFBPTwAY5gp45oxqA)

In the Kanban Board, Klient Tasks are presented in the form of **cards** grouped in **columns** that correspond to the selected grouping option.

In the example illustrated above, the tasks are grouped by **Status**, so each column is named for an available status option (Not Started, Scheduled, In Progress, etc.)

The **None** column is always available. It shows tasks that do not have a set value for the selected grouping option.

To optimize performance, a maximum of **25 cards per column** are displayed upon initial loading of the Kanban. You can use the **Load More Tasks** or **Load All Tasks** buttons at the bottom of a column to display additional Klient Tasks:

​![2024-08-02_16-13-19.gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000W8Tt&feoid=00N1P00000A2Spm&refid=0EMN300000HD589)

> **Note:** The Kanban displays a maximum of **5000 cards** at once. You will not be able to load additional cards once the display limit is reached. Use [filters](#Filter) to narrow down the number of visible task cards.

## **View Options**

The **view options** are found in the settings bar above the Kanban. They let you define which tasks are shown and how they are presented.

### **Quick Add bar**

Type in a Task name and press `Enter` to create a new task that will be automatically added to the Kanban. The task will appear in the column corresponding to the default value for the selected grouping option. If there is no default value, the task will appear in the **None** column.

### **Group By**

Select the **Klient Task field** whose values will be used as column headers for your Kanban. All picklist and lookup Task fields added by a system administrator to the **Kanban Grouping Options** field set (including custom fields) can be used as a grouping option.

If the **Group By** option uses a lookup field, only values used in the visible Kanban cards – along with the **None** value – will display as Kanban columns.

For picklist fields, System administrators can edit or reorder the picklist items, which will be reflected in the **Group By** menu. Read [Update the Picklist Values of a Field](https://krowsoftware.my.site.com/customer/s/article/Update-the-Picklist-Values-of-a-Field) to learn more.

### **Sort By**

Select the **Date field** that will determine the display order of your tasks.

### **Sort Order**

The **Ascending sort order** will display the tasks in **reverse chronological order**, starting with the latest date on top.

The **Descending sort order** will display the tasks in **chronological order**, starting with the earliest date on top.

### **[Filter and Presets]**

There are two filter menus in the Global Kanban: the **Project Filter** menu, which allows you to show or hide entire Klient Projects based on selected filter options, and the **Task Filter** menu, where you can determine which Klient Tasks are visible within each project. In both cases, you can choose from an array of predefined filters or create your own.

![Screenshot 2024-08-02 161638.png](https://klient.quip.com/-/blob/ecMAAAwRSsn/kkyg205N0EuTWfDdG6gnOA)

Select **New** in either menu to create a custom filter view. For more details about applying filters, read [Filters and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets).

You can also select one of Klient’s predefined filters. The **Project Filter** menu offers the following options:

  - **My Projects:** Displays Klient Projects owned by you or assigned to you, except those marked as Archived.
  - **Archived Projects:** Displays Klient Projects marked as Archived.
  - **Template Projects:** Displays Klient Projects marked as Project Template, Public Project Template or Task Template.
  - **By Project:** Allows you to individually select the Klient Projects you wish to display. Archived projects are excluded from this list.
  - **Project Status:** Select one or several values in the popup window corresponding to the Status of the Klient Projects you wish to display.
  - **Project Type:** Select one or several values in the popup window corresponding to the Type of Klient Projects you wish to display.
  - **Account:** Select one or several values in the popup window to display Klient Projects related to specific Accounts.
  - **All Projects:** All Klient Projects are displayed except those marked as Archived.

The **Task Filter** menu offers the following options:

NOTE: It also filters out task for which the related project is Archived AND that the task creation date is older than 365 days ago.

  - **All Tasks:** No filters applied; all Klient Tasks are displayed.
  - **Completed Tasks:** Displays Klient Tasks whose status is set to Completed.
  - **Milestone Tasks:** Displays Klient Tasks marked as a Milestone.
  - **Active Tasks:** Displays Klient Tasks whose status is NOT set to Completed.
  - **Task Status:** Select one or several values in the popup window corresponding to the Status of the Klient Tasks you wish to display.
  - **Sprints:** Select one or several values in the popup window to display Klient Tasks related to these Sprints.
  - **My Tasks:** Displays Klient Tasks for which you are marked as Task Owner.
  - **My Work:** Displays Klient Tasks assigned to you.
  - **Owner:** Type a Project Resource’s name in the popup window to display Klient Tasks owned by that resource.

Custom filters that you create are available in the Project and Task Filter menus, under the list of predefined filters:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2f7x&d=%2Fa%2FN3000001IJTR%2FAAS8BtqScKkZMzlcxLYVIBXCmukW3ltlpX07QZAInX0&asPdf=false)

> **Note:** The task filters you create from the Global Kanban will be available in the Project Kanban and vice-versa.

**
Presets **allow you to save all your defined view settings, including the view mode, view options and filters described above, as well as the selected Grid columns and Timeline scale. Click **Save As** in the Preset menu to create a new preset with the current view settings:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2f9Z&d=%2Fa%2FN3000001IJV3%2FiUv0.wSo1fBpEiUIaIMtOPyzLHefrOu_j.bkytQfSM4&asPdf=false)

Klient remembers the preset you last used and loads this preset by default when you access the Global Kanban.

To learn more about creating custom presets, read [Filters and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets).

### **Find Bar**

Type some keywords to quickly find a task by its name or by its related project.

> **Note:** The content of the Find bar is not taken into account when creating Presets.

### **Compact View**

Enable the **Compact View** toggle to display less information on each task card, allowing you to view more tasks at once on your screen.

### **Hide Empty Columns**

When this toggle is enabled, columns without any task cards in are hidden from view. Hidden columns remain available as a grouping option and will reappear if you edit a task so that it is moved to such a column.

The **Hide Empty Columns** toggle status is not saved in presets. The toggle will disable automatically:

  - When you select a different **preset** or **Group By** value
  - When the selected **Group By** value is a lookup-type field
  - If there are no cards to display within the defined filter settings

## **Task Card**

Within the Kanban, each task card displays some key information about the Klient Task:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2fBB&d=%2Fa%2FN3000001IJWf%2FQzSdx4z9sivbpnb8TP2TiyIWIHd0zMWUiZgyk5m.qSo&asPdf=false)

  1. Klient Task Name
  2. Klient Project
  3. Priority
  4. Due Date
  5. Task Assignee
  6. View Icons

> **Note:** Elements 2-4 above are added by default to the **Global Kanban Card Fields** field set. You can add, remove or reorder the fields in this field set to display different information on the Kanban cards. See [Custom Settings and Field Sets](#Custom_setting) above for more details.

Images from Formula fields added to the** Global Kanban Card Fields field set** display directly on task cards. Images that are over **38px high** and **250px wide** will be resized. Larger images may appear truncated.

### **View Icons**

  - The **view task icon** opens the task in a new tab in the Project navigation bar.
  - The **pencil icon** opens the side panel, where you can view or edit the task details.
  - The **move task** icon allows you to change the task’s position in the Project hierarchy.

    - See [Move a Task](#Move_Task) below for more details.

  - The **checklist icon** opens the task checklist in the side panel, where you can mark items as completed or add new ones.
  - The **clock icon** opens the Time tab in the side panel, where you can view logged hours, use the timer or manually enter time against the task.

    - If there is at least one existing time entry logged against this task, the icon will appear in blue.

  - The **paperclip icon** opens the Files tab in the side panel, where you can view or download files attached to the task or upload new files.

> **Note:** Some icons will not display on task cards where there is no related information entered for that task.

# How to Use

## **Create a Task**

There are two different ways to create a new task from the Project Kanban:

  - **From the Quick Add bar:** Type a name for the task and it will instantly be created and added to the Kanban. The task will appear in the column corresponding to the default value for the selected grouping option. If there is no default value, the task will appear in the **None** column.
  - **From the column header:** Click the **+** in the header of any column to open the Create Task popup. From there, you can enter the task’s details, then click **Save** to create the task.

> **Note: **the **Add New Task** button at the bottom of each column serves the same purpose as the + button in the column header.

It is important to note that Tasks created from the Global Kanban are **not related to any project**. You will need to link a project to the Task manually after its creation:

  1. Locate the Task card on the board and click the **view task icon**.

![Screenshot 2024-08-02 163400.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2fCn&d=%2Fa%2FN3000001IJ6s%2FtBwMaM3DAp2lzPAAG7zMkYt_kzWl1w6gcAM_7j1BrWc&asPdf=false)

  1. This will open the **Task Details page**. From there, click the **Edit **button in the top right corner.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2fEP&d=%2Fa%2FN3000001IJYH%2FQSGoEeNLHGxex12ybAIObPgZRGtVooFL6nbFg3nBtq0&asPdf=false)

  1. In the Edit popup, click the **Project** field, then select an existing project or create a new one.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2fG1&d=%2Fa%2FN3000001IJZt%2FQE2aDJDTB73AeG4Uni8FIzKapMvKzfjWGWiPqLCHhI0&asPdf=false)

  1. Click **Save** to link the Klient project to the task.

## **[Move a Task]**

You can click and drag task cards from one column to another:

![2024-08-02_16-39-23 (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000W8Tt&feoid=00N1P00000A2Spm&refid=0EMN300000BD58P)

When you move a task, the field value of the selected grouping option is updated automatically. For example, in the Kanban illustrated above, the **Status** field of the task **Training** would be updated from **Not Started** to **Scheduled**.

You cannot click and drag the task cards within the same column to change their position manually. The order of the tasks depends on the **Sort By** and **Sort Order** settings. To change the cards’ positions, you should either edit those settings or modify the date values for the desired tasks.

You can move a task’s position within its own Project’s hierarchy – as you would in the Workspace – directly from the Kanban:

  1. Click the **Move Task** icon on the desired task card.
  2. In the popup, select the Klient Task under which you want to move the task. In other words, your task will become a subtask of the one you select here.

    - Click the arrow next to a task in the hierarchy to expand or collapse subtask levels.
    - Select the Project’s name at the top of the hierarchy to move the task to the first level.
    - ***Note:** You cannot move a task from one Klient Project to another from the Global Kanban.*

  3. Click **Move Task** to confirm.

The task will not appear to have moved into the Kanban, but its new position will be visible in the Workspace, and its Work Breakdown Structure (WBS) value will be updated as well.

If you move a parent task, all its subtasks will be moved along with it, keeping the same hierarchy.

> **Note:** You cannot move a parent task under one of its subtasks.

## **Edit a Task**

Some fields of can be edited directly from the Kanban card. Simply click the desired field to edit it, type or select a new value and press **Enter** to save your changes.

![7E511AF6-52CC-4A3F-97DE-ED40E8D2313D.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2fHd&d=%2Fa%2FN3000001IJd7%2Fw4UzdzNyhit8ZENWP4dpLGL9uNOdwdkx4J1qqLUxMF8&asPdf=false)

The following field types are editable:

  - Picklist
  - Date
  - Number
  - Text
  - Checkbox

> **Note:** You do not need to press **Enter** to save changes to picklists and checkboxes; they save automatically when you select a new value.

When you edit a Klient Task from the Kanban, the changes are reflected everywhere across your organization.

# Related Articles

[Project Kanban Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Kanban-Overview)

[Filter and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets)
