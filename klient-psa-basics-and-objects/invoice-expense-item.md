---
title: "Invoice Expense Item"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX7ZKAW"
keywords: "expense on an invoice, bill expenses to a customer, reimbursable expense line, expense billing line, charge an expense, expensed cost on invoice, pass-through expense"
---

# Invoice Expense Item

> Object reference for Krow__Invoice_Expense_Item__c: the billing line tying a reimbursable expense to a Klient PSA Invoice for inclusion, tax, and accounting sync.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX7ZKAW)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)

- [Related Articles](#related-articles)

---

# Invoice Expense Item Object - Klient PSA Basics

An Invoice Expense Item is a billing line that ties a reimbursable expense to an Invoice, so expensed costs can be reviewed, included, taxed, and synced to your accounting platform.

---

# Description

The **Invoice Expense Item** object (`Krow__Invoice_Expense_Item__c`) represents a single expense-based line item on a Klient PSA Invoice. Each record links a reimbursable expense (the **Expense Item**) to a parent **Invoice**, carrying the billable amount, the date the expense was incurred, and the resource or user who incurred it. Invoice Expense Items let billers selectively include expensed costs on a customer invoice and apply the appropriate tax and accounting treatment.

This object is a detail of the **Invoice** object through a master-detail relationship: its sharing is controlled by the parent Invoice, and each record is identified by an auto-number name in the format `IEI-{0000}`. Invoice Expense Items also support the write-off workflow and carry account-code mapping fields used when syncing invoice data to external financial platforms.

​

## Good to know

- Each Invoice Expense Item belongs to one parent **Invoice** through a master-detail relationship. The Invoice is required, and the record's sharing is controlled by its parent Invoice.
- The **Name** of each record is system-generated as an auto-number using the format `IEI-{0000}`.
- The **Include** checkbox controls whether the expense line counts toward the invoice. Only included lines are added to the Invoice's **Expense Amount**, which feeds the invoice subtotal. Ticking or unticking Include also ticks or unticks **Invoiced** on the related Expense Line. Lines added when the invoice is generated start ticked; lines created by hand start unchecked.
- The **Expense Item** lookup points to the originating Expense Line, which is how the line inherits its expense context. The **Product from Expense Type** formula shows the record ID of the Default Product set on that Expense Line's Expense Type (a text value, not a link to the product).
- The **Write-Off Line** and **Written-Off** fields are populated automatically by the write-off process. They should not be edited manually.
- The **Tax Type** picklist mirrors the tax types configured in your external financial platform. Leave it blank unless you want to manually override the default tax type for this line item.
- The **Entity Account Code Mapping** lookup lets you reference the account code relevant to the mapped Entity, which helps ensure accurate mapping when syncing to financial tools.
- The **Account Code Mapping** lookup lets you record the revenue type (account or item) for this expense line so it syncs to your external financial platform. It is separate from Entity Account Code Mapping.
- When an Invoice Expense Item is created for an Expense Line, that Expense Line is automatically marked **Invoiced**. Deleting the Invoice Expense Item clears Invoiced on the Expense Line again, so the expense can be billed on another invoice.

​

## Data Model

The Invoice Expense Item is a child (detail) record of the Klient Invoice and references several related records. Below are its key relationships:

| **Related Object** | **API Name** | **Relationship** | **Description** |
| --- | --- | --- | --- |
| Invoice | `Krow__Invoice__c` | Master-Detail (Parent) | The parent Invoice this expense line belongs to. Controls sharing of the Invoice Expense Item. |
| Expense Item | `Krow__Expense_Line__c` | Lookup | The originating expense line that this invoice line bills for. |
| Project Resource | `Krow__Project_Resources__c` | Lookup | The project resource who incurred the expense. |
| Write-Off Line | `Krow__Invoice_Additional_Item__c` | Lookup | The Invoice Additional Item generated when this line is written off. |
| Entity Account Code Mapping | `Krow__Account_Code_Mapping__c` | Lookup | The account code mapping used when syncing this line to external financial tools. |
| Account Code Mapping | `Krow__Account_Code_Mapping__c` | Lookup | The account code mapping that records the revenue type for this line when syncing to external financial platforms. |
| User | `User` | Lookup | The owner of the expense report this line came from. |
| Invoice Additional Item | `Krow__Invoice_Additional_Item__c` | Lookup (Child) | When this expense line is written off, the Invoice Additional Item created for the write-off points back to it through its Written-Off Expense field. |
| Invoice | `Krow__Invoice__c` | Roll-Up Summary (Parent) | The Invoice's Expense Amount field adds up the Amount of every Invoice Expense Item with Include ticked. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Invoice_Expense_Item__c | ***Invoice Expense Item*** | ***a1a*** | ***20*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Invoice Expense Item Name | Auto Number (IEI-{0000}) | System-generated reference number for this invoice expense line, in the format IEI-0001. It cannot be edited. |
| `Krow__Invoice__c` | Invoice | Master-Detail (Invoice) | The Invoice this expense line belongs to. Required. Klient PSA fills it in when it generates the invoice, and the line cannot be moved to another invoice afterwards. Sharing follows the invoice; deleting the invoice deletes its expense lines. |
| `Krow__Expense_Item__c` | Expense Item | Lookup(Expense Line) | The Expense Line this line bills for, filled in at invoice generation. Only billable, not-yet-invoiced expense lines are picked up. Creating this line ticks Invoiced on the Expense Line; deleting it clears Invoiced again. |
| `Krow__Amount__c` | Amount | Currency(16, 2) | The amount billed, copied once from the Expense Line’s Pre-Tax Amount (tax excluded). Later expense changes do not update it. It counts in the invoice’s Expense Amount only when Include is ticked.<br>⚙ **Copied from the Expense Line’s Pre-Tax Amount when the invoice is generated** — [How it works](#calc-amount) |
| `Krow__Date__c` | Date | Date | The date the expense was incurred, copied from the Expense Date of the linked Expense Line when the invoice is generated. The invoice document uses it as the currency conversion date. |
| `Krow__Include__c` | Include | Checkbox | Controls whether this line counts on the invoice. Generated lines start ticked; lines created by hand start unticked.<br>- Ticked: Amount counts in the invoice’s Expense Amount, the line is sent to your accounting system at sync, and it can be written off.<br>- Unticked: left out of all of these.<br>Changing Include sets Invoiced on the linked Expense Line to match, so unticking frees the expense for a later invoice. Bulk changes: Invoice Workspace.<br>⚙ **Setting: controls Expense Amount, accounting sync, write-off and the Expense Line’s Invoiced flag** — [How it works](#calc-include) |
| `Krow__Product_from_Expense_Type__c` | Product from Expense Type | Formula (Text) | The Default Product’s record ID (not its name) from the linked Expense Line’s Expense Type; blank if none. Sage Business Cloud Accounting uses it as product.<br>⚙ **Formula: Expense Item > Expense Type > Default Product (record ID)** |
| **Resource & User** |  |  |  |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The project resource who incurred the expense, copied from the expense report’s (Expense) Project Resource at invoice generation. Groups expenses by person on the invoice document when Formatting is ’Group By Person, then Task’. |
| `Krow__User__c` | User | Lookup(User) | The owner of the expense report (Expense) this line came from. It is copied when the invoice is generated. |
| **Write-Off** |  |  |  |
| `Krow__Written_Off__c` | Written-Off | Checkbox | Ticked by Write-Off in the Invoice Workspace and cleared by Un-Write-Off. Only included lines qualify. The line and its Amount stay; a negative Write-Off line is added to the invoice instead.<br>⚙ **Set by the Write-Off / Un-Write-Off actions in the Invoice Workspace** — [How it works](#calc-writeoff) |
| `Krow__Write_Off_Line__c` | Write-Off Line | Lookup(Invoice Additional Item) | The negative Write-Off Invoice Additional Item created when this line is written off. Cleared automatically when the write-off is reversed. Do not change it manually.<br>⚙ **Set by the Write-Off action in the Invoice Workspace** — [How it works](#calc-writeoff) |
| **Tax & Accounting Integration** |  |  |  |
| `Krow__Tax_Type__c` | Tax Type | Picklist | Optional tax code for this line, from the tax types set up for your accounting system. Leave blank to use the default tax type. When filled, the Xero sync sends it as the line’s tax type. Klient PSA never fills it. |
| `Krow__Entity_Account_Code_Mapping__c` | Entity Account Code Mapping | Lookup(Account Code Mapping) | Optional Account Code Mapping for the Entity (for example a department or class) this line belongs to in your accounting system. The QuickBooks Online sync sends its account code as the line’s Class. Never filled automatically. |
| `Krow__Account_Code_Mapping__c` | Account Code Mapping | Lookup(Account Code Mapping) | Optional mapping for the revenue account or item this line posts to in your accounting system; never filled automatically. Xero uses its account code over the Expense Type’s, QuickBooks Online as the item, Sage Intacct as the item ID. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique identifier for this record. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of this line’s Amount (multi-currency orgs only), copied from the linked Expense Line at invoice generation. It may differ from the invoice’s currency; the invoice document converts it using the line’s Date. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. For generated invoices this is the user who ran the invoice generation, or the batch’s running user. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last modified this record. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When a user last modified this record. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA when it generates the invoice (single, from the invoice screen, or in batch), or when you write a line off in the Invoice Workspace.

### 1. Amount and the invoice’s Expense Amount

Invoice generation creates one invoice expense line per billable, not-yet-invoiced Expense Line in the invoice period and copies its values once:

| **Field** | **Copied from the Expense Line** |
| --- | --- |
| Amount | Pre-Tax Amount, so tax is not included |
| Date | Expense Date |
| Currency ISO Code | The Expense Line’s currency (multi-currency orgs) |
| Include | Always ticked on generated lines |

- **Amount is not refreshed.** If the Expense Line changes after the invoice is generated, Amount keeps the original value.
- **Expense Amount on the Invoice** adds up Amount for the lines with Include ticked only.

**Example.** Three expense lines on an invoice: 120.00 (Include ticked), 80.00 (Include ticked), 50.00 (Include not ticked). The invoice’s Expense Amount = 120 + 80 = **200.00**.

### 2. What Include controls

| **Effect** | **Include ticked** | **Include unticked** |
| --- | --- | --- |
| Invoice’s Expense Amount | Amount counts | Left out |
| Invoice PDF and invoiced amounts | Line is read | Left out |
| Xero, QuickBooks Online, Sage Business Cloud Accounting and Accounting Seed syncs | Line is sent | Not sent |
| Write-Off in the Invoice Workspace | Allowed | Not allowed |
| Invoiced on the linked Expense Line (when Include changes) | Ticked | Cleared, so the next invoice generation can pick the expense up again |

You can include or exclude several lines at once from the Invoice Workspace.

**Example.** An invoice has expense lines of 120.00 and 80.00, both included: Expense Amount = **200.00**. Untick Include on the 80.00 line: Expense Amount drops to **120.00** and that Expense Line’s Invoiced is cleared, so the next invoice for the period can pick it up again.

### 3. Writing a line off

- **Write-Off** in the Invoice Workspace applies only to selected lines that are included and not already written off. It ticks Written-Off and adds an Invoice Additional Item with Type ’Write-Off’, Description ’Write-Off <line name>’, an Amount of minus this line’s Amount, and Include ticked. Write-Off Line links to that item.
- **The line itself is not changed.** Its Amount stays, so the invoice’s Expense Amount still shows it; the negative item brings the total down.
- **Un-Write-Off** clears Written-Off and deletes the Write-Off item, which empties Write-Off Line. You can also choose to untick Include, which releases the Expense Line from Invoiced.

**Example.** Line IEI-0005, Amount 80.00, included. After Write-Off: Written-Off is ticked and a **-80.00** ’Write-Off IEI-0005’ additional line is added. Expense Amount still shows the 80.00, and the invoice’s net total goes down by **80.00**.

​

---

# Related Articles

[Invoice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-object-reference&tab=helparticle)
[Expense Line](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-line-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Invoice Additional Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-additional-item-object-reference&tab=helparticle)
[Account Code Mapping](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-code-mapping-object-reference&tab=helparticle)
