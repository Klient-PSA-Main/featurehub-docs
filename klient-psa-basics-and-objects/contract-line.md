---
title: "Contract Line"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW"
keywords: "contract line, revenue line, revenue recognition, revenue template, scope key, contract sync, default contract grouping, create contract, not-to-exceed amount, hold revenue, release date, expiry date, approved progress, rollover months, rollover cap, standalone selling price, allocated amount, segment start date, invoiced amount, recognized to date, add to budget, change order, project billing"
---

# Contract Line

> Field reference for the Contract Line object (Krow__Contract_Line__c): the revenue lines of Revenue Recognition, how they are built and synced, billing and revenue terms.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)
  - [Validation Rules](#validation-rules)

- [Related Articles](#related-articles)

---

# Contract Line

The revenue line of a Service Contract. A Contract Line prices one piece of contracted work, ties it to a project or task, and decides how it is invoiced and how its revenue is recognized.

---

# Description

The **Contract Line** (`Krow__Contract_Line__c`) object is a master-detail child of the **Service Contract** (`Krow__Contract__c`). Where the contract records who the agreement is with and when it runs, the line records what was sold: an amount, the quantity and price behind it, the **Klient Project** or task it covers, the **Billing Type** that decides how it reaches an invoice, and the **Revenue Template** that decides how its revenue is recognized.

Contract lines are the revenue lines of Revenue Recognition: every line with a Revenue Template on a project in revenue recognition is recognized on its own, with its own basis, method, dates and terms (hold, not-to-exceed cap, expiry, rollover). They roll up into the contract’s **Total Contract Amount**, **Total Billed**, **Total Budgeted Cost** and **Recognized To Date**.

Most lines are built and kept in sync by Klient PSA from the project, its proposal and its milestone tasks. Those fields are *builder-owned*: change them at the source. The revenue terms are *finance-owned*: set them on the line and no sync overwrites them. A change order is a line you add by hand next to the built ones.

​

## Good to know

- **Most lines are built for you.** A billable project gets its contract and lines automatically when it has **Include in Rev Rec** or **Create Contract** ticked and **Default Contract Grouping** in Klient Configuration is not *Off* (orgs upgrading from an earlier version start at *Off*). The **Create Contract** button on a Proposal and the project’s Create Contract checkbox also build one. On a project that has the single line 51.14 created, Create Contract replaces it with the detailed lines, unless it is invoiced or recognized.
- **Builder-owned vs finance-owned.** On a line with a **Scope Key**, amount, dates, quantity, price, Budgeted Cost, Billing Type, Task and Add to Budget follow the source and a hand edit is overwritten on the next sync. Revenue Template (once set), Not-to-Exceed Amount, Hold Revenue, Release Date, Expiry Date, Approved Progress %, Rollover Months, Rollover Cap % and Standalone Selling Price are yours to set and are never overwritten.
- **Change orders are lines you add.** Add a second line for the amendment and leave the built lines alone. With Add to Budget ticked it raises the project’s Expected Revenue, and the built line keeps sharing only the rest, so nothing is counted twice. Create Contract never removes a line added by hand.
- **A line is recognized only when** it has a **Project** and a **Revenue Template**, and the project has Include in Rev Rec ticked and is neither archived nor a template. Otherwise it does not appear in Revenue Recognition, with no message.
- **The line, not the project, decides the method.** The project’s Revenue Template is only a default for new lines; a template already on a line is never replaced by a sync. % Complete lines on a task follow that task’s % Complete, and the line’s own dates (when both are set) are its service period.
- **Changing a line with posted revenue opens a segment** instead of rewriting the past: Segment Start Date and Segment Opening Recognized are set for you. Lines that are invoiced or recognized are never deleted by a sync; one that no longer matches the billing setup is kept and reported.
- **Contract Line Amount on a line you add is calculated once,** only while blank: Sale Price × Quantity, plus Markup %, less Discount %. Clear it and save to recalculate. Sale Price fills itself from the Product’s price book when blank.
- **Billing for a line you add is set up on its first save** from its Billing Type: no Project Billing for Time & Expense, a Project Billing with one billing line for Immediate and Fixed Fee, an empty Project Billing for the other methods. A Billing Type added later sets nothing up.
- **A Time & Expense line needs both dates.** Invoiced time counts on a line only when the invoice date falls between Contract Line Start Date and Contract Line End Date; each item counts on exactly one line.
- **Invoiced Amount, Actual Hours and Recognized To Date are maintained for you.** The layout lets you edit them, but a typed value is not corrected later. Invoicing no longer changes Budgeted Cost.
- **Setting a Purchase Order fills in blanks:** an empty Project or Vendor is copied from it.
- A Contract Line cannot be moved to another Service Contract after it is saved, and its visibility follows the contract.

​

## Data Model

The Contract Line is the hub of the contract model — it is where the agreement meets delivery, billing and revenue:

| **Object** | **API Name** | **How it connects** |
| --- | --- | --- |
| Service Contract | `Krow__Contract__c` | **Master-detail parent**, not reparentable. Receives this line's amount, invoiced amount and budgeted cost as roll-up totals, and controls who can see the line. |
| Klient Project | `Krow__Project__c` | The project the line covers. Only billable, non-template projects can be selected. This link is what exposes the line to revenue recognition and to project budget figures. |
| Klient Task | `Krow__Task__c` | The task the line covers, with its sub-tasks: a milestone, a phase or a delivered product. Time, expenses and invoices under that task tree count on the line, and % Complete lines follow the task’s % Complete. |
| Billing Type | `Krow__Billing_Type__c` | Its billing method decides whether a Project Billing record is created, whether a billing line comes with it, and how the invoiced amount accumulates. |
| Revenue Template | `Krow__Revenue_Template__c` | Makes the line a revenue line: the method (Template Type), the basis (Revenue Source) and options such as Preset and Cap. Required for the line to be recognized at all. |
| Project Billing | `Krow__Project_Billing__c` | Created from a line you add on its first save (not for Time & Expense or milestone lines), or for built lines by Create Contract, and stamped back onto it. Deleting the line deletes it and its billing lines. |
| Purchase Order | `Krow__Purchase_Order__c` | Optional. When set, supplies the Project and Vendor if either is blank. |
| Organization | `Krow__Organization__c` | The **Vendor** lookup, for subcontracted work. Only Organizations marked as a Vendor can be selected. |
| Product / Price Book | `Product2` / `Pricebook2` | Standard Salesforce pricing records. Supply the Sale Price when it is blank. |
| Revenue Recognition Detail | `Krow__Revenue_Recognition_Detail__c` | Child records (lookup). Each revenue recognition entry posted against the line; together they make up the line's Recognized To Date, and they appear in the Revenue Recognition Detail related list on the line. Deleting the line keeps the entries but clears their link to it. |

​

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Contract_Line__c | ***Contract Line*** | ***a1r*** | ***45*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Contract Line Name | Auto Number (CL{00000000}) | The record name of the Contract Line, numbered automatically (for example CL00000042). It cannot be edited. |
| `Krow__Contract__c` | Contract | Master-Detail(Service Contract) | The Service Contract this line belongs to. Required, and it cannot be changed once the line is saved. The line inherits the contract’s sharing and its amounts roll up to the contract totals. Filled automatically on lines Klient PSA builds. |
| `Krow__Project__c` | Project | Lookup(Klient Project) | The billable, non-template project the line covers. Revenue recognition, invoicing and project budgets find the line through it. Required at first save for any Billing Type other than Time & Expense.<br>⚙ **Set by Klient PSA on the lines it builds; filled from the Purchase Order when blank** — [How it works](#calc-builder) |
| `Krow__Task__c` | Task | Lookup(Klient Task) | The task the line covers, with all its sub-tasks: a milestone, a phase or the task that delivers a product. Time, expenses and invoices under that task tree count on this line, and % Complete lines use this task’s % Complete.<br>⚙ **Set by Klient PSA on milestone, phase and delivered-product lines** — [How it works](#calc-builder) |
| `Krow__Description__c` | Description | Long Text Area | Free-text description of what the line covers. Lines Klient PSA builds carry the proposal line’s description, the phase, role or milestone task name. Copied once to the billing line created on first save for Immediate or Fixed Fee billing methods. |
| `Krow__Scope_Key__c` | Scope Key | Text(255) | Identifies what a line Klient PSA builds covers (the project plus its billing type, phase, role, milestone, proposal line or product), so each sync updates the same line instead of adding one. Read-only; blank on lines added by hand.<br>⚙ **Set by Klient PSA on the lines it builds** — [How it works](#calc-builder) |
| **Pricing & Amount** |  |  |  |
| `Krow__Product__c` | Product | Lookup(Product) | The product sold on this line. When Sale Price is blank, the product’s active price fills it on save. On lines built from a proposal it is the product sold; it is copied to the billing line created on first save for Immediate or Fixed Fee lines. |
| `Krow__Price_Book__c` | Price Book | Lookup(Price Book) | The price book used to price the Product when Sale Price is blank. When blank, Klient PSA uses one active price book from your org, which may not be the Standard Price Book, so set it whenever your org has more than one. |
| `Krow__Sale_Price__c` | Sale Price | Currency | Unit price for the line. A price you enter is kept; leave it blank to take the Product’s price book price. On milestone lines it equals the task’s Milestone Payment.<br>⚙ **Filled from the Product’s price book entry when blank** — [How it works](#calc-amount) |
| `Krow__Quantity__c` | Quantity | Number | Number of units sold, multiplied by Sale Price when Contract Line Amount is calculated. Always 1 on milestone lines; on lines built from a proposal it comes from the proposal lines (summed for a grouped hourly line). |
| `Krow__Unit__c` | Unit | Picklist | What the line represents: Hours, Fixed Fee, Milestone or Expense (restricted, no default). Lines Klient PSA builds set it from their scope. It changes behaviour only when Add to Budget is ticked:<br>- Expense: Budgeted Cost goes to the project’s Expense Budget; Contract Line Amount is not added to Expected Revenue.<br>- Any other value, or blank: Contract Line Amount goes to the project’s Expected Revenue and Budgeted Cost to its Budgeted Cost.<br>⚙ **Setting: Expense sends Budgeted Cost to Expense Budget and leaves Expected Revenue untouched** — [How it works](#calc-budget) |
| `Krow__Discount__c` | Discount % | Percent | Percentage taken off when Contract Line Amount is calculated (only while that amount is blank), applied after Markup %. Changing it later does not recalculate the amount. |
| `Krow__Markup__c` | Markup % | Percent | Percentage added when Contract Line Amount is calculated (only while that amount is blank), applied before Discount %. Changing it later does not recalculate the amount. |
| `Krow__Contract_Line_Amount__c` | Contract Line Amount | Currency | The sold value of the line. Rolls up to Total Contract Amount and is the revenue basis unless an Allocated Amount is set. On lines Klient PSA builds it follows the source; on lines you add it is calculated only while blank.<br>⚙ **From the source on built lines; Sale Price x Quantity + Markup % - Discount % when left blank** — [How it works](#calc-amount) |
| **Line Period** |  |  |  |
| `Krow__Contract_Line_Start_Date__c` | Contract Line Start Date | Date | Start of the period the line covers. With both line dates set, revenue recognition uses them as the service period (otherwise the project’s dates). On Time & Expense lines an invoice counts only if its Invoice Date falls within the line period.<br>⚙ **Set by Klient PSA on the lines it builds** — [How it works](#calc-builder) |
| `Krow__Contract_Line_End_Date__c` | Contract Line End Date | Date | End of the period the line covers. Needed on Time & Expense lines (with either date blank no invoice is matched) and, with the start date, gives Equal Split and rollover lines their term.<br>⚙ **Set by Klient PSA on the lines it builds** — [How it works](#calc-builder) |
| **Billing & Revenue** |  |  |  |
| `Krow__Billing_Type__c` | Billing Type | Lookup(Billing Type) | Its Billing Method decides what a line you add sets up on first save (changing it later sets nothing up):<br>- Time & Expense: no Project Billing; invoices dated in the line period add to Invoiced Amount and Actual Hours.<br>- Immediate or Fixed Fee: a Project Billing plus one billing line for the full amount.<br>- Installment, Recurring, % Complete or Retainer: a Project Billing with no billing line.<br>On projects in revenue recognition or with Create Contract, a line on a task also decides how time under that task is invoiced.<br>⚙ **Setting: Billing Method decides what the first save sets up and how task time is invoiced** — [How it works](#calc-billing) |
| `Krow__Project_Billing__c` | Project Billing | Lookup(Project Billing) | The Project Billing created from this line, filled in automatically. Only Project Billing of the same project can be chosen. Deleting the line also deletes its Project Billing.<br>⚙ **Set automatically when a Project Billing is created from the line** — [How it works](#calc-billing) |
| `Krow__Invoiced_Amount__c` | Invoiced Amount | Currency | How much of the line has been invoiced, before tax. On projects in revenue recognition or with Create Contract, a Time & Expense line also counts its invoiced expenses. Rolls up to Total Billed and is the revenue basis for Billing Event templates. Do not edit it by hand.<br>⚙ **Calculated from invoices; the method depends on the kind of line** — [How it works](#calc-invoiced) |
| `Krow__NTE_Amount__c` | Not-to-Exceed Amount | Currency | The most the line can recognize or invoice. Used by templates with Cap “Not-to-exceed amount” (blank caps at the basis); on a Time & Expense line it caps invoiced time and expenses; on a retainer line that bills overage with no Pre-Paid Hours Limit it is the prepaid revenue limit. Invoicing uses it only on projects in revenue recognition or with Create Contract.<br>⚙ **Setting: Caps revenue (Not-to-exceed cap) and Time & Expense invoicing** — [How it works](#calc-revrec) |
| `Krow__Revenue_Template__c` | Revenue Template | Lookup(Revenue Template) | Makes the line a revenue line and decides how it is recognized: Template Type is the method (Equal Split, % Complete, Milestones, Time & Materials, Billing Event or Hold), Revenue Source the basis (Contract Line Amount or Invoiced Amount). Without one the line never appears in Revenue Recognition. Lines Klient PSA builds get a default; a template already on a line is never replaced by a sync.<br>⚙ **Setting: Decides whether and how the line’s revenue is recognized** — [How it works](#calc-revrec) |
| `Krow__Recognized_To_Date__c` | Recognized To Date | Currency | Revenue posted against the line so far: the sum of its Revenue Recognition Detail records. Rolls up to the contract’s Recognized To Date. Do not edit it by hand; rebuild it with the Klient PSA Utilities page if it drifts.<br>⚙ **Sum of the line’s Revenue Recognition Detail records** — [How it works](#calc-revrec) |
| **Revenue Recognition Terms** |  |  |  |
| `Krow__Hold__c` | Hold Revenue | Checkbox | Ticked: the line recognizes nothing (flagged On hold) until its Release Date, for an acceptance clause or doubtful collection. On the release date everything earned so far is caught up in one period. Ticked with no Release Date, the line stays on hold. Off by default; Klient PSA never sets it.<br>⚙ **Setting: Holds all revenue on the line until the Release Date** — [How it works](#calc-revrec) |
| `Krow__Release_Date__c` | Release Date | Date | When the hold ends. From this date a line with Hold Revenue ticked, or a line on a Hold template, recognizes what it has earned, caught up in that period. |
| `Krow__Expiry_Date__c` | Expiry Date | Date | When unused prepaid hours or amount expire. With a Time & Materials template that has Recognize Unused at Expiry ticked, on and after this date the unused balance (up to the cap, else the basis) is recognized as expiry breakage. |
| `Krow__Manual_Progress__c` | Approved Progress % | Percent | Progress approved by finance. Used only by % Complete templates whose Progress Measure is “Approved % (entered in the run)”, such as the Fixed fee (approved %) preset: revenue = basis × this %, limited to 0–100. Klient PSA never calculates it. |
| `Krow__Rollover_Months__c` | Rollover Months | Number | How many months an unused monthly allowance (line amount ÷ months in the term) stays available. After that it expires and is recognized as breakage.<br>⚙ **Turns on the monthly allowance of a Time & Materials line** — [How it works](#calc-revrec) |
| `Krow__Rollover_Cap__c` | Rollover Cap % | Percent | The most unused allowance that can carry over, as a % of one month’s allowance. Anything above it is recognized as breakage. Blank: no cap.<br>⚙ **Used only with Rollover Months or the Retainer with rollover preset** — [How it works](#calc-revrec) |
| `Krow__Standalone_Selling_Price__c` | Standalone Selling Price | Currency | What this line would sell for on its own. When two or more fixed-price lines of the contract have one, their total price is split by these values. Time & Materials and Billing Event lines keep their own amount.<br>⚙ **Entered by finance; syncs keep your value** — [How it works](#calc-segment) |
| `Krow__Allocated_Amount__c` | Allocated Amount | Currency | The contract price given to this line in proportion to its standalone selling price. Set by Klient; rounding goes to the line with the largest SSP. Blank: Contract Line Amount is the revenue basis. Invoices still follow Contract Line Amount. Read-only.<br>⚙ **Contract price split by Standalone Selling Price** — [How it works](#calc-segment) |
| `Krow__Segment_Start_Date__c` | Segment Start Date | Date | Start of the current terms after the amount, allocated amount, dates or template of a line with posted revenue changed: the day after its latest posted run. Read-only.<br>⚙ **Set when a line with posted revenue changes** — [How it works](#calc-segment) |
| `Krow__Segment_Opening_Recognized__c` | Segment Opening Recognized | Currency | What the line had recognized when the current segment started. Equal Split lines spread only the rest over the rest of the term. Read-only.<br>⚙ **Set when a line with posted revenue changes** — [How it works](#calc-segment) |
| **Cost, Effort & Budget** |  |  |  |
| `Krow__Budgeted_Cost__c` | Budgeted Cost | Currency | The planned cost of delivering the line; feeds project budgets when Add to Budget is ticked. Lines Klient PSA builds take it from the proposal lines or share the project’s Project Budget; milestone lines get none. Invoicing does not change it.<br>⚙ **From the proposal or Project Budget on built lines; entered on lines you add** — [How it works](#calc-builder) |
| `Krow__Add_to_Budget__c` | Add to Budget | Checkbox | Ticked by default on lines you add; always unticked on lines Klient PSA builds (they already come from the project). Decides whether the line counts towards the project’s figures:<br>- Ticked, Unit not Expense: Contract Line Amount adds to Expected Revenue, Budgeted Cost to Budgeted Cost.<br>- Ticked, Unit Expense: only Budgeted Cost counts, in Expense Budget.<br>- Unticked: left out; unticking or deleting a counted line takes its amounts back off.<br>⚙ **Setting: controls whether the line feeds Expected Revenue, Budgeted Cost and Expense Budget** — [How it works](#calc-budget) |
| `Krow__Hours__c` | Hours | Number | Contracted hours for the line, for information. Lines built from a proposal carry the proposal’s hours (summed for a grouped hourly line). Invoicing and revenue recognition do not read it. |
| `Krow__Actual_Hours__c` | Actual Hours | Number | Hours invoiced against the line so far. Only Time & Expense lines are updated; on other lines it stays blank. Do not edit it by hand.<br>⚙ **Calculated from invoiced time (Time & Expense lines only)** — [How it works](#calc-invoiced) |
| `Krow__PO_Number__c` | Purchase Order | Lookup(Purchase Order) | The purchase order covering this line. On save, a blank Project or Vendor is filled from the purchase order; values already on the line are never overwritten. |
| `Krow__Vendor__c` | Vendor | Lookup(Organization) | The vendor delivering this line, for subcontracted work. Only Organizations with Vendor ticked can be selected. Filled from the Purchase Order’s Vendor when blank. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The Salesforce-generated unique identifier of this contract line. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of this line’s amounts (multi-currency orgs only). Lines Klient PSA builds take the currency of their source; when Sale Price comes from a Product, the price book entry’s currency is used. Revenue recognition never adds currencies together. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed this record. Automatic updates from contract sync, invoicing or revenue recognition also count as changes. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last changed, by a user or by an automatic update. |
| `LastActivityDate` | Last Activity Date | Date | The date of the most recent task or event logged against this record. |

## How Calculated Fields Work

Fields with a ⚙ line in the Field Dictionary are filled in or kept up to date by Klient PSA. Three rules apply throughout:

- **Lines Klient PSA builds are kept in sync with their source.** Edit the project, proposal or milestone task, not the line: a hand edit to a field the sync owns is overwritten on the next sync.
- **Billing is set up once, on the first save,** for lines you add yourself.
- **Running totals are maintained for you.** Invoiced Amount, Actual Hours and Recognized To Date follow invoices and posted revenue; a value typed into one of them is not corrected later.

### 1. Lines Klient PSA builds and keeps in sync

Every billable, non-template project can have one Service Contract whose lines match its billing setup. A save syncs the contract automatically only when the project has **Include in Rev Rec** or **Create Contract** ticked, **Default Contract Grouping** in Klient Configuration is not *Off*, and the user can create and edit contracts and contract lines. The **Create Contract** button on a Proposal and the project’s **Create Contract** checkbox build one for any billable project.

| **Source (first that applies)** | **Lines it gives** |
| --- | --- |
| The proposal that has the contract, else the newest Approved or Client Accepted proposal | One line per Fixed Fee, Milestone or Expense proposal line; hourly lines grouped by **Contract Grouping** (one line, by phase or by role) |
| The project itself | Lines that share its **Expected Revenue** and **Project Budget** (one line, or one per phase or role), so the contract total equals Expected Revenue |
| Milestone tasks with a Milestone Payment | Their own line each (Unit Milestone, amount and Sale Price = the payment, Quantity 1, the task’s dates), unless a proposal line covers the task |

Each built line carries a **Scope Key**, so a re-run updates it in place. The sync owns Scope Key, Billing Type, Unit, Task, Contract Line Amount, both line dates, Hours, Quantity, Budgeted Cost, Description, Product, Price Book, Discount %, Markup %, Sale Price and Add to Budget (always unticked). It leaves alone Revenue Template once set, Not-to-Exceed Amount, Hold Revenue, Release Date, Expiry Date, Approved Progress %, Rollover Months, Rollover Cap %, a Standalone Selling Price you entered, and the invoiced and recognized totals. Lines you add by hand (no Scope Key) are never changed.

A new line gets the template its source sets, else the project’s **Revenue Template**, else a template with the preset matching its billing method when your org has one (Milestones for milestone lines, Time & Materials for Time & Expense, Fixed fee (hours %) for Fixed Fee, Installment and Immediate, Fixed fee (task %) for % Complete and task-measured lines, Retainer / Managed services (monthly) for Retainer and Recurring). A line whose scope is gone is deleted only when nothing is invoiced or recognized on it; otherwise it is kept and reported.

**Example.** A Time & Expense project in revenue recognition has Expected Revenue 50,000, Project Budget 30,000 and a milestone task with a Milestone Payment of 10,000. Saving it builds a milestone line of 10,000 (no Budgeted Cost) and one hourly line of 40,000 with Budgeted Cost 30,000: Total Contract Amount = 50,000. Raising Expected Revenue to 60,000 updates the hourly line to 50,000.

Building a contract never changes an Expected Revenue the project already has; when the lines don’t add up to it, Create Contract says so. The one exception is a fixed-fee project billed by milestones with no Expected Revenue: Bottom-Up Planning is turned on, so its Expected Revenue becomes the sum of the milestone payments.

### 2. Sale Price and Contract Line Amount on lines you add

Both are worked out on every save, and only while the field is blank; a value you enter is kept. (Lines Klient PSA builds get their amount from the source, topic 1.)

| **Step** | **What happens** |
| --- | --- |
| 1. Sale Price | If blank and a Product is set: the product’s active price book entry, from the line’s Price Book or, when blank, from one active price book in your org. In multi-currency orgs the line takes the entry’s currency. |
| 2. Base amount | If Contract Line Amount is blank: Sale Price × Quantity, or 0 when either is blank. |
| 3. Markup % | Added to the base amount. |
| 4. Discount % | Taken off the marked-up amount. |

0 counts as a value: clear Contract Line Amount and save again to recalculate.

**Example.** List price 100, Quantity 10, Markup % 20, Discount % 10, Sale Price and Contract Line Amount blank: Sale Price = 100; 1,000 + 20% = 1,200; − 10% = **1,080**. Changing Quantity to 12 later leaves 1,080 until you clear the amount and save.

### 3. Project Billing set up from a line

When a line you add is first saved, Klient PSA reads the Billing Method of its Billing Type and creates the billing records, writing the new Project Billing back to the line. Lines Klient PSA builds get Project Billing only from the Create Contract button, from a project inserted with Create Contract ticked, or when a sync replaces lines that held billing; a project priced by its products and billed by milestones gets none from its product lines. Invoiced Project Billing is never deleted.

| **Billing Method** | **Project Billing** | **Billing line** |
| --- | --- | --- |
| Time & Expense | None (invoices are matched to the line by date, topic 4) | None |
| Immediate, Fixed Fee | Created: Project, line dates, Amount = Contract Line Amount | One for the full amount, dated the Contract Line Start Date (today if blank) |
| Installment, Recurring, % Complete, Retainer | Created as above (Retainer keeps the Billing Type’s overage terms) | None: add billing lines yourself |
| Blank | Nothing, and nothing later if the Billing Type is added | — |

A Project is required for every method except Time & Expense (*Project is not defined on contract line*). A line on a milestone task gets no Project Billing. On projects in revenue recognition or with Create Contract, a line on a task also decides how time under that task tree is invoiced: time under a Time & Expense line is invoiced as time even on a Fixed Fee or Retainer project, and time under any other line is not.

**Example.** Billing Method Fixed Fee, Contract Line Amount 20,000, 1 Jan to 30 Jun: the first save creates one Project Billing of 20,000 and one billing line of 20,000 dated 1 Jan. With Retainer instead, the Project Billing is created with no billing line.

### 4. Invoiced Amount and Actual Hours

| **Line** | **What updates it** |
| --- | --- |
| Time & Expense | Each included invoice line item counts on exactly one Time & Expense line of its project whose start and end dates contain the Invoice Date: the line on the item’s task or nearest parent task, else a line without a task, else any line. It adds the item’s Amount to Invoiced Amount and its Hours to Actual Hours (taken off again when removed). A line with a blank date is never matched. On projects in revenue recognition or with Create Contract, included invoiced expense items count too, on the Time & Expense line of the expense line’s task tree for the Invoice Date, unless a line of another billing method sits first on that task tree (that line then takes the expense). |
| Billed through its own Project Billing | The Amount of each billing line marked Invoiced is added; unmarking or deleting takes it off. |
| On a task, or without Project Billing (projects in revenue recognition or with Create Contract) | Recalculated as the sum, before tax, of included fixed fee items and included invoiced expense items on the tasks the line covers (its task tree; the project’s only line without a task takes the rest). Milestones and fixed fees billed on an account invoice count on the line of their task’s project. |

None of these goes below 0. On a Time & Expense line with a Not-to-Exceed Amount (projects in revenue recognition or with Create Contract), invoicing stops at the cap: the entry that crosses it is billed for what still fits. A partly billed expense stays open, so the rest is billed on a later invoice once there is room; it is never billed twice, and a write-down of a fully billed expense is not billed again. Entries entirely above the cap are left off the invoice and stay billable. Invoiced Amount shows what was billed.

**After upgrading to 51.15.** To recalculate Invoiced Amount for invoices created before the upgrade, an administrator opens the **Klient Utilities** tab, chooses **Recalculate Invoiced Amount on contract lines (Revenue Recognition)**, picks a project or leaves it blank for all revenue recognition projects, and clicks **Run now**. Run it once, right after upgrading and before the first invoice run: the not-to-exceed cap on invoices reads Invoiced Amount.

**Example.** A Time & Expense line runs 1 Jan to 30 Jun. An invoice dated 15 Mar has an included item of 10 hours at 200: Invoiced Amount 2,000, Actual Hours 10; on a project in revenue recognition, an included 300 expense on the same task in that invoice makes it 2,300. An invoice dated 2 Jul does not reach this line. With a Not-to-Exceed Amount of 3,000 and 2,000 already invoiced, a 10-hour entry at 200 is billed for 5 hours (1,000).

### 5. Project Expected Revenue, Budgeted Cost and Expense Budget

Only lines with Add to Budget ticked affect the project. When such a line is created, edited or deleted, or the box changes, the project is adjusted by the difference straight away, never below 0. Lines Klient PSA builds have it unticked, so they never count twice.

| **Unit** | **Expected Revenue** | **Budgeted Cost** | **Expense Budget** |
| --- | --- | --- | --- |
| Hours, Fixed Fee, Milestone or blank | + Contract Line Amount | + Budgeted Cost | Unchanged |
| Expense | Unchanged | Unchanged | + Budgeted Cost |

**Example.** A project has Expected Revenue 10,000 and Budgeted Cost 6,000. You add a change-order line, Unit Hours, Contract Line Amount 5,000, Budgeted Cost 3,000, Add to Budget ticked: the project becomes 15,000 and 9,000. On the next sync the project’s own built line still shares only 10,000 of Expected Revenue, so the contract total is 15,000.

### 6. Revenue recognition

A line is a revenue line when it has a Project and a **Revenue Template**, and the project has Include in Rev Rec ticked and is neither archived nor a template. Each period Klient PSA works out what the line has *earned to date*; **This period** = earned to date − **Recognized To Date**, so late facts are caught up and nothing is counted twice. The basis is Allocated Amount when set, else Contract Line Amount; Revenue Source Invoiced Amount uses Invoiced Amount. The service period is the line’s own dates when both are set, else the project’s.

| **Template Type** | **Earned to date** |
| --- | --- |
| Equal Split | Basis × elapsed ÷ total, by month (a month counts once the date passes the start day) or by day |
| % Complete | Basis × the line’s task % Complete (project % Complete without a task), hours or cost against the estimate, or Approved Progress % |
| Milestones | Milestones completed by the date, by Milestone Payment or Milestone % Payment, at most 100% |
| Time & Materials | Approved billable time and expenses on the tasks the line covers; with Rollover Months, a monthly allowance (see below) |
| Billing Event | Invoiced Amount |
| Hold | 0 until the Release Date, then the full basis |

Line terms: the template’s Cap stops earned at the basis or at **Not-to-Exceed Amount** (flag Capped). **Hold Revenue** freezes the line until **Release Date**. **Expiry Date** recognizes the unused balance as breakage on templates with Recognize Unused at Expiry. **Rollover Months** gives a monthly allowance of basis ÷ term months, used oldest first; what is unused carries over for that many months, limited by **Rollover Cap %**, and the rest is recognized as breakage at month end. If earned falls below what is recognized, 0 is proposed and the line is flagged Negative.

Posting writes one Revenue Recognition Detail per line, which adds to Recognized To Date; editing, deleting or reversing details recalculates it. If it drifts, **Recalculate Recognized To Date on project & contract line** on the Klient PSA Utilities page resets it to the sum of the details.

**Example.** Equal Split by month, 12,000, 1 Jan to 31 Dec, Recognized To Date 1,000, Rev Rec Date 15 Mar: 3 of 12 months = 3,000 earned, so 2,000 is proposed. With Hold Revenue ticked and Release Date 1 Jun, 0 is proposed until 1 Jun; on 1 Jun 5,000 is earned to date (5 of 12 months), so 4,000 is proposed in one go.

**Example.** Rollover: 12,000 over 12 months = 1,000 a month, Rollover Months 1, Rollover Cap % 50. January delivers 300: 700 is unused, only 500 may carry over, so 200 expires. January earns 300 + 200 = 500; the 500 carried into February expires at the end of February if not used.

### 7. Segments and standalone selling price allocation

**Segments.** When the Contract Line Amount, Allocated Amount, a line date or the Revenue Template changes on a line with posted revenue, Klient PSA sets **Segment Start Date** to the day after its latest posted run and **Segment Opening Recognized** to what was recognized. Equal Split then spreads only the remaining amount over the remaining term (no catch-up); other methods keep their cumulative catch-up.

**Allocation.** When two or more fixed-price revenue lines of a contract have a **Standalone Selling Price**, the sum of their Contract Line Amounts is shared in proportion to it and written to **Allocated Amount**; the line with the largest standalone price takes the rounding. Time & Materials and Billing Event lines, lines without a template and lines without a standalone price keep their own amount. Invoices still follow Contract Line Amount, so the difference shows as deferred or unbilled revenue on the contract.

**Example.** Implementation sold at 50,000 (standalone 60,000) and Support sold at 30,000 (standalone 40,000): 80,000 is shared 60:40, so Implementation gets an Allocated Amount of 48,000 and Support 32,000.

**Example.** An Equal Split line of 12,000 (1 Jan to 31 Dec) posted through 31 Mar has recognized 3,000. Its amount is raised to 15,000 in April: Segment Start Date 1 Apr, Segment Opening Recognized 3,000, and the remaining 12,000 is spread over April to December: 1,333.33 for April.

## Buttons & Components

The Contract Line has no custom buttons. Its record page shows the line’s details and its *Revenue Recognition Detail* related list (every posted, adjusted or reversed amount). Lines are added on the Service Contract’s *Contract Lines* list, or built by Klient PSA from these paths:

- **Automatic sync** — saving a billable project with Include in Rev Rec or Create Contract ticked, its source proposal or proposal lines, its milestone tasks or its Project Billing builds or updates the project’s one contract (unless Default Contract Grouping is *Off*).
- **Create Contract (Proposal)** — builds or updates the project’s contract from that proposal, rebuilds its non-invoiced Project Billing from the lines and reports what changed (for example *Contract C00000012 created with 3 lines.*). When the lines’ total differs from the project’s Expected Revenue it adds a warning, *Contract lines total {total}; the project’s Expected Revenue is {expected} ({difference} less). Expected Revenue was not changed.* (*more* when the lines add up to more), and leaves Expected Revenue as it is. Always shown on the Proposal Record Page: a repeat click updates the same contract. With Default Contract Grouping = Off, a repeat click, or a click on a second proposal when another proposal owns the contract, is refused with a message.
- **Create Contract checkbox (Klient Project)** — builds the contract when ticked; a project created with it ticked takes its Project Billing from the contract lines.

​

## Validation Rules

There are no validation rules on the Contract Line object. Nothing prevents editing the system-maintained totals or enforces that the line dates fall within the contract dates. One check exists outside validation rules: a line you add with any Billing Type other than Time & Expense cannot be saved without a Project (*Project is not defined on contract line*).

---

# Related Articles

[Revenue Recognition Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)
[Revenue Recognition Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)
[Service Contract](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=service-contract-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Billing Type](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=billing-type-object-reference&tab=helparticle)
[Invoice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-object-reference&tab=helparticle)
