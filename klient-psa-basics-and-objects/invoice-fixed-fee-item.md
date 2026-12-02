---
title: "Invoice Fixed-Fee Item"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX9BKAW"
keywords: "fixed fee line, fixed price line, milestone billing line, flat fee charge, deliverable billing, fixed-price invoice item, prepayment draw-down line, milestone payment"
---

# Invoice Fixed-Fee Item

> Reference for Krow__Invoice_Fixed_Fee_Item__c: a fixed-fee line on a Klient Invoice covering amounts, pricing, tax, prepayment, write-off, and accounting fields.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX9BKAW)*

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

# Invoice Fixed-Fee Item Object - Klient PSA Billing

An Invoice Fixed-Fee Item is a single fixed-fee line on a Klient Invoice. Each record captures a billable amount, optional product and pricing detail, tax, and the milestone or billing line it originated from.

---

# Description

The **Invoice Fixed-Fee Item** object (`Krow__Invoice_Fixed_Fee_Item__c`) represents an individual fixed-fee line item on a Klient **Invoice**. Each record carries its own billable Amount, an optional Product, Price Book, Quantity, Sales Price (Unit Price), Discount % and Markup %, and tax detail. Tax Amount and Total Amount are calculated automatically for the line, and the Amount of every line with Include ticked is added to the parent Invoice's Fixed Fee Amount.

Fixed-Fee Items are the mechanism Klient uses to bill amounts that are not derived from logged time — milestone and fixed-price task billing, Project Billing Line installments, and prepayment deposits billed to the customer. Write-offs and prepayment draw-downs are not recorded as Fixed-Fee Items: they are created as Invoice Additional Items. The object is a detail of the Invoice (master-detail), so its records are owned, shared, and deleted alongside their parent Invoice.

​

## Good to know

- An Invoice Fixed-Fee Item is always related to a parent **Invoice** through a master-detail relationship. The line inherits the Invoice's sharing and is deleted when the Invoice is deleted.
- The **Item Name** lookup points to a Klient **Task**, allowing a fixed-fee line to be traced back to the milestone or deliverable task that generated it.
- **Tax Amount** is a formula that combines the line-level Tax % with the parent Invoice's Tax %, and **Total Amount** is the formula sum of Amount and Tax Amount — neither is directly editable.
- The **Include** checkbox controls whether the line counts on the Invoice. Only included lines print on the invoice PDF, are added to the Invoice's Fixed Fee Amount and fixed-fee total, and are sent to accounting, and including or excluding a line marks the related Klient Task, Project Billing Line or Project as invoiced or not invoiced. Lines Klient PSA generates are included automatically; a line you add by hand starts unticked.
- Prepayment handling uses the **Is Prepayment?** checkbox and the **Applying to Prepayment** lookup to flag a line that bills a prepayment deposit to the customer and link it to its Prepayment. The Amount of each such line is added to the Prepayment's Debit Amount, and so increases its Balance Amount. Draw-downs against a Prepayment are recorded as Invoice Additional Items, not as Fixed-Fee Items.
- Write-off processing automatically sets **Written-Off** to true and populates the **Write-Off Line** lookup with the Invoice Additional Item created by the write-off. These fields should not be edited manually.
- The **Account Code Mapping** and **Entity Account Code Mapping** lookups carry the revenue type / account code used when syncing the line to external financial platforms such as QuickBooks or Xero.
- The record Name is an auto-number with the display format **IFFI-{0000}**.
- Fixed-fee lines are normally reviewed from the Invoice rather than on their own record page: they appear in the **Invoice Fixed-Fee Items** related list on the Invoice and on the Prepayment, and they can be written off from the **Invoice Workspace**.

​

## Data Model

The Invoice Fixed-Fee Item is a detail record of the Klient Invoice. The Invoice summarises its fixed-fee lines in two roll-up fields: **Fixed Fee Amount** (sum of Amount on lines with Include ticked) and **Is Prepayment Count** (number of lines with Is Prepayment? ticked). Below are the key objects it relates to:

| **Related Object** | **API Name** | **Relationship** | **Description** |
| --- | --- | --- | --- |
| Invoice | `Krow__Invoice__c` | Master-Detail (parent) | The parent Invoice this fixed-fee line belongs to. Controls sharing and ownership of the line. |
| Klient Task | `Krow__Task__c` | Lookup (Item Name) | The milestone or deliverable task that generated this fixed-fee line. |
| Project Billing Line | `Krow__Project_Billing_Line__c` | Lookup | The Project Billing Line that this fixed-fee item was generated from. |
| Prepayment | `Krow__Prepayment__c` | Lookup (Applying to Prepayment) | The Prepayment this line bills a deposit for. When Is Prepayment? is ticked, the line's Amount is added to the Prepayment's Debit Amount. Shown on the Prepayment as the Invoice Fixed-Fee Items (Debit Payment) related list. |
| Invoice Additional Item | `Krow__Invoice_Additional_Item__c` | Lookup (Write-Off Line) | The Invoice Additional Item created when this line is written off. |
| Product | `Product2` | Lookup | The standard Salesforce Product associated with this line for pricing. |
| Price Book | `Pricebook2` | Lookup | The standard Salesforce Price Book the product price is drawn from. |
| Account Code Mapping | `Krow__Account_Code_Mapping__c` | Lookup (Account Code Mapping, Entity Account Code Mapping) | Two lookups to this object: Account Code Mapping holds the revenue type / account code, and Entity Account Code Mapping holds the account code for the mapped Entity. Both are used when syncing the line to external financial platforms. |
| Invoice Additional Item | `Krow__Invoice_Additional_Item__c` | Child lookup (Written-Off Fixed-Fee) | The write-off line created from this fixed-fee item points back to it through its Written-Off Fixed-Fee field. Shown on the fixed-fee item as the Invoice Additional Items related list. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Invoice_Fixed_Fee_Item__c | ***Invoice Fixed-Fee Item*** | ***a-prefixed*** | ***31*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Invoice Fixed-Fee Item Name | Auto Number (IFFI-{0000}) | The record number assigned automatically when the line is created (IFFI-0001). It cannot be edited. A write-off line created for this item uses it in its description ("Write-Off IFFI-0001"). |
| `Krow__Invoice__c` | Invoice | Master-Detail (Invoice) | The invoice this line belongs to. Required. Set when Klient PSA generates the invoice, or chosen when you add a line by hand. The line takes its sharing from the invoice, cannot be moved to another invoice once saved, and is deleted with the invoice. |
| `Krow__Item_Name__c` | Item Name | Lookup(Klient Task) | The milestone task this line bills. Filled in only for milestone lines (completed Milestone? tasks, not yet Invoiced?, with a Milestone Payment or Milestone % Payment); blank otherwise. While set, the task’s Invoiced? tick box follows Include. |
| `Krow__Date__c` | Date | Date | The date shown for the line; lines print on the invoice PDF in date order. Filled in on generation: the billing line’s Date, the Project Start Date for Immediate billing, or the generation day for milestone and % Complete lines. |
| `Krow__Include__c` | Include | Checkbox | Controls whether this line counts on the invoice. Lines Klient PSA generates are ticked; a line you add by hand starts unticked, so tick it. Ticked lines print on the PDF, count in the invoice’s Fixed Fee Amount, Invoice Fixed Item Total Amount and tax total, sync to accounting and count in the project’s Invoiced Amount. Changing it also updates the linked task, billing line, project (Immediate billing) and contract line.<br>⚙ **Setting: controls whether the line is on the PDF, in the invoice totals and in accounting sync** — [How it works](#calc-include) |
| `Krow__Description__c` | Description | Long Text Area(300) | The text printed for the line on the invoice PDF and sent to QuickBooks or Xero. Filled in on generation from the milestone task’s name, the billing line’s Description, "Fixed Fee Entry By Immediate Billing Method", or a standard retainer text. |
| `Krow__Notes__c` | Notes | Text(255) | Optional notes for this line, printed in the notes column of the invoice PDF. Left blank when Klient PSA generates the line. |
| **Pricing & Product** |  |  |  |
| `Krow__Product__c` | Product | Lookup(Product) | The Salesforce product for this line, copied from the project billing line on generation. Reference only: it does not change the Amount. Sent to Sage Financials; if blank, the Default Product of the project’s Billing Type is sent. |
| `Krow__Price_Book__c` | Price Book | Lookup(Price Book) | The Salesforce price book, copied from the project billing line on generation. Reference only: Klient PSA does not use it to set the line’s price or Amount. |
| `Krow__Quantity__c` | Quantity | Number(16, 2) | The quantity shown for this line, copied from the project billing line (retainer lines: its Hours when filled in), or 1 for % Complete lines. It does not recalculate the Amount. Sent to Sage Financials and Sage Intacct. |
| `Krow__Sales_Price_Unit_Price__c` | Sales Price (Unit Price) | Currency(16, 2) | The unit price, copied from the project billing line’s Sale Price on generation. The Amount is not recalculated from Quantity × this price. Sent as the unit price to Sage Financials and Sage Intacct; if blank, the Amount is sent. |
| `Krow__Discount__c` | Discount % | Percent(16, 2) | A discount percentage copied from the project billing line. It does not reduce the Amount, Tax Amount or Total Amount in Klient PSA; it is only sent to Sage Financials. For a discount on the whole invoice, use the invoice’s Discount field. |
| `Krow__Markup__c` | Markup % | Percent(16, 2) | A markup percentage copied from the project billing line. It does not change the Amount, Tax Amount or Total Amount. For Sage Financials the unit price sent is Sales Price (Unit Price) plus this markup (200 + 10% = 220). |
| **Amounts & Tax** |  |  |  |
| `Krow__Amount__c` | Amount | Currency(16, 2) | The amount billed, before tax. Set on generation: the task’s Milestone Payment (or Milestone % Payment × project Expected Revenue), the billing line’s Amount, the project’s Expected Revenue (Immediate) or the amount left to invoice (% Complete). |
| `Krow__Tax__c` | Tax % | Percent(4, 2) | A tax rate for this line only; never filled in automatically. It is charged on top of the invoice’s Tax %, not instead of it, so leave it blank when the invoice rate already covers this line. |
| `Krow__Tax_Amount__c` | Tax Amount | Formula (Currency) | The tax on this line; blanks count as zero. The line’s Tax % and the invoice’s Tax % add together. Included lines add it to the invoice’s tax total.<br>⚙ **Formula: (Amount × Tax %) + (Amount × invoice Tax %)** |
| `Krow__Total_Amount__c` | Total Amount | Formula (Currency) | The line’s value with tax. Included lines add it to the invoice’s Invoice Fixed Item Total Amount and, for milestone lines, the contract line’s Invoiced Amount.<br>⚙ **Formula: Amount + Tax Amount** |
| `Krow__Tax_Type__c` | Tax Type | Picklist | Optional tax code sent with this line to Xero (for example OUTPUT, INPUT, EXEMPTOUTPUT, NONE); leave blank to use Xero’s default for the account. It does not change the Tax Amount and is not sent to other accounting systems. |
| **Prepayment & Write-Off** |  |  |  |
| `Krow__Is_Prepayment__c` | Is Prepayment? | Checkbox | Ticked when this line bills the customer a Prepayment deposit rather than delivered work. Copied from the project billing line when the invoice is generated; defaults to unticked. While ticked and Applying to Prepayment is filled, the line’s Amount (excluding tax) counts towards that Prepayment’s Debit Amount and so its Balance Amount.<br>⚙ **Setting: controls whether the line’s Amount counts towards the linked Prepayment’s balance** — [How it works](#calc-prepay) |
| `Krow__Applying_to_Prepayment__c` | Applying to Prepayment | Lookup(Prepayment) | The Prepayment this line funds, copied from the project billing line. With Is Prepayment? ticked, the line’s Amount builds that Prepayment’s balance. A Prepayment with linked lines cannot be deleted; if removed another way, this is cleared. |
| `Krow__Written_Off__c` | Written-Off | Checkbox | Ticked when you write this included line off from the Invoice Workspace, and unticked if the write-off is undone. Do not change it by hand.<br>⚙ **Set by Write-Off / Undo Write-Off in the Invoice Workspace** — [How it works](#calc-writeoff) |
| `Krow__Write_Off_Line__c` | Write-Off Line | Lookup(Invoice Additional Item) | The negative Invoice Additional Item created when this line was written off. Cleared when the write-off is undone. Do not change it by hand.<br>⚙ **Set by Write-Off in the Invoice Workspace** — [How it works](#calc-writeoff) |
| **Accounting Integration** |  |  |  |
| `Krow__Project_Billing_Line__c` | Project Billing Line | Lookup(Project Billing Line) | The project billing line this line was generated from. While this line is included, the billing line’s Invoiced is ticked; unticking Include or deleting the line clears it, so the billing line can be invoiced again. Sage Intacct uses its project. |
| `Krow__Account_Code_Mapping__c` | Account Code Mapping | Lookup(Account Code Mapping) | Optional override for how this line posts to accounting. QuickBooks: used as the line’s product/service, ahead of the mapping on the task in Item Name. Xero: its Account Code replaces the Default Invoice Account in the Xero settings. |
| `Krow__Entity_Account_Code_Mapping__c` | Entity Account Code Mapping | Lookup(Account Code Mapping) | Optional mapping for the business entity (for example a department or location). Sent to QuickBooks as the line’s Class using the mapping’s Account Code; with no Account Code, no Class is sent. Not filled automatically. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique Salesforce ID of this record. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of the amounts on this line (multi-currency orgs only). Set automatically from the Project Billing Line when the invoice is generated. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed this record. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last changed, by a user or by Klient PSA automation. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in or worked out by Klient PSA. Two rules apply throughout:

- **Only included lines count.** A line with **Include** unticked stays on the invoice record but is left out of the PDF, the invoice totals and accounting sync.
- **Generated lines are ready; manual lines are not.** Every line Klient PSA creates when it generates an invoice is ticked for Include (except lines from a billing line whose Billing Method is not Immediate, Installment, Recurring, Fixed Fee or Time & Expense). A line you add by hand starts unticked.

### 1. What Include controls

The updates below run as soon as the line is saved. Unticking Include, or deleting the line, reverses each one.

| **Where** | **When the line is ticked** |
| --- | --- |
| Invoice PDF | The line is printed, and its Tax Amount is added to the tax total. |
| Invoice totals | Its Amount is added to the invoice’s Fixed Fee Amount; its Total Amount to Invoice Fixed Item Total Amount. |
| Accounting sync | Sent to QuickBooks, Xero, Sage Financials or Sage Intacct when the invoice syncs. |
| Project | Its Amount counts in the project’s Invoiced Amount. For a project whose Billing Type has Billing Method Immediate, the project’s Invoiced? is ticked. |
| Milestone task (Item Name) | The task’s Invoiced? is ticked. |
| Project Billing Line | The billing line’s Invoiced is ticked, so it is not invoiced again. |
| Contract line (same project and task) | Its Invoiced Amount is set to this line’s Total Amount (0 when unticked). |

**Example.** An invoice has two fixed-fee lines: A (Amount 1,000, ticked) and B (Amount 500, unticked). Fixed Fee Amount = **1,000**; only line A prints on the PDF and syncs to accounting. Ticking B raises Fixed Fee Amount to **1,500**.

### 2. Tax Amount and Total Amount

Both are formulas and cannot be typed into. **Tax Amount** = (Amount × the line’s Tax %) + (Amount × the invoice’s Tax %); **Total Amount** = Amount + Tax Amount. Blank values count as zero, so with no rates entered Tax Amount is 0. The two rates **add together**: a line with its own Tax % is also taxed at the invoice rate. Discount %, Markup %, Quantity and Sales Price (Unit Price) are not used.

**Example.** Amount 1,000, line Tax % 5%, invoice Tax % 10%. Tax Amount = 1,000 × 0.05 + 1,000 × 0.10 = **150**; Total Amount = **1,150**. With the line Tax % left blank, Tax Amount = **100** and Total Amount = **1,100**.

### 3. Prepayment deposits

A fixed-fee line with **Is Prepayment?** ticked is the **deposit** that builds a Prepayment’s balance; both it and **Applying to Prepayment** are copied from the project billing line when the invoice is generated. Using the prepayment against later invoices (the draw-down) is recorded as Invoice Additional Items with From Prepayment? ticked, not as fixed-fee lines.

| **Prepayment field** | **Worked out as** |
| --- | --- |
| Debit Amount | Sum of **Amount** (not Total Amount) on the fixed-fee lines linked to it with Is Prepayment? ticked |
| Credit Amount | Sum of the linked Invoice Additional Items with From Prepayment? ticked (negative amounts) |
| Balance Amount | Debit Amount + Credit Amount |

**Example.** A prepayment is billed on two invoice lines of 3,000 and 2,000 (both with Is Prepayment? ticked), then applied to a later invoice as a -1,500 additional item. Debit Amount = **5,000**, Credit Amount = **-1,500**, Balance Amount = **3,500**.

### 4. Writing off a line

In the Invoice Workspace, **Write-Off** works on selected lines that are included and not yet written off. For each line it ticks **Written-Off**, creates an Invoice Additional Item with Type Write-Off, Include ticked, an Amount of minus the line’s Amount (tax is not included) and the description "Write-Off" plus the line’s name, and links that item in **Write-Off Line**. **Undo Write-Off** unticks Written-Off (and optionally Include) and deletes the write-off item, which clears Write-Off Line. The Workspace uses Written-Off to stop a line being written off twice.

**Example.** Line IFFI-0042 has Amount 800. Write-Off ticks Written-Off and creates the additional item "Write-Off IFFI-0042" with Amount **-800**, linked in Write-Off Line. If the line also has a Tax Amount of 80, that **80** is not part of the write-off item. Undo Write-Off deletes the -800 item and clears both fields.

​

---

# Related Articles

[Invoice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Account Code Mapping](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-code-mapping-object-reference&tab=helparticle)
[Invoice Additional Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-additional-item-object-reference&tab=helparticle)
