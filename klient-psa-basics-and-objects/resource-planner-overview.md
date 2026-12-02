---
title: "Resource Planner Overview"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000000aWXKAY"
keywords: "resource planner, capacity planning, schedule resources, available scheduled actual hours, resource utilization view, plan projects grid, allocate resources, planner presets, resource scheduling tool, workload planning, planner filters, plan resource work"
---

# Resource Planner Overview

> Find out how to configure the Resource Planner and use it to schedule your projects

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000000aWXKAY)*

---

##### Table Of Contents

- [Overview](#JSFACArCOx0)
- [Prerequisites](#JSFACAyuUvD)

  - [Required Version](#JSFACAa4OKj)
  - [User Permissions](#JSFACAJvNts)
  - [Custom Settings and Field Sets](#JSFACAS6md0)
  - [Existing Data](#JSFACAVDzM8)

- [How to Access](#JSFACAO58AH)
- [Navigation](#JSFACAFMucs)

  - [1. Left Toolbar](#JSFACAdebA6)
  - [2. Date Picker](#JSFACA41TCf)
  - [3. Right Toolbar](#JSFACA5JvEZ)
  - [4. Resource/Project List](#JSFACAGi7Rn)
  - [5. Planner Grid](#JSFACAhaGwO)

- [Using the Resource Planner](#JSFACAL0fQf)

  - [Create a New Project Assignment](#JSFACAbvlxK)
  - [Edit a Project Assignment](#JSFACAGxW2y)
  - [Create a Task Assignment](#JSFACAS9xGT)
  - [Delete an Assignment](#JSFACA5w2iR)

- [Customizing Status Colors](#JSFACA20Ryz)
- [Related Articles](#JSFACAhBJcf)

---

# Resource Planner Overview

# Overview

The **Resource Planner** is a proprietary Klient interface designed to help you visualize your resources’ work schedules and manage your projects more efficiently. It comprises a grid where you can view available, scheduled, and actual work hours for each resource or project in your Klient environment, allowing you to optimize your project coordination and set realistic deadlines.

Like most Klient tools, the Resource Planner is highly customizable: you can choose the status colors, apply filters, save your display preferences in a preset, and much more. This article describes the different ways you can look at your data in the Resource Planner and explains how to use it to get the most out of our project planning efforts.

# Prerequisites

## Required Version

This feature is available on all Klient versions. However, some elements presented in this article may not be available in earlier versions. See the **Notes for earlier Klient versions** below for more details.

## User Permissions

The Resource Planner is accessible to users in all default Klient Permission Set groups.

## [Custom Settings and Field Sets]

The following **Klient Configuration** custom settings have an impact on the appearance and behavior of the Resource Planner:

- **Display Decimals on Planner:** When checked, summary values display with a precision of 2 decimal places, when applicable. When unchecked, values are rounded as whole numbers.
- **Enable Project Assignment Dates Reside:** When checked, Project Assignment rows only appear in the Planner if part or all of their duration falls within the displayed date range.
- **Enable Task Scheduled Dates Reside:** When checked, Task Assignment rows only appear in the Planner if part or all of their duration falls within the displayed date range.
- **Resource Planner Data Load Batch Size:** Sets the number of rows displayed upon initial load of the Planner, and the number of rows added when clicking **Load More**. If this setting is blank, the default batch size is 50.

​

The following **Klient User Configuration** custom settings can also impact the options available in the Resource Planner:

- **Default Planners to User:** If checked, the user can only see their own assignments in the Resource Planner.

  - Users in the **Klient Admin** Permission Set group are still able to view all resources in the planner.

- **Disable Planner Availability View:** If checked, the **Availability** option is hidden from the view selector.
- **Disable Planner Planned View:** If checked, the **Planned** option is hidden from the view selector.
- **Disable Planner Scheduled View:** If checked, the **Scheduled** option is hidden from the view selector.
- **Disable Planner Utilization View:** If checked, the **Utilization** option is hidden from the view selector.
- **Display Assigned Resources on Planners:** If checked, only resources with at least one Project Assignment in the displayed date range are visible on the Resource Planner.
- **Enable Read Only Mode Resource Planner:** If checked, assignments and schedules cannot be edited from the Resource Planner.
- **Include PTO in Utilization:** If checked, approved Time Off is included when calculating total Utilization.
- **Show Archived Projects on Planner:** If checked, Klient Projects marked as **Archived** are visible in the Resource Planner.

  - ***Note:** Enabling this setting can impact the Resource Planner’s performance for large organizations with many archived projects.*

- **Warn on Over-Scheduling:** If checked, a warning displays when scheduling hours on a Klient Task causes the resource to be overbooked as per their Work Schedule.

​

The following field set of the **Project Assignment** object can modify the content displayed in the Resource Planner:

- **Resource Planner PA Tooltip Fields:** Determines the fields users see when clicking the information icon of a Project Assignment row.

​

The following field set of the **Task Assignment** object can modify the content displayed in the Resource Planner:

- **Resource Planner TA Tooltip Fields:** Determines the fields users see when clicking the information icon of a Task Assignment row.

> **Note for earlier Klient versions:** Project and Task Assignment tooltip field sets are only available as of **Klient v48.10**.

## Existing Data

To use the Resource Planner, you will need access to the following data in your Klient system:

- At least one active **Project Resource** with a defined **Work Schedule**
- At least one active **Klient Project** with **related Klient Tasks**

​

# How to Access

The Resource Planner is available from the **App Launcher**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHDzR&d=%2Fa%2FN3000001Oseb%2FgAJA3r8eycKznK4qQbgpx7lS0XdIE13xVGWpTXQoD0E&asPdf=false)

​

When you open the Resource Planner, the content you see will vary based on your environment’s configuration and your previous usage of the interface.

# Navigation

The Resource Planner interface is divided into four sections, as illustrated below:

![Screenshot 2024-09-20 154353.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGv9s&d=%2Fa%2FN3000001OsgD%2FmLEbGPelt3El_z1j87fEHJ1.kFicfliDrZuv6tmbI44&asPdf=false)

1. Left toolbar
2. Date Picker
3. Right toolbar
4. Resource/Project list
5. Planner grid

Let’s have a closer look at each section and its respective features.

## 1. Left Toolbar

The toolbar on the top left side of the page presents different tools and view options that will adjust the appearance and content of the Planner:

![Screenshot 2024-09-20 155022425.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHNaX&d=%2Fa%2FN3000001Oshp%2F.u1XyDKLVJgMddE7nyoz.tZu7n0Rnj_dg.DeST0Wveg&asPdf=false)

1. **Load More:** To optimize performance, rows do not load all at once when opening the Resource Planner. Click the Load More button to view additional rows.
2. **Refresh:** Use the **Refresh** button to reload the Resource Planner and make sure you are viewing the most up-to-date information.
3. **Expand/Collapse All:** Click this button to quickly expand all project or resource rows to display their respective Project Assignments. Click the button again to collapse the view and hide all Project Assignment rows.
4. **Calendar View:** Select the **Hour**, **Day**, **Week** or **Month** option to adjust the scale of the Resource Planner grid.
5. **Toggle Full Screen:** Use the **Full Screen** button to expand the view and Exit **Full Screen** button or **ESC** key to exit view.

​

> **Note for earlier Klient versions:** The Refresh and Expand/Collapse All buttons are available on the Resource Planner as of **Klient v48.3**.

​

## 2. Date Picker

![Screenshot 2024-09-20 161149.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGtuV&d=%2Fa%2FN3000001OsjR%2F0hOFvmDYw7uFpg4HJVg8EHKi.SSakW.lgOS.DlKIAUo&asPdf=false)

​

​

Use the **arrow buttons** to move the timeline backward or forward. Click the **Today **to center the timeline back on the current date. You can also select a date to jump to that specific day quickly.

​

## 3. Right Toolbar

![Screenshot 2024-09-20 173416.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHA8h&d=%2Fa%2FN3000001OoXm%2FngT_Z4E_PQ0lixjstm3MlVPeTS0md.oUXe46_m7TuLA&asPdf=false)

​

The current view is indicated in the Resource Planner header, before the Gear icon:

![Screenshot 2024-09-20 165746.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHDoH&d=%2Fa%2FN3000001OKGM%2FSJ8ESXQdVUjno47zoWhE2P6FfVYAhXPf9uCnDV714qc&asPdf=false)

​

### Setting Icon

![image](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHCgp&d=%2Fa%2FN3000001Osl3%2FJj7ddMg81CiSoPgRt8fT4J_0o2v5Us7xc92vKQvfkU8&asPdf=false)

​

1. Click on the **Planner view** to select the type of hours to display in the grid:

  - **Planned:** Hours assigned at the **Project Assignment** level.
  - **Scheduled:** Hours assigned at the **Task Assignment** level.
  - **Availability:** Remaining unassigned hours in the Project Resource’s Work Schedule, calculated by subtracting scheduled hours from total work hours.
  - **Utilization:** Actual billable hours logged by the Project Resource.

1. In **weekly **and **monthly **views, you can select the **# of columns** shown in the grid.
2. **Group By**: determines if rows of the Resource Planner are grouped by Project Resource or by Klient Project.
3. **Sort By: **determines the order in which rows appear in the Planner. The default option is alphabetically, by resource first name or project name, but you can also display rows in ascending order of hours for the selected date range.
4. **[Resource Color Coding]:**

![Untitled32456.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH0EE&d=%2Fa%2FN3000001Osmf%2FwGG0xpWpNBtOu4RZ1TkdVrYz1We5oImankmWR4akToc&asPdf=false)

Values in the Planner grid are color-coded to help you see which resources are underbooked or overbooked. In **Planned** and **Scheduled view**, colors are based on a set percentage of the resource’s total availability, which you can define by clicking the **pipette icon**. The apply button appears when any changes are made.

​

> **Note:** In the Availability and Utilization view, ranges are hard-coded as described in the table below and cannot be edited. Percentage ranges are defined individually for each user. If you change this setting, it will not affect other users’ views.

​

Setting an upper and lower value for the middle range will automatically update the thresholds for the other two ranges. Click **Apply **to confirm your selection or **Reset** to restore the default values. The set values apply to both Planned and Scheduled views; you cannot define an individual range for each view.

If the Resource Color Coding is left blank, the default values are applied as defined in the following table.

| View | Customizable or Hard-Coded? | Default Lower Range (Yellow) | Default Middle Range (Green) | Default Upper Range (Red) |
| --- | --- | --- | --- | --- |
| Planned | Customizable | Less than 100% | Exactly 100% | Greater than 100% |
| Scheduled | Customizable | Less than 100% | Exactly 100% | Greater than 100% |
| Availability | Hard-Coded | Less than 0% | 0% - 100% | Greater than 100% |
| Utilization | Hard-Coded | Less than 50% | 50% - 100% | Greater than 100% |

The colors specific to each range can be customized from the **Color Mapping** tab. See [Status Colors](#color) below for more details.

### [Help]

![Screenshot 2024-09-20 155607.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGpVq&d=%2Fa%2FN3000001Odip%2FrZU5I2wtNDTQF1OURCKbz.zocwODYBNtmKw4hA.0okU&asPdf=false)

In the Resource Planner, the **Status** of each Project Assignment is indicated by the background color of the corresponding block of hours in the Planner Grid:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHH71&d=%2Fa%2FN3000001OtUD%2FLob9gNWHEIhhZ4ky87qTQdvNpnMziTJv817CtFgyqUQ&asPdf=false)

​

The specific color for each status is customizable via the **Color Mapping** tab (see [Status Colors](#color) below for more details). You can then click the **Helpicon** of the left toolbar to view the color legend:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHLFO&d=%2Fa%2FN3000001Ost7%2FpFJviCoSmdauEv3P5W.4DmUe.DrdNUb5MPQqop4RLbY&asPdf=false)

​

In the monthly view, you may see some cells with a **Mixed status**. This happens when different Project Assignments occurring within the same month have different statuses. Mixed status cells always appear in royal blue:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGyAo&d=%2Fa%2FN3000001Osuj%2FKg49nW9GBvYo4JA_L56_Fj28NI73YqQAhOFlABgjkCw&asPdf=false)

A colored outline around blocks does not indicate a status: it marks the weekly blocks of one multi-week schedule.

​

> **Note:** Time Off and Holiday rows are always represented in dark blue.

​

## Toggle Option

![Untitled547.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHJ5W&d=%2Fa%2FN3000001Osxx%2FLg884qhbz9_5tVfDYG4x8CMn0d5uPCBcIeRlREiAA68&asPdf=false)

​

### 1. See in Hours/See in %

Depending on the selected view, each cell in the grid indicates the amount of planned, scheduled, available or utilized hours for a specific resource or project and date range. Use the **number/percent toggle** to alternate between displaying the actual number of hours or the percentage of the resource’s total availability. Toggle on both **number/percent **to see both in one view.

### 2. Billable Toggle

Enable the **dollar toggle** to display only projects marked as **Billable**. If the toggle is disabled, all projects are visible regardless of their billable status.

### 3. Display Actual Hours

When this toggle is set to **On**, cells contain a second row indicating the number of logged hours for the corresponding assignment and period, if applicable.

## Filter

![Screenshot 2024-09-20 155538.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGtKo&d=%2Fa%2FN3000001OszZ%2FY_v_9TFwO5YoX2z8J9SZTvuPlbzYAJEmAVbGkY4pI8I&asPdf=false)

Click this button to open the **Filter side panel**, where you can configure different filters to hide or show specific resources and projects.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHGFj&d=%2Fa%2FN3000001Ot1B%2FzQMdivGjgBpCHzxhQYU.314Z4LMNgS86CNJXE7otFE4&asPdf=false)

​

To learn more about using filters in Klient, read [Filters and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets).

### Preset

![Screenshot 2024-09-20 155547.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHFgG&d=%2Fa%2FN3000001Ot2n%2F7zSvZfUhygAEoSUbSjJ8GAibL0d6xw4nxjBANBBWGpg&asPdf=false)

​

> **Note for earlier Klient versions:** Presets are available on the Resource Planner as of **Klient v47.0.1**.

​

You can save an entire array of view settings as a **Preset** to quickly display your preferred layout.

Follow these steps to create a new preset:

1. Configure the view as desired using the options from the left and right toolbar.

  - ***Note:** You cannot save a date within a preset. The Resource Planner always opens at the current date.*

2. Click the **Preset** button and select **Save As**.
3. In the popup, give your preset a significant name and click **Save**.

When you create a new preset, it becomes the default view anytime you access the Resource Planner.

You can create as many presets as desired, and switch from one to another by selecting them in the Preset menu:

![image](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGqzi&d=%2Fa%2FN3000001Oq6Y%2FGINbvD8d_GWMqeoeawEXh.ODZgHWJHPl2Koin0uJSqU&asPdf=false)

​

For more information about presets, read [Filters and Presets](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets).

### Export

![Screenshot 2024-09-20 155557.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGxDD&d=%2Fa%2FN3000001OZ46%2FOzWfg08EEARaXDwYBR5moP5v.VilGOb58aP7CTj21ko&asPdf=false)

​

> **Note for earlier Klient versions:** This feature is available as of Klient v49.3.

​

You can export the content of the Resource Planner to **PDF** or **PNG** format in order to share it with external stakeholders.

​

The generated export file is named **Resource Planner - [Creation timestamp]** and contains all visible data as configured in the current view state, including:

- The timeline scale and date range
- The selected view (Planned, Scheduled, Availability or Utilization)
- The expand/collapse state of each row
- Status colors

​

## 4. Resource/Project List

On the left-hand side of the Planner is the list of all **Project Resources** or **Klient Projects** (depending on the selected mode) to which you have access:

![Screenshot 2024-09-20 175914.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH0xS&d=%2Fa%2FN3000001Om4Z%2FXYUYXluFHUc5wG7C0SxFO0uaLnkDwxQeRu9PJ2ekZ3w&asPdf=false)

​

> **Note:** If the **Display Assigned Resources on Planners** custom setting is enabled, only Project Resources with at least one active Project Assignment will appear in the list.

​

**Klient Projects** are hidden from the Planner in the following cases:

- The **Hide Completed Projects** toggle is on and the Project Status is **Complete**. (Project Status alone does not hide a project.)
- The project’s **Exclude from Planner** box is checked.
- The project is marked as **Archived**.

  - ***Note:** Archived projects remain visible in the Resource Planner if the **Show Archived Projects on Planner** custom setting is enabled.*

- The project is marked as a **Template**.

Click the small **+ icon** on the left of a resource or project to expand all related Project Assignments:

![F02E93DD-84E1-464E-991F-3EE2E3EABE75-ezgif.com-crop.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGkmi&d=%2Fa%2FN3000001OkIt%2FK.AGqz18Ozxcj6caLCTRrLdhlWuMf.aigLJ2bIX.JmY&asPdf=false)

​

The color band next to the name of each project represents the current **Status** of the Klient Project. See [Customizing Status Colors](#color) below for more details.

​

In **Scheduled view**, you can further expand the rows to display tasks and Task Assignment details:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH8IB&d=%2Fa%2FN3000001Ot61%2F54b8m3cabzz06QZNG90NT3I8yZxK6NUuAwWKxmogMlk&asPdf=false)

​

​

The larger **+ icon** on the right allows you to create a new Project Assignment for the corresponding resource or project. Read [Create a New Project Assignment](#Create_New_Project_Assignment) below to learn more.

​

In the expanded view, you can see some icons next to each Project Assignment row:

The **new tab icon** opens the Klient Project or Klient Task record in a new browser tab.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHNkD&d=%2Fa%2FN3000001Ot7d%2FUC2OpeBu2M8EEmdWas8r7wVpPIrL2ekcC4vAca7eX4Y&asPdf=false)

​

​

Click the **information icon** to view a popup with a summary of the Project or Task Assignment:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH1Jy&d=%2Fa%2FN3000001Okds%2FbgpGvaEVo33cVfD3To7LpVXUTEqwA0ssUD0WIdsW18M&asPdf=false)

​

> **Note:** A system administrator can edit the content of the popup by adding or removing fields from the corresponding field sets. See [Custom Settings and Field Sets](#Custom_Settings_Field_Sets) above for more details.

​

On Project Assignment rows, the **pencil icon** opens the **Edit Project For Resource** popup, where you can make changes to the Project Assignment. Read [Edit a Project Assignment](#Edit_Project_Assignment) below for more information about this popup. On Task Assignment rows, the pencil icon opens the [Task Side Panel](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview).

## 5. Planner Grid

The **Resource Planner grid** is the main section of the interface, where you can review and edit assignments for all your projects and resources.

​

When the grid is fully collapsed, each row represents either a Project Resource or a Klient Project. The number in each cell indicates the total planned, scheduled, available or utilized hours (as per the selected view) in the corresponding date range for all **Project Assignments** related to this resource or project.

​

> **Note:** If a filter is applied, hour totals only include filtered Project Assignments.

​

When you expand a specific resource or project, the grid displays specific hours for all related Project Assignments:

![BA2975C3-5839-4223-ADDE-A9FBE7069C08 (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CwzV&feoid=00N1P00000A2Spm&refid=0EMN300000BNAZq)

​

Depending on the selected view options, hovering over a cell may display additional information about the assigned hours:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGwFb&d=%2Fa%2FN3000001Ohg0%2FwmZPjT_fz66DttM981.zfgoJXaEg2DZtYbJG.SISMr0&asPdf=false)

​

In **Resource mode**, cells in the grid are color-coded according to the percentage of the resource’s Work Schedule that the hours represent. The colors and their threshold values are customizable and defined under the [Resource Color Coding](#Resource_Color_Coding) tool.

​

In expanded view, Project Assignment hour blocks are also color-coded based on their **Status**. The color corresponding to each status is indicated under the [Help](#help) tool.

​

In **Planned** and **Scheduled **views, double-click on a cell to edit the number of hours for the selected block of hours. Available options vary depending on the selected date range. For example, in weekly mode, you can assign a specific number of hours for each day of the week:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGCr0&d=%2Fa%2FN3000001OtCT%2F_zjTOu7RM0DZbu9Peuf.XjqVeg9JAmUpza5aBdh9xF4&asPdf=false)

​

Read [Create a New Project Assignment](#Create_New_Project_Assignment) and [Edit a Project Assignment](#Edit_Project_Assignment) below for more details about adding or modifying assignments.

​

You can drag and drop a block of hours horizontally along the timeline. When you do, the **Start Date** and **End Date** of the related Project or Task Assignment Schedule record is updated accordingly, maintaining the scheduled hours’ original pattern.

![B25D5A88-6854-4268-A41D-AB496819E8B4 (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CwzV&feoid=00N1P00000A2Spm&refid=0EMN300000BNEdS)

If you move a time block over another existing time block, the hours from both schedules will be added up and combined into a single Project or Task Assignment Schedule.

​

> **Note:** Hours representing **Holidays** and **Time Offs** cannot be moved in the Planner grid.

​

# Using the Resource Planner

> **Note:** The features in this section are not available if the Klient User Configuration custom setting **Enable Read Only Mode Resource Planner** is checked. See [Custom Settings and Field Sets](#Custom_Settings_Field_Sets) above for more details.

​

The Resource Planner was designed as an interactive tool that helps you manage all your team’s schedules from one place. You can perform different actions directly in this interface.

## [Create a New Project Assignment]

Klient uses the **Project Assignment** object to establish a link between a Project Resource and a Klient Project. When you plan work hours for a resource, these hours are stored in a related **Project Assignment Schedule** record and visible in the Resource Planner.

​

Here is how you can assign a resource to a project from the Planner:

1. In **Resource mode**, locate the desired **Project Resource** in the list.
2. Click the large **+ icon** on the right side of the resource name to open the [**New Project For Resource**] popup.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHI32&d=%2Fa%2FN3000001OtFh%2FMvqETikOwBPsiZf7dX2usgAkEwxIImxMYX0PgsxCqzU&asPdf=false)

​

1. Select the desired Klient Project in the **Project** drop-down.

  - This is the only mandatory field in this form. All other settings will use the default values unless otherwise specified.

2. Optionally, you can select a custom **Role**. If you leave this field blank, the resource’s default **Project Role** will be used.
3. The default **Status** for your Project Assignment is **Booked**. If desired, select a different value.

  - When the Project Assignment has a **User** and its Status is anything other than **Closed**, that user gets Edit access to the project and its tasks, even when Klient Projects are Private.

4. Check the **Schedule Resource** box if you want to allocate hours for this Project Assignment.

  - If you leave this box **unchecked**, project hours can still be assigned to a resource, but they will not be scheduled and no block of hours will appear in the Resource Planner.

5. Check the **Distribute Evenly** box to divide the total hours equally over each work day of the assignment’s duration.

  - If you leave this box **unchecked**, the system will schedule assigned hours so as to fill up daily hours as per the Work Schedule, until all hours have been allocated.

6. Enter the number of hours you want to assign the resource in the **Project Hours** field. If you leave this field blank, you must specify a value in the % Effort field (see next step).
7. Alternatively, you can specify a **% Effort** value if you only want to allocate a portion of the resource’s daily work hours. If you leave this field blank, you must specify a value in the Project Hours field (see previous step).

  - If you checked the **Distribute Evenly** box at step 7, this value will not be taken into account.

8. Under **Start Date** and **End Date**, you can specify the time period for which you want to assign the resource. The default values represent the entire duration of the Klient Project, from its defined Start Date all the way to its End Date.
9. Optionally, add comments in the **Notes** field. All users who can access this assignment from the Resource Planner will be able to read your notes when viewing the Project Assignment details.
10. Set the **daily work hours** that will be used to calculate scheduling for the duration of the assignment. By default, each daily field is populated as per the resource’s work schedule.

  - When you specify a** % Effort **for the Project Assignment, allocated hours are calculated by applying the **% Effort** value to each day’s work hours. For example, if you specify 4 work hours on Mondays and indicate a 50% effort, then 2 hours will be assigned each Monday within the assignment period.
  - If you checked the **Distribute Evenly** box at step 7, these values will not be taken into account.

11. Click **Save**.

## [Edit a Project Assignment]

To edit an existing Project Assignment, click the pencil icon on the relevant row:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHCgq&d=%2Fa%2FN3000001Osl4%2FEG_J1EuRlaHwH5GLFsDfKVRIcdD.E6HYY.Db5VYIGf8&asPdf=false)

​

This opens the **Edit Project for Resource** popup comprising three tabs: **Edit Resource**, **Swap Resource,** and **Add Task Assignment**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGmOE&d=%2Fa%2FN3000001OtHJ%2FFs1jDRnVfxXdWRcL3JC97__9PK5mfsCyFLASAo0v8Gc&asPdf=false)

​

​

The first tab, **Edit Resource**, allows you to modify the settings for the Project Assignment. It contains the same options as the [New Project For Resource](#New_Project_For_Resource) popup described above, from which you can create a new Project Assignment.

​

In the **Swap Resource** tab, type the name of a resource that is not yet assigned to the project to transfer them the Project Assignment and its related schedule. All assigned hours and other settings will be passed on as is to the new resource:

![Untitled245624t23.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGzRp&d=%2Fa%2FN3000001OhZX%2FLQGXaLiKlAGd6RzCgCkcbgp62EE_Ie87csIW.Sm9eZ4&asPdf=false)

​

> **Note:** You may need to refresh the Resource Planner in order to see the assignment under the new Project Resource.

​

When you swap resources for a Project Assignment, Klient performs the following steps in the background:

- The **Project Assignment** and **Project Assignment Schedule** records are transferred to the new resource.
- Any existing **Task Assignment** and **Task Assignment Schedule** records under this Project Assignment are also transferred to the new resource.
- **Timesheets** from the previous project resource remain associated with the Project Assignment.

​

## Create a Task Assignment

> **Note for earlier Klient versions:** This feature is available on the Resource Planner as of **Klient v48.8**.

​

Once a Project Resource is assigned to a project, you can assign them to one of the project’s tasks using the third tab of the **Edit Project for Resource** popup:

1. Click the **pencil icon** next to the desired Project Assignment, then go to the **Add Task Assignment** tab of the popup.
2.  In the **Task** field, select a Klient Task in the drop-down list.

  - Tasks highlighted in grey in the list cannot be selected because the resource is already assigned to them.

3. Optionally, enter a value in the **Hours** or **% Effort** fields to schedule a specific number of hours.
4. By default, the **Start Date** and **Due Date** fields are populated with the values from the related task, but you can edit them as desired.

  - ***Note:** Depending on the Scheduling Mode selected for the related Klient Task, changing a Task Assignment’s **Start Date** or **Due Date** could have an impact on the task’s duration if the selected dates are outside the initial range.*

5. Click **Save**.

​

## Delete an Assignment

To delete a Project or Task Assignment Schedule, simply double-click the desired time block to open the **Edit Project For Resource** popup, then click the **trash can icon** in the top right corner:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHK9f&d=%2Fa%2FN3000001OtM9%2FV4Tdz9L7NcQYxlvJq.5evAKcBeaQ.1La7yE7PE77.Yo&asPdf=false)

​

To delete a Project Assignment altogether, click the **pencil icon** next to the desired row, then click the **trash can icon** in the top right corner of the popup. Once deleted, the row will disappear from the Resource Planner.

# [Customizing Status Colors]

Users assigned to the **Klient Admin** permission set group can customize the colors representing projects’ and assignments’ status in the Resource Planner using the **Color Mapping** tool.

1. In the **App Launcher**, search for the **Color Mapping** tab.
2. Click on the status color you want to update.

  1. See below for more details about available options.

3. Enter the desired hexadecimal code in the field or select a color in the palette.
4. Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHO3Z&d=%2Fa%2FN3000001OtNl%2F5_o3iP5koMbwUUB39QBcXc.ao1_Vm9MNdFsGoxjm9lY&asPdf=false)

​

**Project Status** colors are displayed next to each project’s name:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHEHB&d=%2Fa%2FN3000001OtQz%2F0sERswqZIPLa3P8BKh7EcEFvvpaB.tTAn3DptRrk214&asPdf=false)

​

The default values are as follows:

- **Not Started:** #d6d6d6 (light grey)
- **Pipeline:** #ffc4e1 (light pink)
- **In Progress:** #97d2ee (light blue)
- **At Risk:** #ff9492 (light red)
- **Complete:** #baffbd (light green)
- **Canceled:** #b0bec5 (grey)

> **Note:** The Project Status defaults above are the values applied when Klient PSA is first installed, so your org may use different colors. Orgs installed on an earlier version may still use the older defaults: Pipeline #d91875 (pink), Not Started #ffffff (white), In Progress #3ce600 (green), At Risk #ff8a00 (orange), Complete #00b2ff (blue) and Canceled #de0000 (red). Check the **Color Mapping** tab for your org's colors.

​

**Project Assignment Status** colors are used in the Planner grid to show the status for planned hours at the **Klient Project** level:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHH71&d=%2Fa%2FN3000001OtUD%2FLob9gNWHEIhhZ4ky87qTQdvNpnMziTJv817CtFgyqUQ&asPdf=false)

The default values are as follows:

- **Pipeline:** #ffc4e1 (light pink)
- **Soft Booked:** #855ba4 (purple)
- **Booked:** #44c2ff (light blue)
- **Closed:** #8a989f (grey)

​

**Task Assignment Status** colors are used in the **Scheduled view** of the Planner grid to show the status for scheduled hours at the **Klient Task** level:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGiFn&d=%2Fa%2FN3000001OaJW%2Fahza9vWQlsN2wQekpyA8Y3HmK5pUy8PRRGghgDDcJp0&asPdf=false)

The default values are as follows:

- **Pipeline:** #ffc4e1 (light pink)
- **Soft Booked:** #9a66c1 (purple)
- **Booked:** #009eea (blue)
- **Closed:** #a8b4bd (light grey)

​

> **Note:** The Project Assignment and Task Assignment defaults above are the values applied when Klient PSA is first installed, so your org may use different colors. Orgs installed on an earlier version may still use the older defaults: Pipeline #d91875 (pink), Soft Booked #ffbf5e (orange), Booked #4fd100 (green) and Closed #00b2ff (blue). A status with no color set appears blue (#0070d2). Check the **Color Mapping** tab for your org’s colors.

​

**Resource Planner Summary Row** colors indicate the overall scheduling status of a resource based on the set percentage of their total availability when viewing the Planner in **Resource mode**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHD3Q&d=%2Fa%2FN3000001Omm6%2FIBR3XoWbW3lMlPC43bGwqV54MrbfrzKloPhl0mOLPCo&asPdf=false)

The default values are as follow:

- **Less Than:** #ffedb3 (yellow)
- **Equals:** #9ad59d (green)
- **Greater Than:** #e98c8c (red)

Read [Resource Color Coding](#Resource_Color_Coding) above for more details about configuring availability ranges for each color.

> **Note:** The colors of **Time Off** and **Holiday** rows cannot be customized.

# Related Articles

[Project Assignment - Object](https://krowsoftware.my.site.com/customer/s/article/Project-Assignment-Object)

[Task Assignment - Object](https://krowsoftware.my.site.com/customer/s/article/Task-Assignment-Object)
