---
title: "Project Resource Plan Overview"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKW0CAO"
keywords: "project resource plan, resource plan timeline, scheduled hours per resource, allocate work project, resource plan for a project, over-scheduling warning, resource plan view, plan assignments project, hours breakdown by resource, project level planning"
---

# Project Resource Plan Overview

> Learn more about the Resource Plan, a convenient interface that provides you with a snapshot of your Klient Project's assignments and hours.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKW0CAO)*

---

##### Table Of Contents

- [Overview](#fLBACA4Jgsz)
- [Prerequisites](#fLBACAZDoST)

  - [Required Version](#fLBACAONkmZ)
  - [User Permissions](#fLBACAFPetQ)
  - [Custom Settings](#fLBACA3ov9w)
  - [Existing Data](#fLBACAjPMe8)

- [How to Access](#fLBACAASMgT)
- [Navigation](#fLBACAXWE7X)
- [How to Use](#fLBACAYwa2G)

  - [Create an Assignment](#fLBACAP9gnN)
  - [Edit an Assignment](#fLBACAYoJOv)

    - [From the Edit Popup](#fLBACAQhOxF)
    - [From the Resource Request Planner](#fLBACAZ1YG6)
    - [From the Resource Plan Timeline](#fLBACAN5WRU)

  - [Related Articles](#fLBACAm4mLH)

---

# Project Resource Plan Overview

# Overview

The **Project-level Resource Plan** presents a detailed view of your Project Resources’ scheduled and actual hours for a specific Klient Project to help you allocate the work among team members.

​

In the Resource Plan, the information is presented as a timeline with a separate row for each Project Resource assigned to the Project. For each Project Resource, you can view a rollup of all Klient Task hours for the Klient Project, or a detailed breakdown for each Klient Task.

# Prerequisites

## Required Version

This feature is available on all Klient versions. However, some elements presented in this article may not be available in earlier versions. See the **Notes for earlier Klient versions** below for more details.

## User Permissions

The Resource Plan is accessible to users in all default Klient Permission Set groups.

## Custom Settings

In the **Klient Config** app (accessible from the App Launcher), you can edit the **Project Status Mapping** to customize the colors that represent each Project Status, Project Assignment Status and Task Assignment Status.

​

System Administrators can also edit the following **Klient User Configuration** Custom Setting to modify the behaviour of the Resource Plan:

  - **Warn on Over-Scheduling**: If checked, creating an assignment for a Project Resource will trigger a warning if the assigned hours exceed the Project Resource’s remaining capacity.

## Existing Data

In order to use the Project Resource Plan, you need access to at least one Klient Project.

# How to Access

The Project Resource Plan is available from any Klient Project detailed page. To open a project, simply type its name in the search bar or select it in the Klient Projects list.

Then, click the **Resource Plan** button in the project toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH9Ks&d=%2Fa%2FN3000001OmNu%2FMJJNwrqXBiLJDXlYkrRSQyRgrPtJdiy9ODGroAARCZU&asPdf=false)

# Navigation

> **Note:** The elements presented in this section reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

In the top navigation bar, you will find various view options that control what you see and how the information is displayed.

​

![Screenshot 2024-09-20 190537.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGkeJ&d=%2Fa%2FN3000001OmPV%2FACtURwZmiXc2L64bOEi9buF7I.nvQsK4n_G9p35Eb7U&asPdf=false)

​

## **1. Left Toolbar**

The toolbar on the top left side of the page presents different tools and view options that will adjust the appearance and content of the Planner:

![Screenshot 2024-09-20 184208.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH5Lx&d=%2Fa%2FN3000001OmR7%2FCYuWzszGxrratgbHtNld.rdUfxOzn5zyRmhdY8mvCXk&asPdf=false)

  1. **Back: **button will take you back to the Project Page.
  2. **Refresh:** Use the **Refresh** button to reload the Resource Planner and make sure you are viewing the most up-to-date information.
  3. **Expand/Collapse All:** Click this button to quickly expand all project or resource rows to display their respective Project Assignments. Click the button again to collapse the view and hide all Project Assignment rows.
  4. **Calendar View:** Select the **Hour**, **Day**, **Week** or **Month** option to adjust the scale of the Resource Planner grid.
  5. **Toggle Full Screen**: Use the **Full screen** button to expand full screen and Exit **Full Screen** button or **ESC** key to exit full-screen view.

​

> **Note for earlier Klient versions:** The Refresh and Expand/Collapse All buttons are available on the Resource Planner as of **Klient v48.3**.

​

## **2. Date Picker**

![Screenshot 2024-09-20 161149.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHCdW&d=%2Fa%2FN3000001OmSj%2Fv_nrW5pZuVaG6dMRJP8wUbNjVEeKVhgatXF7baX9zHU&asPdf=false)

​

​

Use the **arrow buttons** to move the timeline backward or forward. Click the **Today **to center the timeline back on the current date. You can also select a date to jump to that specific day quickly.

​

## **3. Right Toolbar**

![Screenshot 2024-09-20 184417.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGdPo&d=%2Fa%2FN3000001OmUL%2FE37pwytlf9kanc_z34SFeSoFN5DLCahaBprkJbRX._E&asPdf=false)

The current view is indicated in the Resource Planner header, before the Gear icon:

### Setting Icon

![Untitled4252435.jpg](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGr7h&d=%2Fa%2FN3000001OmVx%2FJdhMIyEoOd5W0lA9hdOUoULYG3g0rvKlkTa7YNTWqvk&asPdf=false)

​

​

  - Click on the **Planner view** to select the type of hours to display in the grid:

    - **Planned:** Hours assigned at the **Project Assignment** level.
    - **Scheduled:** Hours assigned at the **Task Assignment** level.
    - **Availability:** Remaining unassigned hours in the Project Resource’s Work Schedule, calculated by subtracting scheduled hours from total work hours.
    - **Utilization:** Actual billable hours logged by the Project Resource.

  - In **weekly **and **monthly **views, you can select the **# of columns** shown in the grid.

### Toggle Option

![Untitled3245234.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGpCM&d=%2Fa%2FN3000001OmXZ%2FxnevqlC6R4LG4d8vpUScYduTAfk0y9ogZFPALwpfJzw&asPdf=false)

​

### 1. See in Hours/See in %

Toggle the **# / % button** to alternate between showing the number of hours or their percentage of the Project Resource’s Target Utilization. Toggle on both **number/percent **to see both in one view.

### 2. Display Actual Hours

In Planned or Scheduled view, you can enable the **On/Off toggle** to display the actual hours logged (shown below in blue) underneath the planned/scheduled hours (shown below in green) for each Project Resource.

![image (33).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGoOL&d=%2Fa%2FN3000001Of6I%2F5jjotWkqvgg5gwoLE.AI__1GVG_pZwdcZASVzAVTBzI&asPdf=false)

​

### Export

![Screenshot 2024-09-20 155557.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH4mR&d=%2Fa%2FN3000001OmZB%2FlItroG6H59F0nFAGQn7t6hmq7HqBYJ8H9H1.alwKrVE&asPdf=false)

The **Export button** allows you to download a **PDF** or **PNG** file with the content of the Resource Plan, in order to share it with external stakeholders.

> **Note for earlier Klient versions:** The Export feature is available as of Klient v49.3

​

The generated export file is named **Resource Planner - [Klient Project Name] - [Creation timestamp]** and contains all visible data as configured in the current view state, including:

  - The timeline scale and date range
  - The selected view (Planned, Scheduled, Availability or Utilization)
  - The expand/collapse state of each row
  - Status colors

​

Additionally, in the **Scheduled** view, you can click the + icon next to any Project Resource to expand the list of Task Assignments:

![B5707AFC-2633-427D-A7E9-88235EB37C12.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGrhD&d=%2Fa%2FN3000001OfcY%2F.V_ud11gojxF6d9_oGbXNtBkoz3RX.KFehPwAeJqTCs&asPdf=false)

​

# How to Use

## Create an Assignment

You can create a new Project Assignment directly from the Resource Plan:

  1. Click **New Resource** in the top left corner of the grid.

![image (31).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHCs1&d=%2Fa%2FN3000001Oman%2F9SOi3LYNbY4o0sVKNv7byjK1jePvXkuYqRta6rK0MCo&asPdf=false)

​

  1. In the popup window, select a Project Resource from the **Resource** drop-down.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGVWw&d=%2Fa%2FN3000001OQf8%2FRDvSUM.DytaiKwKsmTBbzgNxKEa.XtejGSNOrUWf.Gg&asPdf=false)

​

> **Note:** The Project Resource’s default Role is indicated in parentheses. If you want to use a different Role for this Assignment, select it in the Role drop-down.

  1. Select a **Status** for the assignment hours:

    - Pipeline
    - Soft Booked
    - Booked
    - Closed *(Selecting this status will hide the related Klient Task from My Timesheet)*
    - Requested

  2. Enter either a **Number of hours** or a **% Effort** valuefor the assignment.

    - **Number of hours** is a fixed value that will be added to the Project Resource.
    - **% Effort** is a percentage of the Project’s Resource’s total capacity (see below) for the specified period.

  3. Select a **Start Date** and **End Date**.
  4. In each day field, enter the **daily capacity** of the Project Resource for this Klient Project.

    - **Example**: You assign 20 hours and enter a daily capacity of 4 hours. The Duration is set from November 1st to November 30th. The Project Resource will have 4 hours planned on this assignment every day from November 1st to November 5th (for a total of 20 hours).

    - **Example**: You enter 50% Effort and a daily capacity of 8 hours. The Duration is set from November 1st to November 30th. The Project Resource will have 4 hours (50% of 8 hours) planned on this assignment every day between November 1st and November 30th.

    - If you entered a **Number of Hours**: The daily capacity will be the maximum time allocated to the Project each day until all hours are scheduled.
    - If you entered a **% Effort**: The specified percentage of the daily capacity will be assigned to the Project Resource until the end of the Project Assignment duration.

  5. Check **Schedule Resource** if you want to create a Project Assignment Schedule in addition to the Project Assignment record.
  6. Check **Distribute Evenly** if you want to spread the assigned number of hours equally across the entire Duration instead of using the maximum daily capacity.

    - **Example**: You assign 30 hours and enter a daily capacity of 4 hours. The Duration is set from November 1st to November 30th. The Project Resource will have 1 hour planned on this assignment every day between November 1st and November 30th.

  7. Check **Create Resource Request** if you want to attach a Resource Request record to this Project Assignment.
  8. Click **Save **to create the Project Assignment.

## Edit an Assignment

### From the Edit Popup

Once an assignment is created, click the **pencil icon** next to the Project Resource’s name to make changes:

![image (32).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH99O&d=%2Fa%2FN3000001Ome1%2FetNHCTOZyyUvgpvL8AP9Cb2hT0CfXsbYjVYx3xAUtbI&asPdf=false)

​

This will launch the **Edit Project For Resource** popup, which offers the same options as the **New Resource** popup described above, but with an additional **Swap Resource** tab:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH2Hd&d=%2Fa%2FN3000001OgLi%2FZ9z0xOkytb6K0PnNU82kom10oucudssQjlDnedzNUtY&asPdf=false)

​

From this tab, you can quickly select a different Project Resource and transfer them the existing assignment.

​

Click the **trash can icon** in the top right corner of the popup to delete the assignment.

​

In **Scheduled** view, clicking the **pencil icon** next to a Klient Task will open the **Task Side Panel**, where you can view and edit the task’s details and schedule.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGjoc&d=%2Fa%2FN3000001Omfd%2FenJtbh8VQDSHqu0l0CzK2Azhyw_Wyc_P.IXN3CWh3Vw&asPdf=false)

​

### From the Resource Request Planner

On the Resource Plan, you can click the name of a Project Resource to open the Resource Request Planner, which displays all other resources with the same role and their respective availabilities on a timeline:

![Screenshot 2024-09-20 183506.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH24k&d=%2Fa%2FN3000001OmhF%2FIG0z2sYnPtzEsHJoMGJ4M1RmT6P.dHuowuI1riq3t_g&asPdf=false)

For each Project Resource, there are two checkboxes that serve different purposes:

  - Select one or several Project Resources with the checkbox on the **left** and click **Compare Resources** to get a side-by-side view of the Project Resources’ details, skills, utilization and cost. From that screen, you can transfer the assignment by clicking the **Book** button under the desired resource.
  - Click the checkbox on the **right** of the Project Resource’s name to transfer them the existing assignment.

### From the Resource Plan Timeline

In **Planned** or **Scheduled** view, you can double-click a block of hours on the timeline to edit a specific daily, weekly or monthly schedule. This will launch the **Edit Project For Resource **popup, but the changes will only apply to the selected hours instead of the entire Project or Task Assignment.

​

> **Note:** You cannot make edits from the Resource Plan timeline in **Availability** or **Utilization** view.

​

It is also possible to edit an assignment by clicking and dragging hour blocks horizontally on the Resource Plan:

![AC1583CD-994D-4AEF-9B5E-D7B7E2C71635-ezgif.com-crop (1).gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IH1AL&d=%2Fa%2FN3000001OmkT%2F1BhZZQFfi4X2LAJYZhAw70LFs2ZdWXsU5Q0dGM3ytC4&asPdf=false)

  - In **Planned view**, you can move **Project Assignment** hours along the timeline.
  - In **Scheduled view**, you can move **Task Assignment** hours along the timeline.

> **Note:** You cannot click and drag hours from one Project Resource to another.

​

To quickly create a new Task or Assignment Schedule, click and drag along part or all of a space in the timeline:

![036DAD9B-7D16-4BE8-BC2F-190C115807AD-ezgif.com-crop (1).gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHD3J&d=%2Fa%2FN3000001Omm5%2F6l6DzqKvJlf9NZW5GtQ.JsNG2gqMXm3FF3kqE7U3dk8&asPdf=false)

Alternatively, you can double-click a space to create a schedule for the entire duration of that space.

# Related Articles

- [Resource Planner Overview](https://krowsoftware.my.site.com/customer/s/article/Resource-Planner-Overview)
