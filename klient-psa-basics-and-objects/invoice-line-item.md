---
title: "Invoice Line Item"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXCPKA4"
keywords: "invoice line, billable line, labor line on an invoice, hours billed line, billed time entry, line amount and rate, invoice detail row, time on invoice"
---

# Invoice Line Item

> Reference for the Invoice Line Item object (Krow__Invoice_Line_Item__c): a billable detail line on a Klient Invoice capturing hours, rate, tax, and amounts.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXCPKA4)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Record Page](#comp-record-page)
    - [Invoice Line Items Related List](#comp-related-list)
    - [Field History Tracking](#comp-history)
    - [Invoice Workspace](#comp-invoice-workspace)
    - [Generate Missing Line Items](#comp-generate-missing)

  - [Validation Rules](#validation-rules)

- [Related Articles](#related-articles)

---

# Invoice Line Item Object - Klient PSA Basics

An Invoice Line Item is a billable detail line on a Klient Invoice. Each line captures the hours, rate, taxes, and amounts that roll up into the parent Invoice total.

---

# Description

The **Invoice Line Item** object (`Krow__Invoice_Line_Item__c`) represents an individual billable line that belongs to a Klient Invoice. Each line item records the work being billed — typically the hours, bill rate, and resulting amount — along with any applicable tax and the resource, task, or timesheet split it originated from.

Invoice Line Items are child records of the **Invoice** object (`Krow__Invoice__c`) through a master-detail relationship, so they share the Invoice's sharing and currency. The line amounts (Amount, Tax Amount, Total Amount) are calculated by formula from the Hours, Bill Rate, and Tax values, and they feed the totals shown on the parent Invoice.

​

## Good to know

- Each Invoice Line Item is tied to a single parent **Invoice** through a master-detail relationship, so it inherits the Invoice's sharing and is deleted with the Invoice.
- The **Amount** field is a formula that multiplies **Hours** by **Bill Rate**, treating blank values as zero.
- The **Tax Amount** formula combines the line-level **Tax %** with the Invoice-level tax rate applied to the line Amount.
- The **Total Amount** formula adds the Amount and the Tax Amount together to give the line value including tax.
- Only lines with **Include** ticked count toward the parent Invoice's **Invoice Line Item Total Amount**. Ticking or clearing Include also marks the related **Timesheet Split** as invoiced or not invoiced. A line must be included before it can be written off.
- A line item can reference the originating **Task**, **User**, **Project Resource**, and **Timesheet Split** so billed work can be traced back to its source.
- The **Account Code Mapping** and **Entity Account Code Mapping** lookups let you tag the line with revenue/account codes that sync to external financial platforms.
- When a line is written off, the **Written-Off** checkbox is set and the **Write-Off Line** lookup points to the Invoice Additional Item created by the write-off process — these are populated automatically and should not be edited manually.
- The record name is an auto-number in the format `IL{000000}`. Field history tracking is switched on for this object, but no fields are tracked out of the box; your admin chooses which fields to track in Setup.

​

## Data Model

The Invoice Line Item is a detail record of the Invoice object. Below are its key related objects:

| **Related Object** | **API Name** | **Relationship** | **Description** |
| --- | --- | --- | --- |
| Invoice | `Krow__Invoice__c` | Master-Detail (Parent) | The parent Invoice this line item belongs to. Line amounts roll up to the Invoice totals. |
| Timesheet Split | `Krow__Timesheet_Split__c` | Lookup | The Timesheet Split the billed work originated from; source of the line's Cost Amount. |
| Klient Task | `Krow__Task__c` | Lookup | The Task the billed work was performed against. |
| Project Resource | `Krow__Project_Resources__c` | Lookup | The Project Resource that performed the billed work. |
| Invoice Additional Item | `Krow__Invoice_Additional_Item__c` | Lookup (Write-Off Line) | The additional line item generated when this line is written off. |
| Account Code Mapping | `Krow__Account_Code_Mapping__c` | Lookup | Revenue/account code used when syncing the line to external financial platforms. |
| User | `User` | Lookup (User) | The Salesforce user who logged the time billed on this line. |
| Account Code Mapping | `Krow__Account_Code_Mapping__c` | Lookup (Entity Account Code Mapping) | An optional second account code for the line, used to tag it with an entity or class in your finance system. |
| Invoice Additional Item | `Krow__Invoice_Additional_Item__c` | Child (Lookup: Written-Off Line) | The Write-Off additional item created when this line is written off points back to the line through its Written-Off Line field. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Invoice_Line_Item__c | ***Invoice Line Item*** | ***a1z*** | ***28*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Invoice Line Item Name | Auto Number (IL{000000}) | System-generated number that identifies the line (IL000001, IL000002 and so on). It cannot be edited. A write-off created from this line uses it in its description, for example "Write-Off IL000123". |
| `Krow__Invoice__c` | Invoice | Master-Detail (Invoice) | The Invoice this line belongs to. Required, and cannot be changed after the line is created. Who can see the line follows the Invoice’s sharing. Filled in automatically when Klient PSA generates lines from logged time. |
| `Krow__Task__c` | Task | Lookup(Klient Task) | The Klient Task the time was logged against, copied from the Timesheet Split when the line is generated. If the line has no Account Code Mapping when saved, the Task’s is copied onto it. Cleared if the Task is deleted. |
| `Krow__Resource__c` | User | Lookup(User) | The Salesforce user who logged the time, copied from the Timesheet Split’s User when the line is generated. Not updated afterwards. |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The person’s assignment on the project (Project Resource), copied from the Timesheet Split when the line is generated. Invoice documents and accounting exports use it to group time by person. If blank, a Klient PSA maintenance job fills it in. |
| `Krow__Timesheet_Split__c` | Timesheet Split | Lookup(Timesheet Split) | The logged time this line bills. An included line marks the split as invoiced so the time is not billed again; unticking Include or deleting the line frees it. Later changes to the split’s Hours, Bill Rate or Time Comments are copied onto the line. |
| `Krow__Date__c` | Date | Date | The date the work was done, copied from the Timesheet Split’s Date when the line is generated. Only time dated within the invoice’s Start Date and End Date (where set) is picked up. Not updated if the split’s date changes. |
| `Krow__Include__c` | Include | Checkbox | Whether the line is billed. Ticked: counts in the invoice totals, prints on the invoice document, goes to the accounting sync and marks its Timesheet Split invoiced, so it is not billed twice. Unticked: reference only; its time stays free to invoice later. Time & Expense invoices generate ticked lines; other billing methods, unticked ones (none if the Billing Type has Do Not Create Time Entry Invoice Lines ticked). Manual lines start unticked.<br>⚙ **Setting: controls invoice totals, invoice document, accounting export and the split’s Invoiced flag** — [How it works](#calc-include) |
| `Krow__Timesheet_Notes__c` | Timesheet Notes | Long Text Area(32768) | The comments entered with the time. Stays in step with the Timesheet Split’s Time Comments, so an edit made directly on the line is overwritten at the next split change.<br>⚙ **Copied from the Timesheet Split’s Time Comments; recopied when the split changes** — [How it works](#calc-sync) |
| **Time & Rate Details** |  |  |  |
| `Krow__Hours__c` | Hours | Number(16, 2) | The hours billed, kept in step with the Timesheet Split’s Hours even after the invoice is generated. Hours × Bill Rate gives the Amount; included lines add up to the Invoice’s Labor Hours.<br>⚙ **Copied from the Timesheet Split’s Hours; recopied when the split changes** — [How it works](#calc-sync) |
| `Krow__Bill_Rate__c` | Bill Rate | Currency(15, 2) | The hourly rate charged, kept in step with the Timesheet Split’s Bill Rate even after the invoice is generated. Hours × Bill Rate gives the Amount.<br>⚙ **Copied from the Timesheet Split’s Bill Rate; recopied when the split changes** — [How it works](#calc-sync) |
| `Krow__Amount_Total__c` | Amount | Formula (Currency) | The line’s value before tax. A blank Hours or Bill Rate counts as zero. Included lines add up to the Invoice’s Labor Amount; a write-off credits this amount.<br>⚙ **Formula: Hours × Bill Rate** |
| `Krow__Cost_Amount__c` | Cost Amount | Formula (Currency) | Internal cost of the time, not the amount charged. Always the linked Timesheet Split’s current Cost Amount; zero if there is no split.<br>⚙ **Formula: the Timesheet Split’s Cost Amount** |
| **Tax & Totals** |  |  |  |
| `Krow__Tax__c` | Tax % | Percent(4, 3) | An optional extra tax rate for this line only. It is added to the Invoice’s Tax %, which already applies to every line, and does not replace it. Klient PSA never fills it; leave it blank unless this line needs extra tax. |
| `Krow__Tax_Amount__c` | Tax Amount | Formula (Currency) | The line’s tax. Blank rates count as zero. Uses the full Amount, so an Invoice discount is not taken off first, and the Invoice’s Tax 2 % is not included.<br>⚙ **Formula: (Amount × Tax %) + (Amount × the Invoice’s Tax %)** |
| `Krow__Total_Amount__c` | Total Amount | Formula (Currency) | The line value including tax. Included lines add up to the Invoice’s Invoice Line Item Total Amount; the Invoice Total uses the Invoice’s own fields.<br>⚙ **Formula: Amount + Tax Amount** |
| `Krow__Tax_Type__c` | Tax Type | Picklist | Optional Xero tax code for this line (for example OUTPUT, INPUT, NONE or EXEMPTOUTPUT). Leave blank to use Xero’s default. Sent only by the Xero sync; it changes no Klient PSA tax or total, and QuickBooks uses the Invoice’s Tax Type. |
| **Accounting & Integration** |  |  |  |
| `Krow__Account_Code_Mapping__c` | Account Code Mapping | Lookup(Account Code Mapping) | The revenue item or account code this line syncs to in your finance system. Set it yourself to override; the QuickBooks, Xero and Sage Intacct syncs use it ahead of task-level or default codes.<br>⚙ **Copied from the Task’s Account Code Mapping when left blank** — [How it works](#calc-acm) |
| `Krow__Entity_Account_Code_Mapping__c` | Entity Account Code Mapping | Lookup(Account Code Mapping) | An optional second account code, used to tag the line with an entity or class in your finance system. The QuickBooks sync sends its Account Code as the line’s Class. Nothing fills it automatically. |
| `Krow__Product_from_Split__c` | Product from Split | Formula (Text) | Record ID of the Default Product on the project’s Billing Type. Blank without a Timesheet Split, Billing Type or Default Product. Used by the Sage sync.<br>⚙ **Formula: Timesheet Split > Klient Project > Billing Type > Default Product** |
| **Write-Off** |  |  |  |
| `Krow__Written_Off__c` | Written-Off | Checkbox | Ticked when the line is written off in the Invoice Workspace; only included lines can be. Un-Write-Off Lines, or un-including the line, clears it. Counts toward Written-Off Hours.<br>⚙ **Set by Write-Off Lines / Un-Write-Off Lines in the Invoice Workspace** — [How it works](#calc-writeoff) |
| `Krow__Write_Off_Line__c` | Write-Off Line | Lookup(Invoice Additional Item) | Links to the negative Write-Off Invoice Additional Item created when this line was written off. Filled in automatically; do not change it. Clears when the write-off is reversed.<br>⚙ **Set automatically by Write-Off Lines in the Invoice Workspace** — [How it works](#calc-writeoff) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique identifier for this record. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of this record in a multi-currency org. Amount, Tax Amount and Total Amount are shown in this currency. A write-off additional item created from this line gets the same currency. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last modified this record, including changes made by Klient PSA automation such as write-offs. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last modified, by a user or by automation. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA when it generates the invoice, when the linked Timesheet Split changes, or when you use the Invoice Workspace. Two rules apply throughout:

- **Typed values can be replaced.** Hours, Bill Rate and Timesheet Notes are recopied from the Timesheet Split whenever the split changes, so an edit made directly on the line does not last.
- **Only included lines count.** Totals on the Invoice, the invoice document and the accounting syncs read lines with **Include** ticked only.

### 1. What Include controls

| **Effect** | **Include ticked** | **Include unticked** |
| --- | --- | --- |
| Invoice’s Labor Amount and Labor Hours | Amount and Hours count | Left out |
| Invoice’s Invoice Line Item Total Amount | Total Amount (with tax) counts | Left out |
| Invoice document and its tax calculation | Line appears | Left out |
| QuickBooks, Xero, Sage and Accounting Seed syncs | Line is sent | Not sent |
| Invoiced on the linked Timesheet Split | Ticked, so the next invoice does not pick the time up again | Cleared when a line is unticked, so the time can be billed again |
| Write-Off Lines in the Invoice Workspace | Allowed | Not allowed |

Deleting a line always clears the split’s Invoiced box. Invoice Line Item Total Amount is recalculated whenever a line is created, edited or deleted. You can tick or untick several lines at once in the Invoice Workspace.

**Which time is picked up.** Invoice generation uses billable time that is not yet invoiced, has non-zero hours and is dated within the invoice’s Start Date and End Date (where set). Time on hold for billing is skipped when **Enable Hold for Billing** is on in the Klient Invoice settings, and only approved time is used when the Invoice has **Invoice Approved Time Only** ticked.

| **Billing method** | **Lines generated from time** |
| --- | --- |
| Time & Expense | Include ticked |
| Other methods (fixed fee, retainer, percent complete) | Include unticked, as reference lines |
| Billing Type has **Do Not Create Time Entry Invoice Lines** ticked | No time lines |
| Line created by hand | Include unticked |

**Example.** An invoice has three included lines: 5 h at 100 (500), 3 h at 100 (300) and 2 h at 150 (300). Labor Amount = **1,100** and Labor Hours = **10**. Untick the 2-hour line: Labor Amount drops to **800** and Labor Hours to **8**, and that line’s time becomes available for the next invoice.

### 2. Values kept in step with the Timesheet Split

| **Line field** | **Copied from the split** | **Recopied when the split changes** |
| --- | --- | --- |
| Hours | Hours | Yes |
| Bill Rate | Bill Rate (and, in multi-currency orgs, its currency) | Yes |
| Timesheet Notes | Time Comments | Yes |
| Date, User, Task, Project Resource | Date, User, Task, Project Resource | No, set once at generation |
| Cost Amount | Cost Amount (formula) | Always shows the split’s current value |

The recopy runs whenever the split’s Hours, Time Comments, Bill Rate or Cost Rate changes, and updates every invoice line linked to that split. The change then flows through to Amount, Tax Amount, Total Amount and the Invoice’s Labor Hours, Labor Amount and Invoice Line Item Total Amount.

**Example.** A split of 7.5 h at a Bill Rate of 120 is invoiced: Amount = **900**. The timesheet is then corrected to 6 h. The line’s Hours becomes **6** and its Amount **720**. If the Bill Rate is then corrected to 110, the Amount becomes **660**.

### 3. Amount, tax and Total Amount

| **Field** | **Calculation** |
| --- | --- |
| Amount | Hours × Bill Rate |
| Tax Amount | (Amount × the line’s Tax %) + (Amount × the Invoice’s Tax %) |
| Total Amount | Amount + Tax Amount |

- Blank values count as zero. The line’s **Tax %** is an extra rate added to the Invoice’s Tax %, not a replacement for it.
- Tax Amount uses the full Amount: the Invoice discount is not taken off first, and the Invoice’s Tax 2 % is not included.
- The Invoice’s Total Tax Amount and Invoice Total are worked out from the Invoice’s own Labor Amount, discount and tax rates; they do not add up the lines’ Tax Amount or Total Amount.

**Example.** 10 h × a Bill Rate of 150 = Amount **1,500**. With a line Tax % of 5% and an Invoice Tax % of 10%: Tax Amount = 75 + 150 = **225** and Total Amount = **1,725**. With the line Tax % left blank: Tax Amount = **150** and Total Amount = **1,650**.

### 4. Account Code Mapping

Each time a line is created or edited, if **Account Code Mapping** is blank and **Task** is filled in, Klient PSA copies the Klient Task’s Account Code Mapping onto the line. A value already on the line is never overwritten, so you can set your own to override it.

| **Finance sync** | **How the line’s Account Code Mapping is used** |
| --- | --- |
| QuickBooks | Its Account Code (or its Name matched to a QuickBooks item) is the line item; falls back to the Task’s mapping |
| Xero | Its Account Code is the line account code, ahead of the Billing Type’s account code and the default invoice account |
| Sage Intacct | Its Account Code is the item ID, with its Intacct Unit of Measurement; falls back to the default item |

**Example.** The Task "Design" has the Account Code Mapping 4000 Consulting Revenue. A line generated for that Task with no mapping gets **4000** when it is saved. Change the line to 4100 Training Revenue and it keeps **4100**; the Task’s code is not copied back over it, and Xero receives 4100 for that line.

### 5. Write-offs

Write-offs are made in the **Invoice Workspace** on the Invoice. Only lines with Include ticked that are not already written off can be written off.

| **Action** | **What happens** |
| --- | --- |
| Write-Off Lines | Written-Off is ticked. A new Invoice Additional Item is created with Type Write-Off, an Amount of minus the line’s Amount (before tax), Include ticked, the description "Write-Off" plus the line name, and the line’s currency. Write-Off Line links to it. |
| Un-Write-Off Lines | Written-Off is cleared and the additional item is deleted, so Write-Off Line clears. |
| Un-Include Lines on a written-off line | Written-Off and Include are cleared and the additional item is deleted. |

**Example.** Line IL000123 bills 10 h × 150 = **1,500**. Write-Off Lines adds an additional item "Write-Off IL000123" of **−1,500** and ticks Written-Off; the line’s 10 hours count toward Written-Off Hours in the Invoice Workspace. Un-Write-Off Lines deletes the −1,500 item and clears both fields.

​

## Buttons & Components

### Record Page

Invoice Line Items open on the Invoice Line Item Record Page on desktop and phone. The page has a highlights panel at the top, a Details tab and the related lists. The Details tab shows the Invoice Line Item Layout: Name, Date, Task, Project Resource, Timesheet Split, Timesheet Notes, Written-Off, Write-Off Line, Include, Invoice, Bill Rate, Hours, Amount and Cost Amount. The tax fields (Tax %, Tax Amount, Total Amount, Tax Type) are not on the layout out of the box; your admin can add them. The highlights panel shows Name, Project Resource, Hours, Total Amount, Invoice and Include.

​

### Invoice Line Items Related List

Invoice Line Items appear as a related list on the parent Invoice and on the Timesheet Split they came from. The Klient Task, Project Resource and Account Code Mapping lookups also provide an Invoice Line Items related list, but it is not on those page layouts out of the box; your admin can add it.

​

### Field History Tracking

Field history tracking is switched on for the Invoice Line Item object and the history related list is on the page layout, but no fields are tracked out of the box. Your admin chooses which fields to track in Setup; changes to those fields then appear in the record's history.

​

### Invoice Workspace

The **Invoice Workspace** action on the Invoice is where you manage the Invoice's line items in one place. Select lines and use **Include Lines** or **Un-Include Lines** to choose which lines are billed. Use **Write-Off Lines** to write off included lines: each written-off line is ticked Written-Off and a negative Invoice Additional Item of type Write-Off is added to the Invoice and linked to the line. **Un-Write-Off Lines** reverses this.

​

### Generate Missing Line Items

The **Generate Missing Line Items** action on the Invoice adds any line items that were not created during the last invoice generation run (for example, when a timesheet entry could not be locked). It runs in the background, brings in only the missing entries, and does not delete or duplicate existing line items. If the Invoice is already fully generated, you see a message that there is nothing to generate.

​

## Validation Rules

No active validation rules are defined on the Invoice Line Item object.

---

# Related Articles

[Invoice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Timesheet Split](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-split-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Account Code Mapping](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-code-mapping-object-reference&tab=helparticle)
[Invoice Additional Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-additional-item-object-reference&tab=helparticle)
