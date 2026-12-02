---
title: "Service Contract"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFmvKAG"
keywords: "service contract, contract object, contract lines, create contract, contract sync, default contract grouping, total contract amount, total billed, recognized to date, deferred revenue, unbilled revenue, contract margin, contract revenue page, contract status, revenue recognition"
---

# Service Contract

> Field reference for the Service Contract object (Krow__Contract__c): the contract header, how contracts are built and synced, and its billed, recognized, deferred and unbilled totals.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFmvKAG)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Create Contract (Proposal)](#btn-create-contract-proposal)
    - [Create Contract (Klient Project)](#btn-create-contract-project)

  - [Validation Rules](#validation-rules)

- [Related Articles](#related-articles)

---

# Service Contract

The commercial header of a customer agreement. The Service Contract identifies the parties and the period and adds up its Contract Lines: what was sold, billed and recognized.

---

# Description

The **Service Contract** object (`Krow__Contract__c`) records the agreement under which billable work is delivered: who it is with, who is invoiced, when it runs, and on what payment terms.

**Read this first: a Service Contract does little on its own.** It holds no amount you can type into, no project link, no billing method and no revenue treatment. All of those live on its **Contract Line** (`Krow__Contract_Line__c`) children, which are the revenue lines of Revenue Recognition. The contract’s totals are roll-ups of those lines: **Total Contract Amount**, **Total Billed**, **Total Budgeted Cost** and **Recognized To Date**, with **Margin**, **Margin %**, **Deferred Revenue** and **Unbilled Revenue** calculated from them.

Treat the Service Contract as the reporting envelope: *what was sold, what has been billed, what has been recognized and what is still to come* across this agreement. Its record page (Contract Revenue Page) shows the Contract Lines with their revenue template, standalone selling price, allocated amount and recognized amount, and the **Contract Revenue** Klient Insights dashboard for this contract. To change or diagnose anything, go to the lines — see the **Contract Line** article linked at the end.

​

## Good to know

- **A contract is usually built, not typed.** Klient PSA keeps one contract per billable project in sync when the project has **Include in Rev Rec** or **Create Contract** ticked and **Default Contract Grouping** in Klient Configuration is not *Off* (orgs upgrading from an earlier version start at *Off*). The **Create Contract** button on a Proposal and the project’s Create Contract checkbox build one for any billable project.
- **Account, Start Date and End Date follow the source.** On every sync they are reset from the source proposal, else the project, so edit them there. Billing Account, Payment Terms, Currency and Contract Status are never set for you.
- **One contract per project.** Re-running a sync or a Create Contract button updates the same contract and lines and never duplicates them. On a project that has the single line 51.14 created, Create Contract replaces it with the detailed lines, unless it is invoiced or recognized.
- **Lines do not map one for one.** Fixed Fee, Milestone and Expense proposal lines each become a line; hourly work is grouped by **Contract Grouping** (one line, by phase or by role). Milestone tasks with a payment get their own line.
- **Change orders are lines you add by hand.** They keep their own dates, amount and terms, the totals present the deal and the amendment as one value, and Create Contract never removes them.
- **Revenue recognition works on the lines.** A line is recognized only when it has a Project and a Revenue Template and the project has Include in Rev Rec ticked. Recognized To Date, Deferred Revenue and Unbilled Revenue show the result for the whole contract.
- **Margin is margin on billing, not on the deal.** Margin is Total Billed minus Total Budgeted Cost, so a signed contract that has not been invoiced shows a negative Margin and a blank Margin %. Compare Total Contract Amount with Total Budgeted Cost to judge contracted profitability.
- **Contract Status is descriptive only.** Hold, Cancelled or Closed does not stop invoicing, revenue recognition or contract sync. Stop the work at the project or the lines.
- **Deleting a Service Contract cleans up less than it looks.** Its lines are deleted with it, but the clean-up that runs when a line is deleted on its own (removing its Project Billing and taking its amounts off the project’s budget figures) does not run. Delete lines one by one first, or set the contract to Cancelled. A synced project gets a new contract at its next sync.
- A Contract Line cannot be moved to another Service Contract once saved, and line visibility follows the contract.

​

## Data Model

Only three objects touch the Service Contract directly. Everything else in the billing and revenue model is reached through the Contract Line, which is where diagnosis usually starts.

| **Object** | **API Name** | **How it connects** |
| --- | --- | --- |
| Contract Line | `Krow__Contract_Line__c` | **Master-detail child**, related list *Contract Lines*. Prices the contracted work and carries every downstream link. Its Contract Line Amount, Invoiced Amount and Budgeted Cost are the source of the three roll-up totals on the contract. |
| Proposal | `Krow__Proposal__c` | Looks up to the contract through its **Service Contract** field, related list *Proposals*. Set automatically on the proposal the contract is built from. |
| Account | `Account` | Parent of the **Account** and **Billing Account** lookups — the contracting customer and the party invoiced, which may differ. |
| **Reached through the Contract Line, not from the contract** |  |  |
| Klient Project | `Krow__Project__c` | Each line points at one project. This link is what exposes the line to revenue recognition and to the project's budget figures. |
| Klient Task | `Krow__Task__c` | A line can cover a task and its sub-tasks: a milestone, a phase or a delivered product. |
| Billing Type | `Krow__Billing_Type__c` | Selected on the line. Its billing method decides how the line reaches an invoice at all. |
| Revenue Template | `Krow__Revenue_Template__c` | Selected on each line. Sets its recognition method and basis. |
| Project Billing | `Krow__Project_Billing__c` | Created from a line you add on its first save, or from built lines by Create Contract; the route by which most billing methods reach an invoice. |
| Revenue Recognition Detail | `Krow__Revenue_Recognition_Detail__c` | Child of each line: every posted, adjusted or reversed amount. Together they make up Recognized To Date. |

​

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Contract__c | ***Service Contract*** | ***a1s*** | ***24*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Contract ID | Auto Number (C{00000000}) | The contract’s reference number, assigned automatically in the format C00000001. It cannot be edited. |
| `Krow__Account__c` | Account | Lookup(Account) | The customer account the contract is agreed with. On contracts Klient PSA maintains it follows the source proposal’s Account, else the project’s, and a hand edit is overwritten at the next sync. Cleared if the Account is deleted.<br>⚙ **Kept in sync with the proposal or project Account** — [How it works](#calc-total) |
| `Krow__Billing_Account__c` | Billing Account | Lookup(Account) | An optional second account recording who is billed when that differs from the contracting customer. For reference only: Klient PSA does not fill it in or use it on invoices. |
| **Status & Terms** |  |  |  |
| `Krow__Contract_Status__c` | Contract Status | Picklist | Lifecycle stage: Draft, Pending Approval, Approved, Active, Under Amendment, Hold, Cancelled or Closed. Set by hand only (blank on generated contracts); it drives no automation, so Hold or Cancelled does not stop invoicing or revenue recognition. |
| `Krow__Payment_Terms__c` | Payment Terms | Picklist | The payment terms agreed: Upon Receipt, Net 30, Net 45 or Net 60. For reference only: entered by hand and not used for invoice due dates. |
| `Krow__Currency__c` | Currency | Picklist | The currency the agreement is written in: USD, CAD, GBP or EUR. For reference only; in multi-currency orgs the amounts use the standard Currency ISO Code field. |
| **Contract Period** |  |  |  |
| `Krow__Start_Date__c` | Start Date | Date | The date the contract takes effect. On contracts Klient PSA maintains it follows the source proposal’s Start Date, else the Project Start Date, widened to cover every project and product line on the contract; a hand edit is overwritten at the next sync.<br>⚙ **Kept in sync with the proposal or project dates** — [How it works](#calc-total) |
| `Krow__End_Date__c` | End Date | Date | The date the contract expires. Kept in sync like Start Date (proposal End Date, else Project End Date, widened to cover every line). Nothing happens automatically when it passes.<br>⚙ **Kept in sync with the proposal or project dates** — [How it works](#calc-total) |
| **Financial Roll-Ups** |  |  |  |
| `Krow__Total_Contract_Amount__c` | Total Contract Amount | Roll-Up Summary (SUM Contract Line) | The total sold value: the sum of Contract Line Amount on all lines. Updates whenever a line is added, changed or removed.<br>⚙ **Roll-up: SUM of Contract Line Amount on Contract Lines** — [How it works](#calc-total) |
| `Krow__Total_Billed__c` | Total Billed | Roll-Up Summary (SUM Contract Line) | The amount invoiced to date, before tax: the sum of Invoiced Amount on all lines, which Klient PSA keeps current as invoices change.<br>⚙ **Roll-up: SUM of Invoiced Amount on Contract Lines (updated by invoicing)** — [How it works](#calc-billed) |
| `Krow__Total_Budgeted_Cost__c` | Total Budgeted Cost | Roll-Up Summary (SUM Contract Line) | The sum of Budgeted Cost on all lines: the planned cost of delivery. Invoicing does not change it.<br>⚙ **Roll-up: SUM of Budgeted Cost on Contract Lines** — [How it works](#calc-cost) |
| `Krow__Margin__c` | Margin | Formula (Currency) | Billed amount less planned cost, blanks counting as zero. Negative until billing passes the planned cost: margin on billing, not on the deal.<br>⚙ **Formula: Total Billed − Total Budgeted Cost** |
| `Krow__Margin_Pct__c` | Margin % | Formula (Percent) | Margin as a share of Total Billed. Blank while nothing has been invoiced; negative when cost is higher than billing.<br>⚙ **Formula: (Total Billed − Total Budgeted Cost) ÷ Total Billed; blank when Total Billed is 0** |
| **Revenue Recognition** |  |  |  |
| `Krow__Recognized_To_Date__c` | Recognized To Date | Roll-Up Summary (SUM Contract Line) | Revenue posted to date on the contract: the sum of Recognized To Date on its lines. Updates as runs are posted, adjusted or reversed.<br>⚙ **Roll-up: SUM of Recognized To Date on Contract Lines** — [How it works](#calc-revenue) |
| `Krow__Deferred_Revenue__c` | Deferred Revenue | Formula (Currency) | Billed but not yet recognized (invoiced ahead). Never negative: 0 when recognition is ahead of billing.<br>⚙ **Formula: Total Billed − Recognized To Date, or 0 when negative** |
| `Krow__Unbilled_Revenue__c` | Unbilled Revenue | Formula (Currency) | Recognized but not yet billed (earned ahead). Never negative. A contract shows either Deferred Revenue or Unbilled Revenue, never both.<br>⚙ **Formula: Recognized To Date − Total Billed, or 0 when negative** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The Salesforce identifier that uniquely identifies this record. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns this record. Contracts generated by Klient PSA are owned by the user whose action created them. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Multi-currency orgs only: the currency of the contract’s amounts. A contract Klient PSA creates takes its project’s currency. Separate from the Currency picklist. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. |
| `CreatedDate` | Created Date | Date/Time | The date and time this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed this record. |
| `LastModifiedDate` | Last Modified Date | Date/Time | The date and time this record was last changed. |
| `LastActivityDate` | Last Activity Date | Date | The due date of the most recent task, or the date of the most recent event, logged against this contract. |

## How Calculated Fields Work

The four totals on a Service Contract are roll-ups of its Contract Lines: they update by themselves and cannot be typed into. Margin, Margin %, Deferred Revenue and Unbilled Revenue are formulas on those totals. To change a total, change the lines (or, for lines Klient PSA builds, their source).

### 1. Total Contract Amount and the contract header

Total Contract Amount adds up Contract Line Amount on every line. Klient PSA builds and syncs one contract per billable project (when the project has Include in Rev Rec or Create Contract ticked and **Default Contract Grouping** in Klient Configuration is not *Off*, or from a Create Contract button). The line amounts come from:

| **Source** | **Contract Line Amount** |
| --- | --- |
| The source proposal (it has the contract, else the newest Approved or Client Accepted one) | Each Fixed Fee, Milestone or Expense proposal line’s Proposed Amount; hourly lines summed per group (one line, by phase or by role) |
| The project itself | Its **Expected Revenue**, less milestone lines and lines added to the budget by hand, so the contract total equals Expected Revenue |
| A milestone task | Its **Milestone Payment** |
| A line you add (a change order) | What you enter, or Sale Price × Quantity with Markup % and Discount % |

On every sync the header is also refreshed: **Account** = the proposal’s Account, else the project’s; **Start Date** and **End Date** = the proposal’s dates, else the project’s, widened to cover every project and product line on the contract. A new contract takes the project’s currency.

Building a contract never changes an Expected Revenue the project already has; when the lines don’t add up to it, Create Contract says so. The one exception is a fixed-fee project billed by milestones with no Expected Revenue: Bottom-Up Planning is turned on, so its Expected Revenue becomes the sum of the milestone payments.

**Example.** A contract has a 20,000 fixed-fee line, a 5,000 milestone line and a 12,500 hourly line: Total Contract Amount = **37,500**. Adding a 4,000 change-order line by hand makes it 41,500.

### 2. Total Billed

Total Billed adds up Invoiced Amount on every line, before tax. Each line’s Invoiced Amount is kept current, never below zero:

| **Line** | **How Invoiced Amount changes** |
| --- | --- |
| Time & Expense | Each included time item counts on exactly one Time & Expense line of its project whose dates contain the Invoice Date (the line on the item’s task or nearest parent task first). On projects in revenue recognition or with Create Contract, included invoiced expense items count on it too. |
| Billed through its own Project Billing | Added to as billing lines are marked Invoiced. |
| On a task, or without Project Billing (projects in revenue recognition or with Create Contract) | The sum of included fixed fee items and invoiced expense items on the tasks the line covers. Milestones and fixed fees billed on an account invoice count on the line of their task’s project. |

**After upgrading to 51.15.** To recalculate Invoiced Amount for invoices created before the upgrade, an administrator opens the **Klient Utilities** tab, chooses **Recalculate Invoiced Amount on contract lines (Revenue Recognition)**, picks a project or leaves it blank for all revenue recognition projects, and clicks **Run now**. Run it once, right after upgrading and before the first invoice run: the not-to-exceed cap on invoices reads Invoiced Amount.

**Example.** Two invoices dated inside a Time & Expense line’s period, for 4,000 and 3,000, plus an invoiced 5,000 milestone: Total Billed = **12,000**. An invoice dated after the line’s End Date adds nothing to that line.

### 3. Total Budgeted Cost

Total Budgeted Cost adds up Budgeted Cost on every line. On lines Klient PSA builds it comes from the proposal lines’ budgeted cost or is the project’s **Project Budget** shared across its lines; milestone lines carry none. On lines you add it is what you enter. Invoicing does not change it.

**Example.** A project with Project Budget 30,000 has one hourly line (Budgeted Cost 30,000) and a milestone line (none). A hand-added change order has Budgeted Cost 3,000: Total Budgeted Cost = **33,000**.

### 4. Margin and Margin %

| **Field** | **Formula** |
| --- | --- |
| Margin | Total Billed − Total Budgeted Cost (blanks count as zero) |
| Margin % | Margin ÷ Total Billed; blank when Total Billed is zero or blank |

**Example.** Total Billed 12,000 and Total Budgeted Cost 9,000: Margin = **3,000**, Margin % = **25%**. With nothing invoiced yet: Margin = −9,000 and Margin % is blank. To judge contracted profitability, compare Total Contract Amount with Total Budgeted Cost.

### 5. Recognized To Date, Deferred Revenue and Unbilled Revenue

**Recognized To Date** adds up Recognized To Date on every line, which is the sum of each line’s posted Revenue Recognition Detail records. Lines are recognized only when they have a Revenue Template and their project has Include in Rev Rec ticked. **Deferred Revenue** is what has been billed ahead of recognition and **Unbilled Revenue** what has been recognized ahead of billing; both are netted for the whole contract, so one of them is always 0.

| **Field** | **Formula** |
| --- | --- |
| Deferred Revenue | Total Billed − Recognized To Date, or 0 when negative |
| Unbilled Revenue | Recognized To Date − Total Billed, or 0 when negative |

**Example.** Total Billed 30,000 and Recognized To Date 22,000: Deferred Revenue = **8,000**, Unbilled Revenue = 0. After another 10,000 is recognized (32,000): Deferred Revenue = 0, Unbilled Revenue = **2,000**.

**Example.** Allocation can create unbilled revenue on its own: a line sold at 30,000 that is allocated 32,000 by standalone selling price is invoiced at 30,000 but recognized up to 32,000.

## Buttons & Components

The Service Contract has no custom buttons of its own. Its record page (Contract Revenue Page) shows the *Contract Lines* list (Product, Project, Revenue Template, dates, Contract Line Amount, Standalone Selling Price, Allocated Amount, Recognized To Date), the **Contract Revenue** Klient Insights dashboard (contract value, recognized, left to recognize, deferred and unbilled revenue, revenue by line month by month), and the Details, Related and Activity tabs. The controls that create a contract live on other objects.

​

### Create Contract (Proposal)

A button on the **Proposal** record, shown on the Proposal Record Page, always visible: a repeat click updates the same contract. With Default Contract Grouping = Off, a repeat click, or a click on a second proposal when another proposal owns the contract, is refused with a message and changes nothing. It builds the project’s contract from this proposal, or updates the one the project already has, links the proposal’s **Service Contract** field, and rebuilds the project’s non-invoiced Project Billing from the lines. It reports what it did, for example *Contract C00000012 created with 3 lines.* or *… already matches this proposal. Nothing changed.* When the contract lines’ total differs from the project’s Expected Revenue, the message adds a warning: *Contract lines total {total}; the project’s Expected Revenue is {expected} ({difference} less). Expected Revenue was not changed.* (*more* when the lines add up to more). Create Contract never changes an Expected Revenue the project already has.

It stops with *Project is not available for this proposal.*, *The project must be billable (and not a template) to have a contract.* or *There is nothing to put on the contract: the proposal has no lines.* Lines that are invoiced or recognized, and lines added by hand, are kept.

​

### Create Contract (Klient Project)

A checkbox on the **Klient Project**, with the help text *“If checked, a contract record will be created for the project upon project creation.”* Ticked on a new or existing billable project, it builds the contract and keeps it in sync even when automatic contracts are *Off*. A project created with it ticked takes its Project Billing from the contract lines instead of from the project.

​

## Validation Rules

There are no validation rules on the Service Contract object. Nothing enforces that **End Date** falls after **Start Date** or that a contract has at least one Contract Line.

---

# Related Articles

[Revenue Recognition Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)
[Revenue Recognition Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)
[Contract Line](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=contract-line-object-reference&tab=helparticle)
[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Billing Type](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=billing-type-object-reference&tab=helparticle)
[Invoice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-object-reference&tab=helparticle)
