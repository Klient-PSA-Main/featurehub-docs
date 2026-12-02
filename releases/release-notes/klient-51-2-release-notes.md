---
title: "Klient 51.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008mAjKAI"
keywords: "reassign task in resource planner, transfer assignment to another person, change assignee, move schedule to different resource, resource request project breakdown, transpose project shortcut, reassign schedule bar, swap resource, version 51.2, distribute hours evenly, re-book resource, right click reassign"
---

# Klient 51.2 Release Notes

> This release streamlines scheduling and staffing with one-click reassignment of TAS/PAS directly in the Resource Planner, clearer resource comparisons through project-level workload breakdowns in Resource Requests, and f

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008mAjKAI)*

---

Released on: January 29, 2026

# 🔥💡Resource Planner - Re-assign TAS/PAS

## Overview

This release introduces the ability to reassign Project Assignment Schedules (PAS) and Task Assignment Schedules (TAS) directly from the Resource Planner. Users can now transfer assignments to different team members with just a few clicks.

##

## What's New

### **Reassign from the Context Menu**

Right-click any schedule bar in the Resource Planner to access the new "Reassign" option. This feature works with both Task Assignment Schedules and Project Assignment Schedules.

![Screenshot 2026-01-28 at 10.58.22 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000tLWgL&d=%2Fa%2FN300000HxNlB%2FFvkVhVID5jMFXLujGeDM68jclLXLyMm.wq3OWEwrAg0&asPdf=false)

### **Reassignment Dialog**

The new reassignment modal provides a streamlined workflow:

- **Task/Project Name** — Displays the current assignment for reference
- **Resource Selection** — Choose the new assignee from a dropdown menu
- **Distribute Evenly** — Optionally toggle this setting to adjust the schedule dates
- **Date Range** — Set custom Start and End dates when Distribute Evenly is enabled
- **Total Hours** — Review the total hours for the assignment

### Flexible View Support

- Reassignments are fully supported across Week, Month, and Quarter scheduler views. The system handles both individual and group reassignments, automatically creating new assignments for the target resource while updating or removing the original as needed.

Group reassignments apply to all schedules in the group only when using the Week view

###

# 💡Project Breakdown in Resource Request Page

### You can now see which projects are consuming a resource's time when comparing candidates for assignments. Click the chevron icon next to any resource name to expand their project breakdown, showing scheduled hours by project across your selected date range. This helps you make informed staffing decisions by understanding existing commitments before booking.

![Screenshot 2026-01-28 at 11.04.49 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000tLRNL&d=%2Fa%2FN300000HxNmn%2FN4ppIgPPceSOlbj1RZon7w3zt.rwsPgwhFS3ekTeQDw&asPdf=false)

**Note:** If projects show no hours, check that schedules fall within your visible date range or that status filters include the assignment's status. Projects marked as Canceled, Complete, Archived, or as templates are excluded from the breakdown.

# 🔥Workspace: Project Transpose Action Added to Toolbar

Enhanced Project and Global Workspaces with quick access to the Project Transpose functionality directly from the workspace toolbar. A new data mapping icon has been added to the workspace toolbar, providing users with a convenient way to transpose projects and adjust schedules without navigating away from their current workspace view.

**Key capabilities:**

- **Project/Editable Workspace**: Clicking the transpose icon opens the project transpose modal with the same functionality as the existing project transpose button. Users can quickly access transpose operations for the current project, adjusting timelines while preserving task dependencies and project structure.

![imgonline-com-ua-twotoone-3hWYjKZ6rE2Qs5.jpg](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000svecj&d=%2Fa%2FN300000HifNS%2FqLd3Po4P2BikdwZw2h7RSWd_GvyqBywRsO7qjsyYueg&asPdf=false)

- **Global Workspace**: The transpose icon provides enhanced flexibility with two options:

  - **Transpose Entire Project**: Select any active project from an alphabetically sorted list (A-Z), then transpose the entire project with all its tasks and dependencies. Only active (in-progress) projects are displayed; completed, archived, and template projects are excluded from the selection list.

![imgonline-com-ua-twotoone-WdUhfmyqvadS5.jpg](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000svckc&d=%2Fa%2FN300000Hifs5%2F3XTPUsWaO9OJwOmocL5zCaNkn.LsvPs5JPVAfwQOU4A&asPdf=false)

![Screenshot 2026-01-21 at 4.48.12 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000svTHZ&d=%2Fa%2FN300000Hifth%2F2Tz3xSZ67SfL6B8VSDL87yy5dQ0XWy1ui7qX.7Do0Bs&asPdf=false)

- **Transpose Specific Tasks**: First select a project from the alphabetically sorted list, then choose specific single or multiple tasks to transpose. After project selection, all tasks from that project are displayed for selection, maintaining full control over which elements are adjusted.

**![Screenshot 2026-01-21 at 4.48.33 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000svcUb&d=%2Fa%2FN300000HifvJ%2FCwgAGQlOfDObjEo9HAyvvbj00pvxMc5m1BsG8HCHoKw&asPdf=false)Filter Independence:** The project transpose functionality operates independently of workspace filters. The project and task selection lists display all eligible items regardless of any filters currently applied to the workspace, ensuring users can transpose projects or tasks even if they are currently hidden by active filters. After the transpose operation completes, workspace filters remain applied.

This enhancement streamlines project schedule management by providing direct access to transpose operations from within any workspace view, reducing navigation steps and improving workflow efficiency.

# Improve It v50.2

## Workspace Toolbar & Columns: Visual Enhancements and Sorting/Filter Improvements

Enhanced the Workspace experience with improved visual feedback for toolbar actions and refined column sorting and filtering behavior.

**Enhancements:**

- Added red borders to the "Clear Column Filters" and "Clear Sort" buttons to improve visibility when filters or sorting are active, making it easier to identify which columns have active filters or sorts applied
- Improved sorting availability to ensure it is only enabled for columns that support sorting (Task Indicators and Predecessors columns now correctly exclude sorting options)
- Enhanced filter icon display consistency to ensure icons properly show and update across all columns after filter and sort operations
- Improved column header focus appearance for better visual clarity

![Screenshot 2026-01-21 at 1.47.24 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dM49&feoid=00N1P00000A2Spm&refid=0EMN300000YUdUz)

## 💡Generate Invoice: Performance Optimization with Async Processing Mode

Enhanced the invoice generation process with a new asynchronous processing mode that significantly improves performance when generating invoices with large numbers of line items, expense items, and fixed fee items, better error handling, and rollback capabilities.

Key improvements include:

- New **InvoiceChildItemsInsertQueueable** class: A dedicated queueable class that handles the insertion of all invoice child items (line items, expense items, fixed fee items) with batching and chaining, preventing governor limit issues
- New **InvoiceChildItemsDeleteQueueable** class: A dedicated queueable class that handles automatic rollback on errors
- Deferred processing mode: Invoice rollups, contract line updates, timesheet split updates, and invoice amount syncs are now collected and processed in bulk at the end of the transaction rather than individually, reducing SOQL queries significantly
- Intelligent caching: Added caching for Task Account Code mappings, Invoice records, and Contract Line records to minimize redundant queries during bulk operations
- Async Processing Mode :

  - Controlled by Enable_Generate_Invoice_In_Async_Mode__c on Krow_Configuration__c
  - When enabled, invoice child items are inserted via chained queueables
  - Better governor limit management for large volumes

- Error Rollback Mechanism :

  - Automatic rollback of successfully inserted items when any insertion fails
  - Prevents partial invoice generation
  - Resets All_Lines_Generated__c invoice field on error

- Completion Tracking :

  - All_Lines_Generated__c field set to true when all child items are successfully inserted

This enhancement addresses governor limit issues (Too many SOQL queries, Too many future calls) that could occur when generating invoices for projects with many timesheet splits.

## Project Invoiced Amount: Enhanced Discount Calculation

Fixed an issue where the Project's Invoiced Amount field was not correctly accounting for invoice discounts. Previously, the Invoiced Amount rollup calculation used the Invoice Subtotal directly without applying the discount percentage, resulting in inflated invoiced amounts on Projects.

The system now:

- Triggers recalculation when the Discount Amount changes on an Invoice (previously only triggered on Invoice Subtotal changes)
- Calculates the Invoiced Amount by summing individual line items with the discount percentage applied to each
- Applies discount correctly to all invoice line item types:

  - Invoice Line Items (time-based)
  - Invoice Fixed Fee Items
  - Invoice Expense Items
  - Invoice Additional Items

- Properly handles multi-currency organizations with currency conversion

## Action Required After Upgrade:

After installing this update, Projects with existing invoices that include discounts may display incorrect Invoiced Amount values. To fix this, you need to trigger a recalculation using one of these methods:

**Option 1: Manual Update (for a few Projects)** Open any Invoice on the affected Project, make a minor edit, and save. This will recalculate the Invoiced Amount automatically.

**Option 2: Batch Update (for many Projects)** Run a batch update on all Invoice records to recalculate Invoiced Amounts across your entire org at once.

## Workspace: Notify Resource(s) Option for Mass Assignment

Enhanced the mass assignment functionality in Workspace Gantt view with the ability to send email notifications to newly assigned resources. A new "Notify Resource(s)" checkbox has been added to the Choose Assignees modal, allowing users to optionally notify resources when performing mass assignment changes.

**Key Features:**

- When checked, email notifications are automatically sent to newly added resources (both Assigned To and Contributors)
- Existing assignees do not receive duplicate notifications
- The checkbox is unchecked by default, preserving existing behavior and giving users control over when notifications are sent
- Uses the same email notification system as the Schedule tab in the task side panel

**How to Use:**

1. Select one or more tasks in the Workspace Gantt view
2. Click the mass action "Choose Assignee" option
3. Add resources to "Assigned To" and/or "Contributors"
4. Check the "Notify Resource(s)" checkbox to send email notifications
5. Click Save

![Screenshot 2026-01-21 at 2.42.47 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000svZd4&d=%2Fa%2FN300000HidTh%2FFlBb1viV8Z7r9GcZwb0kuVUHbIOO2Q8fsWPJA00m1ZA&asPdf=false)

This feature streamlines communication when assigning multiple tasks at once, ensuring resources are promptly informed of their new assignments when needed.

## 🔥💡Klient Project: Dependent Picklist Support on New Project Page

Enhanced the New Project page to support dependent picklist fields. When creating a new project, picklist fields that are configured with dependencies will now dynamically display only the relevant values based on the selected project type. This ensures users see only applicable options for each field, streamlining the project creation process and maintaining data consistency. The dependent picklist functionality automatically filters available values as you select the controlling field (such as Project Type), providing a more intuitive and error-free project setup experience.

## Klient Task: Revenue Calculation Improvements for Non-Billable Tasks and Projects

Enhanced revenue calculations to correctly exclude non-billable tasks and projects from all revenue-related fields. The system now ensures that revenue projections, actuals, and variance calculations accurately reflect only billable work, providing clearer financial reporting and eliminating misleading totals on non-billable work.

**Fields Updated:Project Level:**

- Scheduled Revenue
- Logged Revenue
- Remaining Scheduled Revenue
- Scheduled Revenue at Completion
- Scheduled Revenue Variance
- Expected Revenue

**Task Level:**

- Scheduled Revenue
- Logged Revenue
- Remaining Scheduled Revenue
- Scheduled Revenue at Completion
- Scheduled Revenue Variance

All revenue-related fields now respect the billable flag on both Tasks and Projects, ensuring accurate financial reporting. Revenue calculations now only aggregate data from tasks and projects marked as billable, providing clearer visibility into actual billable revenue projections.

## 🚨💡 My Schedule: Let users edit "My Schedule" LWC

My Schedule Planner on the Home page can now be configured to allow users to create/edit their own schedule assignments. Read-only users remain read-only.

**🚨Upgrade Consideration:** Enable the "Enable Editable My Schedule" setting in Klient Configuration. Disabled by default.

## 🚨 My Timesheet: Configurable View Timesheet Link Visibility

Enhanced My Timesheet with configurable visibility control for the "View Timesheet" link in the Kebab menu (three-dot menu). Administrators can now control which users can see the View Timesheet link through the new custom setting "Enable View Timesheet Button" in Klient Timesheet Config. This provides flexibility in managing timesheet access based on user roles and organizational requirements, allowing administrators to show or hide the link on a per-user basis.

🚨 **Upgrade Consideration**

By default, the "Enable View Timesheet Button" custom setting in Klient Timesheet Config is disabled (unchecked), which means the View Timesheet link will be hidden from the Kebab menu. Administrators who want to make the View Timesheet link visible to users should enable (check) this custom setting or configure it at the user level as needed.

## My Mobile Timesheet: Hours and Minutes Format Support

Enhanced My Mobile Timesheet to support time entry in both decimal hours and hours:minutes (hh:mm) formats. Users can now log time entries using either decimal format (e.g., 1.5 for 1.5 hours) or hours:minutes format (e.g., 1:30 for 1 hour and 30 minutes), providing flexibility based on user preference. The time entry field displays helpful placeholder text showing both format options (e.g., "Enter Hours (e.g., 1.5 or 1,5 or 1:30)"), and the system automatically converts the entered values to the appropriate format for backend processing. This enhancement provides users with a more intuitive way to log time, eliminating the need for manual decimal conversions when thinking in hours and minutes.

![Screenshot 2026-01-20 at 5.08.37 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000sqK8p&d=%2Fa%2FN300000HfgG1%2Fw18ifmZ7iRQq5XciIi.0tosklhIFeSfRKEgiWDlzs5E&asPdf=false)

# Operation Fix it v50.2

## Resource Planner : Soft-Booked Status on Time-Based Scheduling

Fixed a bug where selecting "Soft-Booked" status while creating a Time-Based Schedule in the Global Resource Planner would be ignored, causing the Project Assignment Schedule to default to "Booked" instead. This issue only occurred in the Time-Based Scheduling UI. The selected booking status is now correctly applied.

## Resource Planner : Time-Based Schedule Creation Fix

Fixed an issue where saving a new time-based schedule in the Resource Planner would fail silently when the Project Assignment had no Sunday hours allocated. Schedules now save correctly regardless of Sunday hour settings.

## Resource Planner : Closed Project Assignments Now Visible in Utilization View

Previously, the Resource Planner applied a default filter that excluded Closed Project Assignments from all views, including the Utilization view. As a result, billable actual hours from closed assignments were omitted from utilization reports.

**Fix:** The Utilization view now displays Closed Project Assignments, ensuring all billable actual hours are accurately reflected. The Planned and Scheduled views will continue to exclude Closed Project Assignments as intended.

## Workspace: Copy Task Names to System Clipboard

Enhanced the copy functionality (Ctrl+C / Cmd+C) in the Workspace Gantt view to also copy task names to the system clipboard. When users copy tasks:

- Task data continues to be stored internally for paste operations within the Workspace
- Task names are now additionally copied to the system clipboard as plain text

This allows users to paste task names directly into external applications such as Excel, Google Sheets, email clients, or any text editor. When multiple tasks are selected, each task name appears on a separate line.

## My Timesheet: Date Picker Locale Issue

Fixed an issue where selecting the "today" option in the date picker would incorrectly navigate to the year 1790 for users with certain locale settings (such as French Canada). The date picker now correctly navigates to the current date regardless of the user's locale settings, ensuring proper date navigation across all supported locales.

## My Timesheet: Read-Only PAS Rows for Synced Projects

Users could previously edit PAS (Project Assignment Schedule) hours on My Timesheet for projects with "Sync Project/Task Schedules" enabled—only to have those edits overwritten by the next sync. PAS cells for these projects now appear grayed out and non-editable, clearly indicating the values are system-managed.

## My Timesheet: PAS Component Locale and Row Total Calculation Issues

Fixed a few issues in the My Projects schedule table:

1. **Locale decimal separator**: Fixed an issue where entering hours such as "2.5" would display as "250" for users in locales that use comma as a decimal separator (e.g., German, French). The system now properly supports locale-specific decimal formats, ensuring hours display correctly regardless of user locale settings.
2. **Row total calculation**: Fixed an issue where entering hours on any project row would incorrectly update the total on the first project row instead of the current row. Each row now correctly calculates and displays its own total.

## My Timesheet: My Projects Section Issue with Full Week Time Entry Setting

Fixed an issue where the My Projects section on the My Timesheet page would break when the custom setting "Enable full week time entry or punch in/out" was enabled. The system now properly handles this setting, ensuring the My Projects section displays and functions correctly regardless of whether full week time entry or punch in/out functionality is enabled.

## My Timesheet: Text Overlap on Closed Tasks

Fixed an issue where long project or task names on closed task rows could overlap into adjacent columns when the custom settings "Split Project/Task Fields" and "Disable Completed Tasks" were both enabled. Text now stays within its column boundaries and truncates with "..." when too long, ensuring proper display of read-only completed task rows regardless of project or task name length. This improvement maintains clean, readable formatting across different screen sizes and zoom levels.

## My Timesheet: Column Display and Utilization Color Fixes

Fixed multiple issues on the My Timesheet page to improve display accuracy and color coding behavior:

- **Project Role column resizing**: Fixed an issue where the Project Role column appeared distorted when a Holiday or Time Off entry was present. The column now maintains proper alignment when resized.
- **Color mapping with Exclude Weekends**: Fixed an issue where the color coding for Total Utilization % and Total Logged Hours did not respect the "Exclude Weekends" custom setting. When this setting is enabled and time is entered on weekends, the color now correctly reflects the displayed utilization percentage.

## My Mobile Timesheet: iOS Layout and Date Picker Improvements

Fixed visual layout issues on iOS devices in the My Mobile Timesheet interface to ensure proper display and improved user experience. The improvements include:

- **Weekly View Date Navigation**: Fixed the date picker and navigation chevrons layout on iOS devices where spacing was not rendering correctly. The left/right chevron buttons now maintain consistent positioning, and mobile card view overflow clipping issues have been resolved.
- **New Entry Form Date Input**: Fixed the date input field width on iOS devices to match other form fields (previously appearing narrow or truncated). Replaced the date picker with a native HTML date input for iOS devices, providing better native styling, full-width rendering, and a more familiar interface for iOS users.

These enhancements ensure the My Mobile Timesheet interface displays correctly on iOS Safari with proper spacing, alignment, and native iOS date picker functionality.

## Quick Time: QuickTime Component Play Button Issue with Picklist Mode

Fixed an issue where the Quick Time component's Play button remained disabled on the HOME page when the custom setting "Show Project/Task as Picklist" was enabled (TRUE). Even after selecting a project and task using the picklists, the Play button would stay greyed out and unusable. The system now correctly enables the Play button when the required fields are populated, regardless of whether picklist or lookup mode is used.

The Play button now behaves as follows:

- When **Task is Required** (isTaskRequired = TRUE): Play button enables only when both Project and Task are selected
- When **Task is NOT Required** (isTaskRequired = FALSE): Play button enables when only Project is selected, with Task being optional

This fix ensures consistent functionality across both picklist and lookup field modes for project and task selection.

## QuickBooks Integration: Automatic Duplicate Invoice Number Prevention

Enhanced the QuickBooks invoice sync process to automatically detect and prevent duplicate Invoice Numbers (DocNumbers). Previously, when syncing invoices to QuickBooks, if an invoice number already existed in QuickBooks (e.g., from a manual entry or previous sync), the sync would fail with a duplicate error.

The system now:

- **Pre-sync Validation** — Before creating invoices in QuickBooks, the system queries all existing Invoice DocNumbers from QuickBooks via API
- **Automatic Increment** — If a duplicate is detected, the Invoice Serial Number is automatically incremented to the next available number
- **Format Preservation** — The increment logic intelligently preserves:

  - Prefixes (e.g., INV-001 → INV-002)
  - Leading zeros (e.g., 0001 → 0002)
  - Complex formats (e.g., PRJ-2024-001 → PRJ-2024-002)
  - Pure numeric sequences (e.g., 1234 → 1235)

- **Setting Synchronization** — After successful sync, the Invoice_Integration__c custom setting is updated with the highest Invoice Number to maintain sequence consistency

This enhancement eliminates manual intervention when duplicate invoice numbers occur during QuickBooks synchronization.

## QuickBooks Invoice : Sync Error Resolved

Previously, users encountered the error "You have uncommitted work pending. Please commit or rollback before calling out" during QuickBooks invoice synchronization. This occurred in specific scenarios where a customer creation attempt returned an error (such as "Duplicate Name Exists"), causing the system to update the invoice record before completing subsequent sync operations.

**Fix:** The invoice sync process has been restructured to ensure all HTTP callouts to QuickBooks are completed before any database updates occur. This resolves the conflict that previously interrupted the sync flow and allows invoices to sync successfully, even when handling duplicate customer scenarios.

## 🚨 Sage Intacct Integration: Enhanced Field Mapping for Fixed Fee Items

Enhanced the Sage Intacct integration to support more flexible field mapping configurations for invoice synchronization:

- **Quantity and Price Field Mapping for Fixed Fee Items**: Invoice Fixed Fee Items now support custom field mapping for the quantity and price fields sent to Sage Intacct. This allows organizations to source these values from custom fields rather than the standard Quantity__c and Sales_Price_Unit_Price__c fields.
- **Order Entry Custom Field Mapping **: Removed **quantity price** from the default Order Entry Item field list, allowing these fields to be customized via Sage Field Mapping records.
- Fixed an issue where Sage Field Mapping validation would incorrectly reject valid field mappings when a Salesforce Currency field was mapped to a Sage Intacct field with a DECIMAL data type. The system now correctly accepts both CURRENCY and DECIMAL as valid Sage data types for Salesforce Currency fields.

**🚨 Upgrade Consideration:**

- Existing integrations using default field mappings will continue to work without changes. If Field Mapping doesn't exist, create a new Account code mapping for the field.

## Sage Intacct Integration: Enhanced Field Mapping for Invoice Line Items when line items are grouped.

Enhanced the Sage Intacct integration to support more flexible field mapping configurations for invoice synchronization:

**Location ID Field Mapping for Invoice Line Items**: Invoice Line Items can now have individual Location IDs mapped through custom field mapping. When invoice line items are grouped (based on the "Accounting Line Items Grouping" setting), the system uses the Location ID from the first line item in the group that has a value. If no line item has a mapped Location ID, it falls back to the default location configured on the invoice.

## Klient Invoice : Fixed duplicate Fixed Fee Items Created During Invoice Generation

Fixed an issue where the Batch Invoice Generation process could create duplicate Invoice Fixed Fee Items when processing multiple invoices. The system now tracks processed projects using a unique identifier set to ensure only one Fixed Fee Item is created per project during batch invoice generation.

## 💡Invoice Generation: Configurable Email Notification Options

Added the ability to configure when email notifications are sent after invoice generation. Previously, email notifications were only sent when two or more invoices were generated in a batch operation. Users can now control this behavior with a new Email Notification Option parameter.

**Available Options:**

- **ALWAYS **— Send email notification regardless of how many invoices were generated(including zero)
- **AT_LEAST_ONE **— Send email notification only if one or more invoices were successfully generated
- **AT_LEAST_TWO** — Send email notification only if two or more invoices were generated (default, preserves original behavior)
- **NEVER **— Never send email notifications

This enhancement applies to:

- Single project invoice generation via the Invoice Generation API
- Single account invoice generation via the Invoice Generation API
- Batch invoice generation for multiple projects/accounts

The new option is available as an Invocable Variable (emailNotificationOption) in the GenerateInvoiceAPI class for Flow and Process Builder integrations.

Note: Users who want to receive email notifications for single invoice generation should update their Flows or API calls to use SINGLE or ALWAYS.

## Color Mapping: Status Color Mapping Not Applying When Status Label Changed

Resolved an issue where custom status colors configured in Color Mapping UI would not display in the Planner and Workspace when the status label was modified. The color mapping now uses the API name consistently across all interfaces, ensuring colors persist even when status labels are updated.

## Kanban: Distorted Resource Avatar Display Fix on Kanban Task Cards

Fixed an issue where resource/owner avatar images on Kanban task cards were appearing distorted or misaligned, particularly when additional icons were displayed on the cards (such as checklist or file attachment indicators). The system now displays owner avatars with proper sizing and alignment, featuring a highlighted orange border with a subtle glow effect to clearly identify the task owner. The avatar styling maintains consistent dimensions and positioning across all card views, regardless of the number of icons present on the card.

![Screenshot 2026-01-27 at 12.09.21 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000tH2Tx&d=%2Fa%2FN300000Huedh%2FzlBEq21pNqEqMmcBqUG1zfF1iw3lpKzui_QWTb3zBxQ&asPdf=false)

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
