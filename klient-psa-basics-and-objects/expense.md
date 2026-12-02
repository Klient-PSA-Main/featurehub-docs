---
title: "Expense"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXVlKAO"
keywords: "expense report, submit expenses, expense claim, reimbursement, expense approval, claim expenses, expensify import, expense header, approve expenses, expense sheet"
---

# Expense

> Reference for the Klient Expense object (Krow__Expense_Krow__c): field dictionary, roll-up totals, approval status, accounting-sync fields, and buttons.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXVlKAO)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Clone Expense](#btn-clone-expense)
    - [Import Expenses](#btn-import-expenses)
    - [Import From Expensify](#btn-import-expensify)
    - [Get QB Bill Record](#btn-get-qb-bill)
    - [Get QB Purchase Record](#btn-get-qb-purchase)
    - [Get Sage Expense Record](#btn-get-sage)
    - [Print Expenses](#btn-print-expenses)
    - [Manage Sharing](#btn-manage-sharing)
    - [Expense Record Page](#cmp-record-page)
    - [Add Expense Line](#cmp-add-expense-line)
    - [Submit for Approval](#btn-submit-approval)

- [Related Articles](#related-articles)

---

# Klient Expense Object - Klient PSA Basics

The Klient Expense object captures expense reports submitted against a project, rolling up the amounts logged on each Expense Line and tracking their approval and accounting-sync status.

---

# Description

The **Expense** object (`Krow__Expense_Krow__c`) represents an expense report associated with a Klient Project. It is the header record that groups one or more **Expense Line** records, summing their amounts into billable, non-billable, and total figures. Each Expense is linked to a Project, a Project Resource, and a Project Owner, and carries an Approval Status used in the expense approval process.

The object also supports integration with external accounting systems including Sage Intacct, QuickBooks and Xero, storing the corresponding external record identifiers and the result of each sync attempt.

​

## Good to know

- An Expense is the header record. Its monetary fields (**Expense Total**, **Billable Total**, **Non-Billable Total**, **Total Amount**) are Roll-Up Summaries calculated from the related **Expense Line** child records.
- **Billable Total** sums only Expense Lines marked as Billable, while **Non-Billable Total** sums those that are not. **Expense Total** sums the Expense Amount of all lines regardless of billability.
- The **Project** lookup is filtered to exclude archived projects, so expenses can only be linked to Klient Projects that are not archived.
- The **Approval Status** field drives the expense approval flow, moving through Submitted, Recalled, Rejected, and Approved.
- **Expense Report Date** is required and defaults to today's date when a new record is created.
- Expenses can also be created in bulk: **Import Expenses** (on the Expenses list view) loads expense reports and their lines from a CSV file, and the **Get QB Bill Record**, **Get QB Purchase Record** and **Get Sage Expense Record** buttons pull bills and purchases from QuickBooks and expenses from Sage Intacct. The QuickBooks and Sage buttons are not on the list view by default; an administrator adds them to the Expenses list view buttons.
- The **Expense External Id** is a unique external identifier used to prevent duplicate records during data import and migration.
- When an expense is saved with a **Project**, **Project Owner** is filled automatically with that project’s owner (left blank if the project is owned by a queue) and is cleared if the Project is removed. If **Project Resource** is left blank on a new expense, it is filled with the Project Resource of the expense’s owner.
- When an expense becomes **Approved**, its line amounts are added to the project’s **Expense Cost**; if an approved expense moves out of Approved, they are subtracted again. Deleting an expense also deletes its Expense Lines.
- Expenses are private by default. Each expense is shared automatically with its **Project Owner** and, when **Share Expense with Manager** is ticked in the user’s Klient User Configuration, with the manager of the Project Resource’s user.

​

## Data Model

The Expense object is the header in the expense model. Below are its parent and child objects:

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Expense Line | `Krow__Expense_Line__c` | Child (master-detail). Individual line items of an expense report, each carrying an Expense Amount and a Billable? flag that roll up to the Expense header totals. |
| Klient Project | `Krow__Project__c` | Parent (lookup, field Project). The project the expense report belongs to; archived projects cannot be selected. Shown on the project as the Expenses related list. |
| Project Resource | `Krow__Project_Resources__c` | Parent (lookup, field Project Resource). The resource who incurred the expense. |
| User | `User` | Parent (lookup, field Project Owner). The owner of the expense’s project, filled automatically. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Expense_Krow__c | ***Expense*** | ***a2A*** | ***25*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Expense Report | Auto Number (E{00000000}) | The expense report number, assigned automatically when the record is saved (for example E00000123). It cannot be edited. |
| `Krow__Expense_Description__c` | Expense Description | Text Area | Free-text description of the expense report. It prints on the expense printout and is sent to Sage Intacct as the description. For expenses imported from Sage Intacct, it is filled from Sage and overwritten on later imports. |
| `Krow__Expense_Report_Date__c` | Expense Report Date | Date | The date of the expense report. Required; defaults to today on new records and can be changed. Used as the bill and due date when posted to QuickBooks or Xero. For expenses imported from Sage Intacct, it is the Sage creation date. |
| `Krow__Krow_Project__c` | Project | Lookup(Klient Project) | The Klient Project this expense report belongs to. Only projects that are not archived can be selected. Setting or changing it fills Project Owner with the project’s owner; clearing it also clears Project Owner. When the Project changes, Klient PSA moves every Expense Line on the report to the same project.<br>⚙ **Setting: Changing it updates Project Owner and the Project on every Expense Line** — [How it works](#calc-project) |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The Project Resource who incurred the expense. If blank on a new report, it is filled with the record owner’s Project Resource. It drives sharing with the resource’s manager and identifies the payee when posted to QuickBooks, Xero or Sage Intacct.<br>⚙ **Defaulted from the owner’s Project Resource when blank on create** — [How it works](#calc-project) |
| `Krow__Project_Owner__c` | Project Owner | Lookup(User) | The owner of the expense’s Project, filled automatically. Not refreshed if the project’s owner changes later. With Share Expense with Project Manager on, this user gets edit access.<br>⚙ **Copied from the Project’s owner when Project is set or changed** — [How it works](#calc-project) |
| `Krow__Approval_Status__c` | Approval Status | Picklist | The approval state: Submitted, Recalled, Rejected or Approved (blank until submitted). Moving to Approved adds the report’s costs to the project’s Expense Cost and, when enabled, posts the expense to QuickBooks, Xero or Sage Intacct; moving away from Approved removes the cost again. Expense Lines cannot be deleted while the report is Submitted or Approved, and invoices with Invoice Approved Expenses Only ticked pick up only Approved expenses.<br>⚙ **Setting: Approved adds cost to the project and triggers accounting sync** — [How it works](#calc-approval) |
| **Financial Totals** |  |  |  |
| `Krow__Expense_Total__c` | Expense Total | Roll-Up Summary (SUM Expense Line) | Total Expense Amount of all Expense Lines, billable and non-billable. It does not add the tax of Excluding Tax lines; see Total Amount for that.<br>⚙ **Roll-up: sum of Expense Amount on all Expense Lines** — [How it works](#calc-totals) |
| `Krow__Billable_Total__c` | Billable Total | Roll-Up Summary (SUM Expense Line) | Total Expense Amount of the Expense Lines with Billable? ticked. Like Expense Total, it excludes tax added on Excluding Tax lines.<br>⚙ **Roll-up: sum of Expense Amount where Billable? is ticked** — [How it works](#calc-totals) |
| `Krow__Non_Billable_Total__c` | Non-Billable Total | Roll-Up Summary (SUM Expense Line) | Total Expense Amount of the Expense Lines without Billable? ticked. Billable Total + Non-Billable Total always equals Expense Total.<br>⚙ **Roll-up: sum of Expense Amount where Billable? is not ticked** — [How it works](#calc-totals) |
| `Krow__Total_Amount__c` | Total Amount | Roll-Up Summary (SUM Expense Line) | Total of the lines’ Total Amount, that is, including tax. It can be higher than Expense Total when some lines have Tax Type Excluding Tax.<br>⚙ **Roll-up: sum of Total Amount (tax-inclusive) on all Expense Lines** — [How it works](#calc-totals) |
| **Integration & Sync** |  |  |  |
| `Krow__Intacct_Expense_Id__c` | Intacct Expense Id | Text(30) | The Sage Intacct record number created when this expense was synced from Klient to Sage Intacct. Expenses with this value are skipped by the Get Sage Expense Record import.<br>⚙ **Set by the Sage Intacct expense sync** — [How it works](#calc-sync) |
| `Krow__QB_Expense_Id__c` | QB Expense Id | Text(25) | The QuickBooks bill ID created when this expense was posted to QuickBooks. Once it has a value the expense is not posted again.<br>⚙ **Set when the expense is posted to QuickBooks** — [How it works](#calc-sync) |
| `Krow__Accounting_System_Bill_Id__c` | Accounting System Bill Id | Text(255) | The QuickBooks bill ID of an expense imported with Get QB Bill Record (bill ID-QuickBooks project ID when a bill is split by project). Such expenses are never posted back to QuickBooks.<br>⚙ **Set by the QuickBooks bill import** — [How it works](#calc-sync) |
| `Krow__Accounting_System_Purchase_Id__c` | Accounting System Purchase Id | Text(255) | The QuickBooks purchase ID of an expense imported with Get QB Purchase Record (purchase ID-QuickBooks project ID when a purchase is split by project). Used to match later imports.<br>⚙ **Set by the QuickBooks purchase import** — [How it works](#calc-sync) |
| `Krow__Accounting_System_Expense_Id__c` | Accounting System Expense Id | Text(255) | The Sage Intacct record number of an expense imported with Get Sage Expense Record. Later imports use it to find and update the expense.<br>⚙ **Set by the Sage Intacct expense import** — [How it works](#calc-sync) |
| `Krow__Xero_Expense_Claim_Id__c` | Xero Id | Long Text Area | The ID of the bill created in Xero when the expense was posted on approval, or the error text if posting failed. Despite the API name, expenses go to Xero as bills.<br>⚙ **Set when the expense is posted to Xero** — [How it works](#calc-sync) |
| `Krow__Expense_External_Id__c` | Expense External Id | Text(100) (External ID, Unique) | A unique identifier from an outside system. The Import Expenses CSV uses it to update an existing expense instead of creating a new one; rows without it always create new expenses. Not case-sensitive. |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area | The outcome of the latest sync to Sage Intacct or QuickBooks: a success message (Sage adds the last synced date) or the error returned. Xero results go to Xero Id instead.<br>⚙ **Set by the Sage Intacct and QuickBooks expense sync** — [How it works](#calc-sync) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Globally unique record identifier. |
| `OwnerId` | Owner ID | Lookup(User,Group) | User or queue who owns the expense, normally the person who created it. When Project Resource is blank on create, it is filled with the owner’s Project Resource. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of the expense report in a multi-currency org. Line amounts are converted into the project currency when added to the project’s Expense Cost. Imported QuickBooks and Sage Intacct expenses take the source transaction’s currency. |
| `CreatedById` | Created By ID | Lookup(User) | User who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When a user or automation (for example a sync result update) last modified this record. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA or by Salesforce. If you type into one of them, the next update overwrites it.

### 1. Expense totals from Expense Lines

The four totals are Salesforce roll-up summaries of the report’s Expense Lines. They recalculate immediately whenever a line is added, changed or deleted.

| **Field** | **Adds up** | **Lines** |
| --- | --- | --- |
| Expense Total | Expense Amount | All lines |
| Billable Total | Expense Amount | Billable? ticked |
| Non-Billable Total | Expense Amount | Billable? not ticked |
| Total Amount | The line’s Total Amount: Expense Amount when Tax Type is Including Tax, Expense Amount + Tax Amount when it is Excluding Tax | All lines |

**Example.** Line 1: Expense Amount 100, Tax Type Including Tax, Tax Amount 10, billable. Line 2: Expense Amount 50, Tax Type Excluding Tax, Tax Amount 5, not billable. Expense Total = **150**, Billable Total = **100**, Non-Billable Total = **50**, Total Amount = 100 + 55 = **155**. Only Total Amount includes the tax added on line 2.

### 2. What approval changes

Approval Status is set by your approval process, the Import Expenses CSV or the API. Klient PSA reacts to it as follows.

| **When** | **What happens** |
| --- | --- |
| The report becomes Approved (on create or on change) | The Pre-Tax Amount of every Expense Line with a Project is added to that project’s Expense Cost, converted into the project currency in multi-currency orgs. The expense is also posted to the accounting system, when enabled (see topic 4). |
| The report moves from Approved to any other value | The same amounts are subtracted from Expense Cost (never below zero). |
| An Approved report is deleted | Its lines’ Pre-Tax Amount is subtracted from Expense Cost. |
| The report is Submitted or Approved | Its Expense Lines cannot be deleted. Later QuickBooks imports do not overwrite it. |
| An invoice has Invoice Approved Expenses Only ticked (defaulted from the Organization, on by default) | Only billable lines of Approved reports are added to the invoice. |

**Example.** A report has two lines on Project A with Pre-Tax Amount 100 and 50. Project A’s Expense Cost is 1,000. Approving the report makes Expense Cost **1,150**; recalling it afterwards brings it back to **1,000**.

### 3. Project, Project Owner and Project Resource

- **Project Owner** is copied from the Project’s owner when the expense is created with a Project or its Project changes, but only when that owner is a user (a queue is skipped). If Project is blank, Project Owner is cleared. It is not refreshed when the project’s own owner changes later.
- **Changing the Project** to another project moves every Expense Line on the report to that project.
- **Project Resource**, if left blank on a new report, is filled with the Project Resource linked to the record owner’s user.
- **Sharing**: with Share Expense with Project Manager ticked in Klient User Configuration (the default), the Project Owner gets edit access to the expense; the previous Project Owner’s access is removed when it changes.

**Example.** Tom creates an expense on Project A (owned by Maria) and leaves Project Resource blank. On save, Project Resource = **Tom’s Project Resource** and Project Owner = **Maria**. Tom then changes the Project to Project B (owned by Li): Project Owner becomes **Li** and every Expense Line on the report moves to **Project B**.

### 4. Accounting system IDs and Sync Result

Expenses flow to and from accounting systems in two directions. Each direction has its own ID field, so you can tell where an expense came from.

| **Field** | **Direction** | **Filled when** |
| --- | --- | --- |
| Intacct Expense Id | Klient to Sage Intacct | An Approved expense is synced to Sage Intacct (Sync Expense ticked in Intacct Integration and Send to Intacct ticked on the project) |
| QB Expense Id | Klient to QuickBooks | An expense becomes Approved with Enable QBintegration and Sync Expense ticked in QB Integration Detail. Its reimbursable lines are posted as a bill |
| Xero Id | Klient to Xero | An expense becomes Approved with Enable Xero Integration ticked. Its reimbursable lines are posted as a bill; errors are stored here too |
| Accounting System Bill Id | QuickBooks to Klient | Get QB Bill Record imports a QuickBooks bill |
| Accounting System Purchase Id | QuickBooks to Klient | Get QB Purchase Record imports a QuickBooks purchase |
| Accounting System Expense Id | Sage Intacct to Klient | Get Sage Expense Record imports a Sage expense report |
| Sync Result | Klient to Sage Intacct or QuickBooks | After each sync: a success message or the error returned |

- An expense that already has a QB Expense Id or an Accounting System Bill Id is not posted to QuickBooks.
- An incoming Sage expense whose record number matches an Intacct Expense Id is skipped, so expenses that started in Klient are not overwritten.
- When Import Mapped Expenses Only is ticked in Intacct Integration, a Sage expense with no lines mapped to both a Klient project and an expense type is not imported, and a previously imported one is deleted.
- QuickBooks bills and purchases with lines for several mapped projects create one expense per project, keyed as the QuickBooks ID, a hyphen and the QuickBooks project ID.

**Example.** QuickBooks bill 145 has lines for two mapped projects (QuickBooks project IDs 12 and 30). Get QB Bill Record creates two expenses with Accounting System Bill Id **145-12** and **145-30**. Neither is ever posted back to QuickBooks.

**Example.** A Klient expense is approved with QuickBooks integration enabled. It is posted as a bill, QB Expense Id is filled with the bill ID and Sync Result reads **Record Synced Successfully.** Because QB Expense Id now has a value, the expense is not posted again.

​

## Buttons & Components

### Clone Expense

This button is no longer available: it opens a page that only shows "No Longer Available". To copy an expense report, use the standard Clone action.

​

### Import Expenses

A button on the Expenses list view that opens the Import Expenses page. Choose a CSV file and click **Import Expenses** to create expense reports and their Expense Lines in bulk. Rows that carry an Expense External Id update the matching existing expense instead of creating a duplicate. The import runs in the background and returns you to the Expenses list.

​

### Import From Expensify

This button is no longer available: it opens a page that only shows "No Longer Available". Expensify import is not supported.

​

### Get QB Bill Record

A mass-action button that fetches Bill records from QuickBooks to create corresponding expense entries in Klient.

​

### Get QB Purchase Record

A mass-action button that fetches Purchase records from QuickBooks to create corresponding expense entries in Klient.

​

### Get Sage Expense Record

A mass-action button that fetches Expense records from Sage Intacct to create corresponding expense entries in Klient.

​

### Print Expenses

A record button that opens the Print Expenses page in a new window for printing the expense report.

​

### Manage Sharing

A record button that recalculates the automatic sharing of the expense, so it is shared again with its Project Owner and, when Share Expense with Manager is enabled, with the resource’s manager, then returns you to the expense. It does not open a page where you choose who to share with. The button is not on the Expense page layout by default; an administrator can add it.

​

### Expense Record Page

The Lightning record page for expenses. The header shows an Approval Status path that tracks the report through Submitted, Recalled, Rejected and Approved, and the page has three tabs: Details, Add Expense Line and Related.

​

### Add Expense Line

A tab on the Expense record page for adding Expense Lines to the report directly from the expense. You enter the line details (project, task, expense type and amount), attach receipts, and save the line to this expense. It works on desktop and mobile.

​

### Submit for Approval

The standard Submit for Approval action on the expense record, used to send the report into your organisation’s expense approval process. The Approval History related list shows each approval step.

---

# Related Articles

[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Expense Line](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-line-object-reference&tab=helparticle)
