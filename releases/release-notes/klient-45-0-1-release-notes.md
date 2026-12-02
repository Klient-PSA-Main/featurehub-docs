---
title: "Klient 45.0.1 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJq4CAG"
keywords: ""
---

# Klient 45.0.1 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJq4CAG)*

---

##### Table Of Contents

- [New Features](#JDQACASiT1z)

  - [Show Subtasks from Global Workspace Right-Click Menu](#JDQACAbCJvI)
  - [Project Status Button](#JDQACAMkIxR)

    - [Added Elements](#JDQACA286Aa)
    - [Learn more](#JDQACApOTHb)

  - [Additional Forecast Data on Klient Task Object](#JDQACADlU4Q)

    - [Added Elements](#JDQACAxYlA5)

  - [Enhancements](#JDQACA71g9Y)

    - [Global and Project Kanban Enhancements](#JDQACA7YtWb)

      - [Added Elements](#JDQACAuWWKy)
      - [Learn More](#JDQACA7kqDT)

    - [Other Enhancements](#JDQACAQYu5s)

  - [Known Issues](#JDQACAFlMkD)
  - [How to Upgrade](#JDQACAelHVo)

---

# Klient 45.0.1 Release Notes

This release introduces a Subtasks right-click option in the Global Workspace, a Project Status button on the Klient Project page, and new forecast fields on the Task object, along with several other enhancements and bug fixes.

---

# New Features

## Show Subtasks from Global Workspace Right-Click Menu

When using the Global Workspace in Grid view, there is a new right-click menu button to quickly **show subtasks** according to their hierarchy level.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWBK&feoid=00N1P00000A2Spm&refid=0EM4z000005QJGh)

​

This button is available for all Project and Parent Task folders in the Workspace. It offers 3 options for the selected folder:

  - **One Level**: Expand to display direct child tasks only.
  - **Two Levels**: Expand to display direct child tasks and their direct children.
  - **All Levels**: Expand to display all tasks and subtasks in the folder.

##
Project Status Button

The **Project Status** button, which was available in previous Klient versions, has been added back to the Klient Project detailed page toolbar:

![image (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWBK&feoid=00N1P00000A2Spm&refid=0EM4z000005QJGm)

Clicking this button will generate the Project Status report in PDF format. The PDF will open in a new tab in the project navigation bar, where it can be downloaded for external sharing.

###
Added Elements

In order to use this feature, you will need to manually add the **Project Status** button to your page layout after upgrading. [Click here](https://klient.force.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions.

| **Object Name** | **Element Type** | **Element Name** | **Position in Page Layout** |
| --- | --- | --- | --- |
| Klient Project | Button | Project Status | Klient Project Detail - Custom Buttons |

###
Learn more

Read our Help Article about the [Project Status Report](/articles/Knowledge/Create-and-Share-a-Project-Status-Report) to learn more about this feature.

##
Additional Forecast Data on Klient Task Object

We added fields to the Klient Task object to allow for a more granular view of forecasted hours.

  - The **EAC Hours (% Complete)** formula field indicates the forecasted total number of hours that will be logged against this task once it is completed. It represents the sum of Hours Remaining (Forecasted) and Total Hours Logged.
  - The **Hours Remaining (Forecasted)** formula field shows the forecasted remaining number of hours required to complete the task, based on the Total Hours Logged and the current completion percentage. If no percentage value is entered, it will show the highest value between the Estimated Hours and the Total Hours Logged.
  - The **Hours Remaining Billable (Forecasted)** field displays the forecasted remaining number of billable hours required to complete the task, based on the Total Billable Hours logged and the completion percentage. If no percentage value is entered, it will show the highest value between the Estimated Hours and the Total Billable Hours Logged.
  - The **EAC Hours (ETC)** formula field shows a forecast of the number of billable hours that will be logged against this task once it is completed. It is calculated as the sum of Estimated Hours to Complete and Total Billable Hours.

> **Note: **The EAC Hours (% Complete) and EAC Hours (ETC) fields offer two distinct ways of calculating the estimated hours at completion, either from the completion percentage or from a manually entered Estimated Time to Complete. It is recommended NOT to combine those two methods, but rather to select the one that best fits your business needs.

###
Added Elements

This feature introduces new fields that will require some additional configurations when you upgrade from a version prior to v45.0.1 :

  - If you are using **custom permission sets**, make sure to give the relevant users read access to the added fields.
  - The new fields must be added to the object **page layout**, as described below. [Click here](https://klient.force.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions.

| **Object Name** | **Element Type** | **Element Name** | **Position in Page Layout** |
| --- | --- | --- | --- |
| Klient Task | Field | EAC Hours (% Complete) | Hours & Financials Summary section |
| Klient Task | Field | Hours Remaining (Forecasted) | Hours & Financials Summary section |
| Klient Task | Field | Hours Remaining Billable (Forecasted) | Hours & Financials Summary section |
| Klient Task | Field | EAC Hours (ETC) | Hours & Financials Summary section |

---

# Enhancements

## Global and Project Kanban Enhancements

We have added the following enhancements to our Project Kanban and Global Kanban:

  - We added a new **field set** to the Klient Task object named **Global Kanban Board Fields** where you can select the specific fields that will appear on Global Kanban task cards.
  - In the Global Kanban, the colour of the task cards corresponds to the colour of their respective projects.
  - In the main navigation menu, the **Kanban Board** was renamed **Global Kanban**.
  - The Project Kanban is now accessible as a standalone page, from a button in the Project Toolbar *(see **Added Elements** below)*.
  -  The **Compact View** mode can now be enabled to reduce the size of the task cards. In the Project Kanban, with this view, each card displays only the Task name, the Assignee picture and the view icons. In the Global Kanban, the Project name is also displayed.
  - You can now use the **Find Bar** to search tasks by Project name in addition to the Task name.

###
Added Elements

In order to view the Project Kanban on a standalone page, you will need to manually add the **Kanban** button to your page layout after upgrading. [Click here](https://klient.force.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions.

| **Object Name** | **Element Type** | **Element Name** | **Position in Page Layout** |
| --- | --- | --- | --- |
| Klient Project | Button | Kanban | Klient Project Detail custom buttons |

###
Learn More

Read our Help articles about the [Project Kanban Overview](/articles/Knowledge/Project-Kanban-Overview) and the [Global Kanban Overview](/articles/Knowledge/Global-Kanban-Overview) to find out more about these features.

##
Other Enhancements

  - **Task Rates** are now taken into account when a user enters time against a **Global project** for which they do not have a Project Assignment.
  - The following fields have been added to the **Project Baseline** object:

    - Non-Billable Expense Cost (Logged)
    - Non-Billable Cost Amount (Logged)
    - Total Cost Amount (Logged)
    - Billable Cost Amount(Logged)
    - Schedule Status
    - Scope Status
    - Budget Status

  - The calculation of the **Total Cost Amount** for Klient Projects now includes the sum of Total Cost Amount fields from approved Timesheets and Fixed Cost Amount fields for milestone Tasks.
  - A confirmation message has been added when closing the side panel to prevent users from accidentally losing unsaved changes.
  - When using the **Resource Planner** in Week view, it is now possible to **drag and drop** Task Assignment Schedules in order to move them.
  - In the **Resource Planner**, all projects are now displayed in the Project view when no project-specific filters are selected.

---

# Known Issues

  - In the **Resource Planner**, when using the Planned mode in Month view, changes made by dragging and dropping hours from one month to another are not saved in the system.

---

# How to Upgrade

Contact Klient Support if you would like to upgrade to this version.

​
