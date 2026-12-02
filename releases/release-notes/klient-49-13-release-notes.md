---
title: "Klient 49.13 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000049sjKAA"
keywords: ""
---

# Klient 49.13 Release Notes

> This release introduces new enhancements on Resource Planner such as ability to filter resources based on Scheduled Utilization, Right Click - Delete, Move single TAS/PAS and CTRL + Select & Right Click to Move multiple 

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000049sjKAA)*

---

Released on: December 21, 2024

# Operation Fix it v49.13

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Include Milestone Revenue in Project-Level Expected Revenue Roll-Up for Bottom-Up Planning- C-00011362

In bottom-up planning, the Project-Level "Expected Revenue" roll-up now includes revenue from all tasks, including Milestones. Previously, only tasks with scheduled hours linked to a TA with a Bill Rate were considered. With this enhancement, Milestone revenue is factored into the roll-up, ensuring a more comprehensive and accurate calculation of Expected Revenue.

## Include Fixed Cost Amount in Total Cost Calculation for Milestone and Non-Milestone Tasks- C-00011536

The Fixed Cost Amount field (Krow__Milestone_Cost_Amount__c) now applies to all tasks, regardless of their milestone status. The Total Cost Amount calculation has been updated to include Fixed Cost Amount values for both milestone and non-milestone tasks.

## Improved Resource Swapping in Resource Planner for Real-Time Updates- C-00011614

Resource swapping in the planner now updates in real time. When a project, task, or hours are moved to a new resource, they will automatically appear under the new resource and be removed from the original resource without requiring a manual refresh.

## Enhanced Vendor Invoice Processing for Accurate Line Item Availability- C-00011673

Addressed an issue where excluded vendor line items and expense items were not correctly marked as available for new vendor invoices. Now, the items marked as "Include = FALSE" will properly reflect their availability for future invoices.

## Fix for Task Assignment End Date Updates in Project Schedule Sync- C-00011560

Fixed an issue where updating a task assignment end date to an earlier date retained the old weekend date in the schedule. The synchronization process now accurately reflects the new end date, ensuring proper schedule updates.

## Resolved Deletion Issue for existing Non-Owner TA & their TAS in Resource Planner- C-00012146

Resolved an issue where adding a new task assignment from the Resource Planner unintentionally deleted existing non-owner task assignments and their details. Task assignments are now preserved, ensuring no deletions occur during this process.

## Block Time Entry for Inactive Resources in Timesheet Visualforce Page- C-00012166

Fixed an issue where time could be added from the timesheet detail component for inactive project resources in the Timesheet Visualforce page. Now, new time entries are blocked for inactive resources, aligning with the behavior in My Timesheets.

## Fix for Consultant Execution Dashboard to Include Approved Timesheet Hours- C-00012081

Updated the filters on the Consultant Execution Dashboard to include both submitted and approved hours. Now, components displaying billable and non-billable hours for the current and previous week will reflect hours from timesheets with both "Submitted" and "Approved" statuses, ensuring accurate data.

## Deprecate Display Charts field in Project Settings custom setting- C-00012220

The "Display Charts" field in the Project Settings custom setting has been deprecated. This change removes the field to streamline project settings and improve functionality.

## Subject Field Now Editable in Send Email Functionality on Project Status Report & Invoice

The subject field in the "Send Email" functionality for Project Status Reports and Invoices is now editable, allowing users to customize the subject line before sending.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000G0rPh)

# Improve It v49.13

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Checkbox Display for Boolean Columns with Keyboard Navigation Support

This update introduces a more intuitive display for Boolean columns in the grid, replacing the true/false picklist with checkboxes. The change enhances usability while maintaining full keyboard navigation support, including the ability to check or uncheck the checkboxes using the Enter key for seamless interaction.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000GAMkP)

## Enhanced Timesheet Approval with Delegated Approver Functionality

This release introduces enhanced functionality for Timesheet approvals with delegated approvers. Timesheets are now automatically shared with delegated approvers upon submission, similar to how they are shared with managers. Users can add or edit delegated approvers via the Manager Detail page.

In the Timesheet Approval interface, delegated approvers can:

- View Timesheets assigned to them through the new "My Delegated Approvals" option in the Approval drop-down.
- See the names of resources for whom they are delegated approvers in the Resource drop-down.
- Approve or update the status of Timesheets assigned to them.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000GAHpZ)

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000GAG8k)

Additionally, when a system admin updates the delegated approver's email, the new delegated approver will gain access to the relevant Timesheets, while the previous approver will lose access. Read more about how Delegated Approver works:

[https://krowsoftware.my.site.com/customer/s/article/How-do-I-delegate-Timesheet-approval-during-my-absence](https://krowsoftware.my.site.com/customer/s/article/How-do-I-delegate-Timesheet-approval-during-my-absence)

## Enhanced Accounting Line Item Grouping for QuickBooks- C-00011756

**New Grouping Options for QuickBooks Integration:**

You can now reuse existing picklist values for grouping Accounting Line Items in QuickBooks with the following supported options:

- **Do not group (Default)**: Maintains the current implementation.
- **Project**: Groups all hours into a single summary line when invoicing by project.

  - **Amount**: Sum of all `line.bill_rate * line.hours`.
  - **Note**: `<Qty>` and `<UnitPrice>` fields will not be sent.

- **Resource**: Groups by resource name (A-Z).

  - **Amount**: Sum of a resource’s specific `line.bill_rate * line.hours`.
  - **Note**: `<Qty>` and `<UnitPrice>` fields will not be sent.

- **Task and Bill Rate**: Groups by task and bill rate, supporting fixed-fee scenarios.

## Enhanced Project Sorting in New Project Import Wizard

In the New Project Import Wizard, the project list will now be sorted by the most recently viewed projects. If only a few projects are recently viewed, they will be displayed without repetition. If no projects are recently viewed, the list will default to the current sorting logic.

## Exclude Archived Projects from New Project Import Wizard

In the New Project Import Wizard, projects marked as "Archived = True" will no longer be displayed, ensuring only active projects are available for import.

## Revised Toggle Options and Introduced new 'Milestone View' in the Workspace

The "Toggle" label has been removed from all toggle options. View button options have been moved into the toggle menu in the Global Workspace. A new "Milestone View" toggle has been added to the Project Workspace, allowing users to display milestone tasks when enabled. Additionally, the order of toggle options has been updated.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000G0pPV)![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000G0pSj)

## Workspace Enhancement: Right-Click Column Management with Contextual Options and Right-Side Insertion

Workspace column management is now improved with enhanced right-click functionality. Changes and new columns appear based on the location of the right-click, enabling more intuitive adjustments and the ability to insert columns to the right.

## Workspace Enhancement: Introduced Right-Click Menu Options for Timeline and Gantt Views

Introducing right-click menu options for the Timeline and Gantt views in Workspace, similar to the Grid functionality, enabling faster and more intuitive interactions, such as task management and editing directly from the context menu.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000G0pMH)

## Task Field Labels Consistency Update

Updated field labels and descriptions for consistency across tasks

## Increase Popup Size for RTA/Text Area in Workspace

Increased the size of popups that open when double-clicking the RTA/Text area (e.g., Description) from the Workspace for improved visibility and usability.

## Workspace Enhancement: Display Start/End Dates on Hover in Timeline View

In the Workspace Timeline view, hovering over a taskbar or milestone will display a popup showing the start and end dates for the task or milestone.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000G0pfd)

## Added 'Save As' Option for Custom Filters in the Task Filters panel

The Task Filters panel now includes a "Save As" option for custom filters on Workspace and Kanban, allowing users to save personalized filter settings. Upon clicking "Save As," a pop-up window will appear, enabling users to name and save their custom filters for future use.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000G0pnh)

## Timeline Status Toggle for Gantt/Timeline View

Added a "Timeline Status" toggle for Gantt/Timeline view. When enabled, the task status is displayed within the task bar on the timeline. Users can save this setting to presets.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000G0q0b)

# Groupings for PAS/TAS created/updated outside Resource Planner Interface

Enhanced the scheduling functionality in the Resource Planner to ensure seamless grouping of resources across multiple weeks and extended periods. Maintained grouping integrity when task start or due dates are updated, whether through the planner, task side panel, or standard record pages, by adhering to established grouping logic.

# Introducing Scheduled Utilization Filter in Resource Planner

This update adds a new filter option in the Resource Planner’s Scheduled View, allowing users to filter by Scheduled Utilization. The filter option is exclusive to the Scheduled View and is not visible in other views. By default, the picklist will display 'Select,' and upon clicking, users can choose from available options.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000Gi88j)![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000Gi8tV)

# Enhanced Resource Planner - Right Click - Delete, Move, Group

This release introduces enhanced deletion functionality for TAS/PAS bars in the Resource Planner. Users can now delete individual bars or entire groups using a right-click context menu, with dedicated options for **"Delete" and "Delete Group." **

![Untitled235sfdgv (1).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000PAE1h&d=%2Fa%2FN3000004IABV%2FZicrzWaiDAuKCt1j5RZUAPxzbj3WCMndBqRbhvqtEMg&asPdf=false)

Hold down Ctrl and click to select multiple PAS/TAS blocks, then right-click and choose the Delete option from the context menu or simply press the Delete key.

![Untitled23sdvsdbg (1).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000PADdW&d=%2Fa%2FN3000004IAD7%2FAHqRx6N9mELpCJuzqaz4HD2nQ.TJA8keRVuu996SbGM&asPdf=false)

Along with this, the ability to** move TAS/PAS **blocks to different dates directly from the Resource Planner using a right-click "Move" option. Users can choose the start date with a calendar picker while preserving the assignment's duration. The feature includes a confirmation warning for grouped schedules and applies across global and project planners at all scales (daily, weekly, monthly).

![Screenshot 2024-12-10 180742.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000PAD7G&d=%2Fa%2FN3000004IAGL%2F3jRIs0CYr5GH0mMbgwz2lQyuhawnk7EgCUV7mu1e95I&asPdf=false)

Lastly, users now have the ability to group multiple TAS/PAS blocks in the Resource Planner by selecting them and using a right-click **"Group"** option. The selected bars will be highlighted in grey. This functionality is available in both Week and Day views.

![sfg34t.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000PABS2&d=%2Fa%2FN3000004IAOP%2FXYxs3VTe_WX5sN6GVneLP8XghM3KFeRUBllJORLWNrk&asPdf=false)

# Enhanced the functionality of Move Multiple TAS/PAS blocks on Resource Planner

This feature enables users to multi-select different TAS/PAS blocks using Ctrl+Select, either within the same PA/ TA or across different PAs/ TAs per resource. When dragging and dropping the selected TAS/PAS, the interval between them is maintained, and all selected TAS/PAS will be moved. This functionality is applicable in the Planned/Scheduled view, for Daily, Weekly, and Monthly view. Users can also use the right-click Move option to move the multiple TAS/PAS blocks. The users can see the option of Move (only in the same PA/ TA).

![Untitledwdgwergwre.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWDF&feoid=00N1P00000A2Spm&refid=0EMN300000Gk6yr)

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
