---
title: "Klient 50 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000004gThKAI"
keywords: ""
---

# Klient 50 Release Notes

> This release introduces rebranding of My Work page to My Deadline along with improvements of the same (such as reordering of columns, column sorting icon, project navigation, status color mapping, color pills aligned lik

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000004gThKAI)*

---

Released on: January 31, 2025

# Enhanced 'My Deadline' Experience (Formerly 'My Work')

The 'My Work' page has been rebranded as 'My Deadline' and includes several usability and interface enhancements:

- Columns are now ordered as **Priority, Task Name, Status, Project Name, Due Date, and Assigned**.
- A sorting icon has been added to indicate the current sorting order for columns.
- The tab name has been updated from **Loading** to **My Deadline **in the Console App.
- Clicking on a project now navigates directly to the project's page.
- Status colors in the task menu align with their respective statuses.
- Labels now match the dimensions and style used in the Workspace, with less rounded corners.
- The assignee order mirrors the grid layout, with the owner displayed on the left.
- Fixed the floating menu bar issue for a more stable interface.
- Resolved the error when adding a quick task with more than 80 characters.
- The "No Due Date" section will now only appear if tasks without due dates exist, and the label is updated to **No Due Date** (without the dash).

![My Deadlines Improvements-Image - 1.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDI&feoid=00N1P00000A2Spm&refid=0EMN300000ImrCX)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000T02pB&d=%2Fa%2FN3000005tbvJ%2F_lDVxAFbcTI4RP8DKc70Ynf3J2ZO80Vsw0FMQhwwOjU&asPdf=false)

These improvements aim to provide a more intuitive and polished user experience.

# Workspace - Quick Filter for Assignee and Picklist Columns

The following improvements have been made to the filtering functionality on Workspace columns for better task management and easier navigation:

- **Quick Filter for Assignee Column:**

  - A new right-click option on the Assignee column header allows users to filter tasks by assignee.
  - A context menu displays a list of all unique project resource names, allowing users to select or deselect assignees.
  - An icon will appear on the left of the column when a filter is applied, and users can clear the filter via the "Clear Filter" option in the context menu.
  - Users can also remove column filters via the "Clear Column Filters" button.
  - Quick filters now work together with task filters and multiple-column filters are supported.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000T094N&d=%2Fa%2FN3000005tXi2%2FdwKUJzZEr4Dokqf_uoWQCYqv05iP9orjNYl4glgyj30&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000T0MZJ&d=%2Fa%2FN3000005tbyX%2FOYk3JEPCZjJCTO_QIpyHU4CncxsQpzimqGK9na2g_wA&asPdf=false)

- **Quick Filter for Picklist Column:**

  - A new right-click option on the Picklist column header allows users to filter tasks by specific picklist values.
  - The dropdown menu displays all unique picklist values for that column, allowing multi-selection filtering.
  - An icon appears on the left of the column when a filter is applied, and users can clear the filter through the "Clear Filter" option.
  - The "Clear Column Filters" button can be used to remove all column filters, providing an option to reset the workspace grid.
  - The feature now supports saving column filters to presets and is also available for use on the Global Workspace.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000T0HI0&d=%2Fa%2FN3000005tc09%2FJy6UMJOsgOYPkbvlk9eMZDKyEhaUMIdBnkwkbxnUXdQ&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000T0Crj&d=%2Fa%2FN3000005tXoW%2FQ.QvzfDKu8Jp_L334h4sJfzpq9pEqIKMhsGGiaWlGQQ&asPdf=false)

These updates aim to streamline task filtering and enhance the user experience by providing more precise criteria for searching and managing tasks.

# Workspace Improvements

Some minor improvements to Workspace

## Enhanced Preset Sharing and Visibility Across Workspaces - C-00012221

**Preset Visibility**:

- Presets created in **Editable and Project Workspaces** are visible only within their respective workspaces.
- Presets created in **Global Workspace** are visible only within the Global Workspace, with the following exception:

  - A Global Workspace preset is displayed in italics when accessed from the Editable Workspace.
  - Switching to a different preset in the Editable Workspace hides the Global Workspace preset.

**Preset Sharing**:

- **Editable Workspace**:

  - Preset Sharing is now enabled in the Editable Workspace.
  - Shared presets from Editable or Project Workspace are available across both Editable and Project Workspaces but remain inaccessible in the Global Workspace.

- **Global Workspace**:

  - Preset Sharing is now enabled in the Global Workspace.
  - Shared presets from the Global Workspace remain exclusive to the Global Workspace and are not visible in Editable or Project Workspaces.

## Improved Visibility for Grid/Timeline Separator on Workspace

The Grid/Timeline Separator in the Workspace has been enhanced for better visibility. It is now 1 pixel wider and features a darker blue color for improved contrast and usability.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDI&feoid=00N1P00000A2Spm&refid=0EMN300000IBldx)

# Improve It v50

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Project Workspace Shortcut icon in the Project Import Wizard

An icon to open the project's workspace in a new tab has been added to the Project Import Wizard under the Project Template, Task Template, and Existing Project tabs.

﻿![Untitledewfwesvg.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000RrkjV&d=%2Fa%2FN3000005O7AL%2FOG52UeyDR_XnYB2A0zo5lM7jdZK8TIiFzuTcoa88UdU&asPdf=false)

## Implemented Intacct - Vendor Invoice Custom Mapping - C - 00012388

Now we are Supporting Custom Mapping of Klient custom text field to API Parameter 'APBILL DESCRIPTION'

## Fixed Scroll Bar Visibility in Project Filter on My Work

Resolved an issue where the scroll bar was not appearing in the Project filter component on the My Work page (now My Deadline) when there were too many projects to display.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDI&feoid=00N1P00000A2Spm&refid=0EMN300000Imv1d)

## Kanban Menu Bar Layout Customization

Introduced a configurable token to control the layout of the Kanban menu bar. Users can now choose between "Full" and "Compact" layouts. The default is set to "Full," but users can modify it according to their preference.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDI&feoid=00N1P00000A2Spm&refid=0EMN300000Imuwn)

## Simplified Project/Task Selection in Quick Time Entry- C-00012560

This release removes the dependency on the Project Typeahead feature from Quick Time Entry (QTE) and updates the custom setting **"Show Project/Task as Picklist on Mobile"** to **"Show Project/Task as Picklist"** includes help text: *"Convert type-ahead fields to dropdowns for Quick Time Entry"*.

This change enhances usability by replacing typeahead fields with dropdowns, ensuring a more streamlined and user-friendly experience when selecting projects and tasks.

## New Home Page with Dashboard

New Klient Homepage is now available that introduces key sections, components and dashboards for better organization and efficiency.

- **Navigation bar** with quick access to Klient Advisory, Help Articles, and Release Notes.
- **Component tabs:** My KPIs, My Deadlines, My Schedule, My Kanban, My Timesheet.
- **Role-based views:** Customized experiences for Consultants and Delivery Managers.

![Screenshot 2025-02-04 185343.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000T8yKu&d=%2Fa%2FN3000005xdP3%2F6.kCXmaQBq_A4IbRHEch9sOd5GkPWVDr_hOWU9PtCd8&asPdf=false)

# K - Operation Fix it v50

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Fix for Task Assignment Owner Update Display on Project Workspace -C- 00011685

Resolved an issue where the Task Assignment Owner on the Project Workspace was not updating automatically after using the "Change Resource" button to assign a new owner. Previously, a page refresh was required to view the updated owner. With this fix, the new owner is displayed immediately after closing the "Choose Assignees" window, restoring the expected functionality.

## Fixed Survey Schedule Recipient List Not Updating Based on Criteria Changes- C- 00012125

Fixed an issue where the Survey Schedule recipient list was not updating when a project no longer met the defined criteria. This was caused by permission limitations for certain users. A custom permission set was created to grant the necessary Create/Delete permissions, ensuring that updates to project criteria are correctly reflected in the recipient list. Further consideration is being given to moving part of the process to system mode to prevent similar issues for users with limited permissions.

## Fixed Error Handling for Task Date Changes in the Task Side Panel- C-00012440

Addressed an issue in the Task Side Panel where attempting to change a task date to an invalid value resulted in conflicting behavior. This fix ensures invalid date changes do not trigger unnecessary save prompts.

## Fix for Custom Task Statuses in Workspace Task Updates- C- 00012472

Resolved an issue in the Workspace where custom task statuses were not displaying correctly. Previously, newly configured statuses would not appear, and deleted out-of-the-box statuses like "Scheduled" would still show as options. With this fix, the status choices now accurately reflect the current values of the Status field, ensuring consistency and alignment with custom configurations.

## Fix for Invoice Subtotal Calculation Discrepancy in Invoice Workspace

Resolved an issue in the Invoice Workspace where the Invoice Subtotal was not displaying the correct value. The subtotal calculation in the Invoice Workspace now matches the calculation on the Invoice Record page, ensuring consistency and accuracy.

## Resolved Issue with Adding Billing Type Field in Project Column (Global Workspace)

Resolved an issue in the Global Workspace where adding the Billing Type field to the Project Column caused an error. This fix ensures seamless addition of the field without any disruptions.

## Release Notes: Fix for Missing Permissions in 'My Timesheet'- C- 00012782

After upgrading to Klient v49.14.2, some users encountered a missing permissions error when accessing 'My Timesheet.' This issue affected customers who created a Time Entry Only permission set group, including predefined sets such as:

- Klient Execution And Delivery Default Tabs
- Klient Execution And Delivery User No Currency
- Klient All Apex Classes and VF Pages

The out-of-the-box permission set **'Klient Execution And Delivery User No Currency'** has been updated to include **READ access on the Resource Role Rate** and **READ access on the Role field** to resolve the missing permissions error.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
