---
title: "Klient 50.9 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000007vftKAA"
keywords: ""
---

# Klient 50.9 Release Notes

> This release delivers powerful productivity enhancements across workspace management, timesheet handling, and accounting integrations. The new Mass Update functionality in Workspace Grid enables bulk field updates across

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000007vftKAA)*

---

Released on: November 11, 2025

# 💡Workspace: Added Mass Update Fields Functionality to Workspace Grid

Added Mass Update functionality to the Workspace Grid, allowing users to efficiently update supported fields across multiple selected tasks in bulk.

**Key Features:**

- Right-click on column header or row (with one or more tasks selected) to access "Mass Update [Field Name]" option
- Opens modal displaying number of tasks to be updated and an appropriate input field for the data type
- Supported field types: Text (excluding RTA), Date, Number (including % and currency), Boolean, and Picklist (excluding Status)
- Mass Update option appears below Filter option for supported fields only
- Updates are applied to all selected tasks upon confirmation

![Screenshot 2025-11-03 at 2.00.08 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000mvTZY&d=%2Fa%2FN300000F1fA9%2F6zEVVpgsyKCgDkPe5BHpqJiv5BZCxhi.i9D2LnJndqY&asPdf=false)

**Shortcut Legend Updates:**

- Added Mass Update Fields section with keyboard/mouse shortcuts
- **Windows:** Hold Shift/Ctrl + Mouse Click to select multiple tasks & Right-click
- **Mac:** Hold Shift/⌘ + Mouse Click to select multiple tasks & Right-click

# 🚨 QuickBooks : Sync QBO Bills to Klient Expenses

This enhancement extends the QuickBooks Online (QBO) integration to support **Bill-to-Expense synchronization**, allowing organizations to import **Bills from QBO into Klient as Expenses**. Previously, only **Klient Expenses → QBO Bills** were supported. With this update, users can now choose whether to sync from **QBO Purchases** (existing option) or **QBO Bills** (new option), offering greater flexibility for accounting workflows.

- The **Accounting System Bill ID** field in Klient is populated for all synced expenses from QB.
- Approved Expenses in Klient are **not re-posted** to QBO if already linked to a Bill.
- All sync events and failures are logged under the **Integration Logs** tab. Partial syncs (e.g., missing line items or zero amounts) are recorded for review.

**Controlled Syncing of Purchase Records**

- Admins can enable/disable this new pull-based sync through a **Get Expense from Bill **flag.

![Screenshot 2025-10-29 at 2.49.04 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000mXXT1&d=%2Fa%2FN300000EsLCH%2FyH_X2cjhnwbCL1HzjLNwIys54VNLmiCdHRRfJPAbdTM&asPdf=false)

Records can be synced using either:

- The **Klient Utility** – *“Get Vendor Bill Records from QuickBooks”*
- The **“Get QB Bill Record”** button is available on the **Expense List View**.

![Screenshot 2025-10-29 at 2.46.16 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000mXQcq&d=%2Fa%2FN300000EsLDt%2Fk0QIi2NFM5sCUsMlUNK_QM3R2z5JUv2zZiTXbamE7ic&asPdf=false)

If no date is entered, clicking **Run Now** will automatically use a default range from **today** back to the past **six months.🚨Upgrade Consideration: **Select Object Manager → Expense → List View Button Layout → Edit the List View to add the 'Get QB Bill Record' button.

![Screenshot 2025-10-29 at 2.30.04 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000mXbzf&d=%2Fa%2FN300000EsLFV%2FWTWO48nMryn7fqm5qMprl92W1oxP7IQdlTdenPbSGwI&asPdf=false)

# Task Side Panel : UI Enhancement Updates

This release introduces several usability and visual enhancements to the **Task Side Panel**, improving task visibility and consistency across tabs.

**Schedule Tab: **

- All columns in the Schedule Tab are now sortable. Simply click any column header (e.g., Name, Role, Hours, or Availability) to reorder the data. The checkbox column is the only one that cannot be sorted, as it is used only for selecting tasks.![Screenshot 2025-11-19 at 11.27.34 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000oOXPS&d=%2Fa%2FN300000Fdoyn%2F78K29wGYdttA.eM9EvLa1I9Mbb7hO9fdJQLBiqPRDr4&asPdf=false)

**Checklist Counter:**

- Added a visual counter showing the number of **open (non-completed) checklist items** next to the **Checklist** tab.

**Time Counter:**

- The **Time** tab now displays the **total hours logged** (e.g., *“29h”*) next to the tab label.

![Screenshot 2025-10-31 at 1.59.19 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000mlJIF&d=%2Fa%2FN300000ExmDR%2FYmeAjXppys.MDyTCcRVYYT_gW03aW.73Fc3TBwhKEto&asPdf=false)

**Consistent UI Styling:**

- All tabs (**Details, Repeat, Spend, Schedule**) now use the same **label font, color, and alignment** for a unified look.
- Input fields have been repositioned beside their labels for better readability.
- **Scheduling Mode** label and **column headers** (Assigned/Available Resources and Time & Actuals) use a larger, consistent font size.

![Screenshot 2025-11-06 at 2.57.32 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000nEmDS&d=%2Fa%2FN300000FAUaT%2F8S6Z7C93UDmNWn8iSWta29BiEi5l9J.phVzk4x7ABmA&asPdf=false)

# Improve It v50.9

## 💡Sage Intacct Integration : Configurable Invoice Line Items Ordering

This release adds the ability to control the order of **Invoice Line Items** sent to Sage Intacct. We now apply an `ORDER BY` when querying line items, driven by a new customer-configurable setting on **Krow__Intacct_Integration__c**: **Invoice Line Items Order** (`Krow__Invoice_Line_Items_Order__c`, Text, 255). Admins can enter the **API name** of any **Number** or **Text** field on the Invoice Line Item object to determine the sort sequence used for Sage Intacct **Order Entry Sales Invoices**. If left blank, the integration preserves prior/default ordering.

## Global Workspace: Added Support for Displaying Project Owner in Global Workspace

Added support to display the Project Owner field in the global workspace. When the Project Owner field is included in the fieldset, it will now be available in the "Other Project columns" list, allowing users to add it to the workspace interface.

![Screenshot 2025-11-04 at 1.42.11 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000n23K9&d=%2Fa%2FN300000F4hKH%2FgknnMKyDK_B1ulmGMJN3.C0CZgjGvxS7fy2v.QFMIOY&asPdf=false)

## Invoice PDF : Custom Label Added for Invoice Field

Added a **custom label** for fields on the **Invoice** object to support multi-language functionality. This enhancement allows customers to **view invoice PDF details in their preferred language. **

## Resource Utilization : Deprecation of Total Hours Utilization Field and Update to Utilization % Formula

- **Total Hours Utilization** (`Krow__Total_Hours_Utilization__c`) has been **deprecated** to eliminate redundancy and improve calculation accuracy.
- The** Utilization %** field formula has been updated to include an enhanced calculation formula. The new formula logic ensures accurate utilization results by incorporating validation checks that prevent divide-by-zero and blank value errors. Specifically, it now evaluates whether key fields, such as *Work Week Hours* and *Target Utilization,* are blank or zero before performing any calculations. If these conditions are met, the formula safely returns a value of zero instead of producing an error.

This change improves system reliability and reporting consistency for utilization metrics.

## 🚨 Project Workspace : Public Project Workspace – Read-Only External Access

In this release, a new **Public Project Workspace** field has been added to the **Project** object, allowing users to share a **read-only view** of the Project Workspace with external stakeholders such as customers or partners. This enhancement provides a secure and user-friendly way to grant visibility into project progress without exposing editable project data.

The **Public Project Workspace** field is a **hyperlink**, similar to the existing *Project Status Report* link. When clicked, it opens the **Project Workspace** in a **new tab** in **read-only mode**, using the existing **workspace fieldset** to display columns visible to guest users.

![Screenshot 2025-11-04 at 2.40.32 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000n1vfy&d=%2Fa%2FN300000F4jM5%2FYRCW22P4kBHH_4Vxoxmdqv2xxIZps09GNoXbnxV_Zqs&asPdf=false)

- If a **Public Project Preset **field in **Project** is defined, the workspace uses that preset layout.
- If no preset is defined, the **standard workspace view** is displayed by default.

![Screenshot 2025-10-29 at 10.23.04 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000n2CFN&d=%2Fa%2FN300000F4jNh%2FUxqvLvR.aK54Ht5dqUbc4tegAgr48V9AKLK2zZ6fnZY&asPdf=false)

**🚨Upgrade Consideration :**

Add Site URL in **Custom Settings --> Project setting --> Site URL**

![download (7).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000n2CGz&d=%2Fa%2FN300000F4jPJ%2FVtdPBxMjyAZU5paPt5ZBpQ_w2RsD9g16FzTdZ42643I&asPdf=false)

## My Timesheet – Smart Auto-Scroll to Earliest Event of the Week

The My Timesheet calendar now automatically scrolls to the start time of the **earliest event** in the visible week to help you land where work begins. When viewing **Today**, if no events exist for the current day, the calendar locates the earliest event **any day this week** and scrolls to its start time; if you navigate to **Previous** or **Next Week**, the same logic applies for that selected week.

## Resource Planner : Coach Mark for Preset Creation

A new coach mark has been introduced to guide users in creating their **first preset** within the Resource Planner. When no preset has been saved, a tooltip will appear prompting the user to create one, ensuring they’re aware of this feature and its benefits. The coach mark includes a direct link to the Preset help article for further guidance. Once a user creates a preset, the coach mark will automatically be hidden to prevent unnecessary repetition.

![Screenshot 2025-11-06 143040.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000nEphZ&d=%2Fa%2FN300000FAUCH%2FsDcyZg1G05u1d.bLjHFluESWV63EAmfTHfQputqbbZw&asPdf=false)

## 💡My Deadline: Added Preset Functionality to My Deadline Page

Added preset functionality to the My Deadline page, allowing users to save and manage custom views. Presets now save filter settings and section expand/collapse states, enabling users to quickly switch between their preferred My Deadline layouts.

![Screenshot 2025-11-01 at 3.16.58 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000mrWau&d=%2Fa%2FN300000EzrvP%2FRGCBK3PvdxxQnXY11S5fnc1QpMlhWTutg8Ot.rbECgM&asPdf=false)

**🚨 Upgrade Consideration:** Existing customers must manually add the "My Deadline" value to the Type field (Krow__Type__c) in Klient Presets (Krow__Klient_Presets__c) to enable this feature.

## Project Status Report: Adaptive Section Layout for Project Status PDF Report

The Project Status PDF report now intelligently adapts section layouts based on fieldset configuration and content type across multiple sections. This improvement provides better readability and preserves formatting for specific field types.

**What's New**

The Tasks, Milestone Tasks, Issues, and Risks sections in the Project Status PDF report will now display in a table format when the respective fieldset contains seven or fewer fields and no Rich Text Area (RTA) fields are present. When either condition is not met—if there are more than seven fields or if an RTA field is included in the fieldset—these sections will display in non-tabular format to accommodate complex content and formatting.

The table format is applied exclusively to the PDF report and does not affect the Visualforce page display, ensuring the PDF is optimized for printing while maintaining the standard view in the application.

![Screenshot 2025-11-03 at 3.32.35 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000mvjkj&d=%2Fa%2FN300000F1hdN%2FqwT0jxGNFBDTAh2G_JEr9JXGlcmRn0iKIKuSiB0YtwQ&asPdf=false)

﻿![Screenshot 2025-11-03 at 3.35.36 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000mvjmL&d=%2Fa%2FN300000F1hez%2FPXLhPtkB6WwKMidQ26xrnmc_..ZcUJGlellxVWL0yf0&asPdf=false)

## 🔥💡Timesheet – Automatic Split Across Month Boundary with Seamless Entry

When a timesheet week spans two calendar months, the system now automatically splits the **timesheet master** into two linked records (one per month) while keeping a **single, continuous row** for user entry. Users can enter hours across the entire week in the same row; on **save** or **reload**, the row is rendered as month-aware: cells belonging to the active month remain editable and populated, and cells that fall in the other month are **greyed out** to indicate they’re displayed for context only. All **timesheet details** are associated with the correct master based on each entry’s date, ensuring accurate periodization for approvals, billing, and reporting without changing the day-to-day data entry experience. This update improves compliance and reporting integrity across the month-end while preserving a smooth, unified workflow for end users.

## Project Import Wizard: Completed and Archived Project Support

Users can now view and select from complete and archived projects within the Project Import Wizard. This enhancement removes previous filtering restrictions and allows teams to import historical project data when needed for analysis, reporting, or project cloning purposes.

![Screenshot 2025-11-03 at 2.08.18 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000mve3V&d=%2Fa%2FN300000F1fQH%2FlokAfQOfLt8Ff9lg24hfoG7PcLZifi9SjPbOvdCcheA&asPdf=false)

# Operation Fix It v50.9

## Project Resource : Restriction on Deleting Project Resource Records with Related Data

New safeguards have been added to prevent accidental deletion of **Project Resource** records that are linked to other project or time-related data. Previously, users could delete a project resource even if it was associated with active records such as Timesheets, Project Assignments, Tasks, Expenses, or Time Off requests.

With this enhancement, any attempt to delete a Project Resource that has related records will now be **blocked**, and the system will display a clear message listing all associated dependencies. The message indicates the number of related items found (e.g., timesheets, expenses, time-off requests, and project or task assignments).

This validation runs when a Project Resource is deleted from the record’s Delete button in Salesforce Classic and from the **Onboarding Wizard**. In Lightning Experience, the standard Delete action is used.

## Klient Tasks : Now Support Queue-Owned Projects (Error Prevention in Task Trigger)

Improved task creation and updates for projects owned by a **Queue**. Previously, attempting to add or modify a Klient Task under a queue-owned project could raise an error from the task trigger. The logic has been enhanced to **detect queue ownership and skip automatic user assignment** in those cases, preventing the error while allowing the Task to be created/updated successfully.

## Invoice: Permission Update to enable Klient Users to Post Invoices to QuickBooks

The **Klient User** permission set group has been updated to include the necessary **Read access** on the **QB Integration Details** object. This change resolves an issue where users with the Klient User permission set could generate invoices but were unable to post them to **QuickBooks Online (QBO)** due to insufficient access rights.

## Workspace: Added Right-Click Column Filtering Support for Owner and Task Assignment Owner Fields

Added filtering support for REFERENCE type fields, including Owner and Task Assignment Owner. Users can now apply filters to these fields using the right-click column menu, in addition to the existing sorting capability.

![Screenshot 2025-10-31 at 2.35.05 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Cx9B&feoid=00N1P00000A2Spm&refid=0EMN300000Vcxur)

## Project Status Report: Missing Tasks with Completion Date This Week

Updated Project Status Report logic to include tasks with a completion date in the current week. "This Week's Tasks" now displays tasks where either the due date or completion date falls within the current week.

## Kanban: Checklist Icon Opening Time Tab Instead of Checklist Tab

Fixed an issue in Kanban where clicking the checklist button on a task would open the Time tab instead of the Checklist tab. The checklist button now correctly opens the task side panel to the Checklist tab, even when the "Default Side Task Panel to Time Tab" user configuration setting is enabled.

## Timesheet Approval : Fixed Mass Timesheet Updates/Approvals Error in Timesheet Split

Resolved an issue where mass updates or approvals of timesheets could fail with an error in `Krow.TimesheetTrigger` / `Krow.TimesheetSplitTrigger` (null reference while linking Task Assignments to Timesheet Splits). The update introduces null-safety checks, validates related records before linking, and skips/defers link operations when prerequisite data is missing, preventing the “CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY / NullPointerException” seen during bulk actions. With this fix, users can complete **Mass Approve Timesheet** operations.

## Invoice PDF : Fixed Issue where Invoice PDF Shows Broken Logo

This update fixes an issue where the **Invoice PDF** displayed a **broken image icon** in place of the company logo when the **Organization field** on the invoice was empty or the linked organization had **no logo** uploaded.

## Kanban: Hide Empty Columns Setting on Kanban Now Saves to Preset

Updated Kanban functionality so the "Hide Empty Columns" setting is now saved as part of the preset configuration for all field types except lookup fields. Users can configure this setting and it will persist when switching between presets or reloading the page.

## Generate Missing Timesheet Notification : Improved Email Handling for Missing or Invalid Template IDs

This update enhances the system’s email delivery logic to handle scenarios where an **incorrect or missing Email Template ID** is configured in **Custom Settings**. Previously, if the template ID was invalid or inaccessible.

With this fix:

- If the specified **Email Template ID** is **missing or incorrect**, the system now **automatically defaults to the standard email template** to ensure the message is still sent.
- If the email cannot be sent due to other issues—such as **user access restrictions**, **missing permissions**, or **folder access errors**—the system will **not display a false success message**. Instead, it will **show an accurate and descriptive error message**, helping users or admins identify and correct the issue quickly.

## Missing Timesheet Notification : Update – Label and Help Text for

The custom setting for the **Missing Timesheet Notification** has been updated for clarity.

- **Label changed** from *“Missing Timesheet Org-Wide Email Sender”* to *“Missing Timesheet Summary Recipient.”*
- **Help text updated** to correctly describe that this field specifies the **recipient** of the summary email sent after running the Missing Timesheet Notification.

This update makes the field’s purpose clearer and prevents configuration confusion.

## Proposal: Added Project Assignment Support for Fixed Fee Projects

Added support for Project Assignments in fixed fee projects alongside Milestone tasks and Project Billing Lines when importing into Proposal. For fixed fee projects, Budgeted Cost on the Proposal is derived from Project Assignment Cost Amount, while Expected Revenue is calculated from Milestone and Project Billing Line amounts, providing greater flexibility in proposal assembly.

![Screenshot 2025-11-03 at 3.57.14 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Cx9B&feoid=00N1P00000A2Spm&refid=0EMN300000VgxHy)

## Update Legacy Force.com URLs Before Salesforce Spring ’26

Salesforce has begun retiring **legacy force.com URLs** with the **Winter ’26 release**. Customers accessing Experience Cloud sites through **klient.force.com** are affected, as automatic redirects to the new domain are no longer supported. Beginning with **Spring ’26 (February 2026)**, legacy redirects will be permanently disabled.

To ensure continued access, all references is updated to the new site URL:

- **Old URL:** klient.force.com
- **New URL:** [https://krowsoftware.my.site.com/customer/s/login/](https://krowsoftware.my.site.com/customer/s/login/)

**Temporary Workaround (Until Spring ’26):**

Admins can temporarily restore site access by navigating to **Setup → My Domain → Redirections** and selecting:

- *Redirect legacy (non-enhanced) My Domain hostnames*
- *Maintain legacy redirections during the Winter ’26 upgrade*

⚠️ This workaround will only function until **Spring ’26**, after which Salesforce will permanently disable legacy URL redirection.

## My Timesheet: Project/Task Row Duplication on My Timesheet When Comments Mode is Enabled

Fixed an issue on the My Timesheet page where project and task rows were duplicated when Comments Mode was toggled ON. Rows now display correctly without duplication when switching to Comments Mode.

## Resource Planner : Fixed “Hide Empty Rows” Behavior

Resolved an issue where the **“Hide Empty Rows”** toggle in the **Scheduled View** displayed incorrect results when Project Assignments and Task Assignments were unsynced. The filter now correctly relies on **Task Assignments (TAs)**, ensuring accurate row visibility and total scheduled hours in the Resource Planner.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
