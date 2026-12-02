---
title: "Expense Line"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXIrKAO"
keywords: "single expense, itemized expense, expense item, receipt line, cost line, add an expense line, billable expense, reimbursable cost, mileage line, one line on an expense report"
---

# Expense Line

> Reference for the Expense Line object (Krow__Expense_Line__c): an itemized cost line under an Expense, with amount, tax, allocation, billing, multi-currency and accounting fields.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXIrKAO)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Field Sets](#field-sets)
  - [Buttons & Components](#buttons-components)

    - [Edit Expense Line](#btn-edit-expense-line)
    - [Expense Line Record Page](#btn-record-page)
    - [New Expense Line](#btn-new-expense-line)

  - [Validation Rules](#validation-rules)

    - [Cannot Enter Negative Amount](#vr-negative-amount)
    - [Less Than Max Amount](#vr-max-amount)

- [Related Articles](#related-articles)

---

# Expense Line - Klient PSA Basics

An Expense Line is a single itemized cost recorded against an Expense Report. Each line captures the amount, date, type, and project/task allocation of one reimbursable or billable expense.

---

# Description

The **Expense Line** object (`Krow__Expense_Line__c`) represents an individual cost item submitted as part of an Expense Report. Each Expense Line records a single expense's amount, date, expense type, merchant, and tax treatment, along with how the cost should be allocated to a Project, Task, Account, Department, or Practice.

Expense Lines are children of the Expense object (`Krow__Expense_Krow__c`) through a master-detail relationship (the field on the Expense Line is labelled Expense Report), so each line inherits the sharing and lifecycle of its parent Expense. The object supports billable and reimbursable flagging, multi-currency capture (foreign amount, exchange rate, and foreign currency), tax handling, mileage/distance-based expenses, and synchronization with external accounting systems such as QuickBooks, Sage Intacct, and Xero.

​

## Good to know

- Each Expense Line belongs to one **Expense** via the **Expense Report** master-detail field. The line's sharing and visibility are controlled by its parent Expense.
- The **Expense Type** lookup is required, and an Expense Type cannot be deleted while Expense Lines reference it. The **Limit** field on the Expense Type sets the maximum allowable Expense Amount, enforced by validation; if Limit is blank, no maximum is enforced. The Expense Type also sets the line's defaults on entry (see [What the Expense Type sets up](#calc-type)).
- **Total Amount** is a formula: when the Tax Type is "Including Tax" it equals the Expense Amount; otherwise it equals the Expense Amount plus the Tax Amount.
- **Pre-Tax Amount** is a formula calculated as Total Amount minus Tax Amount, treating blank values as zero.
- The **Task** lookup only accepts tasks that belong to the Project selected on the Expense Line. The **Project** lookup suggests only non-archived projects, but this filter is optional, so an archived project can still be selected.
- Multi-currency expenses can be captured using the **Foreign Amount**, **Foreign Currency**, and **Exchange Rate** fields.
- Mileage-style expenses can be recorded using **Distance**, **Expense Rate**, and **Rate Unit** (Mile(s) or Km(s)).
- The accounting system ID fields are populated automatically once a line is successfully synced: **Accounting System Bill Line Id**, **Accounting System Purchase Line Id** and **Accounting System Txn Id** for QuickBooks, **Accounting System Expense Line Id** for Sage Intacct, and **Xero Receipt Id** for Xero.

​

## Data Model

The Expense Line object is a child of the Expense and references several Klient PSA records. Below are its parent object, the records it looks up to, and the objects that link back to it:

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Expense (parent) | `Krow__Expense_Krow__c` | The parent Expense this line belongs to, through the Expense Report field (master-detail). Lines appear in the Expense Lines related list on the Expense. |
| Expense Type | `Krow__Expense_Type__c` | Lookup (required) through the Expense Type field. Sets the type and maximum amount (Limit) for the line. An Expense Type cannot be deleted while lines use it. |
| Klient Project | `Krow__Project__c` | Lookup through the Project field. The project the expense is allocated to; lines show in the project's Expense Lines related list. |
| Klient Task | `Krow__Task__c` | Lookup through the Task field. Limited to tasks of the selected project. |
| Account | `Account` | Lookup through the Account field. The customer account associated with the expense. |
| Department | `Krow__Department__c` | Lookup through the Department field. The department the expense is allocated to. |
| Practice | `Krow__Practice__c` | Lookup through the Practice field. The practice the expense is allocated to. |
| Invoice Expense Item (child) | `Krow__Invoice_Expense_Item__c` | Linked through its Expense Item lookup (related list Invoice Expense Items). Records the expense line when it is billed on an invoice. |
| Vendor Expense Item (child) | `Krow__Vendor_Expense_Item__c` | Linked through its Expense Item lookup (related list Vendor Expense Items). Links the expense line to a vendor payment. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Expense_Line__c | ***Expense Line*** | ***Krow*** | ***40*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Expense Line | Auto Number (EL{00000000}) | The unique reference Salesforce gives each Expense Line when it is saved, for example EL00000123. It cannot be edited. It is also sent as the line reference when expense claims are pushed to Xero. |
| `Krow__Expense__c` | Expense Report | Master-Detail(Expense Report) | The Expense Report this line belongs to. Required; it cannot be changed after saving. The line takes its sharing and Project from the report. Lines cannot be deleted while the report is Submitted or Approved, and deleting the report deletes them. |
| `Krow__Expense_Type__c` | Expense Type | Lookup(Expense Type) | The kind of expense, such as Hotel or Mileage. Required. On entry it sets up the line: Billable? follows the type’s Billable Default, Reimbursable? follows Default to Reimbursable, Merchant shows only with Display Merchant, Tax Type and Tax Amount only with Include Tax, a receipt is required with Receipt Required, and Mileage types use distance-and-rate entry. Expense Amount cannot exceed the type’s Limit. A type in use cannot be deleted.<br>⚙ **Setting: controls the line’s defaults on entry and caps Expense Amount at its Limit** — [How it works](#calc-type) |
| `Krow__Expense_Item__c` | Expense Item | Picklist | Optional sub-category. Shipped values: Airfare, Meals, Travel (admins can edit the list). Not on the expense entry screen; filled through the Klient API or when added to the page layout. Sent to Xero with bills, matched by name to a Xero item code. |
| `Krow__Merchant__c` | Merchant | Picklist | Where the expense was incurred. Shown on the entry screen only when the Expense Type has Display Merchant ticked, otherwise saved blank. Ships with one sample value (ABC Taxi): replace it with your merchants. Sent to Xero as the receipt contact. |
| `Krow__Description__c` | Description | Long Text Area(500) | A free-text description of what this expense line was for, up to 500 characters. Shown by default on the Add Expense Line form (Expense Line Edit field set). The CSV expense import cuts longer text to 500 characters; the Expense API rejects it. As a long text area it cannot be used in report filters. |
| **Amounts & Tax** |  |  |  |
| `Krow__Expense_Amount__c` | Expense Amount | Currency(18, 2) | The expense amount in the Expense Report’s currency. Required, 0 by default, never negative or above the Expense Type’s Limit. Whether it includes tax depends on Tax Type.<br>⚙ **Calculated on entry for mileage and foreign-currency lines; typed otherwise** — [How it works](#calc-mileage) |
| `Krow__Tax_Amount__c` | Tax Amount | Currency(18, 2) | The tax or VAT on the expense. Shown on the entry screen only when the Expense Type has Include Tax ticked, otherwise saved as 0. With Including Tax it is part of the Expense Amount; with Excluding Tax it is added on top. |
| `Krow__Tax_Type__c` | Tax Type | Picklist | Says whether the Expense Amount already includes the Tax Amount. Values: Including Tax (default) and Excluding Tax; a blank value is set to Including Tax when the line is saved. It decides Total Amount and Pre-Tax Amount, and so the amounts used on customer invoices, vendor invoices and the project’s expense costs. Shown on the entry screen only when the Expense Type has Include Tax ticked.<br>⚙ **Setting: controls whether tax is inside or on top of the Expense Amount** — [How it works](#calc-tax) |
| `Krow__Total_Amount__c` | Total Amount | Formula (Currency) | The line amount including tax. Blank amounts count as 0. The Expense Report’s Total Amount adds up this field.<br>⚙ **Expense Amount when Tax Type is Including Tax; otherwise Expense Amount + Tax Amount** |
| `Krow__Pre_Tax_Amount__c` | Pre-Tax Amount | Formula (Currency) | The line amount without tax. This is the amount used on customer invoices, vendor invoices and the project’s expense costs.<br>⚙ **Total Amount - Tax Amount (blanks count as 0)** |
| **Dates & Allocation** |  |  |  |
| `Krow__Expense_Date__c` | Expense Date | Date | The date the expense was incurred. Required; the entry screen suggests today. It decides which date range the line falls into when customer or vendor invoices are generated, and is copied to the invoice or vendor invoice item. |
| `Krow__Project__c` | Project | Lookup(Klient Project) | The Klient Project the expense is charged to. It decides which invoices and project expense costs the line counts in. Archived projects are hidden in the lookup by default.<br>⚙ **Copied from the Expense Report and kept in step with it** — [How it works](#calc-project) |
| `Krow__Task__c` | Task | Lookup(Klient Task) | Optional Klient Task the expense relates to. Only tasks of the line’s Project can be chosen; on the entry screen the task list loads once a Project is selected. |
| `Krow__Account__c` | Account | Lookup(Account) | The customer account for the expense, sent to QuickBooks as the customer. A manually chosen Account is replaced by the Project’s. Invoicing by account uses the Project’s Account, not this field.<br>⚙ **Filled from the Project’s Account** — [How it works](#calc-project) |
| `Krow__Department__c` | Department | Lookup(Department) | The department the expense is allocated to. Not filled by Klient PSA. Used by the Sage Intacct integration: sent as the department on exported expenses and filled on imported ones. |
| `Krow__Practice__c` | Practice | Lookup(Practice) | The practice the expense is allocated to. Not filled by Klient PSA. Sent as the class when expenses are exported to Sage Intacct. |
| **Billing & Status** |  |  |  |
| `Krow__Billable__c` | Billable? | Checkbox | Whether the expense is recharged to the customer. Ticked lines with a Project can be invoiced once; unticked lines are never invoiced and add to the project’s Non-Billable Expense Cost (Logged), which reduces Margin(Logged). It picks Billable Total or Non-Billable Total on the Expense Report. The field default is ticked, but the entry screens apply the Expense Type’s Billable Default (the classic page first copies the Project’s Billable).<br>⚙ **Setting: controls invoicing and Non-Billable Expense Cost (Logged)** — [How it works](#calc-billing) |
| `Krow__Reimbursable__c` | Reimbursable? | Checkbox | Whether the person who incurred the expense is paid back. Unticked by default; choosing an Expense Type sets it from the type’s Default to Reimbursable. Only reimbursable lines are picked up by batch vendor invoices for a vendor’s resources, and only they are sent in QuickBooks or Xero expense claim exports. Lines imported from QuickBooks purchases or bills are ticked.<br>⚙ **Setting: controls vendor invoices and QuickBooks/Xero expense claims** — [How it works](#calc-billing) |
| `Krow__Invoiced__c` | Invoiced | Checkbox | Ticked when the line is on a customer invoice, so later invoice runs skip it; cleared if its invoice expense item is excluded or deleted. Do not change it by hand.<br>⚙ **Set when the line is included on an invoice** — [How it works](#calc-billing) |
| `Krow__Vendor_Paid__c` | Vendor Paid | Checkbox | Ticked when the line is on a vendor invoice (Vendor Payment); cleared if its vendor expense item is excluded or deleted. Shows which expenses were already passed on for payment.<br>⚙ **Set when the line is included on a vendor invoice** — [How it works](#calc-billing) |
| **Multi-Currency & Mileage** |  |  |  |
| `Krow__Foreign_Amount__c` | Foreign Amount | Number(18, 2) | Multi-currency orgs: the amount on the receipt, in the Foreign Currency. The entry screen converts it into the Expense Amount; nothing recalculates it after saving.<br>⚙ **Drives Expense Amount: Foreign Amount / Exchange Rate x report currency rate** — [How it works](#calc-currency) |
| `Krow__Foreign_Currency__c` | Foreign Currency | Text(100) | Multi-currency orgs: the ISO code of the currency paid in, for example EUR, picked from the org’s active currencies. Changing it re-fills the Exchange Rate and recalculates the Expense Amount.<br>⚙ **Defaults to the Expense Report’s currency** — [How it works](#calc-currency) |
| `Krow__Exchange_Rate__c` | Exchange Rate | Number(16, 8) | Multi-currency orgs: the rate that turns the Foreign Amount into the Expense Amount. It is a rate against your corporate currency, not the report’s currency, and can be overwritten.<br>⚙ **Pre-filled from Setup > Manage Currencies; saved to 3 decimals** — [How it works](#calc-currency) |
| `Krow__Distance__c` | Distance | Number(8, 2) | Mileage expense types (Category Mileage or Mileage/Fuel): the distance travelled, in the line’s Rate Unit.<br>⚙ **Drives Expense Amount: Distance x Expense Rate** — [How it works](#calc-mileage) |
| `Krow__Expense_Rate__c` | Expense Rate | Currency(18, 3) | Mileage expense types: the price per mile or kilometre. Stored on the line, so later changes to the Expense Rate record do not alter saved lines.<br>⚙ **Copied from the Expense Type’s active Expense Rate for the Rate Unit** — [How it works](#calc-mileage) |
| `Krow__Rate_Unit__c` | Rate Unit | Picklist | Mileage expense types: the unit the Distance is in. Values: Mile(s), Km(s). Choosing a unit picks the matching Expense Rate of the Expense Type; Mile(s) is used when the type has none. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Multi-currency orgs only: the currency of the line’s amounts. The Add/Edit Expense Line screen always sets it to the Expense Report’s currency; the currency paid in is held in Foreign Currency. |
| **Integration Fields** |  |  |  |
| `Krow__Expense_Line_External_Id__c` | Expense Line External Id | Text(100) (External ID, Unique) | Your own unique reference for the line (not case-sensitive). The CSV expense import matches on it to update the existing line instead of creating a duplicate; it can also be set through the Expense API. |
| `Krow__Inserted__c` | Inserted | Date/Time | Legacy field from the Expensify expense import. No longer used. |
| `Krow__Item_Id__c` | Item Id | Picklist | Legacy Sage Intacct item code. Not used by Klient PSA. |
| `Krow__Xero_Receipt_Id__c` | Xero Receipt Id | Long Text Area(32768) | The Xero Receipt ID of this line, or the error Xero returned (starting ’Error-->’). Used to attach the receipt to the Xero expense claim. Do not edit it.<br>⚙ **Set by the Xero sync** — [How it works](#calc-sync) |
| `Krow__Accounting_System_Bill_Line_Id__c` | Accounting System Bill Line Id | Text(255) | The ID of the QuickBooks bill line this expense line came from, so later imports update the line instead of duplicating it.<br>⚙ **Set by the QuickBooks bill import** — [How it works](#calc-sync) |
| `Krow__Accounting_System_Purchase_Line_Id__c` | Accounting System Purchase Line Id | Text(255) | The ID of the QuickBooks purchase line (card or cheque payment) this line came from. Older bill imports may also have stored bill line IDs here.<br>⚙ **Set by the QuickBooks purchase import** — [How it works](#calc-sync) |
| `Krow__Accounting_System_Txn_Id__c` | Accounting System Txn Id | Text(255) | The ID(s) of the QuickBooks transactions linked to this line’s bill line, comma-separated when there are several. Only reimbursable lines are sent.<br>⚙ **Set by the QuickBooks bill export** — [How it works](#calc-sync) |
| `Krow__Accounting_System_Expense_Line_Id__c` | Accounting System Expense Line Id | Text(255) | The Sage Intacct record number of the expense line this line came from, so later imports update it instead of duplicating it.<br>⚙ **Set by the Sage Intacct expense import** — [How it works](#calc-sync) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique 18-character Salesforce ID of this expense line. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this expense line. |
| `CreatedDate` | Created Date | Date/Time | When this expense line was created. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this expense line was last changed, by a user or by automation such as an accounting sync. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA or an accounting integration, or change how Klient PSA treats the line. Two rules apply throughout:

- **Entry-screen values are fixed when the line is saved.** The Expense Type defaults, the mileage amount and the currency conversion are worked out on the expense entry screen. Changing the Expense Type, its Expense Rate records or the currency rates in Setup later does not change lines already saved.
- **Pre-Tax Amount is the amount that travels.** Customer invoices, vendor invoices and the project’s expense costs use the line’s Pre-Tax Amount, so Tax Type decides whether tax is in those figures.

### 1. What the Expense Type sets up

When a user picks an Expense Type on the expense entry screen, Klient PSA reads these settings from it:

| **Expense Type setting** | **Effect on the line** |
| --- | --- |
| Billable Default | Billable ticks Billable?; Not Billable clears it |
| Default to Reimbursable | Ticks or clears Reimbursable? |
| Display Merchant | Shows Merchant; otherwise Merchant is saved blank |
| Include Tax | Shows Tax Type, Tax Amount and Total Amount; otherwise Tax Amount is saved as 0 and Tax Type is Including Tax |
| Receipt Required | The line cannot be saved until a receipt file is attached |
| Category Mileage or Mileage/Fuel | Amount entry switches to Distance x rate (see [3. Mileage lines](#calc-mileage)) |
| Limit | Checked on every save: the line is rejected when Expense Amount is above the Limit. Blank Limit = no cap |

The Limit check uses Expense Amount, not Total Amount, so tax added on top with Excluding Tax is not counted against it.

**Example.** Expense Type Meals has a Limit of 50 and Billable Default = Not Billable. Expense Amount **60** is rejected ("The amount entered is greater than the maximum allowable for this expense type."). Expense Amount **45** with Excluding Tax and Tax Amount 9 is accepted: Total Amount is 54, above the Limit, but only Expense Amount is checked. Billable? is cleared automatically.

### 2. Tax Type, Total Amount and Pre-Tax Amount

| **Tax Type** | **Total Amount** | **Pre-Tax Amount** |
| --- | --- | --- |
| Including Tax (default; also used when blank) | Expense Amount | Expense Amount - Tax Amount |
| Excluding Tax | Expense Amount + Tax Amount | Expense Amount |

- **On the line’s Expense Report:** Total Amount adds up the lines’ Total Amount (always with tax). Expense Total, Billable Total and Non-Billable Total add up Expense Amount, which includes tax only on Including Tax lines.
- **Elsewhere:** Pre-Tax Amount is carried onto invoice expense items and vendor invoice expense items, and into the project’s Expense Cost and Non-Billable Expense Cost (Logged).

**Example.** Expense Amount 120, Tax Amount 20. With Including Tax: Total Amount **120**, Pre-Tax Amount **100**, so 100 goes on the invoice. With Excluding Tax: Total Amount **140**, Pre-Tax Amount **120**, so 120 goes on the invoice.

### 3. Mileage lines

For an Expense Type with Category Mileage or Mileage/Fuel, the entry screen lists the Rate Units of the type’s active Expense Rate records (a general rate before project-specific ones). Picking a Rate Unit copies that record’s rate into Expense Rate (3 decimals). The user enters Distance, and Expense Amount = **Distance x Expense Rate**. In multi-currency orgs the currency is locked and Foreign Amount is set to the same value. If the type has no active Expense Rate, the unit is Mile(s) with a rate of 0.

**Example.** Expense Type Mileage has an active Expense Rate of 0.670 per Mile(s). Distance 120.00 gives Expense Amount = 120.00 x 0.670 = **80.40**. If the Expense Rate record is later changed to 0.700, this line stays at 80.40.

### 4. Expenses paid in another currency

Multi-currency orgs only. On the Add/Edit Expense Line screen the user picks the currency the receipt was paid in (Foreign Currency, which starts as the Expense Report’s currency) and types the Foreign Amount. Exchange Rate is pre-filled with that currency’s conversion rate from Setup > Manage Currencies, which is a rate against your corporate currency, and can be overwritten. Klient PSA then fills:

**Expense Amount = Foreign Amount / Exchange Rate x the Expense Report currency’s conversion rate**

The screen recalculates when the currency, Foreign Amount or Exchange Rate changes. An Exchange Rate of 0 gives an Expense Amount of 0. The line’s own currency (Currency ISO Code) is always the Expense Report’s currency.

**Example.** Corporate currency USD; Expense Report in GBP (rate 0.80); receipt paid in EUR (rate 0.90). Foreign Amount 90.00, Exchange Rate 0.90: Expense Amount = 90.00 / 0.90 x 0.80 = **80.00** GBP. Had the report been in USD (rate 1), Expense Amount would be **100.00**.

### 5. Project and Account

- **Project:** on create, a blank Project is filled from the Expense Report’s Project. When the report’s Project is changed, every line on the report moves to the new Project.
- **Account:** on create, when the line has a Project, Account = the Project’s Account, replacing anything entered (and blank if the Project has no Account). On later saves, Account is reset to the Project’s Account when Project changes or Account is blank; otherwise your value is kept.

**Example.** A line is created on project P1 (Account Acme) with Globex chosen as Account: it is saved with Account **Acme**. The line is later moved to project P2 (Account Initech): Account becomes **Initech**.

### 6. Billing, reimbursement and invoice status

| **Field** | **What it does** |
| --- | --- |
| Billable? ticked | Eligible for customer invoices when the line has a Project, Invoiced is unticked and the Expense Date is in the invoice range (the invoice can be limited to approved reports). Counts in the report’s Billable Total. |
| Billable? unticked | Never invoiced. Counts in the report’s Non-Billable Total. Its Pre-Tax Amount (in the project currency) is added to the project’s Non-Billable Expense Cost (Logged) as soon as the line is saved, whatever the report’s approval status; Margin(Logged) subtracts it. |
| Reimbursable? ticked | Eligible for batch vendor invoices for a vendor’s resources, and included in QuickBooks and Xero expense claim exports. |
| Invoiced | Ticked when an invoice expense item is created for the line; follows the item’s Include box; cleared when the item is deleted. |
| Vendor Paid | Ticked when a vendor expense item is created for the line; follows the item’s Include box; cleared when the item is deleted. |

Lines on Approved reports also add their Pre-Tax Amount to the project’s Expense Cost. The **Recalculate Non-Billable Expense Cost (Logged)** utility rebuilds that total for one project.

**Example.** A project has two lines with Pre-Tax Amounts of 100 (billable) and 40 (non-billable). Non-Billable Expense Cost (Logged) = **40**. Untick Billable? on the 100 line: **140**. Then tick Billable? on the 40 line: **100**.

**Example.** A billable line of 100 is added to an invoice, so Invoiced is ticked and the next invoice run skips it. Untick Include on its invoice expense item: Invoiced is cleared and the next run picks the **100** up again.

### 7. Accounting integration IDs

| **Field** | **Filled by** | **Used for** |
| --- | --- | --- |
| Accounting System Bill Line Id | QuickBooks bill import (one line per account- or item-based bill line) | Matching on later imports |
| Accounting System Purchase Line Id | QuickBooks purchase import (one line per account- or item-based purchase line) | Matching on later imports; older bill imports also stored bill line IDs here |
| Accounting System Txn Id | QuickBooks bill export of reimbursable lines: the transactions QuickBooks linked to each bill line, or cleared when there are none | Reference only |
| Accounting System Expense Line Id | Sage Intacct expense import: the Intacct line record number | Matching on later imports |
| Xero Receipt Id | Xero sync: the receipt ID, or Xero’s error message | Building the Xero expense claim |

On each later import, matched lines are updated, and lines that are no longer in the accounting system are deleted. Expense Reports that are Submitted or Approved are skipped by the QuickBooks imports, and expense reports that were created in Klient PSA and sent to Sage Intacct are skipped by the Sage Intacct import. The Sage Intacct import only updates a line when its Expense Type, Expense Amount, Expense Date, Project, Department or Billable differs.

**Example.** A QuickBooks bill with **3** lines is imported: Klient PSA creates an Expense with 3 Expense Lines, each holding its bill line ID. Before the next import one bill line is removed in QuickBooks and another changes amount: the changed line is updated and the removed one is deleted, leaving **2** lines. If the Expense had been Submitted in the meantime, the import would leave all **3** lines untouched.

​

## Field Sets

The following field set is defined on the Expense Line (`Krow__Expense_Line__c`) object.

### Expense Line Edit (`Krow__Expense_Line_Edit`)

Used to create and edit expense lines from the Expense screen.

**Displayed fields (2):** Expense Report, Description.
**Also available to add (12):** Account, Created By, Created Date, Department, Distance, Expense Line External Id, Invoiced, Item Id, Practice, Task, Vendor Paid, Xero Receipt Id.

​

## Buttons & Components

### Edit Expense Line

In Lightning (desktop and mobile), clicking Edit on an Expense Line opens the Klient expense line form instead of the standard edit page. The form lets you change the date, expense type, amount, tax, distance and rate, foreign amount, currency and exchange rate, project and task, and attach receipts.

### Expense Line Record Page

The Lightning record page for Expense Lines on desktop and mobile, showing the highlights panel, a Details tab and the related lists.

### New Expense Line

A legacy Salesforce Classic list button. It does not create lines from the selected records: it only redirects to the old Expense Line entry page for the parent Expense, and that page now shows "No Longer Available". The button is not placed on the Expense page layout. To add lines, use the Expense screen in Klient PSA.

​

## Validation Rules

### Cannot Enter Negative Amount

The Foreign Amount and the Expense Amount cannot be negative. Error message: "You cannot enter a negative amount"

​

### Less Than Max Amount

The Expense Amount cannot exceed the Limit set on the selected Expense Type (no check when Limit is blank). Tax added on top with Excluding Tax is not counted. Error message: "The amount entered is greater than the maximum allowable for this expense type."

---

# Related Articles

[Expense](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Expense Type](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-type-object-reference&tab=helparticle)
[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Practice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=practices-object-reference&tab=helparticle)
