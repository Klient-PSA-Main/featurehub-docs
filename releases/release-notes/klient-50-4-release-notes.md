---
title: "Klient 50.4 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000006E6jKAE"
keywords: ""
---

# Klient 50.4 Release Notes

> This release introduces impactful improvements across scheduling, financial operations, and task tracking, all designed to enhance efficiency, clarity, and user satisfaction. The Align Schedule with Logged Hours function

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000006E6jKAE)*

---

Released on: May 29, 2025

# 🚨💡 Align Schedule with Logged Hours via Project, List View, Flow and Resource Planner

This release introduces a powerful enhancement across multiple areas of the platform to align task schedules with actual logged hours, offering both manual control and automation options for project managers and resource managers. The feature is now accessible from the Project Layout, Resource Planner, Flow, and Project List View, ensuring flexibility at scale.

### **Key Enhancements:**

#### **1. Align Schedule with Logged Hours at the Project Level**

A new “Align Schedule with Logged Hours” button is available in the Project Layout, opening a detailed modal that facilitates bulk alignment of task schedules.

- A modal displaying the Project Name, along with input fields for Clear From Date and Clear Until Date (defaulted to the project’s start and end dates), and Project Schedule Hours and Logged Hours information.
- The totals for Schedule Hours and Logged Hours in the selected date range dynamically update based on user input.
- The modal also includes a toggle for per-task alignment. When the toggle is Off, all tasks in the project are aligned using the project-level date range.
- Clicking Save applies the alignment across all tasks within the selected date range, adjusting Tasks and associated Task Assignments (TAs) Schedule Hours with Logged Hours accordingly. A confirmation message appears upon successful execution.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000dqt27&d=%2Fa%2FN300000AXGZi%2Ftur6ak.CpdRXlA2PHhP9J106OCgU8PFCjo8U.K9nVyw&asPdf=false)

![Screenshot 2025-05-28 at 12.22.27 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cXFDh&d=%2Fa%2FN3000009x4NN%2Fz7XWbgDsBVKRLYTMGrSRLk0A25HHtdf6zuLQxQmyfoI&asPdf=false)

#### **2. Per-Task Alignment Mode**

When the Align per Task toggle is enabled in the modal:

- Users are presented with a view of project tasks.
- Users can select one or more tasks to align their schedule with logged hours.
- Clicking Save aligns the selected tasks and their TAs to reflect logged effort.

This offers granular control for managers to update specific tasks without impacting the entire project.

![Screenshot 2025-05-28 at 12.25.39 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cXEmI&d=%2Fa%2FN3000009x4Oz%2FNE_fxj7N17SGiX3LJf8SlwFOxGM4SR6k5AnW2KON5Pc&asPdf=false)

#### 3. **Alignment in Resource Planner**

In the Scheduled View of the Resource Planner, a new Align Schedule icon appears next to each project.

- Clicking it opens the same modal experience as in the Project Layout, with full support for per-task alignment and project-level totals.
- Enables quick updates by resource managers directly from the planner without navigating to the project.

![Screenshot 2025-05-27 at 3.13.00 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQM8i&d=%2Fa%2FN3000009twkX%2F3V9gV9TqvwiLm2FaGBgEJydVgrl0kQ0B084DgjS35f0&asPdf=false)

![Screenshot 2025-05-28 at 12.44.50 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cXBBk&d=%2Fa%2FN3000009x4Qb%2FlLKKrC0yIjHMaCdVJwPosW016T.9cQzWjXpJOpDP5wA&asPdf=false)

#### **4. Automation via Flow**

System administrators can now automate schedule alignment through a new Flow action:

- Supports both Project ID arrays and Task ID arrays (Task IDs take precedence if both are provided).
- Accepts Clear From and Clear Until dates to define the alignment range.
- Ideal for large-scale or recurring schedule adjustments.

![Screenshot 2025-05-27 at 3.26.08 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQS7f&d=%2Fa%2FN3000009twqz%2FQq5.IaO9GbAeWl1Sa8H2NOE8tUHKuXarOfrcXo24DlE&asPdf=false)

#### **5. Project List View Bulk Action**

A new “Align Schedule with Logged Hours” button has been added to the Klient Project List View:

- Users can select multiple projects and trigger the alignment via modal interface.
- The backend logic is powered by the same **Flow action** introduced above.
- A success message confirms the update, streamlining bulk project adjustments.

![Screenshot 2025-05-27 at 3.21.17 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQDiH&d=%2Fa%2FN3000009tuNm%2F4IM6V.B16EQDrtIOikOYSDTwiNewVnO1GKwSPAXTDWI&asPdf=false)

![Screenshot 2025-05-28 at 12.42.40 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cXAQw&d=%2Fa%2FN3000009x442%2FKOGDoJVGVcg5JNj_7aawofryqcUOzEFltM2MmZWLm8w&asPdf=false)

This update delivers a unified, flexible, and scalable solution for aligning scheduled hours with actual logged work—supporting day-to-day task management and broader operational workflows alike.

**🚨 Upgrade Consideration:**

To use the **Align Schedule with Logged Hours** feature on the Klient Project existing customers needs to add this button to the respective page layout.

![Screenshot 2025-05-29 at 7.37.54 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cfReJ&d=%2Fa%2FN300000A0enh%2F0zgrQ4rB.zoy8S4iDAjk.xdbQbH2LrgddWodoLzBtjs&asPdf=false)

![Screenshot 2025-05-29 at 7.38.25 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cf8aA&d=%2Fa%2FN300000A0eu9%2Fqfgsvdce25CHgnG0pv6Gxh8FcQjUlu.hQjIuM63wLEw&asPdf=false)

To use the **Align Schedule with Logged Hours** feature on the Klient Project List view existing customers needs to add this button to the respective Klient Project List View Button Layout.

![Screenshot 2025-05-29 at 7.42.05 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cfGSm&d=%2Fa%2FN300000A0evl%2FZp9gaBsPt8FYn4sDgQApUEdY7IMHTKaNsoPFt7OLekc&asPdf=false)

![Screenshot 2025-05-29 at 7.42.31 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000celDn&d=%2Fa%2FN300000A0UOZ%2FTZihYXV1V3Xg7ywF57G6ul6rYlARrJfGT_A_B0NQ27c&asPdf=false)

# 🚨 🔥 Prepayment with Invoicing and Billing Enhancements

The Prepayment release introduces a complete framework to manage, apply, and track prepayments within project billing and invoicing workflows. This includes a new Prepayment object, extended invoicing logic, automation for recalculations, and updates to the invoice generation interface.

### **Key Enhancements:**

- **New Prepayment Object**:
- Introduced a new `Prepayment` object to capture and manage project-related prepayments. Includes a custom tab, private sharing settings, and permissions configured for Admin, User, and Read-Only roles. Made visible in Klient PM and Tab apps.

![Screenshot 2025-05-23 at 3.01.44 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQosx&d=%2Fa%2FN3000009u4QL%2Fxv44ky8FL2vp_CZwsyEpJag1eMl6TQlePOV4g1SObcc&asPdf=false)

- **Project & Invoicing Object Enhancements**:

  - Project Billing Line, Invoice, Invoice Fixed-Fee Item, and Invoice Additional Item objects have been extended with new fields to support prepayment tracking.
  - New related lists on Account and Project layouts show prepayment data like balance, credit/debit amounts, and dates.
  - A new Lightning Page layout for Invoices includes a Prepayment related list.

![Screenshot 2025-05-23 at 3.27.02 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cR0qr&d=%2Fa%2FN3000009u4Rx%2FL.RYQhbSkGo2GmQOZK0bOSOu1mDUXoHZJkefHPzTZ8s&asPdf=false)

![Screenshot 2025-05-23 at 3.27.38 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cR0pG&d=%2Fa%2FN3000009u4TZ%2FsKvrEc3vWn4R5sN0bZaOIHhBUxMTgRkPslLiiybI1BI&asPdf=false)

![Screenshot 2025-05-23 at 3.28.01 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQohf&d=%2Fa%2FN3000009u4II%2Fa1bXzDb.owAeKk9pt498uh6OrVqcmHY4KMxIonV2SYY&asPdf=false)

- **Prepayment Creation Workflow**:

  - A guided screen flow on the Project record allows users to create prepayments with real-time calculation between percentage and currency amount. On save, related billing and billing line records are automatically created and linked to the prepayment.

![Screenshot 2025-05-23 at 2.34.59 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQhHz&d=%2Fa%2FN3000009u4Wn%2Few012aXejqwpzYeGPuxQZuNObiKL0znDmz1zcZgeJzw&asPdf=false)

![Screenshot 2025-05-23 at 2.57.43 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQlND&d=%2Fa%2FN3000009u4YP%2FWTiXuNyqDHYgN01er.5SRgioIObjFDI62alC9gtcH_w&asPdf=false)

- **Balance Recalculation Logic**:

  - Automated recalculation of prepayment balances occurs when relevant invoice records are created, updated, or deleted. A new **"Update Balance"** button allows for manual recalculation as needed.

![Screenshot 2025-05-23 at 3.18.29 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQm7z&d=%2Fa%2FN3000009u4a1%2F4LWAOZPG_KBuZxCZwoQo8VVjXVzPtl7urWo8atJ3wEU&asPdf=false)

- **Apply Prepayment to Invoice**:

  - Users can now apply available prepayments through a new "Apply Prepayment" action on the Invoice. The system provides a guided UI with validation and automatic creation of an Invoice Additional Item reflecting the applied amount.

- **Deletion Rules for Prepayments**:

  - Prevents deletion of any prepayment already used in invoicing. If unused, related billing and billing line records are deleted with the prepayment.

![Screenshot 2025-05-27 at 5.35.00 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQplm&d=%2Fa%2FN3000009u4er%2FeoFMLHSYf3ERIi9D80bi5J4RWka1i94XvVa9HLtMql8&asPdf=false)

- **Generate Invoice Page Enhancements**:

  - A new **"Prepayment"** option has been added to the **"Search For"** picklist. When selected, the search returns only Project Billing Lines with `Is_Prepayment__c = true` and `Krow__Invoiced__c = false`. This query bypasses the Approved/Not Approved filter for accurate prepayment invoicing

![Screenshot 2025-05-27 at 12.39.57 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQq8M&d=%2Fa%2FN3000009u4gT%2FFmZ2c_XxtUDpfU9HWo7jTgKCXrcw2gxaO6i2FuAc84U&asPdf=false)

**🚨 Upgrade Consideration:**

For existing customers, to use the Prepayment feature following configurations are required

- To see the Prepayment related list on Account page user needs to add the Prepayments Related list to the respective Account page layout.

![Screenshot 2025-05-28 at 11.34.00 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cX9hp&d=%2Fa%2FN3000009x3uL%2F.nlWrt1eD8eXsNm6MtAb4EeCTGXRPX9V4SnL6_6qn6w&asPdf=false)

![Screenshot 2025-05-28 at 11.43.55 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cX9t4&d=%2Fa%2FN3000009x3vx%2Fa1U3v.MWLbi7tPGDBzzKK55Xz2c5Fp7pzGiHozqfVPQ&asPdf=false)

- Existing customers needs to add **Create Prepayment** button on the respective Klient Project page layout to use this feature
- Existing customers needs to add **Prepayments** related list on the respective Klient Project page layout to see all the Prepayments applied to that Project
- Existing customers needs to add **Apply Prepayment** button on the respective Invoice Page layout to apply the created Prepayment on Invoice

  - Customers needs to add **Include Prepayment?** & **Is Prepayment Count** fields to the respective Invoice Page layout
  - Customer needs to add **Is Prepayment?** & **Applying to Prepayment **fields to the Invoice Fixed-Fee Item Layout
  - Customer needs to add **From Prepayment?** & **Applying to Prepayment **fields to the Invoice Additional Item Layout

- Existing customers needs to add **Is Prepayment?** & **Applying to Prepayment **fields to the Project Billing Line Layout to see the changes

# 🚨💡 QuickBooks: Sync Expenses from Klient as Bills to Quickbooks

Introduced a new integration capability allowing approved Klient Expense records to be synced to QuickBooks as Bills, enhancing financial operations and vendor management efficiency. This feature is designed to work specifically for expenses linked to project resources **that are not marked as vendors**.

A new custom setting, **“Sync Expense”**, has been added under the QuickBooks Integration configuration. When enabled (`true`), approved Klient expenses will be considered for sync; by default, this setting is disabled (`false`).

#### **Key Highlights:**

- **Conditional Sync Behavior:**

  - Only **approved expense records** where the associated **Project Resource is not a vendor** are eligible for sync.
  - Sync operation creates a **Bill in QuickBooks** with mapped line item details.

- **New Fields Introduced:**

  - `QB_Expense_Id__c` (on Expense object): Stores the QuickBooks Bill ID post successful sync.
  - `QB_Vendor_Id__c` (on Project Resource object): Captures the QuickBooks Vendor ID for proper vendor linkage.
  - `Sync_Expense__c` (on QB Integration Detail): Enables or disables expense syncing functionality.
  - `Default_Expense_Account__c` (on QB Integration Detail): Default account code used for expense posting if not defined on expense type.

- **Sync Logic & Mapping:**

  - Only **reimbursable expense lines** (`Reimbursable__c = true`) are synced.
  - Sync includes key mapped fields such as `DueDate`, `TotalAmt`, `VendorRef`, and detailed expense line breakdowns like `Amount`, `TaxAmount`, `AccountRef`, and `CustomerRef`.
  - Billable status is conditionally set based on the `Billable__c` flag.

- **Error Handling:**

  - Any sync failure is logged for tracking and resolution.

Klient also supports syncing **attached receipts** with expense records to **QuickBooks Bills**. When an approved expense is synced, any associated receipts will be uploaded to QuickBooks and stored as **Attachable** objects.

- When an **expense is synced to QuickBooks as a Bill**, any **attached receipts** will now also be synced and linked to the corresponding **Bill** in QuickBooks, ensuring complete documentation and audit support.
- If a receipt fails to sync, the error is captured in the **Expense Sync Result** field.
- This ensures all synced expenses have proper support documentation in QuickBooks.

Additionally, users can now **edit the "Default Expense Account"** and **"Sync Expense"** field value directly from the **QuickBooks Integration Hub UI**, providing greater flexibility and control over expense sync behavior.

**🚨 Upgrade Consideration:**

System administrators will need to add the following fields to their respective page layouts within their orgs.

- Field `QB_Expense_Id__c` to Expense Object page layout
- Field `QB_Vendor_Id__c` to Project Resource Object page layout

# 🔥 Workspace – Enhanced Task Visibility with Task Indicators Column

The Workspace - Task Indicators release introduces a powerful new column to the workspace that delivers immediate visual insights into the status of key task attributes. This feature enhances how users view, understand, and act on task information, streamlining decision-making and improving workflow visibility.

#### **Task Indicators Column Toggle**

A new "Task Indicators" toggle is now available in all workspaces:

- When enabled, a dedicated column appears directly after the WBS column.
- This column can be reordered to fit user preferences and is included in saved workspace presets.
- Disabling the toggle will hide the column, allowing for a customizable and clutter-free view.

#### ![Screenshot 2025-05-22 at 3.17.02 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cPqLi&d=%2Fa%2FN3000009tvdB%2FRMCEts_zsi2.vxo979bbxvOr4VwoqVmrO_dkg_rddKA&asPdf=false)

#### **Visual Status Icons**

The Task Indicators column introduces four distinct visual indicators, each representing a key task dimension:

- **Checklist Indicator**

  - Grey Icon: No checklist exists.
  - Blue Icon: Checklist exists with open/incomplete items.
  - Green Icon: All checklist items are completed.
  - Hovering over the icon displays tooltips like *"No Checklist"*, *"Open Checklist"*, or *"Completed Checklist"*.
  - Clicking the icon opens the Checklist tab in the task side panel for quick access.

- **Time Indicator**

  - Grey Clock Icon: No time has been logged on the task.
  - Blue Clock Icon: Time has been logged.
  - Hovering shows a tooltip: *"No Logged Time"* or *"Logged Time"*.
  - Clicking opens the Time tab in the task side panel.

- **Milestone Indicator**

  - Pink Icon: Milestone task is open (Status ≠ Completed).
  - Green Icon: Milestone task is completed (Status = Completed), matching the completed checklist color.
  - Hovering reveals the milestone’s status.
  - Icons are meant for visual reference only.

- **Overdue Task Indicator**

  - Red Circle Icon: Task is overdue (past due date and not completed).
  - Hovering displays a tooltip: *"Task Overdue – Due Date: [DD/MM/YYYY]"*.
  - This indicator only appears for active overdue tasks and is hidden for completed ones.
  - Overdue indicators are shown alongside other icons in the Task Indicators column.

![Screenshot 2025-05-22 at 3.19.45 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQNPh&d=%2Fa%2FN3000009tven%2FxPjMBLhNk0r1mz7rkz3QFmf4qa1IewG2_lkDvTbkB10&asPdf=false)

![Screenshot 2025-05-22 at 3.21.10 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQFaF&d=%2Fa%2FN3000009tvgP%2F0i6uVBKg5GaHmvhD147N6FLprZmrgTArQifdEfhA5oM&asPdf=false)

![Screenshot 2025-05-22 at 3.20.36 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQNRJ&d=%2Fa%2FN3000009tvi1%2FUGD3.XzYBVLoZLm8mymmKZzrhxBYwQDYGHiFjp0yA70&asPdf=false)

- **File Indicator**

  - The icon appears as the first indicator only when a task has attached files. A tooltip ("Task has File(s)") is shown on hover.

#### ![Screenshot 2025-05-22 at 10.11.25 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000diY17&d=%2Fa%2FN300000ATUsz%2FVDYCPmmmD_FunH_AB0wECcuAVAFe_qvtd2nDLYPtbE0&asPdf=false)

####

**Task Indicators Filtering**

A sophisticated filtering mechanism is now available for the Task Indicators column:

- Right-clicking on the column header opens a context-specific filter menu (excluding the "Hide" option).
- The filtering UI uses logical grouping, allowing OR conditions within a group and AND conditions across multiple groups.
- Available filter options include:

  - Checklist: No Checklist, Open Checklist, Completed Checklist
  - Time: No Time, Has Time
  - Milestone: No Milestone, Open Milestone, Closed Milestone
  - Overdue: Overdue, Not Overdue

Users can combine filters to isolate tasks with precise attribute combinations—for example, "Open Checklist" AND "Overdue" tasks.

![Screenshot 2025-05-22 at 3.28.05 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cQNSv&d=%2Fa%2FN3000009tvjd%2FOEGwjigP.UA4.oBirgNvhfrLf1R7sFhWwE3B86ovxUs&asPdf=false)

# My Timesheet : Improved UI

The layout of the **My Timesheet** page has been optimized to eliminate unnecessary scrollbars and enhance usability across different screen sizes. Key adjustments include:

- **Layout Split:** Left section now takes up **60%** of the width, and the right (days columns) takes **40%**.
- **Spacing Optimization:** Reduced padding and spacing between **day columns** to conserve horizontal space.

![Screenshot 2025-05-30 125134.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEj&feoid=00N1P00000A2Spm&refid=0EMN300000PUIsL)

# K - Improve it v50.4

## 🔥💡Timesheet Mass Approval: Added Task Filter Box in Split Mode - C- 00005612

A new Task filter has been added to the Timesheet Mass Approval interface when Split mode is enabled. This multi-select picklist allows users to filter timesheets by tasks associated with the logged time. When the Project is selected, the Task filter dynamically displays only the tasks linked to the selected project, enabling more accurate and efficient approvals.

![Screenshot 2025-05-09 at 8.01.11 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000bdUKH&d=%2Fa%2FN3000009ZKuj%2FNjWwWdEfl7uZ9LDb.klGEbxQtT2QJ.VeCPPR3XEaFJI&asPdf=false)

## 💡Expense LWC: Display Overridden Label for Foreign Amount Field - C- 00008332

Updated the Expense Lightning Web Component (LWC) to display the overridden field label for "Foreign Amount" instead of the default label. Previously, even when the "Foreign Amount" field label was overridden (e.g., to "Expense Incurred"), the component continued to show the original label. This update ensures consistency between the configured label and what users see in the LWC.

![Screenshot 2025-05-08 at 1.07.10 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ax4qr&d=%2Fa%2FN3000009Hd6D%2FE8B3wV835AJ9xp7KNfE.ZwXb6BROHIsvYwAhzGKe24E&asPdf=false)

![Screenshot 2025-05-08 at 1.19.28 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000awyzy&d=%2Fa%2FN3000009Hd7p%2FzZS7fnTCJduDl5BI1rvm6JOX8bxfTzUBmTGpMHPmOXk&asPdf=false)

## 🔥💡Project Workspace: CSV Export Now Reflects Visible Grid Columns - C- 00012008

The CSV export functionality in the Project Workspace has been updated to reflect the columns currently visible in the user's grid view. Previously, exports relied on the static `Krow__Tasks_Export` fieldset, which did not account for customized or filtered column views. With this improvement, exports now dynamically match the user's current grid configuration, ensuring more accurate and relevant data output.

## 💡 Expense: Archived Projects Removed from Project Dropdown - C- 00012066

Archived projects are now excluded from the project dropdown in the Expense and Expense Lines. This ensures users can only select active projects when creating or editing expense and expense line records, improving data accuracy and preventing association with outdated project entries.

## 💡 Task Side Panel: Tooltip Added for Disabled Send Notification Icon - C- 00012128

A tooltip has been added to the disabled Send Notification icon in the Task Side Panel. This tooltip appears when the icon is disabled due to the resource lacking an associated email address, helping users understand why the action is unavailable.

![Screenshot 2025-05-06 at 2.13.55 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000awy5W&d=%2Fa%2FN3000009Hd9R%2F7e9BOBILZvDUk8VCnLUmhupMLNPcwfZcst0m8s9uYdI&asPdf=false)

## 💡 Timesheet Mass Approval : Editable Time Comments Field - C - 00012422

The **Time Comments** field on the **Timesheet Approval** page is now **editable** for approvers. Previously, this field was read-only, limiting the ability to make quick corrections. With this update, approvers can directly modify time comments, allowing for quick fixes such as correcting typos or clarifying entries, without having to return the timesheet to the resource.

This change improves approval efficiency and streamlines the review process.

![kjgffxcghj.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEj&feoid=00N1P00000A2Spm&refid=0EMN300000PUHt3)

## 💡 Project Status Report: Added Organization Logo to PDF - C- 00012485

The organization logo is now included in the Project Status Report PDF. When a user downloads the report, the respective organization's logo will be displayed, enhancing branding and presentation consistency.

![Screenshot 2025-05-23 at 12.46.57 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEj&feoid=00N1P00000A2Spm&refid=0EMN300000P4v69)

## Expense Report: Improved Handling of Recent File Attachments on Expense Lines - C- 00012523

Improved the behavior of attaching receipts from Recent Files. Now, when a receipt is added to an Expense Line from Recent Files, it is also automatically attached to the parent Expense Report, ensuring consistency and reducing the need for duplicate uploads.

## Editable Workspace: Improved Project Loading When Switching Between Presets

Improved the project loading behavior in the Editable Workspace when switching between presets or using the refresh button. Previously, all projects were reloaded before loading the selected project, causing unnecessary delays and flickers. With this update, only the current project reloads while leveraging the already loaded Global Workspace data, resulting in faster performance and reduced latency.

## 🔥💡 Resource Planner: Filter by Project Type - C- 00012666

We've added a new filter to the Resource Planner that allows users to filter projects by their type. This enhancement makes it easier to manage and allocate resources based on specific project categories, helping users quickly find and focus on the most relevant projects.

![Screenshot 2025-05-07 at 4.01.24 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000awmPL&d=%2Fa%2FN3000009Haeb%2FhA21KaQtvGZJCD6AIStROkvkh_WVL8srWXUl0MWu2hw&asPdf=false)

## 💡 Resource Planner: Added Toggle to Hide Weekends in Day View - C- 00012793

A new toggle option has been added to the Resource Planner's Day view, allowing users to hide weekends from the schedule display. This enhancement provides a cleaner view for teams that operate only on weekdays, improving usability and focus on working days.

![Screenshot 2025-05-08 at 12.48.46 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000awy8j&d=%2Fa%2FN3000009HcID%2F0aKPu8mysmiQ1.udRf5AOxfZiifPhK_15MvsaBKZg7I&asPdf=false)

## Deprecate Slack-Related Fields Across Klient Package - C - 00012714

The following Slack-related fields are **"DEPRECATED"**, as the Slack integration is no longer maintained or functional.

- **Project Resource:**

  - `Krow__Slack_Account_Email__c`
  - `Krow__Slack_Member_Id__c`
  - `Krow__Slack_Member_Name__c`

- **Project & Project Baseline:**

  - `Krow__Slack_Channel_Id__c`

- **Klient User Configuration (Custom Setting):**

  - `Krow__Enable_Slack__c`

## 🔥💡 Added 'Overdue' Field to Task Object in Package with UI and Access Updates - C- 00013010

A new Boolean formula field named "Overdue" has been added to the Task object in the package. This field automatically determines if a task is overdue based on its due date and if the task status != Canceled or Completed. Access to the field has been granted to all PS users. The field has also been added to the Klient Task page layout, as well as the Task Details and Grid Columns fieldsets for improved visibility and usability.

![Screenshot 2025-05-04 at 12.04.36 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ax6nq&d=%2Fa%2FN3000009HdFt%2Flk5i5LZt4ZERf4vhtIPV62XgeBo810yzpxZWK.C9S6U&asPdf=false)

## My Deadlines: Prevented Duplicate Counting of Tasks in "All Tasks" Summary

This improvement enhances the accuracy of the "All Tasks" count in the My Deadlines module. Previously, tasks that appeared in multiple sections (such as both "Overdue" and "Due Today") were being counted multiple times, leading to inflated totals.

With this enhancement:

- Each task is now counted only once in the "All Tasks" summary, regardless of how many sections it appears in.
- This provides users with a clearer and more accurate representation of their overall task load.

This improvement ensures better task tracking and supports more effective prioritization within the My Deadlines view.

## Workspace: Improved Copy/Paste Experience in Gantt with Loader and Scroll Fixes

Enhanced the Copy/Paste experience in the Workspace Gantt view by fixing scroll issues, preventing UI freezes, and ensuring better performance while pasting. A loader has been added to improve clarity, and all relevant fields are now correctly copied.

![Screenshot 2025-05-02 at 2.26.40 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ax36s&d=%2Fa%2FN3000009HdHV%2FD8UB3o186M24vKukf5bV.5HxJ3Wf0f30nEgZBWfHFyU&asPdf=false)

## My Deadlines: Reduced Cell Height in Calendar View for Better Visibility

This UI improvement refines the Calendar view within the My Deadlines module by reducing the height of individual cells. The change provides a more compact layout, allowing users to view more tasks and dates at a glance without excessive scrolling.

![Screenshot 2025-05-02 at 3.41.08 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000awsuY&d=%2Fa%2FN3000009HcZy%2F.lmmUmhxO.EcxWMhB3HjKtM_Halmr65LxAt5BBobUAU&asPdf=false)

## Missing Timesheet Notification: Added Menu Icon

This improvement introduces a menu icon for the Missing Timesheet Notification, making it easier for users to access. The icon is now available in the appropriate menu section, enhancing visibility and ensuring users can quickly navigate.

![Screenshot 2025-05-02 at 2.40.00 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000awXa0&d=%2Fa%2FN3000009HU6A%2FoWTe.mP.gsSrBbG_abuSkFW_zYkjk5vN36msh3FCHU8&asPdf=false)

## 🔥💡 Klient Survey: Adjusted Star Spacing in VF Email Embedded Question Component - C- 00013217

Updated the spacing between stars in the embedded question component of the CSAT survey within the VF email template. This change improves visual clarity and aligns the star layout with client expectations for a more user-friendly experience.

![Screenshot 2025-05-30 115136.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEj&feoid=00N1P00000A2Spm&refid=0EMN300000PUJWg)

## Global Kanban: Project Lookup Now Respects User Access Permissions - C- 00013129

When creating tasks from the global Kanban board, the project lookup now correctly filters projects based on the user's access permissions. Users will only see and be able to select projects for which they have at least read access, preventing access errors and improving the task creation experience.

## Onboarding Wizard: Quick Access to Create new Projects and Learning

Enhanced the final step of the Onboarding Wizard with two new buttons:

- **Create your first Project** – Opens the new project creation page.
- **Follow our eLearning courses** – Links the user to our training portal.

As with the existing flow, **clicking any of the three buttons** on the final review page will redirect the user to the **main landing page**, ensuring a smooth and consistent transition post-onboarding. These additions help users quickly start working and access guided learning right after onboarding.

![Screenshot 2025-05-05 171809.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000aeCFU&d=%2Fa%2FN30000098YCD%2FYzpYMEcg8ZlmrHYoA324oW6U_paoj2GnouFf2t2.UPM&asPdf=false)

## 💡 Resource Planner: Updated Availability View Color Logic and Labeling Enhancements - C- 00012876

This update introduces a more intuitive color scheme to the Resource Planner's Availability view, helping users quickly assess resource booking status:

- 🟢 **Green**: Fully booked (availability ≤ 0)
- 🟠 **Orange**: Some availability (0 < availability ≤ 50)
- 🔴 **Red**: High availability (availability > 50)

![Screenshot 2025-05-16 at 6.34.33 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000beXOG&d=%2Fa%2FN3000009Zat4%2FT4EhiT_JRQY7Nl0FKsOcBODOUpIR7ClpeHEL.29CIwo&asPdf=false)

**Additional Changes:**

- Removed the previous resource-based color coding from both the Availability and Utilization views.
- Updated the label from "Resource Planner Summary Row Colors" to "Resource Planner Summary Row Colors (Planned, Scheduled and Utilization View)" in Color Mapping for clarity.

![Screenshot 2025-05-16 at 6.36.13 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000beWdT&d=%2Fa%2FN3000009ZcBh%2FEgshdRtL0wo6U0GX5MOCCwCbt7OMoKHHyUNFWq5e3iY&asPdf=false)

These changes aim to improve visual consistency and usability across planning views.

## 🚨🔥💡 Klient Survey: Support Custom Labels for CSAT Star Ratings - C- 00013217

You can now add custom labels beneath each star in CSAT questions. These labels will appear both on the main survey page and within embedded survey components, providing more context and clarity for respondents.

![Screenshot 2025-05-30 115136.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEj&feoid=00N1P00000A2Spm&refid=0EMN300000PUHpp)

**🚨 Upgrade Consideration:**

System administrators need to give READ access to field Krow__CSAT_Rating_Labels__c in Krow__Survey_Question__c object to the **Guest User **in the Survey Site Settings

## Add Priority to Klient Project available Field Sets Definitions - C- 00013385

Updated the Klient Project field set definitions to include the `Krow__Priority__c` field. This ensures the priority field is now available and visible where the field set is used, enabling better project prioritization and visibility.

![Screenshot 2025-05-14 at 10.41.09 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000bdV3R&d=%2Fa%2FN3000009ZKxx%2FEfD9t7me0r788mGCowbbRsYTo8CDCMo5jOOsBKicTxk&asPdf=false)

# K - Operation Fix it v50.4

## Project Creation: Fixed Issue with Custom Status Default Value Not Being Selected - C- 00012970

Fixed an issue in the New Project creation UI where the custom status default value was not being selected. Now, when a custom status picklist value is set as the default (e.g., 'Pipeline'), it will automatically be selected when creating a new project. This ensures consistency and improves the user experience when setting project statuses.

![Screenshot 2025-05-02 at 1.59.17 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ax6HZ&d=%2Fa%2FN3000009HdCf%2F2hdyfYBl.1H8PKwDA1DgHp9WTeLdPLYg8Ri79jBQToQ&asPdf=false)

![Screenshot 2025-05-02 at 2.00.14 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ax6cX&d=%2Fa%2FN3000009HdEH%2FbrvgJlRkEJEiGJnISvwb94aYdDTAjBlwNAGV7Yk4UcI&asPdf=false)

## Workspace: Fixed Task Start Date & Due Date Not Syncing with Task Side Panel Schedule tab - C- 00012721

This update addresses an inconsistency where changes made to a task’s start date or due date in the Workspace grid were not being reflected in the Task Side Panel Schedule tab.

With this fix:

- Updating the Task Start Date or Due Date from the Workspace grid will now automatically reflect in the Task Side Panel Schedule tab.
- Additionally, if a Task Assignment (TA) exists, its start and due dates will also update accordingly to maintain consistency across the task timeline.

This ensures more reliable scheduling behavior and eliminates the need for manual synchronization between different parts of the UI.

## Task Planner Tooltip Fix - C - 00013084

Resolved an issue where task tooltips in the Task Planner incorrectly displayed user Role and Resource details after hovering over a user. Tooltips now consistently show the correct task-related information regardless of prior interactions.

## Standardize API Versions to 45 and Above

This release initiates a review to identify and assess all metadata elements (such as Apex classes and triggers) with outdated API versions. The objective is to determine the feasibility of updating all components to **API version 45 or higher**, ensuring alignment with current Salesforce standards and reducing the risk of deprecated functionality.

## Preserve 'Close for Time Entry' When Task Assignment Status Changes - C- 00013261

The Close for Time Entry field on Task Assignments will now retain its value once set to TRUE, even if the Task Assignment status changes to something other than *Closed*. This prevents unintended reopening of time entry when modifying Task Assignment details and ensures better control over time entry closure.

![Screenshot 2025-05-07 at 11.13.17 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ax3LN&d=%2Fa%2FN3000009HdKj%2FyNKTvk74zditGg9VLIpHRY3vxdq9BFDl0bOKuXLsB4M&asPdf=false)

## 💡 Timesheet: Improved Timesheet Sharing Logic for Inactive Project Owners or Managers - C- 00013138

Enhanced the timesheet sharing logic to handle scenarios where either the Project Owner or the Project Manager is inactive. Previously, if the Project Owner was inactive, the timesheet sharing process failed and no shares were created. With this update:

- If the Project Owner is inactive, the system will create the timesheet share with the Manager of Resource (if active).
- If the Manager of Resource is inactive, the system will create the timesheet share with the Project Owner (if active).
- If both are active and the relevant custom settings are enabled (`Share Timesheet with Manager = TRUE` and `Share with Project Manager = TRUE`), shares will be created with both users.

This ensures reliable timesheet sharing and prevents failures due to inactive users in key roles.

## My Timesheet: Extra Delete Icon Appears in Status Column When 'Hide Weekend' Is Enabled"

An issue in the My Timesheet interface has been resolved where an extra Delete icon appeared in the Status column when adding a new row with the 'Hide Weekend' toggle enabled. This visual inconsistency has been fixed, ensuring a cleaner and more accurate UI when managing timesheet entries with weekends hidden.

## Time Entry Component: Fixed Layout Overflow Issue Across All Record Pages - C- 00013368

Resolved a visual bug in the Time Entry component across all record pages where the Notes field was overflowing into other UI elements. The fix includes reducing the component height, adding a scrollbar for better content handling, and slightly adjusting the global action container to ensure consistent layout and usability.

![Screenshot 2025-05-09 at 11.54.36 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000bdULt&d=%2Fa%2FN3000009ZKwL%2FY0rF6KxfRtpHUmIbq8Slu3jWwJSa1S8IrCrZceOVbv4&asPdf=false)

## Sage Intacct: Sync Error for Fixed Fee Invoices in Non-Multicurrency Orgs - C - 00013373

Resolved a sync issue encountered when posting invoices to **Intacct** for non-multicurrency organizations. Previously, attempting to sync an invoice containing a single Fixed Fee item resulted in a sync error. With this update, invoices with Fixed Fee items can now be successfully posted to Intacct in non-multicurrency environments without errors.

## Resource Planner: 'Hide Empty Rows' Now Considers Completed Tasks

The 'Hide Empty Rows' toggle in the Resource Planner has been enhanced to account for tasks with a Completed status—even if those tasks have associated Task Assignments (TAS). Previously, such rows remained visible, leading to unnecessary clutter. With this enhancement, these rows are now properly hidden in the Scheduled view when the toggle is enabled, providing a more streamlined and relevant planning view.

## My Deadline: Custom Settings for Task Side Panel Tabs Visibility Now Supported

Previously, the custom settings to show or hide tabs in the Task Side Panel were not being applied on the **My Deadline** page. This issue has been resolved. The Task Side Panel on the My Deadline page now correctly reflects the configured tab visibility settings from Custom Settings (Klient User Configuration).

## Workspace: RTA Fields Now Maintain Formatting (Bulleted/Numbered Lists, Indentation)

Previously, certain formatting in RTA (Rich Text Area) fields—such as bulleted lists, numbered lists, indent, and outdent—was not being maintained in the Workspace grid. This issue has now been fixed, and all supported formatting is properly preserved and displayed within the grid.

![Screenshot 2025-05-26 at 6.51.16 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cKzfu&d=%2Fa%2FN3000009rH0k%2Fxl2I2Ou3QhklwCb3_E_JAoTriNc8VgpdMW8YW3mZLL4&asPdf=false)

﻿![Screenshot 2025-05-26 at 6.50.17 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000cLCQ7&d=%2Fa%2FN3000009rMrd%2FzBX6sY.ZOivJL8BDUvWdITIirHVsvYi3sb5XWBx14Js&asPdf=false)

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
