---
title: "Project Workspace Overview"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PyAWCA0"
keywords: "manage project tasks workspace, project gantt overview, workspace navigation, task side panel, critical path baseline, reschedule tasks, indent outdent tasks, new vs legacy workspace, project workspace safari issue, workspace actions context menu"
---

# Project Workspace Overview

> Find out how to use Klient's Project Workspace to manage your projects efficiently.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PyAWCA0)*

---

##### Table Of Contents

- [Overview](#YWBACAOPt86)

  - [Which Version of the Project Workspace Am I Using?](#YWBACAfEVEe)

- [Prerequisites](#YWBACAZEKfZ)

  - [Required Version](#YWBACALLQhr)
  - [Upgrade Considerations](#YWBACA6ioEk)
  - [User Permissions](#YWBACAA4Ztp)
  - [Custom Settings and Field Sets](#YWBACAigCBh)
  - [Existing Data](#YWBACAsc2qX)

- [How to Access](#YWBACAOU7Tz)
- [Navigation](#YWBACAHaJL4)

  - [Layouts](#YWBACABrLzj)
  - [Actions Context Menu](#YWBACAjyIXa)

    - [Choose Assignee](#YWBACAIcmuy)
    - [Create Baseline](#YWBACASya9T)
    - [Delete Tasks](#YWBACAAb05u)
    - [Indent/Outdent](#YWBACAX0IBB)
    - [Reschedule Tasks](#YWBACA6SFyx)
    - [Toggle Full Screen](#YWBACAsWIfN)
    - [Expand/Collapse All](#YWBACArZi7s)

  - [Toggle Options](#YWBACAZdhTp)

    - [Toggle Baseline](#YWBACA10iOA)
    - [Toggle Critical Path](#YWBACAYbsw0)
    - [Toggle Slack Time](#YWBACA9CODP)

  - [Update Status](#YWBACAhgcJX)
  - [Filters and Presets](#YWBACAAXDQn)
  - [Export](#YWBACABJXBl)
  - [Task Side Panel](#YWBACAcixH9)

- [Related Articles](#YWBACAEScDR)

---

# Project Workspace Overview

# Overview

*Starting in version 43.7 as a beta release and version 48.9 as a generally available feature, Klient offers an enhanced Workspace interface that delivers improved speed and modernized features. This article describes the new Project Workspace. While still available, the legacy Workspace is no longer supported. To learn more about the legacy Project Workspace, read *[*Project Workspace Overview** (Legacy Version)*](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview-Legacy-Version)*. See below if you are unsure which version of the Project Workspace you are using. *

The **Project Workspace** is a highly customizable interface that allows you to manage your Klient Project’s tasks and track their progress. With its intuitive click-and-drag design, you can easily organize your work the way you like it without navigating through multiple screens.

You can create tasks and subtasks directly from the Workspace and easily access essential Klient features such as Task Assignments and Time Entry.

## **Which Version of the Project Workspace Am I Using?**

If you are not sure which version of the Project Workspace you are accessing in your Klient environment, simply look in the top left corner. The new Project Workspace features a **Back to Project** button next to the green checkmark, while the legacy Project Workspace only has a green checkmark.

**New Project Workspace:**

![image.png](https://klient.quip.com/-/blob/PbeAAA5j6IR/zA-lE6DfqVtGiS-LReyDLA)

**Legacy Project Workspace:**

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2Uyx&d=%2Fa%2FN3000001IIM5%2FSt1MSqa3B2R1CBPUuI6djXzrqfNflfuj6fZ4iWATgcU&asPdf=false)

> **Note:** As of **Klient v48.9**, a warning message displays on the legacy interface to remind you that you are viewing a version of the Workspace that is no longer supported.

# Prerequisites

## **Required Version**

This feature is available as a beta release with **Klient v43.7** and as a generally available feature starting with **Klient v48.9**. However, some features described here may only be available on later versions. See **Notes for earlier Klient versions** below for more details.

> **Known Limitation:** When added to the Klient Project record page as a Lightning component, the Project Workspace may not display properly in **Safari** browser. If you are experiencing rendering issues, try viewing the page in a different browser such as Chrome.

## **Upgrade ConsiderationsKlient v43.7 and later (Beta setup):**

- System Administrators need to configure the new Project Workspace in their environment before it is available for use. To do so, follow the steps provided in [this help article](https://krowsoftware.my.site.com/customer/s/article/How-can-I-try-the-new-Project-Workspace).

**Klient v48.9 and later (generally available feature):**

- If you had previously set up the new Project Workspace as part of the **beta release**, please note that the built-in Workspace buttons and tabs now redirect users to the new Workspace. You may remove any custom Workspace buttons added to your interface to avoid duplicates.
- If you are using the Workspace in a **Salesforce Community**, a system administrator must perform some edits to transition to the new Workspace. [Click here](https://krowsoftware.my.site.com/customer/s/article/How-do-I-upgrade-my-Community-with-the-New-Workspace) for detailed instructions.

## **User Permissions**

The Project Workspace is accessible to users in all default Klient Permission Set groups.

## **[Custom Settings and Field Sets]**

System Administrators can edit the **Klient User Configuration** Custom Settings below to personalize the Project Workspace for their organization:

- **Enable Read Only Mode Gantt:** Prevents users from making changes to Klient Tasks from the Workspace.
- **Gantt Columns:** Defines the columns displayed by default in Grid view.

The following **Klient Configuration** Custom Settings also impact the functionalities of the Project Workspace:

- **Allow Export:** Adds an **Export icon **on the Project Workspace, allowing all your users to export the content of the Project Workspace in various formats.

  - ***Note:** Using the Export feature requires sharing your Project data with a third party for processing purposes.

*

The following field sets of the **Klient Task** object can be edited to control the contents in the Workspace:

- **Grid Columns:** Defines the fields available to choose from when customizing the columns in Grid View, both in the Project Workspace and Global Workspace.
- **Task Details:** Defines the fields shown under the Details tab of the Task Side Panel.

## **Existing Data**

In order to use the new Project Workspace, you will need access to at least one Klient Project.

# How to Access

The Project Workspace is available from any **Klient Project detailed page**. To open a project, simply type its name in the search bar or select it in the Klient Projects list.

Then, click the **New Workspace** button in the project toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2cEv&d=%2Fa%2FN3000001IINh%2FZ6lYB.MaAspotdQTyF4dmbIWHdCaafzeu0FpL.Q9GBs&asPdf=false)

# Navigation

> **Note:** The elements presented in this section reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

Although it is presented in a more visual, unified way, the information presented on the New Project Workspace is the same data that you would find on the Klient Project page or any other object page. This means that, if you update a field on the Workspace, the changes will be reflected everywhere across your organization.

> **Note:** When you make a change on the Workspace, make sure to wait until the green checkmark icon appears in the top left corner before changing anything else. Any edits made before a prior edit is confirmed might not be saved.

![NewGIF+(3)+(1)+(2).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dM8t&feoid=00N1P00000A2Spm&refid=0EMN300000BHtRZ)

In some cases, it is recommended to manually refresh the Workspace to make sure you are viewing the latest data. For example, if you update a subtask, the parent task’s summary fields require a manual refresh to display updated numbers.

Use the **Refresh** button in the top left corner of the screen to refresh the Workspace:

![image.png](https://klient.quip.com/-/blob/PbeAAA5j6IR/HFN8L-JldEN4-QVgAqranw)

> **Note for earlier Klient versions:** The Refresh button is only available on Klient v48.3 and later versions.

## **Views**

The Project Workspace offers four views:

- **Gantt:** A side-by-side juxtaposition of the Grid and the Timeline.
- **Assignment:** A side-by-side juxtaposition of the Grid view and a list of assigned hours for each Project Resource added to the project. [Click here](https://krowsoftware.my.site.com/customer/s/article/Workspace-Assignment-View) to learn more about the Assignment view.
- **Grid:** A collapsible list of all your tasks and subtasks with customizable columns. [Click here](https://krowsoftware.my.site.com/customer/s/article/Workspace-Grid-View) to learn more about the Grid.
- **Timeline:** A Gantt chart showing the progress of your tasks over time. [Click here](https://krowsoftware.my.site.com/customer/s/article/Workspace-Timeline-View) to learn more about the Timeline.

You can easily switch between views by selecting the desired option in the **Views menu**:

![image.png](https://klient.quip.com/-/blob/PbeAAA5j6IR/OjtEPuj9_GynsECwvy1O-g)

## **Actions Context Menu**

The Actions Context Menu can be found in the toolbar above the Workspace Grid, on the right of the Layouts menu. They let you define the relationship between the tasks and display or hide additional information.

![image.png](https://klient.quip.com/-/blob/PbeAAA5j6IR/sISod5GzeQ7ejtm4-LOWEg)

### **Choose Assignee**

Use this action to change the Task Assignment owner for the selected task. If the selected Project Resource was not assigned to the project, they will be added automatically. Hold the Shift or Ctrl + up/Down key to select multiple tasks and change their Task Assignment owner all at once.

### **Create Baseline**

A **baseline** is a way to preserve your project’s parameters and timeline at a specific point in time. It can serve as a measurement tool for the actual performance of the project as it evolves.

User the **Create Baseline** action to create a new baseline with your project’s current settings. You can then display it in Timeline view using the **Toggle Baseline** option.

### **Delete Tasks**

Click here to delete the selected task. You can also hold the **Shift **or **Ctrl + up/Down **key to select multiple tasks and delete them all at once.

> **Note:** If you delete a Parent Task, all of its Child Tasks will also get deleted.

### **Indent/Outdent**

Click on these actions in the Actions Context Menu to change the hierarchy of the selected Klient Task. Click the **Indent Tasks **action to make the selected task a child of the task right above it. Inversely, the **OutdentTasks **actionwill bring back the selected child task to the level of its parent.

![image.png](https://klient.quip.com/-/blob/PbeAAA5j6IR/hteNO4IoppnaTfuO6g-0Hw)
!

To indent or outdent several tasks at once, hold the **Shift **or **Ctrl + up/Down **key to select multiple tasks before clicking the Indent Tasks or Outdent Tasks action. You can also press Shift + Right arrow to Indent tasks and Shift + Left Arrow to Outdent tasks. All selected tasks must be on the same level for this to work.

### **Reschedule Tasks**

When you create a Klient Project from a template, all Klient Tasks have the same start date by default. You can then use the Reschedule Task option to rearrange the tasks’ start dates based on their respective duration and dependencies, as established in the template.

![NewGIF+(5)+(1)+(3).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dM8t&feoid=00N1P00000A2Spm&refid=0EMN300000BHtBR)

### **Toggle Full Screen**

Click this button to view the Workspace in full screen. To exit the full screen mode, click the button again or press the **Esc** key.

![image.png](https://klient.quip.com/-/blob/PbeAAA5j6IR/AhN1qp-G88XHnhzJpBDz4w)

​**Expand/Collapse All**

By clicking this button, you can quickly expand all levels of child tasks, or hide them to display only the parent tasks at the project’s root level.

## **Toggle Options**

The Toggle Options Menu can be found in the toolbar above the Workspace Grid, on the left of the Task Filter button.

!

### **Timeline Status**

### This option allows you to display or hide the task statuses within the task bars on the timeline. This option only affects the **Timeline** and **Gantt **view modes.

### **Baseline**

This option allows you to display or hide the Project Baseline. This option only affects the **Timeline** and **Gantt **view modes.

If your project does not have a baseline, you can create one by clicking the **Create Baseline** action in the Actions Context Menu.

### **Critical Path**

A task is considered part of the project’s critical path if changing its end date would have an effect on the project’s end date. Enable this option to highlight in red the Klient Tasks that are part of the project’s critical path. This option only affects the **Timeline** and **Gantt** view modes.

### **Slack Time**

Slack time is defined as the time frame in which you can move the Klient Task’s end date without affecting the project’s end date. Enable this option to display each Klient Task’s slack time in gray stripes. This option only affects the **Timeline** and **Gantt** view modes.

### **Milestone view**

This option allows you to display or hide the Milestone tasks in the Grid in all view modes.

### **Task Indicators**

This option allows you to display or hide the Task Indicators column, which visually represents key task attributes like checklist, time, milestones, overdue status, and files. This option is available in all view modes and can be reordered and saved as part of a Preset.

### **Hide Dependencies**

This option allows you to display or hide the dependency lines between tasks. This option only affects the Timeline and Gantt view modes and can be saved as part of a Preset.

## **Update Status**

You can right-click on the task and click/ hover on the **Update Status** option to update the task’s **Status** field. Hold the **Shift **or **Ctrl + up/Down **key to select multiple tasks and update their Status all at once.

!

## **[Filters and Presets]**

If you only want to view specific tasks in your Workspace, select a predefined **filter **option, or create your own customized set of filters through the Filters menu:

![image.png](https://klient.quip.com/-/blob/PbeAAA5j6IR/WJa6n-CHOFZkmL-UZMcdqw)

> **Note:** The filters you create from the Project Workspace will be available as Task Filters in the Global Workspace and vice-versa.

Select **New** to create a custom filter view. For more details about applying filters, read [Filters and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets).

You can also select one of Klient’s predefined filters:

- **All Tasks:** No filters applied; all Klient Tasks are displayed.
- **Completed Tasks:** Displays Klient Tasks whose status is set to Completed.
- **Milestone Tasks:** Displays Klient Tasks marked as a Milestone.
- **Active Tasks:** Displays Klient Tasks whose status is NOT set to Completed or Archived.
- **Task Status:** Select one or several values in the popup window that correspond to the Status of the Klient Tasks you wish to display.
- **Sprints:** Select one or several values in the popup window to display Klient Tasks related to these Sprints.
- **My Tasks:** Displays Klient Tasks owned by you or assigned to you.
- **My Work:** Displays Klient Tasks assigned to you.
- **Owner:** Type a Project Resource’s name in the popup window to display Klient Tasks owned by that resource.

**
Presets **allow you to save all your defined view settings, including the view mode, view options and filters described above, as well as the selected Grid columns and Timeline scale. Click **Save As** in the Preset menu to create a new preset with the current view settings:

![Screenshot 2024-07-23 16543423.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2cJl&d=%2Fa%2FN3000001IIfR%2F8gcbW38LfSHvcRvqbxk.prJb0CbC0zhZSlLk.7a8RA8&asPdf=false)

When you create a new preset, it becomes the default view when you access the Project Workspace.

## **Export**

> **Note:** In order to make the Export feature available in your Klient environment, a System Administrator must enable the **Allow Export** custom setting. See [Custom Settings and Field Sets](#CustomsettingsfieldSets) above for more details.

You can export the Gantt view of the Project Workspace in order to save or share a snapshot of your Klient Project’s state at a given moment in time. Simply click the **Export** button and select the desired format (PDF, PNG, CSV or MS Project) to generate an export file.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2Yt1&d=%2Fa%2FN3000001IIh3%2FeOvbRx80ix8v2RE8Ywpb4HOIbQc0z9ewDou.onCrnsc&asPdf=false)

​

The file will download on your device with the following name format: **[PROJECT NAME] - MM-DD-YYYY HH_MM**, using the timestamp of the export.

- For **PDF and PNG files**, the data is exported as presented, using the view options, filters and presets selected at the time of the export.
- For **MS Project files**, the data is exported as an XML file designed specifically to be used in Microsoft Project.
- For **CSV files**, view options and filters are not taken into consideration. All Klient Tasks related to the Klient Project, along with only the columns currently visible on the UI, will be exported.

## **Task Side Panel**

The **Task side panel** allows you to view or edit a specific task’s information without leaving the Workspace. There are two ways to open the panel, depending on the view you are in:

- **In the timeline**, double-click the line of a task.
- **In the grid**, click the pencil icon next to a task’s name:

![image (4).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000I2cLN&d=%2Fa%2FN3000001IIif%2FTZP.splJi99HtifgQ9koYo4WlD9lo0qmhsypNa.KZa4&asPdf=false)

The panel will open on the right side of your screen. You can then select another Klient Task in the Workspace to change the information in the panel.

![image.png](https://klient.quip.com/-/blob/PbeAAA5j6IR/lpzUsuj6W2BwBIRH4L36gw)

The Task side panel has several tabs where you can perform different actions related to your Klient Task. Any change you make from there will be reflected in the Workspace in real-time.

Review our [Task Side Panel Overview](https://klient.quip.com/CgFtAQGLi3Q9) article for more details.

# Related Articles

[Global Workspace Overview](https://krowsoftware.my.site.com/customer/s/article/Global-Workspace-Overview)
[Workspace Grid View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Grid-View)
[Workspace Timeline View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Timeline-View)
[Workspace Assignment View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Assignment-View)
[Filters and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets)
