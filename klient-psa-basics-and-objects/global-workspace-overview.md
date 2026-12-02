---
title: "Global Workspace Overview"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000008VRKAY"
keywords: "view all projects one screen, global workspace navigation, all projects overview, cross project view, workspace layouts presets, monitor multiple projects, side by side projects, global gantt, new vs legacy workspace, workspace filters export"
---

# Global Workspace Overview

> Find out how to get an overview of all your projects in Klient's Global Workspace.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000008VRKAY)*

---

##### Table Of Contents

- [Overview](#MeUACAEumeT)

  - [Which Global Workspace Am I Using?](#MeUACAjOlN2)

- [Prerequisites](#MeUACA7UkJT)

  - [Required Version](#MeUACAGPV1w)
  - [Upgrade Considerations](#MeUACA9UobW)
  - [User Permissions](#MeUACA4UK5g)
  - [Custom Settings and Field Sets](#MeUACAhMnQJ)
  - [Existing Data](#MeUACAWRyYL)

- [How to Access](#MeUACALy94A)
- [Navigation](#MeUACACQmyf)

  - [Display Modes](#MeUACAQOOX3)
  - [View Options](#MeUACAXNgGA)
  - [Filters and Presets](#MeUACAphz7n)
  - [Export](#MeUACAqhXdd)

- [Related Articles](#MeUACAvq5a9)

---

# Global Workspace Overview

# Overview

*Starting in version 43.7 as a beta release and version 48.9 as a generally available feature, Klient has revamped its Workspace interfaces to bring you an enhanced experience and modernized features. This article describes the new Global Workspace. Some features described here may not be available on the legacy Global Workspace, which is no longer supported.*

If you like to monitor the progress of all your projects from one convenient, all-encompassing view, look no further than the **Global Workspace**. This proprietary Klient interface presents a highly customizable snapshot of all your active projects.

The Global Workspace uses a set of cascading folders similar to the one seen in the Project Workspace, but with one key difference: instead of focusing on only one Klient Project, it presents a side-by-side view of all the projects to which you have access, allowing you to make quick edits as needed.

## **Which Global Workspace Am I Using?**

If you are not sure which version of the Global Workspace you are accessing in your Klient environment, simply look in the **top left corner**. The New Global Workspace uses the drop-down layouts menu, as opposed to the Legacy Global Workspace’s side-by-side buttons:

**New Global Workspace:**

![image.png](https://klient.quip.com/-/blob/LGHAAArTebi/OiDC0jHt0a0j026Fo1MN0g)

![image.png](https://klient.quip.com/-/blob/LGHAAArTebi/eZZ7dcxWlJ4dMt5Kz-8SOA)

**Legacy Global Workspace:**

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHnDL&d=%2Fa%2FN3000001PI4P%2FWYnWTNZjvxRa_mt5izZWAYPQB671a7wau21cxE8..co&asPdf=false)

![Screenshot 2024-09-07 124254.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000II0Dr&d=%2Fa%2FN3000001PIHJ%2FNM9e9akWVSimFW78nz6_1dvzLhCgRUdFgSMNF4otMi0&asPdf=false)

> **Note:** As of **Klient v48.9**, a warning message displays on the legacy interface to remind you that you are viewing a version of the Workspace that is no longer supported.

#
Prerequisites

## **Required Version**

The new version of the Global Workspace is available as a beta release with **Klient v43.7** and as a generally available feature starting with **Klient v48.9**.. Some features described here may not be available in earlier versions. See **Notes for earlier Klient versions** below for more details.

## **Upgrade ConsiderationsKlient v43.7 and later (Beta setup):**

- System Administrators need to configure the new Global Workspace in their environment before it is available to users. To do so, follow the steps provided in [this help article](https://krowsoftware.my.site.com/customer/s/article/How-can-I-try-the-new-Global-Workspace).

**Klient v48.9 and later (generally available feature):**

- If you had previously set up the new Global Workspace as part of the **beta release**, please note that the built-in Workspace buttons and tabs now redirect users to the new Workspace. You may remove any custom Workspace buttons added to your interface to avoid duplicates.
- If you are using the Workspace in a **Salesforce Community**, a system administrator must perform some edits to transition to the new Workspace. [Click here](https://klient.force.com/customer/s/article/How-do-I-upgrade-my-Community-with-the-New-Workspace) for detailed instructions.

## **User Permissions**

The Global Workspace is accessible to users in all default Klient Permission Set groups.

##
**[Custom Settings and Field Sets]**

System Administrators can edit the **Klient User Configuration** Custom Settings below to personalize the Global Workspace for their organization:

- **Enable Read Only Mode Gantt:** Prevents users from making changes to Klient Tasks from the Workspace. This can be useful when granting customers access to the Gantt through the Community.
- **Gantt Columns:** Defines the columns displayed by default in Grid view.

The following **Klient Configuration** Custom Setting also impacts the functionalities of the Global Workspace:

- **Allow Gantt Export:** Adds an **Export **button on the Global Workspace Grid, allowing all your users to export the content of the Project Workspace in various formats.

  - ***Note:** Using the Export feature requires sharing your Project data with a third party for processing purposes.

*

The following field set of the **Klient Task** object can be edited to control the contents of the Grid view:

- **Grid Columns: **Defines the fields available to choose from when customizing the columns in Grid View, both in the Global Workspace and Project Workspace.

The following field set of the **Klient Project** object can be edited to control the contents of the Grid view:

- **GWorkspace Project Columns: **Defines the fields available to choose from when customizing the columns in the Grid view of the Global Workspace.

## **Existing Data**

You do not need any particular data to access the Global Workspace. However, if you do not have access to any active **Klient Project**, the Global Workspace grid will be empty.

# How to Access

The Global Workspace tab is accessible via the **App Launcher**. Simply type `Global Workspace` to find it:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHu8R&d=%2Fa%2FN3000001P7SM%2FTfL.Ix9bVPXq..gS9i6kUekS27TYUySDIC3ltHxJwlA&asPdf=false)

# Navigation

> **Note:** The elements presented in this section reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

The first time you access the Global Workspace, you will see a list of all active **Klient Projects** to which you have access, based on your org’s sharing settings. Each project is represented as a folder with its Tasks and Subtasks shown as a hierarchy of subfolders. Click the **+ or - icon** next to a folder to expand or collapse it:

![63FCAD93-FEEE-4BA3-92B4-D43FE0AE36E7 (1).gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHnv1&d=%2Fa%2FN3000001PI9F%2FOdj3Cg0KSccw0FZQXCvx81i9DOLuh7cCQdLi1tgZKwk&asPdf=false)

Although it is presented in a more visual, unified way, the information presented on the Global Workspace is the same data that you would find on the Klient Project page or any other object page. This means that, if you update a field from anywhere in your org, the changes will be reflected in the Workspace.

In some cases, it is recommended to manually refresh the Workspace to make sure you are viewing the latest data. For example, if you open the Global Workspace first thing in the morning, keep the tab open all day, and look at it again at the end of the day, updates to the data that have been made since you first opened it will not show, because the Workspace does not refresh automatically.

Use the **Refresh** button in the top left corner of the screen to quickly refresh the Workspace:

![image.png](https://klient.quip.com/-/blob/LGHAAArTebi/yb72NZX36TGWXWhlO7LcNw)

> **Note for earlier Klient versions:** The Refresh button is only available on Klient v48.3 and later versions.

##
**Display Modes**

In the Global Workspace, all the information you see is read-only. However, clicking the **green pencil icon** next to a Klient Project will take you to the **Project Workspace** for that project, where changes can be made. From there, simply click the **arrow button** in the top left corner to go back to the Global Workspace.

!

The Global Workspace offers three main display modes:

- **Gantt:** A side-by-side juxtaposition of the Grid and the Timeline.
- **Grid:** A collapsible list of all the projects to which you have access, including their tasks and subtasks, with customizable columns. [Click here](https://krowsoftware.my.site.com/customer/s/article/Workspace-Grid-View) to learn more about the Grid.
- **Timeline:** A Gantt chart showing the progress of your tasks over time. [Click here](https://krowsoftware.my.site.com/customer/s/article/Workspace-Timeline-View) to learn more about the Timeline.

You can easily switch between modes by selecting the desired option in the **Views menu**:

![image.png](https://klient.quip.com/-/blob/LGHAAArTebi/wzDkKj3mB5Y6gSOOxPSeWg)

In Timeline or Gantt mode, you can use the **Days**, **Weeks,Months, Quarters, and Years** options from Calendar menu to adjust the scale of the timeline. The **Default** option displays all three timeframes (Days, Weeks, and Months)on separate lines, with weekends in grey. These options do not have any impact on the Grid view.

!

![image.png](https://klient.quip.com/-/blob/LGHAAArTebi/hsE8x8bpI_2pnpJEvRnvpA)

## **Toggle Options**

You can select one or several options in the **Toggle Options **menu to display specific content:

!

- **Timeline Status: **This option allows you to display or hide the task statuses within the task bars on the timeline. This option only affects the Timeline and Gantt view modes.
- **Milestone View:** Only tasks marked as Milestones are displayed.
- **Tasks View:** Only task rows are displayed without any project rows.
- **Parent View:** Projects with a defined Parent Project are displayed as sub-folders within the hierarchy of those projects.
- **Task Indicators: **Allows you to display or hide the Task Indicators column, which visually represents key task attributes like checklist, time, milestones, overdue status, and files. This option is available in all view modes and can be reordered and saved as part of a Preset.
- **Hide Dependencies: **Allows you to display or hide the dependency lines between tasks. This option only affects the Timeline and Gantt view modes and can be saved as part of a Preset.

View options can be combined with each other. For example, if you enable both **Milestone View** and **Tasks View**, then only tasks marked as Milestones will display without any project rows.

## **Filters and Presets**

There are two filter menus in the Global Workspace: the **Project Filter** menu, which allows you to show or hide entire Klient Projects based on selected filter options, and the **Task Filter** menu, where you can determine which Klient Tasks are visible within each project. In both cases, you can choose from an array of predefined filters or create your own.

![Screenshot 2024-09-07 135831.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IIJxu&d=%2Fa%2FN3000001PINl%2F_0hCwcVKevCcVUs4DFAMI0FEiQjcw.NoV0.Nkd2BU_w&asPdf=false)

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

- **All Tasks:** No filters applied; all Klient Tasks are displayed.
- **Completed Tasks:** Displays Klient Tasks whose status is set to Completed.
- **Milestone Tasks:** Displays Klient Tasks marked as a Milestone.
- **Active Tasks:** Displays Klient Tasks whose status is NOT set to Completed.
- **Task Status:** Select one or several values in the popup window corresponding to the Status of the Klient Tasks you wish to display.
- **Sprints:** Select one or several values in the popup window to display Klient Tasks related to these Sprints.
- **My Tasks:** Displays Klient Tasks for which you are marked as Task Owner.
- **My Work:** Displays Klient Tasks assigned to you.
- **Owner:** Type a Project Resource’s name in the popup window to display Klient Tasks owned by that resource.

Custom filters that you create will be available in the Project and Task Filter menus, above the list of predefined filters in Alphanumeric ASC order:

![image.png](https://klient.quip.com/-/blob/LGHAAArTebi/vj5d1M0ArfwsT8Zni18Maw)

![image.png](https://klient.quip.com/-/blob/LGHAAArTebi/RDqVx4whvFHiogvK_imXbg)

> **Note:** The task filters you create from the Global Workspace will be available in the Project Workspace and vice-versa.

**
Presets **allow you to save all your defined view settings, including the view mode, view options and filters described above, as well as the selected Grid columns and Timeline scale. Click **Save As** in the Preset menu to create a new preset with the current view settings:

![image (3).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHnoT&d=%2Fa%2FN3000001PISb%2FOeCFq9Pkwqb9fY1mowMVfpPj_d03kRMAjbyOcUSXihM&asPdf=false)

Klient remembers the preset you last used and loads this preset by default when you access the Global Workspace.

To learn more about creating custom presets, read [Filters and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets).

##
**Export**

> **Note:** In order to make the Export feature available in your Klient environment, a System Administrator must enable the **Allow Gantt Export** custom setting. See [Custom Settings and Field Sets](#Custom_Settings_and_Field_Sets) above for more details.

​
You can export the Grid view of the Workspace to save or share a snapshot of your Klient Projects’ state. Simply click the **Export** icon and select the desired format (PDF, PNG, or MS Project) to generate an export file.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHXyq&d=%2Fa%2FN3000001PIVp%2FrjYmFWLO2tg0CJ494hTBGScMByNLyPbvCIhVsCsbzIs&asPdf=false)

​

The file will download on your device with the following name format **[PRESET NAME] - MM-DD-YYYY HH_MM**, using the timestamp of the export.

> **Note:** If no preset is applied to the Global Workspace, the file name will be **All Projects - MM-DD-YYYY HH_MM.
**

- For **PDF and PNG files**, the data is exported as presented, using the view options, filters and presets selected at the time of the export.
- For **MS Project files**, the data is exported as an XML file designed specifically to be used in Microsoft Project.

# Related Articles

[Project Workspace Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview)

[New Workspace Grid View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Grid-View)

[Workspace Timeline View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Timeline-View)

[Filters and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets)
