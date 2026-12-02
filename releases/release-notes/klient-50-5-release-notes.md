---
title: "Klient 50.5 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2025-07-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000006gkXKAQ"
keywords: ""
---

# Klient 50.5 Release Notes

> This release delivers powerful enhancements focused on automation, localization, and user experience. Tasks now auto-schedule based on updates to their dependent tasks, streamlining project workflows. Currency fields now

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000006gkXKAQ)*

---

Released on: July 8, 2025

# 🔥💡Rescheduling Linked Tasks Automatically - C - 00012830

Klient introduces support for triggering the **"Reschedule Task"** functionality, enabling automated updates of dependent task dates. Previously, linked tasks would not automatically adjust their dates when a parent task was modified unless users manually clicked the "Reschedule Tasks" button in the Workspace. This enhancement addresses a key customer expectation: that changes to task dates, whether through direct record updates or in the Workspace grid.

# 💡Workspace: Locale, Currency-Based Formatting Support for Number, Date & Currency Fields on Grid & Assignment UI - C- 00007472

To improve readability and align with Salesforce user preferences, the Workspace module now supports locale-based formatting for Currency and Date fields across Gantt, Grids, and the Assignment view.

### Key Enhancements:

- Currency Fields:

  - Numbers now reflect the user's locale (e.g., comma as a decimal delimiter in Dutch locale).
  - Single-currency orgs: Currency symbol is based on the corporate currency.
  - Multi-currency orgs: Currency symbol is fetched from the record level (e.g., Project, Task, Task Assignment).

- Date Fields:

  - All date-type fields now follow the user's locale format in all supported views.

![Screenshot 2025-07-07 at 12.23.12 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fw3qj&d=%2Fa%2FN300000BKvjl%2Fv8UpSzP3sJ4vKImXUrPJs0m9LhJ7WQFGm1XU0OaaDo4&asPdf=false)

﻿![Screenshot 2025-07-07 at 12.23.31 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fw3sL&d=%2Fa%2FN300000BKvlN%2F0rIe2sNo0BU2CYphaL4ZssvZC4TXmcZpb946uNfxw4M&asPdf=false)

This update brings consistency with Salesforce standard behavior and enhances user experience for international teams using localized formats.

# My Timesheet: Enhanced Keyboard Navigation

Improved keyboard navigation and accessibility across the My Timesheet interface to streamline timesheet entry without a mouse. Enhancements include:

- Full support for Tab and Shift+Tab navigation across all input fields, including the comments bubble and delete icon.
- Enter key now opens the comments popup with focus ready for input, activates buttons, and toggles settings.
- In Project & Task combo input:

  - Down arrow now allows navigating the task dropdown list.
  - Tab properly exits the field and moves to the next cell, avoiding focus loss.

These updates enable a more efficient, accessible, and user-friendly timesheet experience for keyboard users.

# Resource Planner: New Availability View Color Mapping with Configurable Ranges

Added support for color mapping in the Availability View of the Resource Planner summary row. A new section titled "Resource Planner Summary Row Colors (Availability view)" is now available under Color Mapping settings.

By default, the following color rules are applied:

- Green for availability ≤ 0 (Low Availability)
- Orange for availability = 50 (Some Availability)
- Red for availability > 50 (High Availability)

![Screenshot 2025-07-01 at 2.52.57 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fSaIn&d=%2Fa%2FN300000B9hgv%2F7RX7G78d6ebv5y4jaANR6gWIyLVIG5QP5oEGa7C_0kk&asPdf=false)

﻿![Screenshot 2025-07-01 at 2.59.03 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fSXw4&d=%2Fa%2FN300000B9hiX%2FD_TEtefPATh.echgG7xHRoSnrSud_IXnfIU8jllnaUQ&asPdf=false)

Users can configure these thresholds and colors via the settings dropdown in the Resource Planner. Changes are immediately reflected in the Availability view, allowing better visual insights into resource availability.

# 🚨💡Quickbooks: Sync Purchase Records

- Klient now supports syncing QuickBooks Purchase records into Klient as Expense records, allowing for improved alignment between external accounting data and internal project financials. When a new Purchase record is created in QuickBooks, the sync process will automatically create, update, or delete a corresponding Expense in Klient.
- A new custom setting, **“Get Expense from Purchase”**, has been added in the QuickBooks integration settings to enable or disable this sync (default = **false**). Each Purchase Line Item in QuickBooks is mapped to an Expense Line Item in Klient, with key fields like **Amount**, **Billable status**, **Expense Type**, and **Expense Date** being captured and translated according to defined mappings. The QuickBooks **AccountRef** is linked to the **Vendor** field in Klient. Existing Purchase records in Klient will be updated instead of duplicated.
- In parallel, the integration now captures the **LinkedTxn.TxnId** returned by QuickBooks when syncing expenses. This ID will be stored in Klient Expense Line item (Accounting System Txn Id) for future use during invoice creation, ensuring that previously recorded Bills are correctly referenced in QuickBooks without duplicating line items. This applies to billable expense lines.

This update not only increases automation and reduces data discrepancies between platforms but also improves financial traceability across the expense and invoicing lifecycle.

**🚨 Upgrade Consideration:Step 1: Create a Site in Salesforce :**

1. In Salesforce, navigate to **Setup > Sites and Domains** >** Sites**.
2. On the **Sites** page, click **New.**
3. Enter **Site Label, Site Name**, and **Site Contact.**
4. In Site’s detail page, populate :-

  1. **Active**: true
  2. **Default Web Address**: your domain name plus path(**path :** "**/quickbooksPurchase")**(Example:[https://YourSiteDomain/quickbooksPurchase](https://YourSiteDomain/quickbooksPurchase))

5. Enter **Active Site Home Page **as **QBIntegration_new**
6. Click on Save.

**Step 2: Set Guest User Permissions :**

1. In your Site’s detail, click the **Public Access Settings** button.
2. On the Public Access Settings page, click on assigned users.
3. In the Profile’s detail, click on **Full Name** of the guest user to open its User record.
4. Assign **Klient Guest User** Permission Set to the User.
5. Click on Save.

**Step 3: In QuickBooks, we have to configure webhooks for setting up the connection :**

1. In your QuickBooks account, Create or select your app in the [Intuit Developer Dashboard](https://developer.intuit.com/).
2. Go to **Development Settings **or** Production Settings** based on the QuickBooks environment you want to use.
3. Under **Keys & Credentials**, find the **Webhooks** section.
4. Under Endpoint URL, enter the URL (Example: [https://YourSiteURL/quickbooksPurchase/services/apexrest/namespace/quickbooks](https://YourSiteURL/quickbooksPurchase/services/apexrest/namespace/quickbooks)).
5. Select the Events you want to subscribe to. Here, we will select Purchase having operations(Create, Update and Delete) and Click on Save.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000gGUGT&d=%2Fa%2FN300000BUpJh%2FMC9uppms5ZCc1EGTC.9w0_xYx52dQyTRl_wWcO29soo&asPdf=false)**Note :**

The app you created offers two types of settings:

- **Development Settings** apply to your Sandbox environment.
- **Production Settings** apply to your live QuickBooks environment.

System administrators will need to add the following fields to their respective page layouts within their orgs.

- Field Accounting_System_Purchase_Id__c to Expense Object page layout
- Field Accounting_System_Purchase_Line_Id__c to Expense Line Object page layout
- Field Accounting_System_Txn_Id__c to Expense Line Object page layout
- Field Accounting_System_Expense_Type_Id__c to Expense Type Object page layout

# 🚨💡Survey : Emoji-Based Embedded Survey Questions - C - 00013070

A new emoji-based survey question type has been introduced for embedded survey emails, expanding beyond the previously supported NPS and CSAT formats. Users can now include emojis such as 😊, 😑, and 😒 to represent sentiment scales ranging from very good to very bad. These emojis appear without labels to maintain a clean layout, with descriptive text shown on hover. When a recipient selects an emoji, their response is immediately recorded in the Test Response field. This enhancement offers a more engaging and intuitive way to collect feedback directly from email, improving response quality and user experience.

﻿![Screenshot 2025-07-09 at 1.49.24 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000g9kGN&d=%2Fa%2FN300000BRJrR%2FHSKxnmX8u7rLmXr0zQaAv7kg.nGuk2J3qNMN_FHteWw&asPdf=false)

**🚨 Upgrade Consideration:**

To use this feature, add the "Emoji" picklist value to Krow__Question_Type__c field on the Survey Question object.

# Improve It v50.5

## 💡Timesheet Sharing: Auto Re-share with New Project Owner or Resource Manager on User Change -C- 00012568

Enhanced timesheet sharing logic to ensure visibility for updated project stakeholders. When the project owner or resource manager is changed, timesheets are now automatically re-shared based on the custom settings:

- If "Share Timesheet with Project Manager" is enabled, timesheet shares will be updated to include the new project owner.
- The "Recalculate Sharing" button now also respects this custom setting, ensuring that the correct users have access to submitted or approved timesheets after any role change.

This improvement ensures accurate and consistent timesheet visibility as project roles evolve.

## 🔥💡My Timesheet: Auto-Submission for Full Week Time Off or Holiday Coverage -C- 00012681

Timesheets will now be automatically submitted when a user has a full week of approved time off or a combination of time off and holidays that equals their total scheduled work hours (e.g., 40 hours). In such cases, manual submission of Timesheet is no longer required.

## 🚨💡Missing Timesheet: Support for Custom Lightning Email Templates in Timesheet Notifications - C - 00012823

This enhancement introduces support for using **custom Lightning email templates** for Timesheet Notification emails, replacing the previously hardcoded email content that could not be modified. This change allows organizations to personalize their reminders with branded content and tailored messaging.

Admins can now configure the following email template:

- Incomplete Timesheet Notification - Template to send email to resources who have submitted partial timesheets
- Missing Timesheet Notification - Template to send email to resources who have not submitted timesheets
- Missing Timesheet Notification To Sender - Template to send email to Missing Timesheet notification sender

By enabling templated email support, this update provides flexibility for HR and operations teams to align notifications with organizational tone, visual identity, and internal compliance messaging, eliminating the need for code changes to adjust email content.

![Screenshot 2025-07-14 at 3.18.35 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000gWOyJ&d=%2Fa%2FN300000Bb0p7%2FEWU1.bCvCaJRw.AilhtWrsRMiI6ll9UjacH_7ZrX6go&asPdf=false)

**🚨 Upgrade Consideration:**

- To use this feature, navigate to Quick Find and search for Lightning Email Templates, enable Folders and Enhanced Sharing.

![Screenshot 2025-07-10 at 3.09.50 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000gGK2c&d=%2Fa%2FN300000BUq2r%2FMh7RBhdA1.k2SLTsWeLDhfbHMMeKtprD.ExwHjSmgXM&asPdf=false)

- From the App Launcher, go to **Email Templates** and open the **All Folders** view. Locate the **KlientPSA** folder, then share it with the appropriate users who should receive or send timesheet missing notifications.

![Screenshot 2025-07-10 at 3.12.49 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000gFtos&d=%2Fa%2FN300000BUq4T%2FZM8wvtNTQUrX8onaC48n8_dkaF7vkUs3P5I9E7KeNDI&asPdf=false)

## Workspace: Toggle to Hide Dependency Lines in Timeline

A new toggle option "Hide Dependencies" has been added to all Workspace views with Timeline. When enabled, this option hides the dependency lines between tasks, offering a cleaner visual layout. The toggle is OFF by default and can be saved as part of a Preset, allowing users to personalize their Timeline view based on preference.

![Screenshot 2025-06-21 at 7.41.36 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ef1kK&d=%2Fa%2FN300000Ar8eP%2FQmHnnL2IZf8ikY39t7_bzJCg7_Pqhwy3ZPYwsnsDCro&asPdf=false)

## 💡Project Forecast : Public API for Forecasting with Flow-Compatible Parameters - C - 00012680

A new public API method has been introduced to enable asynchronous project forecasting with parameter support, offering the same capabilities as the Klient Utilities forecast batch. This allows users to trigger forecasting from Flows by passing parameters such as `projectId` (single or multiple), `startDate and` `endDate.` The API runs in the background without returning results to the caller, providing a flexible and scalable solution for automated forecast generation across projects.

## Workspace: Updated “+” Icon Behavior to Create Sibling Tasks at Task Level

The behavior of the “+” icon in the Workspace Grid has been updated for improved task management. When clicked at the task level, the icon will now create a sibling task instead of a child task, aligning its behavior with the Shift + Enter shortcut. This change streamlines task creation at the same hierarchy level. The existing behavior remains unchanged at the project level, where the “+” icon will continue to create a child task.

## Prepayments: Create Prepayments via Flow Using New Invocable Action

Introduced a new invocable Apex action called CreatePrepayment, allowing users to create prepayments directly from Salesforce Flow. This action supports the following editable input parameters:

- Project ID (Record ID)
- Expected Revenue (Currency)
- Prepayment % (Percentage)
- Prepayment $ (Currency)
- % Applied to Each Invoice (Percentage)

Upon successful validation, a Prepayment record is created with all relevant fields populated. This enables automation and consistency in handling prepayment logic across project workflows.

## My Timesheet: Enable Search in Project/Task Column

Enhanced the My Timesheet experience by enabling search functionality in the Project/Task column. Users can now easily search and select from available Projects, streamlining timesheet entry. This improvement simplifies navigation and boosts usability in complex timesheet environments.

![Screenshot 2025-07-03 at 1.45.02 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fdU53&d=%2Fa%2FN300000BE7zN%2FTQ18TdvZA6pNG84ex36DsLZHlCvrn0oDTu7WRiZsR68&asPdf=false)

## 💡QuickBooks : Bounced Payment Handling Alignment - C - 00013432

Enhanced **QuickBooks integration** to correctly support bounced payment scenarios as per QBO’s official process. **Previously**: If a payment in QuickBooks was unlinked from an invoice and reassigned to an expense (as part of handling a bounced payment), Klient would still show the payment as valid and linked to the invoice.

**Now**: Our updated **Get Payment logic** accurately detects when a payment is no longer tied to an invoice and is instead linked to an expense in QuickBooks.

The corresponding **Klient payment is automatically removed when such a condition is detected**, ensuring accurate and up-to-date invoice records. This fix eliminates discrepancies between QuickBooks and Klient when managing bounced payments, ensuring cleaner financial records and reducing the risk of reporting errors.

## 💡Survey : Radio Button Embedding in Visualforce Templates - C - 00013453

The existing "Radio Button" survey question can now be embedded directly into Visualforce templates. Maintains the same functionality and appearance as when used in standard surveys.

![Untitledsfgwesd.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fM84A&d=%2Fa%2FN300000B7AE1%2FEKBt_qgGkpXIK8C7wqv0RX7_RMZWAFxq7zW873EWnbQ&asPdf=false)

## 🔥Align Schedule to Logged Hours No Longer Restricted to Project Owners

The "Align Schedule to Logged Hours" feature is no longer limited to project owners. Any user who has visibility of the align button/icon across supported views (Task Side Panel, Resource Planner, or Project List view) can now execute the action. This change ensures more flexibility and broader usability across different interfaces.

## Utility Bar: Removed Notes Utility Bar from All Applications

The Notes utility bar has been fully removed from all apps to streamline the interface and maintain focus on relevant content.

## Klient Project: Full URL Now Displays Correctly on New Project Creation UI -C- 00013600

Resolved an issue where URL fields were being truncated on the New Project Creation UI. When a long URL was entered during project creation, it was cut short (e.g., `https://krowsoftware--partial.sandbox.lightning.force.com/...` became `https://krowsoftware--partial.sandbox.li`). The UI has been updated to now retain and display the complete URL as expected during project creation.

![Screenshot 2025-06-20 at 7.32.59 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000eZuzc&d=%2Fa%2FN300000ApSJ3%2FIfyDUen1UNguOxOBMeHr3Vg6cTm8OJk8vsYxZQ43nFE&asPdf=false)

## Invoice PDF: Removed Extra Spacing Between Fields and Left-Side Project Name - C-00013613

Updated the Invoice PDF layout to improve readability and presentation. This includes:

- Removal of extra spacing between invoice fields.
- Removal of the project name displayed on the left side of the PDF.

![Screenshot 2025-06-19 at 12.32.10 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000eRhJZ&d=%2Fa%2FN300000AmJYr%2FpxSd6ER1iKsROJyUENu9nGiZn1vT6_9l1Jzhkbhrv9k&asPdf=false)

These changes ensure a cleaner and more professional-looking invoice document.

## 🔥Workspace: Child Task Creation Now Inherits Parent Task Dates

Updated the task creation behavior in Workspace so that when a child task is created, it automatically inherits the start date and due date from its parent task. Sibling tasks continue to default to today's date. This ensures better consistency and alignment in task timelines.

## Workspace: Task Indicators Now Configurable as Column with Updated Display Rules

Enhanced the Task Indicators in the Workspace module with new visibility controls and display logic improvements:

- Task Indicators can now be shown or hidden as a column using the right-click column selector, similar to the Task Name.
- The toggle state is synced—adding/removing the column updates the toggle automatically and vice versa.
- Task Indicators column position is set below Project & Task Name for better visibility.
- Users can now save this column visibility in their presets.

![Screenshot 2025-07-01 at 6.23.56 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fTH16&d=%2Fa%2FN300000B9p1l%2Fcj_EACi8YTJ1DdDt88FDKVQrXQlwb32cMOeD30FZNeU&asPdf=false)

- Milestone tasks with Payment now have updated styling:

  - Black icon for active milestones
  - Green icon with a black border when completed

- Updated Overdue indicator logic to exclude tasks with status "Canceled" or "Completed" from being flagged as overdue.

![Screenshot 2025-07-01 at 6.20.57 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fT0rc&d=%2Fa%2FN300000B9p3N%2FzrXxCuUcCNoJEfAtgnbI2i6TfmjSTt42yvq10asfYDY&asPdf=false)

These updates aim to improve clarity and control over task visuals within the Workspace.

## 🚨Prepayment: Updated Field Set for Invoice Fixed-Fee and Additional Items Lists

The field sets for the related lists on the Prepayment object have been updated to improve visibility and consistency. Specifically, the Invoice Fixed-Fee Items (Debit Payment) and Invoice Additional Items (Credit Payments) related lists now reflect the revised field configurations. This update ensures that relevant details are accurately displayed for both debit and credit payment records linked to the Prepayment object.

![Screenshot 2025-07-01 at 5.12.40 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fSxSA&d=%2Fa%2FN300000B9l1N%2FN37Q0J9cZ.xNJoFywEJdRvEvJ5O8uLdkhsSsVyP91W0&asPdf=false)

**Upgrade Consideration:**

Existing customers needs to add these fields from the Prepayment object page layouts related lists

![Screenshot 2025-07-01 at 6.32.31 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fTIwS&d=%2Fa%2FN300000B9pJV%2FfKuK24k3ixzLnffzFOHmnMgtORm8vU8c1mTsq.yhUIM&asPdf=false)

# Operation Fix it v50.5

## Proposal: Import from Project on Proposal for Fixed Fee Projects Excludes Role-Based Lines, Includes Only Milestones and PBL – C-00013294

Previously, when importing from a Fixed Fee Project into a Proposal, the system incorrectly included both Role-based lines and Milestones, leading to extra proposal lines that were not relevant to Fixed Fee billing. This update ensures that:

- Only Milestones with Milestone Payments and Project Billing Lines (PBL) are imported into the Proposal.
- Role-based lines (with hours and rates) are no longer included for Fixed Fee Projects.

![Screenshot 2025-07-01 at 12.37.59 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000Qbjt&feoid=00N1P00000A2Spm&refid=0EMN300000RJ4gH)

The behavior has been refined for the following scenarios:

- Importing from an existing Fixed Fee Project creates Proposal Lines only for Milestones and PBLs.
- Creating a new Project via Proposal and then importing ensures correct mapping to Milestones only.
- Refreshing from Project correctly syncs PBLs if any to the Proposal.
- No impact on functionality for other project types or workflows.

This improves accuracy and clarity in Proposal generation for Fixed Fee billing scenarios.

## Sorting Enabled for Lookup type Fields like Billing Type in Global Workspace

Previously, sorting was not functioning on the Billing Type column within the Global Workspace due to limitations with lookup fields. This update ensures that sorting now works correctly on lookup fields such as Billing Type, allowing users to organize and analyze data more effectively.

## Mobile Timesheet – Component Error on Project Selection - C - 00013376

Resolved an issue where selecting a project after choosing an account in the Mobile Timesheet caused a component error (`Cannot read properties of undefined (reading 'filter')`). The fix introduces proper safeguards preventing errors and restoring normal functionality.

## Expense Line: Foreign Amount Validation and Exchange Rate Update -C- 00013414

Resolved an issue in Expense Line creation where updating the exchange rate after entering a foreign amount triggered a validation error.

*﻿*

With this fix:

- Users can now safely update the exchange rate after entering the foreign amount without encountering errors.
- The expense amount is correctly recalculated based on the updated exchange rate.

This enhancement ensures smoother and more accurate expense entry for multi-currency use cases.

## Side Task Panel : Enhanced Search Accuracy and Performance in Side Task Panel - C - 00012795

This fix resolves issues with the resource search functionality in the Side Task Panel, where results were inconsistently matching the input (e.g., “James”) and loading slowly, particularly when over 200 resources were present. The update improves both the **accuracy** of search filtering and the **performance** of result loading across Kanban, Workspace, and Resource Planner views, ensuring consistent and reliable search behavior for users managing teams and community accounts.

## Expense : Precision Issue with Exchange Rate on Add Expense Line - C - 00013430

Resolved an issue where the exchange rate displayed on the Add Expense Line screen was rounded to two decimal places, causing slight discrepancies in the calculated Expense Amount for multi-currency projects. The system now correctly displays and applies the full configured exchange rate, ensuring accurate conversion between project and org currencies and consistent values across all fields.

## Deprecation of TaskListLWC Component -C- 00013388

The TaskListLWC component has been officially deprecated. As part of this update:

- The component’s content has been blanked out to prevent further use.
- “Deprecated” has been added to the component name to clearly indicate its status.

![Screenshot 2025-07-08 at 12.56.22 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000g2Y2J&d=%2Fa%2FN300000BOAsj%2FsklILogg06erh8ZzQAysrwUFkdKCSkIvh9MTVum_nZE&asPdf=false)This change helps avoid unintended usage in new development and encourages migration to updated or supported alternatives

## My Timesheet : Resolved Task Visibility Issues Related to “Display Only Assigned Task” Setting - C - 00013262

The issue with task visibility in My Timesheet has been resolved by updating the logic to rely solely on Task Assignment records when the “Display Only Assigned Task” setting is enabled. Previously, visibility was inconsistently affected by the `Assigned_by` field, leading to confusion and missing tasks for users with valid assignments. With this fix, tasks now appear correctly for users who have a Task Assignment, regardless of whether `Assigned_by` is populated or empty.

## Quickbook : Improved Account Code Mapping Support - C - 00013468

**Account Code Mapping (ACM)** is now properly applied when grouping invoice lines by **Task and Bill Rate**. Previously, the sync would default to a generic service item in QuickBooks, ignoring the account code from the related task. This behavior has been corrected to ensure accurate mapping.

Resolved a **sync error encountered when grouping by Project**. In earlier versions, this option failed due to improper handling of account codes, especially when the project was not directly associated with a valid ACM. The system now better handles such cases and aligns with QuickBooks' expectations.

Overall, the system now ensures that **ACM is respected from either the related Task or Invoice Line Item**, even in grouped scenarios — minimizing manual correction in QuickBooks and supporting broader invoicing use cases.

## Resource Planner : Dynamic Total Hours Adjustment in Time-Based Scheduling

To prevent negative hour scenarios, we've enhanced the **Time-Based Scheduling** feature. Now, when users edit a schedule and input a **lower total number of hours**, the system will **automatically update the "Total Hours" field** to match the new value. This dynamic adjustment ensures data consistency and eliminates discrepancies between scheduled and total hours, improving reliability and user experience during schedule management.

## Timesheet Approval : Prevent Custom Validation Rule from Re-triggering on Already Approved Timesheet Splits - C - 00013328

This release resolves a regression where the **Month-End Validation Rule** was incorrectly triggered during timesheet approvals by split—specifically in scenarios where a single timesheet contains entries spanning across two different months. When approving splits for the *second month* (e.g., May), the system previously attempted to reprocess already approved splits from the *first month* (e.g., April). Although no status change occurred, the backend update modified the **Last Modified Date**, which caused the validation rule to re-fire and block the operation.

With this fix, the system now intelligently bypasses validation rules for **already approved timesheet splits**, ensuring that no redundant DML operations or validations are triggered. This prevents users from encountering errors tied to retroactive month-end restrictions when finalizing multi-month timesheet approvals.

The update improves compatibility with custom validation logic and ensures a seamless approval experience in split-mode timesheet workflows, particularly when dealing with overlapping calendar periods.

## Expense: Support Added for XLS and XLSX File Uploads on Expense Line Attachments -C- 00013489

Previously, users were unable to upload `.xls` and `.xlsx` files when adding attachments to an Expense Line in Klient, as these common Excel formats were not included in the list of accepted file types. This update adds support for both `.xls` and `.xlsx` formats, allowing users to upload Excel files as part of their expense documentation.

## Quickbook : Resolved Sync Error Caused by Spaces in Company ID - C - 00013579

This fix addresses a critical issue where QuickBooks sync would fail if the Company ID pasted from QuickBooks contained spaces (e.g., `xxxx xxxx xxxx xxxx`). The integration now automatically strips spaces from the Company ID to ensure a valid callout URI format. This prevents errors such as `Illegal character in opaque part at index 32` during invoice posting or batch sync operations. Users can now copy and paste the Company ID directly from QuickBooks without needing to manually remove spaces.

## Resource planner : Display 'h' Suffix When Showing Scheduled Hours in Planner

With this fix, all scheduled hour values now consistently show the **‘h’** (for hours) suffix when "See in Hours" is enabled. This enhancement applies across all planner views, including *Planned*, *Scheduled*, and different calendar configurations (daily, weekly, monthly), and holds true regardless of the grouping mode

![Screenshot 2025-07-08 at 5.23.03 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000g9oS1&d=%2Fa%2FN300000BRJmb%2F1WSCNwPiTWmg.3L6MztIRRtLmjqpo3_i5z1_ce9gwus&asPdf=false)

## Resource Planner : Date Range Now Preserved When Switching Views or Adjusting Columns

This release includes a bug fix that addresses an issue where the selected date range in the Resource Planner would unexpectedly reset when users changed planner views (e.g., *Planned*, *Scheduled*, *Availability*, *Utilization*) or adjusted the number of columns. With this fix, the date range remains stable and unchanged during these interactions, ensuring a smoother and more predictable planning experience. Users can now confidently switch views or modify column settings without losing their selected timeframe.

## Workspace: Task Loses Focus on Ctrl+Enter or Shift+Enter

Resolved an issue where the task input would lose focus when starting to type immediately after creating a new task using Shift+Enter, Ctrl+Enter, the "+" icon, or the Add Task Above/Below actions. With this fix, the cursor remains focused in the new task input field, allowing users to begin typing without interruption. This behavior is now consistent across both standard and editable Workspace views.

## Mass Timesheet Approval: Improved Task Filter to Reflect Relevant Search and Project Context

Improved the Task filter behavior on the Mass Timesheet Approval page. By default, the Task dropdown is now empty. Once a search is performed and timesheet split cards are returned, the dropdown dynamically populates with only the tasks present in the search results. Additionally, the Task filter also correctly reflects tasks based on selected Project filters without duplication.

![Screenshot 2025-07-02 at 2.11.16 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fWOIv&d=%2Fa%2FN300000BAqv3%2FWukP5G_9mYqdIvVgCbnDED9u8lj68dQJLPjj1_dPOwM&asPdf=false)

﻿![Screenshot 2025-07-02 at 2.09.02 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000fWIew&d=%2Fa%2FN300000BAqwf%2FkICxUiQF7IKFnq8GI7K89PQDiMVyiBDlB4o.vD0bORo&asPdf=false)

## Workspace: Overdue Indicator Now Correctly Flags Tasks with Past Due Dates

Some tasks with a due date of yesterday were not being marked as overdue due to a different timezone. This caused inconsistent behavior where certain past-due tasks were not flagged correctly. The logic has been updated to ensure that the overdue indicator reliably reflects due dates in the past, accounting for timezone differences.

## Align Schedule with Logged Hrs : “Align per Task” Mode No Longer Depends on Project Dates

Previously, the "Align per Task" mode in Align Schedule with Logged Hours was incorrectly influenced by the project’s start and end dates. This caused misalignment when logged time existed outside the project boundaries. With this update, task-level alignment now works independently of project dates, ensuring all logged and scheduled hours are properly synced.

## Workspace: Enable Auto Scheduling Config with Task Date Adjustment & Timeline Updates

This update introduces the Auto Scheduling configuration in the Workspace module. Users can now adjust task start and due dates for any linked tasks (first, middle, last) directly from the Grid or Task Side Panel. When dates are changed, the task duration and timeline update accordingly, and changes persist across refreshes and page reloads.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
