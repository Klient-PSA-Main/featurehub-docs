---
title: "Klient 50.6 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000006wR7KAI"
keywords: ""
---

# Klient 50.6 Release Notes

> This release introduces powerful new capabilities and usability enhancements across multiple modules. A major addition is the Customizable Project Status Report, enabling tailored report generation per project type throu

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000006wR7KAI)*

---

Released on: August 8, 2025

# 🚨🔥💡Customizable Project Status Report

We have introduced a new object called **Project Status Configuration**, which allows users to define how project status reports are generated based on project type. This object includes various fields that control the visibility and structure of different sections in the report.

#### Project Status Configuration Object Fields:

- **Name** *(Text 255)* – Unique name for the configuration.
- **Project Type** *(Picklist)* – Must match the Project object's project type.
- **Display Current Week Tasks** *(Checkbox)* – Show current week’s tasks in the report.
- **Display Last Week Tasks** *(Checkbox)* – Show last week’s tasks in the report.
- **Display Next Week Tasks** *(Checkbox)* – Show next week’s tasks in the report.
- **Display Issues** *(Checkbox)* – Show project issues in the report.
- **Display Milestones** *(Checkbox)* – Show project milestones in the report.
- **Display Risks** *(Checkbox)* – Show risks in the report.
- **Fieldset Project**: API name of the fieldset to show fields in the project status report detail section.
- **Fieldset Current Week Tasks**: API name of the fieldset to show columns in the current week tasks table.
- **Fieldset Last Week Tasks**: API name of the fieldset to show columns in the last week tasks table.
- **Fieldset Next Week Tasks**: API name of the fieldset to show columns in the next week tasks table.
- **Fieldset Issues**: API name of the fieldset to show columns in the issues table.
- **Fieldset Milestones**: API name of the fieldset to show columns in the milestones table.
- **Fieldset Risks**: API name of the fieldset to show columns in the risks table.

**Fieldset Fields**: These fields let you control which columns appear in each section of the Project Status Report. You can enter the API name of a **custom fieldset** to tailor the layout of each part of the report.

If you leave a fieldset **blank** or enter an **invalid name**, the system will automatically use a default layout for that section

Each field accepts up to **255** characters.

#### ![PSR.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iLu99&d=%2Fa%2FN300000CZTJb%2Ffk12n4DuwWKAcu.nzfqEbnczvvpwijA44bHgJtPcbL4&asPdf=false)

Note:

You can create **more than one Project Status Configuration** for the same project type.

When you generate a Project Status Report:

- If **no configuration** is found for the project type, a **default report** is used.
- If there’s **only one configuration**, it’s **automatically selected**.
- If there are **multiple configurations**, a pop-up appears showing the available options. You’ll see which sections are included and how each report is set up. You can then choose the one you want to use.

![edited layout.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iMAsE&d=%2Fa%2FN300000CZYPh%2FkUaiT3zKLv8Og_GQHD7q39fZiV2CZc3XslZqwGoaYMQ&asPdf=false)

![report 1.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iM0zM&d=%2Fa%2FN300000CZYRJ%2FZ7UJy2GW1e5E7gJvlIKuhPtxLf1pFcbcg4YaQauDVL0&asPdf=false)![report 2.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iMB3V&d=%2Fa%2FN300000CZYSv%2FwXvtpa2.YpSOzmMoakrmb__UZsf8FbJNsIfcC6qB_2Y&asPdf=false)

![Screenshot 2025-08-11 at 4.33.02 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000i9xxB&d=%2Fa%2FN300000CS1wj%2Fo0RzHgp59tNUixhrAGu2a7zuX5qaF4ivELe2KzLMHdY&asPdf=false)

The final report will:

- **Include only the sections you selected**, such as tasks, issues, milestones, and risks, as per the Configuration.
- **Follow the layout defined in your Report**, using the fieldsets you provided for each section.

**🚨 Upgrade Consideration:**

- Ensure your Project Type values from the Klient Project Object are added to the Project Type picklist field on Project Status Configuration object
- To add a help guide on the record pagelayout. Drag and drop Rich Text on the Edit Page layout and save the following text.

ℹ️ Help Guide

Use this configuration to customize your project’s status report:

- 🗂️ **Project Type**: Set which project type this config applies to.
- ✅ **Checkboxes**: Choose which sections (tasks, issues, milestones, risks) appear.
- 🗃️ **Fieldsets**: Add fieldset API names to control which fields show in each section.
- 💡 **Tip**: If multiple configs match a project type, users can select one from a visual modal.
- ![Screenshot 2025-08-11 at 4.06.04 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000i9vnJ&d=%2Fa%2FN300000CRxBa%2FFIdKWnFi99gvEgBHtIqx_ZhksBOjK2av13_bdE4YHnU&asPdf=false)

# 🚨🔥My Timesheet : SF Events Calendar Integration on My Timesheet Page

We’ve introduced a new **“Calendar” toggle** feature on the **My Timesheet** page that allows users to visually manage and log time entries through an interactive calendar interface. When toggled **ON**, a **Calendar **appears below the timesheet, enabling users to view events and seamlessly add them to their timesheet.

- ** Click events in the calendar display: Event Name, Start Date, End Date, **A **tooltip** that indicates the event status.
- **Event Color Codes:**

🔵 **Blue** – Event not yet added to the timesheet

🟡 **Yellow** – Event added but timesheet not yet saved

🟢 **Green** – Event successfully saved to timesheet

![Screenshot 2025-08-12 at 4.12.33 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iE1nh&d=%2Fa%2FN300000CUWZq%2FUutuh.BC4vpdpqbYpGozgc3GzcxYCpo3b_Gue4uqa6o&asPdf=false)

#### How to Use It

1. **Click on a blue event** to view details:

  1. You’ll see the **Event Name**, **Start Date**, and **End Date**
  2. An **Add to Timesheet** button will appear. ![Screenshot 2025-08-12 at 4.16.25 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iE1pJ&d=%2Fa%2FN300000CUWpx%2F3C8w2H4P4Hvij..GQfUrdLlD2y66ENwZ5FO.YtZdkDc&asPdf=false)

2. **Click "Add to Timesheet"** to open a modal form (similar to Quick Time Logs), pre-filled with: Event name in the Notes field, Event duration as Hours and Event date. ![Screenshot 2025-08-12 at 4.15.05 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iE1qv&d=%2Fa%2FN300000CUWrZ%2FAZU_9NBlzIVCTUQrRjbw3uEVD6tmAt8k3CXMmbtire0&asPdf=false)
3. Once added, the event turns **yellow** until you save the timesheet.
4. After saving:

- Events successfully added turn **green**
- Events that fail to save remain **yellow**

The toggle is **OFF by default**. It is **disabled** when using **Comments mode, Punch time** or **Full-time entry** Custom setting.

🚨 Upgrade Consideration

Admins need to enable Lightning Web Security so components gain stronger namespace isolation, improved performance, and better compatibility with modern JavaScript and third-party libraries

Navigate to Quick Find -> Session Settings and enable "Use Lightning Web Security for Lightning web components and Aura components"

![Screenshot 2025-08-14 at 11.22.48 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iM0T3&d=%2Fa%2FN300000CZTg9%2Fd6TBea3snjOFyCw_cyw_mGHDvCBD9qD_2WFgD_RyBlc&asPdf=false)

# 🔥 💡Resource Planner: Usability Enhancements – New Toggles, Compare Icon, Color Settings & Distribute Schedules Evenly

This release introduces several usability and visual enhancements to the **Resource Planner** for improved task management and planning experience:

- **New Toggles Added:**

  - **Hide Completed Tasks**: Easily filter out completed tasks using a new toggle in the options menu (**enabled by default**). When combined with **"Display Actual Hours"**, actuals for completed tasks are hidden. This setting can be saved in presets. The previous custom setting **"Show Completed Tasks On Resource Planner"** has been deprecated.
  - **Hide 0 Values**: A new toggle added across all scales and in both **Planned** and **Scheduled** views (**enabled by default**) hides **time blocks with 0 hours**. When **"Hide Empty Rows"** is also enabled, rows where all visible blocks are hidden due to 0 hours will also be hidden. This setting can be saved in presets.

![Screenshot 2025-08-05 at 1.18.32 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hrjeA&d=%2Fa%2FN300000CGwnV%2FeeKf.zwvKqZltZd7ABcwKiDRefsGyFAF1YfLhu45YQE&asPdf=false)

![Screenshot 2025-08-05 at 1.32.14 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hrerT&d=%2Fa%2FN300000CGwp7%2Fpuxgt_Copx0NwQfRu23d6vteVM5vXqKRzx25AcRmW_I&asPdf=false)

- **Compare Resource Icon:**

  - A **"Compare Resource"** icon has been added before the information 'i' icon at the resource level in the **Project Resource Plan**, opening the Compare screen.
  - In **Global Resource Planner**, the icon appears at the Project level (when grouped by resource) and at the Resource level (when grouped by project).
  - Clicking directly on the resource still expands the section as expected.

![Screenshot 2025-08-04 at 4.54.22 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hrdVY&d=%2Fa%2FN300000CGw7Z%2FxQIFnEoXrCi6zC6Tr4M.I5rBmHT36zVaXpfQLhfsvKA&asPdf=false)

- **Color Coding for Display Actual Hours:**

  - A new section under the **Color Mapping** page allows users to customize the color used for displaying actual hours.
  - The default color is `#66a9e4`, and contrast is handled for better readability.

![K - Resource Planner - Usability & Visual Improvements-Image - 2.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hrjhN&d=%2Fa%2FN300000CGwqj%2FQPEktzqQzk7VZvDiL6izORsX7lJvrLnjJjDZ8BYCPyk&asPdf=false)

- **New Feature – Distribute Evenly -C-00004147:**

  - Previously, when creating a new Project Assignment or Task Assignment Schedule from the **Project** or **Global Resource Planner**, users had to manually calculate and enter daily allocations, as there was no built-in option to distribute hours evenly across the selected workdays.
  - To enhance efficiency and usability, a proposed improvement is introduced a "Distribute Evenly" checkbox—similar to what exists for EDIT WEEK SCHEDULE in Week view. This feature would automatically divide the total scheduled hours across all available workdays within the selected range in Week or Month view, removing the need for manual entry. For instance, entering 20 hours in the monthly view would automatically allocate those hours evenly across the month, streamlining planning and reducing the risk of input errors.

![Feature Request - Distribute Evenly on Resource Planner Task Schedules-Image - 1.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hrjmI&d=%2Fa%2FN300000CGyqv%2F6Uwyw63wlFuotjxl2_clI2Kqf3wtut7IfHKnGR85QNo&asPdf=false)

- **Improved Filter Usability – Picklist Support**

  - Filters of type **picklist** now show a dropdown list of values, making selection quicker and more intuitive.
  - Both standard and **custom picklist values** are supported.

![Screenshot 2025-08-05 at 3.43.48 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hrsr7&d=%2Fa%2FN300000CGy4X%2FJMArOYZvzJhFE41nP3Yv7juAQVhNxnCqRMYGwgWfm4k&asPdf=false)

# My Timesheet – View and Resubmit Rejected Timesheets in Split Approval Mode

A new "View Rejected Times" button has been added to the My Timesheet screen, allowing users to view and resubmit rejected timesheet splits when all the following conditions are met:

- Mass Timesheet Approval by Split is enabled,
- Enable Split Approval Process is enabled,
- At least one rejected timesheet split exists.

### Key Enhancements:

- The "View Rejected Times" modal displays all rejected timesheet splits, not limited to the current week.
- The modal is responsive to screen size, with all columns clearly visible.
- Users can select one or multiple rejected entries and resubmit them directly from the modal.
- After resubmission, the My Timesheet screen refreshes automatically and reflects the updated status.

![Screenshot 2025-08-13 at 1.30.27 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iI4dK&d=%2Fa%2FN300000CX0iH%2FUvtKWA9AtFCs28zNhuHSz2oRVPx8Wv0cwnxxi_zy6DU&asPdf=false)

![Screenshot 2025-08-13 at 1.25.58 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iI5j3&d=%2Fa%2FN300000CX0jt%2FLmEmYyI.MFmNM9ZCfdJ8OcBP.V_rGDnhtSV4HAQHOu8&asPdf=false)

### Resubmission Logic:

- If a user updates only Hours or Notes, the same timesheet split is modified and resubmitted.
- If the user changes Project, Task, or Billable flag, the original rejected split is deleted, and a new timesheet entry is created and re-submitted with the updated values.

### Other Key Details:

- Rejected timesheet splits that have been successfully resubmitted will no longer appear in the modal.
- The "View Rejected Times" button will also disappear if there are no remaining rejected splits.
- A warning message is shown if the user attempts to take action without selecting any row.
- The modal also includes a Delete button to remove unwanted rejected timesheet entries.
- Compatible with the "Allow New Time Entry After Submit" custom setting — the behavior respects the setting’s value.

This feature does not affect the existing "Resubmit Rejected Times" functionality.

# Improve It v50.6

## Global Workspace: Handling of Large Data Sets with Filter Prompt -C- 00013422

To address system limitations when loading a large number of projects, Global Workspace now handles heap size errors gracefully. If the backend fails to load data due to excessive project volume, the workspace header will load without data, and a warning message *“Unable to load workspace due to many projects, please use filters.”* will prompt users to apply filters. This prevents crashes and guides users toward narrowing down their dataset for successful loading.

![Screenshot 2025-07-31 at 1.40.32 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hf8VW&d=%2Fa%2FN300000CAQLh%2FpeQlYUGzXpV5sHI8DEwJ5snX04.SUNoT08s_HdTv.zc&asPdf=false)

## 🚨Klient Project: Project Analytics Component Added to Default Project Layout

The Project Analytics component has been added to the default Project Layout in the Klient Project module, offering an at-a-glance view of key performance indicators such as estimated hours, logged hours, actual vs. budgeted revenue, and margin rate.

![Screenshot 2025-08-04 at 1.56.19 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hp40o&d=%2Fa%2FN300000CFevt%2FQq8TsBRraXlwG4AuMVzTHdhm3znRCijOdQr3RErcKfI&asPdf=false)

**🚨Upgrade Consideration:**

For existing customers, this component will not be automatically added to customized project layouts. To use it, navigate to the Project object’s edit page layout in Salesforce and manually add the Project Analytics component.

## 🚨Report : Rejected and Recalled Timesheets Excluded from Uninvoiced Billable Splits Report - C - 00013631

In this release, the **Uninvoiced Billable Timesheet Splits** report where **rejected** and **recalled** timesheets were incorrectly included in the results. The report now accurately reflects only valid, billable timesheet entries, ensuring cleaner data and more reliable invoicing insights. The user can edit the Report to add a filter.

🚨Upgrade Consideration: Add a filter where approver status is not equal to Rejected or Recalled.

![Screenshot 2025-08-12 at 7.31.08 PM (1).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000iIEhV&d=%2Fa%2FN300000CX3TF%2FofrkUndz.Kyo3geM61WIfcnBCWyMoosLIxXaY4gJuSk&asPdf=false)

## Align Schedule with Logged Hours: Modal UI Updated to Highlight Mismatched Hours

In the Align Schedule with Logged Hours modal, when Align per Task is enabled, rows where Scheduled Hours differ from Logged Hours are now visually highlighted in yellow. This UI enhancement helps users quickly identify tasks that need schedule alignment.

![Screenshot 2025-08-04 at 2.18.05 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hp5uY&d=%2Fa%2FN300000CFfIT%2FE_JZ_sGiBuBTszrOd4loX2GRFftLA7cuO.PP53TQTRk&asPdf=false)

## Klient PSA App Console Tab Order Updated for Improved Navigation

The navigation order in the Klient PSA App Console has been updated to improve user experience and prioritize frequently accessed modules. Key tabs like Klient Projects, Klient Tasks, and Global Workspace are now positioned more intuitively for streamlined access during daily operations.

![rtaImage.jpeg](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hEOxp&d=%2Fa%2FN300000BvZp7%2Fp64C_hKqIHimk9r79hqESkb9eWpabXIpBJPEjomM9v0&asPdf=false)

## My Timesheet: New “Sch vs Log” Toggle to Control Task Hour Columns

A new toggle called “Sch vs Bill Log” has been introduced on the My Timesheet page to give users more control over task-related hour columns.

Key Improvements:

- When the toggle is ON, the SCH, BILL LOG (previously BILL), and VAR columns are displayed.

![Screenshot 2025-07-28 at 4.59.19 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hT2k4&d=%2Fa%2FN300000C3RmM%2FZ0vJPi76nNMLuVGE8Zt1B4IGpprDlmGLHjYlJ0cmYWs&asPdf=false)

- When the toggle is OFF, these columns are hidden.

![Screenshot 2025-07-28 at 4.59.43 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hT9SA&d=%2Fa%2FN300000C3RpZ%2Ft99chCr8Nm0oCe09uYM0OaHGKb1_7Hq4fvCgKdGbzkE&asPdf=false)

- The BILL column has been renamed to BILL LOG, with updated help text: *“Total Billable hours logged against the Task for the entire Task duration”* (visible on cell hover).
- The toggle is OFF by default and remembers the user’s last state.
- The "Display Task Hours on Timesheet" custom setting is no longer applied on the My Timesheet page.
- The same custom setting is still respected on the Timesheet Approval page (Time Entries component).

This enhancement offers a more tailored and intuitive timesheet experience for users managing their own time entries.

## 🔥Global Workspace: "Save As" Option Enabled for Custom Project Filters

The "Save As" option is now available for custom project filters in the Global Workspace, allowing users to duplicate and modify their personalized filter views with ease.

![Screenshot 2025-07-26 at 3.30.10 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hQUuY&d=%2Fa%2FN300000C28Af%2F7QIlc9k.az2b5o4thBCXUCqJRUPw_74u_NPstfbBREA&asPdf=false)

## 🔥Workspace: Right-Click Column Filter Support for Boolean/Checkbox Fields

Added support for right-click column filtering on Boolean/Checkbox fields in the Workspace module. This enhancement brings consistency with existing right-click filter functionality available for Status fields, allowing users to quickly filter records based on true/false values directly from the column header.

![Screenshot 2025-08-04 at 3.41.33 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hpD5h&d=%2Fa%2FN300000CFfn7%2FWA8BKkRnJ6W2.5LT0Y3D5MlRmS8j3lbPabKeNY52CN8&asPdf=false)

## Survey : CSAT Question Custom Label is Now Optional

We've enhanced the CSAT survey configuration by making the custom label for the satisfaction question optional.

![Screenshot 2025-07-25 at 4.13.30 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hN6bp&d=%2Fa%2FN300000C0P9B%2FMXBOMHnitedGN.2d_wiGKWCa9jNihRmsyOORrUJlsOQ&asPdf=false)

## 🔥Align Schedule with Logged: Date Range Support Added in Task View

Improved the **"Align Schedule with Logged"** feature with the addition of two new fields—**Clear From** and **Clear Until**—when the **Align per Task** toggle is enabled. These fields help define the date range for aligning scheduled hours with logged hours.

- **Clear From** and **Clear Until** are auto-filled based on task start/end dates or logged time ranges—whichever is earlier/later.

![Screenshot 2025-08-06 at 2.19.40 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hvok5&d=%2Fa%2FN300000CJRLl%2FcDnzIuw4zRwdQcg3aJaMYx6zfqBQoFSD9jSVOrQ9NUg&asPdf=false)

- The date range updates dynamically based on selected tasks and can also be edited manually.
- Only the selected tasks will have their scheduled hours adjusted.
- A warning is shown if no tasks are selected when attempting to save.

This enhancement offers better control and flexibility when aligning hours at the task level.

## My Timesheet: New Refresh Icon Added for Quick Refresh

A "Refresh" icon has been added next to the resource picklist on the My Timesheet page. It refreshes the view and works seamlessly with both "Split Project/Task Fields" and Comments Mode, regardless of their toggle states.

![Screenshot 2025-08-04 at 4.35.40 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hp8na&d=%2Fa%2FN300000CFeuI%2FEorsLujXuzgjb4R.VDMhYP0qYY54vFfliJg.Vx3bzr8&asPdf=false)

## Klient Task: ‘Duration Scale’ Field Removed from Grid Columns fieldset -C- 00013551

The ‘Duration Scale’ field has been removed from the Grid Columns fieldset in the Klient Task module to streamline available options and prevent confusion.

![Screenshot 2025-07-29 at 8.06.34 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hXP0m&d=%2Fa%2FN300000C64QF%2FAQTAeky628.oXjyCzfOjJcQrgAxd4ELmJ2DSfQs3zxg&asPdf=false)

## Project Assignment Utilization: Fix for PAU Scheduled Job CPU Time Limit Issue - C - 00013393

A fix has been implemented to resolve CPU time limit errors occurring during the execution of the Project Assignment Utilization (PAU) scheduled job. The issue was caused by processing large volumes of data without project filters, leading to long-running batch operations and partial job failures.

## My Deadlines: Refresh Icon Added to Grid View

A new refresh icon, has been added to the My Deadlines page (Grid View only). Clicking it refreshes all sections and updates the task list dynamically.

![Screenshot 2025-08-05 at 2.22.45 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hrlEY&d=%2Fa%2FN300000CGx5F%2FEH04CHszS4iqgdyCJhmdCatiib4vrw7QYZEKYftY9o4&asPdf=false)

## 🔥Timesheet: Custom Setting to Control Timesheet Auto-Submission on PTO Approval

A new custom setting "Auto-submit TS on TO Approval" has been added under Timesheet Configuration.

- When enabled, timesheets will be auto-submitted if approved PTO and/or holiday hours fully match the resource’s scheduled hours for the week.
- When disabled (default), the timesheet will not be auto-submitted, and manual submission will be required, even if the PTO or holiday hours align with the resource's work schedule maintaining the existing behavior.

﻿![Screenshot 2025-08-06 at 1.50.36 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hvdgd&d=%2Fa%2FN300000CJQPi%2F.G0dfX7MR19z5q2a4JjX7e_yH.wFYmFteHq1krVO9CU&asPdf=false)

This setting offers more flexibility in managing auto-submission of timesheets based on time off scenarios.

**Upgrade Consideration:**

By default, this setting is disabled. To use this feature, administrators must enable the "Auto-submit TS on TO Approval" custom setting under Timesheet Configuration.

## 🔥Missing Timesheet Notification : Custom Email Templates for Timesheet Notifications

Introduced three new custom settings in **Klient Configuration** that allow specifying email templates by their Salesforce Template ID.

- Incomplete Timesheet Notification
- Missing Timesheet Notification To Sender
- Missing Timesheet Notification

User can clone the existing email template from the managed package and enter its respective ID in this custom field. When a valid template ID is provided, the selected template is used for email communication; if the field is left blank or contains an invalid/deleted ID, the system defaults to the managed package templates. This enhancement enables greater flexibility in customizing email content while maintaining a reliable fallback.

Note: If you use an image, it must have a **Public Link**. One of the options is to **use Salesforce Files**

1. Upload the image to **Files** in Salesforce.
2. Open the file and click **Public Link.**
3. Click on **Create Public link.**
4. **Add **public link in the email template

# Operation Fix It v50.6

## Project : Incorrect Update of "Non-Billable Expense Cost (Logged)" Field on Project - C - 00013287

An issue was identified where updating the **Amount** on a **billable expense line** was incorrectly triggering updates to the **"Non-Billable Expense Cost (Logged)"** field on the associated project. This has been fixed by correcting the field calculation logic to ensure only **non-billable expense lines** impact this field.

## Klient Utility : Clarified Instructions for "Update Rate Card On Project" - C - 00013578

The **instruction text** under the **"Klient Utility: Update Rate Card On Project"** has been updated to remove a misleading statement.

## Workspace: Salesforce Session Reminder Now Persists with Active Filters

The Salesforce session timeout reminder now appears reliably when tasks are moved, if filters are applied in the Workspace. Additionally, if the user selects the “Don’t show again for this Salesforce session” checkbox, the reminder modal will no longer appear for the remainder of the active session, ensuring a smoother and less repetitive user experience.

![Screenshot 2025-08-04 at 2.07.15 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hp9Gb&d=%2Fa%2FN300000CFf3x%2F2p3OKO0LoSk2fDvMnAnxkkBRfDm_sD0ZACGCGz0_osk&asPdf=false)

## Workspace: Gantt View Now Maintains Horizontal Scroll Position on Column Updates

This enhancement ensures a smoother user experience in the Workspace module. When working in Gantt or Assignment Grid views, the horizontal scroll position is now maintained while adding or removing columns. Previously, these actions would reset the scroll bar to the far left, disrupting user focus. With this improvement, users can continue working without losing their place on the timeline or grid.

## Sage: Sync Error Logging for Sage Job

An enhancement has been made to the **Sage job** to improve error tracking. Any **sync errors** that occur during job execution are now automatically **captured and recorded in the Log object**. This update ensures better visibility into integration failures and simplifies troubleshooting for administrators.

![renditionDownload.jpeg](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hjDDF&d=%2Fa%2FN300000CCksz%2Fppv83z.XEKYblKFje3wlEVukwqh4dSDLvee4r.L3QYY&asPdf=false)

## Workspace: Export Fix for Truncated RTA Fields in PDF/PNG -C- 00013647

In the Workspace module, exporting project to PDF or PNG was previously truncating content in the Description and other Rich Text Area (RTA) fields. This issue has been resolved by adjusting the export formatting and line spacing, ensuring that full content is now correctly displayed in exported files.

![Next-Gen AI-Driven Customer Engagement - 23.07.2025 14_13.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hEsEI&d=%2Fa%2FN300000Bvfph%2FVMM_ptueschRm32R3JQwl6ZRt8XfzsOHd_ZOreOYNd8&asPdf=false)

## My Timesheet: Comment Box Display Issue Resolved

Fixed an issue where the comment box in the My Timesheet view was cut off or not fully visible, ensuring proper display and usability across all time entry fields.

## Prepayment: Permission Error Resolved for Long Project Names -C- 00013817

Fixed an issue where creating a prepayment for projects with names reaching the 80-characters triggered a permission error. Project names are now truncated appropriately to accommodate the prepayment suffix and prevent errors.

![Screenshot 2025-07-26 at 3.40.55 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000hQc2T&d=%2Fa%2FN300000C28Ij%2F38mTqPHuQvydG45apXH6iIs1ZyW59LTcczqslHTmBlM&asPdf=false)

## Task Assignment : Error Blocking Task Assignment Changes When Cost Rate Is Empty - C - 00013827

An issue was resolved where users encountered an **error** when attempting to update fields such as **Dates**, **Hours**, **% effort**, and others on the **Task Assignment** record page if the **Cost Rate** field was empty. This unintended validation behavior has been fixed, and users can now successfully edit task assignment details even when the cost rate is not set.

## Workspace: Prevent Timeline Actions on Tasks Not Fully Created

This fix ensures that timeline actions cannot be performed on tasks that are not yet fully created in the Workspace module. It prevents premature interactions and helps maintain data integrity during the task creation process.

## Resource Utilization : Records with Invalid End Dates - C - 00013807

A fix has been implemented to address an issue where running the **Recalculate Utilization** utility in Klient—while the **Utilization End Date** on a **Project Resource** was empty and the job was executed outside the valid start date range—resulted in the creation of **duplicate utilization records**. These records shared the same start date but had end dates that were incorrectly set earlier than the start date. The utility logic has been corrected to prevent this behavior and ensure valid date ranges are maintained during recalculation.

## Klient Task: Deprecated Krow_Task_Export Fieldset

The `Krow__Tasks_Export` fieldset on the Klient Task object has been relabeled to **Deprecated** to indicate it is no longer in use. This change is part of the ongoing cleanup and deprecation of legacy components.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
