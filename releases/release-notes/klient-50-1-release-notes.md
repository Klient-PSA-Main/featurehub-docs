---
title: "Klient 50.1 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000005HRdKAM"
keywords: ""
---

# Klient 50.1 Release Notes

> This release introduces several key features such as Filters in My Deadline page, enhancements to Resource Planner such as configurable # of columns, supports dynamic readable font color based on background, ability to s

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000005HRdKAM)*

---

Released on: March 4, 2025

# Task Filters in My Deadlines Page

**Bringing Filters Component to My Deadlines Page**

The My Deadlines page now includes the same filter component used in Workspace/Kanban, enhancing task management efficiency. The default selected filter is **My Work**, and only relevant standard filter options are displayed.

**Key Updates:**

- Filters work in conjunction with the My Work filter across all sections (No Due Date, Overdue, This Week, Next Week, Later).
- Users can create custom filters, with the Assigned to Me option enabled by default. Other options will be greyed out.
- Filters persist when switching between Grid and Calendar views, ensuring consistency in task visibility.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VRdMo&d=%2Fa%2FN3000006vzWL%2FTQnvfEtWhB_hQK5bVE4EbuIzKTCJdqO_WueDv5tNnlU&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VRdeo&d=%2Fa%2FN3000006vzXx%2FKd6fMc5KkHoZiqiQ5HIVJnUqW12KJjrVJL2gZEctmFg&asPdf=false)

**Important Upgrade Considerations:**

- If you are upgrading from an earlier Klient version, you need to add the Filter Type Value in Klient Filter Setting custom object to use custom Task Filter component on My Deadlines page following the steps in this article: [How can I use custom filters on My Deadlines Page?](https://klient.force.com/customer/s/article/How-can-I-use-custom-filters-on-My-Deadlines-Page)

# Resource Planner - # of Columns customization

We have introduced more customization options in the **Resource Planner**, allowing users to control how many days and weeks are displayed in different views for improved flexibility and navigation.

**Customizable Day View**

- Users can now adjust the number of days displayed instead of always seeing a full month.
- Navigation moves one day at a time using next/previous controls.
- The selected column count persists when switching to Week and Month views.
- Returning to Day View resets to displaying the full month.

**Customizable Week & Month View**

- **# of Weeks** dropdown lets users select between **1 and 31 weeks** for Week and Month views.
- The layout dynamically adjusts to maintain a clear and readable display.
- The selected number of weeks persists when switching views.
- Existing functionalities, such as expanded row retention, remain unaffected.

![dfwe.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VYRk1&d=%2Fa%2FN3000006zFJd%2FYSATld7ZR0aWHZPQiKi.Y2F3iJPfVu0RRa8AW1gh2kQ&asPdf=false)

These updates provide greater flexibility in planning, allowing users to tailor their views based on specific scheduling needs while ensuring a seamless experience across all views.

# My Timesheet UI Enhancements: Status Icons, Logo Update, and Font Standardization

The My Timesheetpage has been updated with multiple UI enhancements to improve usability, consistency, and visual appeal:

**Status Icons for Better Visual Clarity:**

- Replaced the text-based status indicators (Submitted, Approved, Rejected, etc.) with intuitive icons.
- This change reduces white space and enhances readability, allowing users to quickly identify the status of their timesheets at a glance.

**Updated My Timesheet Logo Icon:**

- The My Timesheet page now features a refreshed logo icon for a more modern and polished appearance.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VResM&d=%2Fa%2FN3000006vzZZ%2FVJE8wWn.fjfPG40yJo_ofToi.WQUYwhLxIq1Xa4ddzU&asPdf=false)

**Font Standardization for Consistency:**

- The font family for the top banner and timesheet section has been updated to align with the default system font.
- Font size remains unchanged, ensuring a consistent look and feel across the application while improving readability.

These enhancements contribute to a more streamlined and visually cohesive My Timesheet experience.

# Workspace: Zoom In/Out Timeline

We have introduced Zoom In/Out functionality for the Timeline and Gantt views, providing users with enhanced control over their viewing experience.

### **Key Enhancements:**

- **Zoom Controls:** Users can zoom in and out using dedicated + and - buttons, incrementing or decrementing the zoom level.
- **Mouse & Keyboard Support:** CTRL + Mouse Scroll enables smooth zooming in and out for a more intuitive and flexible experience.
- **New Scales**: Quarters and Years options are now added in Calendar view
- **Adaptive Zoom Behavior:**

  - The zoom level dynamically adjusts based on the selected time scale (Days, Weeks, Months, Quarters, or Years).
  - When switching between different time scales, the zoom resets to a predefined default level for each scale.
  - Zooming in removes columns, providing a more detailed view, while zooming out adds columns, expanding the visible time range.
  - Once the maximum zoom-in or zoom-out level is reached, the scale automatically shifts to the next appropriate level (e.g., from Days to Weeks or Months to Quarters and vice-versa).

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VRgKy&d=%2Fa%2FN3000006vzg1%2FQEQyyUKWRF3YGS5faikewwBmmtieCwramw7Qc5j6RNk&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VRawx&d=%2Fa%2FN3000006vzhd%2FamneMJAXFpAJ7v47.GcYc96hb0RD_moseVzUu4OAmk0&asPdf=false)

- **Preset Save :** When saving a preset, the selected zoom granularity is now retained, ensuring a consistent experience when reloading the preset.

This update improves navigation within Timeline and Gantt views, making it easier to customize and maintain a preferred zoom level while working with different time scales.

# Workspace - Task Copy & Paste Enhancements

This release introduces a streamlined way to copy and paste tasks within the workspace. Users can now duplicate tasks using right-click options or keyboard shortcuts (CTRL + C / CTRL + V), making task management more intuitive and efficient.

###

### **New Features & Enhancements**

### **Copy Task(s) (Right-Click or CTRL + C)**

Users can now copy one or multiple tasks using:

- Right-click menu → Select "Copy Task(s)"
- Keyboard shortcut → Press CTRL + C

**Key Highlights:**

- The "Copy Task(s)" option appears after "Move Task" in the right-click menu
- All selected tasks and their fields (including custom fields) are copied
- If non-consecutive tasks are copied, they will be pasted consecutively

### **Paste Task(s) (Right-Click or CTRL + V)**

Once a task is copied, users can paste it using:

- Right-click menu → Select "Paste Task(s)"
- Keyboard shortcut → Press CTRL + V

**Key Highlights:**

- The paste option is only visible if a task has been copied
- New tasks are inserted right after the selected task where Paste Task(s) is applied
- Pasting is not supported at the 'Create a new task' row at the bottom of the project

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000WIl1I&d=%2Fa%2FN3000007I7DV%2FXWgJbveRuq.8fBOMRWTQL8XK_P3K5MkeITk3fkKLkkA&asPdf=false)

### **Paste Confirmation Modal**

To give users more control, a Paste Task modal appears when pasting, offering two options:

1. Paste Task Name Only
2. Paste All Task Fields (Excluding specific financial & formula fields)

When pasting All Task Fields, following fields are excluded

- ANY FORMULA FIELD and
- Krow__Actual_Cost_Task__c
- Krow__Billable_Amount_Logged__c
- Krow__Billable_Hours__c
- Krow__Budgeted_Cost_From_Sub_Tasks__c
- Krow__Expected_Revenue_From_Sub_Tasks__c
- Krow__Invoiced__c
- Krow__Non_Billable_Hours__c
- Krow__Scheduled_Hours__c
- Krow__Sub_Tasks_Scheduled_Hours__c
- Krow__Sub_Tasks_Total_Hours__c
- Krow__Sub_Tasks_Total_Logged_Hours__c
- Krow__Total_Billable_Amount__c
- Krow__Total_Billable_Amount_Sub_Tasks__c
- Krow__Total_Billable_Hours_Sub_Tasks__c
- Krow__Total_Cost_Amount__c
- Krow__Total_Cost_Amount_Sub_Tasks__c
- Krow__Total_Estimated_Hours_From_Sub_Tasks__c
- Krow__Total_Hours_Logged__c
- Krow__Total_Hours_Billable_Logged__c
- Krow__Total_Non_Billable_Amount__c
- Assignees

Filters remain applied after pasting, ensuring a clean and organized workspace

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000WJa0X&d=%2Fa%2FN3000007I7F7%2FKfpBrcCUMmABAr0rxaPUUmEJw6vY40S5ZfIGRwlBCck&asPdf=false)

This enhancement improves task duplication efficiency, reduces manual re-entry, and provides a familiar copy-paste experience.

**Note:** WBS for the pasted tasks might be unexpectedly ordered when refreshing the page.

# Improve It v50.1

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Add Expense Line - Locale Support for Decimal and Thousand Separators- C- 00012522

Add Expense Line feature now correctly supports locale-based formatting for decimals and thousand separators. For users with the Dutch locale, currency values will be displayed using a comma (**,**), instead of a period (**.**) as the decimal separator (e.g., x,xx). This update ensures a more consistent and region-appropriate user experience.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEZ&feoid=00N1P00000A2Spm&refid=0EMN300000JNWnR)

## Enhanced Resource Utilization with Week and Month-Level Support - C - 00012551.

This update enhances Resource Utilization by enabling support for both Weekly and Monthly utilization simultaneously. A new field, **"Utilization Type"**, has been added to the Resource Utilization object, allowing values of **Monthly** and **Weekly**, with **Monthly** set as the default.

Additionally, a new custom setting, **"Create Resource Utilization by Week"**, has been introduced alongside the existing **"Create Resource Utilization by Month"** setting. The system now follows these rules:

- If **both settings are FALSE** or **"Create Resource Utilization by Week" is TRUE**, utilization is processed on a **weekly** basis (default behavior).
- If **"Create Resource Utilization by Month" is TRUE**, utilization is processed on a **monthly** basis.
- If **both settings are TRUE**:

  - In **synchronous mode**, the system processes utilization **by month**, maintaining current behavior.
  - In **asynchronous mode**, utilization is processed for **both week and month**.

To minimize impact, existing behavior is preserved where possible. The new field’s description clarifies that **synchronous mode supports only either Monthly or Weekly processing**, with Monthly taking precedence. If both settings are **FALSE**, Weekly remains the default. Additionally, the **"Utilization Type"** field is set to **Read-Only** for all PS users.

## New Project Option Hidden for Users Without Create Permission- C- 00012572

In this update, the New Project option will no longer be visible in the dropdown menu on Planner, Kanban, and Workspace interfaces for users who do not have the Create permission for projects. This ensures a more streamlined user experience by preventing unauthorized users from seeing options they cannot access.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEZ&feoid=00N1P00000A2Spm&refid=0EMN300000KQbgL)

## Planner - Filter by PAS

Added the new filter option for Project Assignment Status in the resource planner.

![Screenshot 2025-03-03 155334.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VLXTl&d=%2Fa%2FN3000006t49B%2FiHVlFpqWvAKLqF.lAXWtdq.aBelgQP6_yR2MAzWmTWk&asPdf=false)

## Support dynamic foreground color handling in planner - C- 00012656

Improved the Resource Planner feature to dynamically adjust font color based on the foreground color.![Screenshot 2025-03-03 174456.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VLk1F&d=%2Fa%2FN3000006t6Nt%2FUcOaB69MO7FW62pD4ZzuLmbE0At5lOG_HhERjTUmcZ4&asPdf=false)

## Preload Enhancement- New Project Page & Task Side Panel Now Preloaded

In Klient Preload, the New Project page and Task Side Panel have been enhanced for a smoother experience. The Checklist tab in the Task Side Panel is now preloaded by default, ensuring quicker access. Additionally, the "Hide Completed" toggle is now set to True by default, helping users focus on active tasks without manual adjustments. These improvements streamline task management and improve workflow efficiency.

**Note:** The Checklist tab will be preloaded by default only if the **"Default Side Task Panel to Schedule Tab"** and **"Default Side Task Panel to Time Tab"** options in Klient User Configuration are not checked.

## Missing Timesheet Notification - Timezone Handling Enhancement

The Missing Timesheet Notification feature has been enhanced to provide more flexibility in handling timezones. When triggering the notification via Flow or UI, users can now specify whether to include a timezone. If "None" or no timezone is specified, the notification will be sent to all resources who have not submitted their timesheet, using the timezone of the running user. This ensures accurate and consistent notification delivery across different regions.

## ICU Upgrade: Locale & Version Enhancements for Spring '25- C- 00012687

Upgraded ICU to enhance locale handling and version support for Spring '25. This update improves internationalization, ensures compatibility with the latest standards, and enhances performance for locale-sensitive operations.

## Workspace Enhancement: Right-Click Column Option – Wrap Field Name

The "Wrap 'Field Name'" option has been added to the right-click menu for grid columns on Workspace, allowing users to toggle text wrapping for RTA, Long Text Area, and Text fields. When enabled, the selected column's content will wrap within the grid for improved readability. When disabled, the text remains in a single line. This setting can be saved in the Presets and is available across Project, Editable, and Global workspace grids, ensuring a consistent user experience.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEZ&feoid=00N1P00000A2Spm&refid=0EMN300000K5aow)

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEZ&feoid=00N1P00000A2Spm&refid=0EMN300000K5d0P)

## Wrapped the text for Project and Task Names in the Resource Planner.

Enhanced the Resource Planner to show up to 80 characters for Project and Task names.

﻿![Screenshot 2025-03-03 175354.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VLmPZ&d=%2Fa%2FN3000006t6nh%2FOZOBQcTMykMnPImAz9Xb1KIHvCU3le8zFI6iSucGw9I&asPdf=false)

## Display Actual Hours now available on Task level

Enhanced the feature in the Resource Planner. When the Display Actual Hours toggle is ON, logged hours appear below the task similarly to the project.

![Screenshot 2025-03-04 120041.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000VRVkU&d=%2Fa%2FN3000006w19y%2FerltjpcE09NS9wBzYBSNiDF4PdGARmlgTx5SI3IaIu0&asPdf=false)

## Implemented the feature of hiding "Time Off" row in the planner.

Implemented the feature where, "Time Off" row in the planner is hidden if there are no time off or vacation entries within the selected date range.

# Operation Fix It v50.1

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Fixed Horizontal Scroll Bar Reset Issue in Global Workspace Grid- C- 00011762

Fixed an issue where the horizontal scroll bar in the Global Workspace Grid view would shift to the right-end side after switching to the Gantt view and back. By default, the scroll bar now retains its position on the left-end side when switching views, ensuring a consistent user experience.

## Workspace Assignment UI Fieldset Issue Fix- C- 00012438

Resolved an issue in the Workspace Assignment UI where the **Start Date** and **End Date** fields were not functioning correctly. This fix ensures that date selections work as expected, improving the accuracy and usability of project scheduling.

## Fixed the issue of changing date manually of scheduled hours to recalculate end date in resource planner - C - 00012439.

Resolved the problem of manually altering the scheduled hours start date to properly recalculate the end date in the resource planner.

## Workspace Export - Corrected Numbering Display for All Days- C- 00012499

An issue affecting Workspace exports has been fixed. Previously, when exporting to PDF or PNG, the numbering was only displayed for the first 30 days, omitting the subsequent days. This has now been corrected to ensure that all days are properly displayed.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEZ&feoid=00N1P00000A2Spm&refid=0EMN300000JNWVh)

## Resource Planner tooltip to include fields from the Related objects - C - 00012596

Resolved the Resource Planner tooltip issue to incorporate fields from the Related objects.

## Updating PA status from Resource Request - C - 00012691.

Resolved an issue where completing the hiring of a resource from a request application correctly updates the status of the PA.

## Support Multi select picklist in Project creation - C - 00012774.

Implemented multi-select picklists for project creation that accommodate values featuring special characters.

## Retain Load More Order - C - 00012785.

Fixed an issue to retain the order of Projects/Resource Displayed in Planner when Loading more lists.

## My Deadlines (formerly My Work)- Prevent Error When No Project Sharing- C- 00012890

Fixed an issue in My Deadlines (formerly My Work) where users without project sharing but with task assignments encountered an error. A check has been added to ensure that the system handles this scenario properly, preventing unexpected errors and improving the user experience.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
