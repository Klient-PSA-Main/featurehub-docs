---
title: "Klient 49 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002R0vKAE"
keywords: ""
---

# Klient 49 Release Notes

> We are proud to present Klient v49, the very first release of 2024! In this new version, we improved the consistency of Project Assignments and Task Assignments, added an easy way to delete Klient Tasks from the Workspac

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002R0vKAE)*

---

Released on: 22 February 2024

# Alignment of Project Assignments and Task Assignments

Benefit from more consistency across your assignments! We made the following improvements to the behaviour of Project Assignments and Task Assignments so that their data stays aligned when updates are made:

- The **Update Rate Card On Project** utility now automatically updates the Role on Task Assignments when there is a change on the Project Assignment, including in cases where a Project Resource has multiple roles within the same Klient Project.
- Task Assignment and Resource Request records are now automatically **deleted** when the corresponding Project Assignment is deleted.

To learn more, read [Project Assignment](https://krowsoftware.my.site.com/customer/s/article/Project-Assignment-Object) and [Task Assignment](https://krowsoftware.my.site.com/customer/s/article/Task-Assignment-Object).

# Delete Task from Workspace Right-Click Menu

You can now easily delete Klient Tasks using the new right-click menu option in the **Project and Global Workspace**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000005m7ve&d=%2Fa%2FN30000005BcL%2FEm.WIV7PPAARytyaQFbSfvc9Ycbd3Ragk540jKdzcSs&asPdf=false)

***Note: A task cannot be deleted once a resource has logged time against it.*

# Task Hours and Health Indicators

You can now view the state of your tasks at a glance thanks to the new **hours and health indicators**!

We added fields to the **Klient Task** object that allow you to display color-coded indicators for the status of your tasks. You can then add those indicators to your favorite Klient interfaces, such as the Workspace or Kanban, so that you instantly know which tasks need your attention.

The following fields are now available:

- **Hours Status (Act vs Est):** A picklist field where you can select a color (Green, Amber or Red) that represents the status of hours for this task.
- **Hours Status (Act vs Est) Indicator:** An indicator of the color selected in the **Hours Status (Act vs Est)** field.
- **Task Health:** A picklist field where you can select a color (Green, Amber or Red) that represents the overall health status of this task.
- **Task Health Indicator:** An indicator of the color selected in the **Task Health** field.

You can get full details about these new fields in our [Klient Task Field Dictionary](https://krowsoftware.my.site.com/customer/s/article/Klient-Task-Object#KPeACAxVKP9).

# Operation Fix It - v49

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Missing Timesheets Process Utility Messaging - C00007880

We edited the help text and messaging for the **Missing Timesheets Process** utility so that it properly reflects the operations performed when the utility runs.

The new help text reads as follows:

*This process will create missing timesheet entries for the current or previous week if any Project Resource does not have a Timesheet record. If it runs during the weekend, process the current week. If it runs during a weekday, process the previous week.﻿*

## Optimized Sync Schedule Process - C00008821

To avoid query overload issues, we made some coding improvements to the process behind the **Sync Schedules** button on the Klient Project record page and the **Sync project schedules from task schedules** utility. These features are now able to support long-term projects with a large number of Project Assignments, as expected.

## Account Code for Reimbursable Expenses in Xero - C00009971

When syncing Expenses with your Xero account, you can now specify a different **Account Code** for expenses marked as **Reimbursable**. Simply enter the Account Code in the new **Reimbursable Account Code** field to the **Expense Type** object and it will be automatically used for reimbursable expenses lines of this type.

***Note: A system administrator must add the Reimbursable Account Code field to the Expense Type page layout before it is visible in your environment. *[*Click here*](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout)* for detailed instructions.*

Read [Xero Integration Overview](https://krowsoftware.my.site.com/customer/s/article/Xero-Integration-Overview) for more information about syncing Klient Data with Xero.

## Assignee Avatars in Workspace Export File - C00010310

Avatars from the **Assignee** column now display properly in the file generated when **exporting the Workspace** to PDF or PNG format.

## WBS Order in Quick Time Entry and Mobile Timesheet - C00010341

Klient Tasks in the **Quick Time Entry** and **Mobile Timesheet** picklists are now ordered according to the Work Breakdown Structure (WBS) instead of alphabetically.

***Note: Tasks will display in alphabetical order on Mobile Timesheet picklists if the Klient Configuration custom setting Show Project/Task as Picklist on Mobile is enabled.*

## Deprecated Lag Days Field on Klient Task - C00010421

The **Klient Task** field **Lag Days** has now been deprecated, as it is no longer used by any current features of the Klient platform.

We also deprecated the **Update Task Link Lag Days** utility, as well as the following fields of the related **Baseline Task** object:

- Lag Days
- Predecessor
- Total Minutes
- Total Task Time Hours

***Note: A system administrator can safely remove these unused fields from page layouts. *[*Click here*](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout)* for detailed instructions.*

## Hours Distribution with Fixed Effort Scheduling Mode - C00010448

**Estimated Hours** are now correctly redistributed among remaining resources when you delete an assignment on a Klient Task that uses the **Fixed Effort** scheduling mode.

## Dates Displayed as per User Locale on Timesheet Approval UI - C00010449

To improve consistency across the platform, **date fields** in the Timesheet Approval interface are now showing in the User's locale format.

## Create Time Off on Holidays - C00010583

It is now possible to create a **Time Off** on the same day as a **Holiday Date**. This was designed, among other purposes, to let resources complement a partial Holiday Date with their own Time Off.

If no duration is specified in the **Hours** field of the Time Off, the hours will be calculated as the difference between the **Work Schedule hours** and the **Holiday hours**.

Read [Request Time Off](https://krowsoftware.my.site.com/customer/s/article/Request-Time-Off) for more information.

## Update TAS Component for New Project Resource on My Timesheets - C00010621

When you select a different Project Resource on **My Timesheets**, the **TAS Component** now updates properly with the new resource's data.

## Calendar Event Created for One-Day Time Off - C00010662

**Calendar Events** now get automatically created for **approved Time Offs** with a 1-day duration when the **Klient User Configuration** custom setting **Create Event from Time-Off** is enabled.

## Fixed QuickBooks Integration Payments Sync Error - C00010685

We fixed a bug that prevented Klient users from syncing payments from a linked QuickBooks account in some cases where the **Accounting Company ID** is defined at the Organization level.

## Deprecated Enable Task Status Updates Only Custom Setting - C00010688

The **Klient User Configuration** custom setting **Enable Task Status Updates Only** has been deprecated.

## Include Timesheet Users Only in My Timesheets Resource Picklist - C00010714

Only Project Resources for which the **Timesheet User** field is checked are now displaying in the **Resource Picklist** on **Timesheet Approval**.

***Pro Tip: Uncheck the Timesheet User field on Placeholder resources to remove unnecessary resources from the picklist.*

## Global Kanban Custom Filters Using Archived Field - C00010715

We fixed an issue that was preventing cards from displaying properly in the **Global Kanban** when custom filters were configured with the Klient Project field **Archived**. This field can now be used as expected to display tasks from archived projects.

## Advisory Bar on Project Assignment and Task Assignment Pages - C00010720

We added links to relevant help articles in the **Advisory Bar** on the page layouts of **Project Assignments** and **Task Assignments**, so that you can easily find the most useful information without leaving the page.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000005zOVl&d=%2Fa%2FN30000005W8v%2FxzqvOv2xZiqutD2p_jLMZHXNRVYf8MhjULM1M3G5Ou8&asPdf=false)

Read [Configure the Advisory Bar](https://krowsoftware.my.site.com/customer/s/article/Configure-the-Advisory-Bar) for detailed instructions on how to add the Advisory Bar to Klient page layouts.

## Picklist Value Names on Klient Project Creation Page - C00010761

We fixed a bug that caused some picklist values to display under their **API Name** on the Klient Project creation page when the **Klient Configuration** custom setting **Enable Project Records Types** is checked. All picklist values now display under their **Label Name** as expected.

## Filter By Project List Sorted Alphabetically in Global Kanban - C00010797

When a user selects **By Project** in the **Project Filter** menu of the **Global Kanban**, the list of available projects is now sorted alphabetically to improve clarity.

![2024-02-09_15-40-09.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000005zeJ6&d=%2Fa%2FN30000005WVV%2FScOdcO7sfNcDcoxsS98y2cXXLCZ8LtcL1w5coO9O4hM&asPdf=false)

## Null Values in Resource Planner Tooltip - C00010814

Following the improvements made to [**Resource Planner Tooltips**](https://krowsoftware.my.site.com/customer/s/release-notes?c__navigationid=613048347a30303030314f49453732454148) in release 48.10, we added a fix to make sure that selected fields always display in the tooltip, including those with no specified value.

## New Workspace Read-Only Mode - C00010823

The new version of the **Workspace**, released in Klient v48.9, is now available in **Read-Only** mode, as was also possible in the legacy Workspace.

To use this mode, check the **Klient User Configuration** custom setting **Enable Read Only Mode Gantt** for the desired Organization, user profile or specific User.

## Assign Hours for a New Month in the Resource Planner - C00010827

We found an issue on the **Resource Planner** where **Project Assignment Schedules** are not created properly when a Project Assignment is created for a month that ends with a partial week, and additional hours are manually assigned to the next month's days within the partial week. The issue has been fixed, and the next month's hours are now scheduled as expected.

## Images Included in Print Expense PDF - C00010846

When using the **Print Expense** button to generate a PDF version of an Expense record, **image files** attached to related Expense Lines now also appear in the PDF.

## Assign Team with Inactive Team Lead - C00010882

It is now possible to assign a Team to a Klient Task when the designated **Team Lead** is an **Inactive Project Resource**. This can be done from the **Project Workspace** or the **Project Kanban**.

***Note: If you assign a Klient Task to a Team whose lead is inactive, the resource who has been on the team the longest will be set as Task Owner.*

## Project Resource Field Now Mandatory on Project Resource Team Object - C00010899

When creating a **Project Resource Team** record in order to add a resource to a team, the **Project Resource** field is now mandatory, to ensure that the new record is linked to an existing Project Resource.

***Note: If you are upgrading from an earlier Klient version, a system administrator should update the Project Resource Team record page layouts to mark the Project Resource field required. *[*Click here*](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout#EditingFieldProperties)* for detailed instructions.*

## Removed Back Button from Workspace on Community - C00010922

To prevent errors and redirecting issues, we removed the **Back to Project** button from the Workspace component that can be dropped on Lightning pages and Experience Site pages (communities).

## Resource Request Fields Now Required on Page Layout - C00010966

To help resolve potential issues when loading the **Search Resources** interface, we made the three following fields of the **Resource Request** object required at the page layout level:

- Klient Project
- Project Assignment
- Status

***Note: If you are upgrading from an earlier Klient version, a system administrator will need to manually mark those fields as Required on the Resource Request page layout. *[*Click here*](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout#EditingFieldProperties)* for detailed instructions.*

## Default Scale in Workspace for First-Time Use

When a user loads the **Workspace** for the first time and has no defined preset, the **Default scale** is now used instead of the Monthly scale.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000005yqc5&d=%2Fa%2FN30000005VO9%2FdowScl4WEa6zCnL9cfSpDs7Dp00Fir4gETWIVXvjRBg&asPdf=false)

## Revert Number Fields to Null State in Workspace

When erasing the existing value from a number field directly in the **Workspace Grid**, the field now reverts to a null (blank) value instead of zero.

## Invoice PDF API Now Uses New Template

The **GenerateInvoicePDF API** now uses the newest version of the Invoice PDF, which has been available as of **Klient v48.8**.

For more information, read [Generate Invoice PDF API](https://krowsoftware.my.site.com/customer/s/article/Generate-Invoice-PDF-API).

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
