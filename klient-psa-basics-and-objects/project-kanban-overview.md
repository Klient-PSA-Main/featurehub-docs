---
title: "Project Kanban Overview"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJMnCAO"
keywords: "kanban board, task board, drag and drop tasks, group tasks by status, sort tasks, card view, visual task tracking, project board columns, quick add task kanban, field sets kanban, to-do board, move task between columns, hide empty columns"
---

# Project Kanban Overview

> This detailed overview will show you how to navigate on Klient's Project Kanban page.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJMnCAO)*

---

##### Table Of Contents

- [Overview](#LYAACApf4mq)
- [Prerequisites](#LYAACA1BaBh)

  - [Required Version](#LYAACAbRXZj)
  - [User Permissions](#LYAACAVNFga)
  - [Existing Data](#LYAACA6rS6L)
  - [Custom Settings and Field Sets](#LYAACAi5FSb)

- [How to Access](#LYAACAJyE0D)
- [Navigation](#LYAACAONGcK)

  - [View Options](#LYAACA2ugFO)

    - [Quick Add bar](#LYAACAzBm4L)
    - [Group By](#LYAACA1NRvd)
    - [Sort By](#LYAACAj2tK0)
    - [Sort Order](#LYAACArqeMQ)
    - [Filter](#LYAACAmPrms)
    - [Presets](#LYAACAAwiIr)
    - [Find Bar](#LYAACA9qaS9)
    - [Compact View](#LYAACAUcz3V)
    - [Hide Empty Columns](#LYAACAZMLRu)

  - [Task Card](#LYAACA3X66P)

    - [View Icons](#LYAACA96Uwh)

  - [How to Use](#LYAACAS8D26)

    - [Create a Task](#LYAACAoy7DK)
    - [Move a Task](#LYAACAlkJHE)
    - [Edit a Task](#LYAACAE8cfW)

  - [Related Articles](#LYAACAP1Jeg)

---

# Project Kanban Overview

# Overview

The **Project Kanban** was designed to help you visualize and track the progress of the project as a whole. It is a visual tool where you can group and organize your project tasks in an intuitive, click-and-drag interface.

You can create new tasks directly on the Kanban board, then group, sort and filter them based on your needs.

# Prerequisites

## **Required Version**

This feature is available as of Klient version 39.2.

## **User Permissions**

The Project Kanban is accessible to users in all default Klient Permission Set groups.

## **Existing Data**

  - The Project Kanban exists within the **Klient Project** object. In order to view it, you need access to at least one project.
  - If the Klient Project does not have any related **Klient Tasks**, the Kanban board will display as empty.

## **[Custom Settings and Field Sets]**

The following field sets of the **Klient Task** object can be edited to control the contents of the Project Kanban.

> **Note:** The names of some field sets will vary based on the Klient version in which you made your initial installation. See the table below for details.

| Field Set Name | ​ | Description | Note |
| --- | --- | --- | --- |
| Klient v48.4.4 and prior | Klient v48.5 and later | ​ | ​ |
| Not available | Kanban Grouping Options | Determines the options available in the **Group By** view menu. | Only Picklist and Lookup fields can be used as grouping options for the Kanban. Other field types added to this field set will not appear in the Group By menu. |
| Project Task Board Add | Kanban New Task Form Fields | Determines the fields available in the form when creating a new Klient Task from the Kanban. | ​ |
| Project Task Board-Sortfields | Kanban Sorting Fields | Determines the options available in the **Sort By** view menu. | Only Date fields can be used as sort options for the Kanban. Other field types added to this field set will not appear in the Sort By menu. |
| Project Task Board Fields | Project Kanban Card Fields | Determines which fields appear on each card of the Project Kanban. | Only fields with a set value are displayed on Kanban Cards. |

# How to Access

The Project Kanban is available from any **Klient Project detailed page**. To open a project, simply type its name in the search bar or select it in the Klient Projects list.

Then, click the **Kanban** button in the project toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2YWJ&d=%2Fa%2FN3000001IJgM%2FP4rFZQTN4Iw2u8rEcM6fhEXxHVW40wjGUZzoTL_K7LQ&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2pSI&d=%2Fa%2FN3000001IM37%2FdL_4BfYjyNCJUyvC.LtlXJKCH8RZaXJIiiiAaNfu564&asPdf=false)

# Navigation

> **Note:** The elements presented in this section reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

When you open the Kanban, the Klient Project’s existing Tasks will display in the following layout:

![Screenshot 2024-08-02 164553.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2qEf&d=%2Fa%2FN3000001IM4j%2FL0qCkXMrfRbMJRZssWePECdMl7VFut8EohoAHDxNaQQ&asPdf=false)

In the Kanban, Klient Tasks are presented in the form of **cards** grouped in **columns** that correspond to the selected grouping option.

In the example illustrated above, the tasks are grouped by **Status**, so each column is named for an available status option (Not Started, Scheduled, In Progress, etc.)

The **None** column is always available. It shows tasks that do not have a set value for the selected grouping option.

To optimize performance, a maximum of **25 cards per column** are displayed upon initial loading of the Kanban. You can use the **Load More Tasks** or **Load All Tasks** buttons at the bottom of a column to display additional Klient Tasks:

![2024-08-02_16-13-19.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2qGH&d=%2Fa%2FN3000001IM6L%2FqagwXPGsQDcWgKA_lRfXNvAb0Gdxyh3.AmOdzYwiffo&asPdf=false)

> **Note:** The Kanban displays a maximum of **5000 cards** at once. You will not be able to load additional cards once the display limit is reached. Use [filters](#filter) to narrow down the number of visible task cards.

## **View Options**

The **view options** are found in the settings bar above the Kanban. They let you define which tasks are shown and how they are presented.

### **Quick Add bar**

Type in a Task name and press `Enter` to create a new task that will be automatically added to the Kanban. The task will appear in the column corresponding to the default value for the selected grouping option. If there is no default value, the task will appear in the **None** column.

### **Group By**

Select the **Klient Task field** whose values will be used as column headers for your Kanban. All picklist and lookup Task fields added by a system administrator to the **Kanban Grouping Options** field set (including custom fields) can be used as a grouping option.

If the grouping option uses a lookup field, only values used in the visible Kanban cards – along with the **None** value – will display as Kanban columns.

For picklist fields, System administrators can edit or reorder the picklist items, which will be reflected in the **Group By** menu. Read [Update the Picklist Values of a Field](https://krowsoftware.my.site.com/customer/s/article/Update-the-Picklist-Values-of-a-Field) to learn more.

### **Sort By**

Select the **Date field** that will determine the display order of your tasks.

### **Sort Order**

The **Ascending sort order** will display the tasks in **reverse chronological order**, starting with the latest date on top.

The **Descending sort order** will display the tasks in **chronological order**, starting with the earliest date on top.

### **[Filter]**

If you only want to view specific tasks, select a predefined filter option, or create your own customized set of filters.

The filters that you save on the Project Kanban will also be available on the Global Kanban.

Please note that the **My Tasks** option in the filter menu will show all tasks assigned to you, while the **My Tasks** option under Filter by owner when creating a new filter will show all tasks of which you are the owner.

![image.png](https://klient.quip.com/-/blob/MLRAAApJrlQ/Jc4z_WUEGkmQ6IXSdPsbUA)

​

### **Presets**

Click **Save As** to create a preset with the current view settings. You can then quickly switch between views by selecting saved presets in the list.

When you create a new preset, it will become the default view when you access the Project Kanban.

The presets that you create from the Project Kanban are also available on the Global Kanban.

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

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2mSp&d=%2Fa%2FN3000001IMBB%2FFadXGGfksO_gXtGm2Zwt6Rli52KlqfmyMlqzmrFRi3k&asPdf=false)

  1. Klient Task Name
  2. Klient Project
  3. Priority
  4. Due Date
  5. Task Assignee
  6. View Icons

> **Note:** Elements 2-4 are added by default to the **Project Kanban Card Fields** field set. You can add, remove or reorder the fields in this set to display different information on the Kanban cards. See [Custom Settings and Field Sets](#Custom_setting) above for more details.

Images from Formula fields added to the Project Kanban Card Fields field set display directly on task cards. Images that are over 38px high and 250px wide will be resized. Larger images may appear truncated.

### **View Icons**

  - The **view task icon** opens the task in a new tab in the Project navigation bar.
  - The **pencil icon** opens the side panel, where you can view or edit the task details.
  - The **move task icon** allows you to change the task’s position in the Project hierarchy.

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

## **[Move a Task]**

You can click and drag task cards from one column to another:

![2024-08-02_16-48-26 (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMAe&feoid=00N1P00000A2Spm&refid=0EMN300000BD6kP)

When you move a task, the field value of the selected grouping option is updated automatically. For example, in the Kanban illustrated above, the **Status** field of the task **Post-testing review** would be updated from **Not Started** to **Scheduled**.

You cannot click and drag the task cards within the same column to change their position manually. The order of the tasks depends on the **Sort By** and **Sort Order** settings. To change the cards’ positions, you should either edit those settings or modify the date values for the desired tasks.

You can move a task’s position within the Project’s hierarchy – as you would in the Project Workspace – directly from the Kanban:

  1. Click the **Move Task** icon on the desired task card.
  2. In the popup, select the Klient Task under which you want to move the task. In other words, your task will become a subtask of the one you select here.

    - Click the arrow next to a task in the hierarchy to expand or collapse subtask levels.
    - Select the Project’s name at the top of the hierarchy to move the task to the first level.

  3. Click **Move Task** to confirm.

The task will not appear to have moved into the Kanban, but its new position will be visible in the Workspace, and its Work Breakdown Structure (WBS) value will be updated as well.

If you move a parent task, all its subtasks will be moved along with it, keeping the same hierarchy.

> **Note:** You cannot move a parent task under one of its subtasks.

## **Edit a Task**

Some fields of specific types can be edited directly from the Kanban card. Simply click the desired field to edit it, type or select a new value and press **Enter** to save your changes.

![7E511AF6-52CC-4A3F-97DE-ED40E8D2313D.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2qOL&d=%2Fa%2FN3000001IMEP%2FLGJ7cikJuksfPQtT43DRz5H4c.hbg153HugcADEeeBA&asPdf=false)

The following field types are editable:

  - Picklist
  - Date
  - Number
  - Text
  - Checkbox

> **Note:** You do not need to press **Enter** to save changes to picklists and checkboxes; they save automatically when you select a new value.

When you edit a Klient Task from the Kanban, the changes are reflected everywhere across your organization.

# Related Articles

[Global Kanban Overview](https://krowsoftware.my.site.com/customer/s/article/Global-Kanban-Overview)

[Filters and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets)

[​](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets)
