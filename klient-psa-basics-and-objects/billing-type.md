---
title: "Billing Type"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWzVKAW"
keywords: "billing method, time and materials, t&e, fixed fee, retainer, milestone billing, recurring billing, installment, percent complete billing, how work is billed, billing configuration, overage and prepaid hours, Immediate billing, when is it invoiced, which amount, invoice generation, upfront invoice"
---

# Billing Type

> Reference for the Klient PSA Billing Type object (Krow__Billing_Type__c): billing method, default product, overage and pre-paid hours settings, and related records.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWzVKAW)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Compact Layout](#comp-compact-layout)
    - [Advisory Bar](#comp-advisory-bar)
    - [Klient Projects Related List](#comp-klient-projects)

- [Related Articles](#related-articles)

---

# Billing Type

A Billing Type defines how work is billed in Klient PSA. It groups a billing method together with default product, rate, and overage settings that can be applied to projects, proposals, and contracts.

---

# Description

The **Billing Type** object (`Krow__Billing_Type__c`) represents a reusable billing configuration that determines how time and amounts are billed to a customer. Each Billing Type record carries a **Billing Method** (Immediate, Time & Expense, Installment, Recurring, % Complete, Retainer, or Fixed Fee) along with supporting settings such as a default product, an excess rate, a pre-paid hours limit, an account code, and the **Do Not Create Time Entry Invoice Lines** option.

Billing Types are referenced by other Klient PSA records — including Klient Projects, Proposals, Proposal Lines, and Contract Lines — to control the billing behavior applied to that record. They can also be associated with a Product to drive default billing on commercial documents.

​

## Good to know

- The **Billing Method (`Krow__Billing_Method__c`)** picklist defines the billing approach for the record. Available values are Immediate, Time & Expense, Installment, Recurring, % Complete, Retainer, and Fixed Fee.
- When a Billing Type is applied to a **Klient Project** through the Project's Billing Type lookup and no billing type is entered, the project is considered a Time & Expense project.
- The **Default Product (`Krow__Default_Product__c`)** lookup ties the Billing Type to a Product (`Product2`). It is used by the Sage accounting integration: when an invoice for a project with this Billing Type is sent to Sage, the Default Product and the Account Code are taken from the project's Billing Type. It does not automatically fill in a product on projects, proposals or contract lines.
- The **Bill On Overage (`Krow__Bill_On_Overage__c`)** checkbox, the **Excess Rate (`Krow__Excess_Rate__c`)** and the **Pre Paid Hours Limit (`Krow__Pre_Paid_Hours_Limit__c`)** apply to Retainer billing. When a Klient Project is created with a Retainer Billing Type, these three values are copied onto the project's Project Billing; invoicing then bills work beyond the retainer when Bill On Overage is ticked. Changing them on the Billing Type later does not update existing Project Billings. See [Retainer overage](#calc-overage).
- The **Pre Paid Hours Limit (`Krow__Pre_Paid_Hours_Limit__c`)** field stores the number of hours included before overage applies.
- The same Billing Type can be reused across multiple records (Projects, Proposals, Proposal Lines, Contract Lines, and Products), keeping billing configuration consistent.
- The **Do Not Create Time Entry Invoice Lines (`Krow__Skip_Time_Entry_Invoice_Lines__c`)** checkbox stops invoices from listing information-only (not included) time entry lines for projects that use this Billing Type. It is intended for Fixed Fee and other non-Time & Expense billing, where those lines are not needed.
- The standard Billing Type page layout shows only Billing Type Name, Billing Method, Do Not Create Time Entry Invoice Lines and Account Code. Default Product, Bill On Overage, Excess Rate and Pre Paid Hours Limit are not on it; an administrator must add them to the layout before users can see or edit them on the record.

​

## Data Model

The Billing Type object is a reusable configuration record referenced by several Klient PSA objects. Below are the objects that look up to Billing Type, and the Product it looks up to through Default Product:

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Klient Project | `Krow__Project__c` | References the Billing Type to determine the billing method for the project. If no Billing Type is entered, the project is considered a Time & Expense project. |
| Proposal | `Krow__Proposal__c` | References the Billing Type applied to the proposal. |
| Proposal Line | `Krow__Proposal_Line__c` | References the Billing Type applied to an individual proposal line. |
| Contract Line | `Krow__Contract_Line__c` | References the Billing Type applied to an individual contract line. |
| Product | `Product2` | References the Billing Type associated with the product. |
| Product (Default Product) | `Product2` | Billing Type looks up to Product through its Default Product field (shown on the Product as the Billing Types related list). This is separate from the Product's own Billing Type field. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Billing_Type__c | ***Billing Type*** | ***Krow*** | ***14*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Billing Type Name | Text(80) | The name you pick on a Project or Contract Line. It is only a label: billing behaviour comes from the Billing Method, so you can have several Billing Types with the same method (for example "Fixed Fee - No Invoice Lines"). |
| `Krow__Account_Code__c` | Account Code | Text(255) | Code sent to your accounting integration with invoices for projects on this Billing Type. Xero: the line account code (an Account Code Mapping wins). Sage: finds the Ledger Account by name. Accounting Seed: the Revenue GL Account; invoices go only if it is set. |
| **Billing Configuration** |  |  |  |
| `Krow__Billing_Method__c` | Billing Method | Picklist | Decides how projects using this Billing Type are billed and forecast. Values: Immediate, Time & Expense, Installment, Recurring, % Complete, Retainer, Fixed Fee. Only Time & Expense (also used when a project has no Billing Type) invoices time entries and counts scheduled billable hours as forecast revenue. Immediate, Installment, Recurring and Retainer create a Project Billing when a new project is saved.<br>⚙ **Setting: controls invoicing, the Project Billing made with a new project, and forecasting** — [How it works](#calc-new-project) |
| `Krow__Skip_Time_Entry_Invoice_Lines__c` | Do Not Create Time Entry Invoice Lines | Checkbox | For Billing Methods other than Time & Expense (for example Fixed Fee). Invoices for these projects normally list billable, unbilled time entries as information-only lines that are not included in the total. Tick this to stop those lines being created; the invoice amount is unaffected. Unticked by default. No effect on Time & Expense, whose time entries are always invoiced.<br>⚙ **Setting: When ticked, non-Time & Expense invoices get no information-only time entry lines** — [How it works](#calc-invoice) |
| `Krow__Default_Product__c` | Default Product | Lookup(Product) | Product used on invoice lines sent to Sage: time-based invoice and vendor lines take it from their project’s Billing Type, and fixed-fee items without a Product use it. Not used by other integrations or invoice calculations. |
| **Overage & Pre-Paid Hours** |  |  |  |
| `Krow__Bill_On_Overage__c` | Bill On Overage | Checkbox | Retainer billing only: tick to bill work beyond the retainer on top of the retainer amount. How the overage is worked out depends on Pre Paid Hours Limit and Excess Rate. The value is copied, with those two fields, to the Project Billing created for a new Retainer project, and invoicing uses that copy, so later changes here do not affect existing projects. Unticked by default. No effect for other Billing Methods.<br>⚙ **Setting: Copied to the Project Billing of new Retainer projects; turns on overage invoicing** — [How it works](#calc-overage) |
| `Krow__Excess_Rate__c` | Excess Rate | Currency(18, 2) | Hourly rate for hours over the Pre Paid Hours Limit on Retainer projects with Bill On Overage. Blank or 0 uses each time entry’s own bill rate. Not used when Pre Paid Hours Limit is blank.<br>⚙ **Copied to the Project Billing of new Retainer projects; invoicing uses that copy** — [How it works](#calc-overage) |
| `Krow__Pre_Paid_Hours_Limit__c` | Pre Paid Hours Limit | Number(18, 2) | Hours per billing period the retainer covers (Retainer with Bill On Overage). Hours beyond it are overage. Blank or 0 switches to amount-based overage: time value above the retainer amount.<br>⚙ **Copied to the Project Billing of new Retainer projects; invoicing uses that copy** — [How it works](#calc-overage) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | Lookup() | Globally unique record identifier. |
| `OwnerId` | Owner ID | Lookup(User,Group) | User or queue that owns this record. Billing Types are shared read-only by default, so only the owner (and users above them in the role hierarchy or with Modify All) can edit a Billing Type. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of this record in a multi-currency org. It applies to the Excess Rate amount. |
| `CreatedById` | Created By ID | Lookup(User) | User who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When a user last modified this record. |

## How Calculated Fields Work

Settings with a **⚙** line in the Field Dictionary change how projects are billed and forecast. Two rules apply throughout:

- **The project’s Billing Type decides.** Klient PSA reads the Billing Method and the other settings from the Billing Type on the Klient Project. A project with no Billing Type behaves as Time & Expense.
- **Copies are made once.** The Project Billing created with a new project takes its values at that moment. Later changes to the project’s Billing Type, or to the Billing Type record, do not update existing Project Billings.

### 1. Project Billing created with a new project

When a Klient Project is saved for the first time with a Billing Type and **Create Contract** not ticked, Klient PSA creates a Project Billing for some Billing Methods. Its Amount is the project’s Expected Revenue (0 if blank), in the project’s currency. Contract Lines with a Billing Type create Project Billings in a similar way.

| **Billing Method** | **Project Billing created** |
| --- | --- |
| Immediate | Yes, plus one billing line for the full amount dated the Project Start Date (or today) |
| Installment | Yes |
| Recurring | Yes, with Start and End Date copied from Project Start Date and Project End Date |
| Retainer | As Recurring, plus Bill On Overage, Pre Paid Hours Limit and Excess Rate copied from the Billing Type |
| Time & Expense, % Complete, Fixed Fee | No |

**Example.** A project with Expected Revenue 10,000 and an Immediate Billing Type is created with Project Start Date 1 March. Klient PSA creates a Project Billing of **10,000** with one billing line of **10,000** dated 1 March. The same project with a Time & Expense Billing Type gets **no** Project Billing.

Immediate also applies when an existing project’s Billing Type is changed to an Immediate Billing Type: a Project Billing and its billing line are created at that moment, from the current Expected Revenue and Project Start Date. The other Billing Methods create nothing on a change. To add a missing line, set the Billing Type to **--None--**, save, then set it back to the Immediate Billing Type and save.

**Warning.** Changing the Billing Type back to Immediate always adds a new billing line, even when the project already has one or it has already been invoiced. Both lines are then invoiced. Do it only when the line is missing.

### 2. What an invoice bills

The Billing Method of the project’s Billing Type decides where the invoice amount comes from and what happens to time entries.

| **Billing Method** | **Invoice amount from** | **Time entries** |
| --- | --- | --- |
| Time & Expense (or no Billing Type) | Billable time entries at their bill rate | Invoiced as lines |
| Immediate, Installment, Recurring, Fixed Fee | The project’s billing lines | Information-only lines, not included |
| % Complete | The project’s percentage of completion | Information-only lines, not included |
| Retainer | The retainer amount plus any overage (see topic 3) | Information-only lines, not included |

**When a billing line is invoiced.** Generate Invoice bills a project’s billing lines that are not yet invoiced and whose Date falls within the invoice Start Date and End Date. The project must be Billable. Once billed, the line is marked Invoiced and is never picked up again. A line dated before the invoice dates is not included, so widen the dates to cover it. A new Fixed Fee project gets no billing lines (unless Create Contract is ticked, which adds one line for the full amount): to bill a fixed fee in monthly amounts, add a Project Billing on the project and one Project Billing Line per month with its Date and Amount. Completed milestone tasks with a Milestone Payment are billed as well, whatever their date.

**Example.** An Immediate project with Expected Revenue 10,000 and Project Start Date 5 October has one billing line of **10,000** dated 5 October. Invoicing 1–30 September or 1–30 November finds **nothing**. Invoicing 1–31 October creates one invoice of **10,000**. Running October again finds **nothing**.

**Warning.** The billing line’s Amount and Date are copied once. Changing the project’s Expected Revenue or Project Start Date afterwards does not update the line. Edit the billing line’s Amount or Date before you invoice.

Information-only lines are created for time entries that are billable, not yet invoiced and have hours above 0, excluding entries on hold for billing when Hold for Billing is enabled and entries outside the invoice dates when dates are given. Tick **Do Not Create Time Entry Invoice Lines** on the Billing Type to skip them.

**Example.** A Time & Expense project with 40 approved billable hours at 150 invoices **6,000**. A Fixed Fee project with a billing line of 8,000 and 20 unbilled billable hours at 150 invoices **8,000**, with an information-only line for the 20 hours that adds nothing to the total. With Do Not Create Time Entry Invoice Lines ticked, the invoice is still **8,000** and has no time entry line.

### 3. Retainer overage

Overage is billed only when **Bill On Overage** is ticked on the project’s Project Billing (copied from the Billing Type when the project was created). The values used are those on the Project Billing, not the Billing Type.

| **Pre Paid Hours Limit** | **Excess Rate** | **Overage for the period** |
| --- | --- | --- |
| Blank or 0 | Not used | Billable amount of the period’s approved time entries minus the retainer billing line amount; nothing extra if the time is worth less than the retainer |
| Set | Set | Hours over the limit × Excess Rate |
| Set | Blank or 0 | Hours over the limit, each at the time entry’s own bill rate |

Any overage amount already recorded on the billing line is deducted.

**Example.** Retainer 5,000 per month, Pre Paid Hours Limit 40, Excess Rate 150. 38 hours logged: invoice **5,000**. 46 hours logged: overage = 6 × 150 = 900, invoice **5,900**.

**Example.** Retainer 5,000 per month with no Pre Paid Hours Limit. Time worth 7,500: overage = 7,500 − 5,000 = 2,500, invoice **7,500**. Time worth 4,000: invoice **5,000**.

### 4. Revenue forecasting

Scheduled billable hours add forecast revenue only when the Billing Method is **not** Retainer, Recurring, Fixed Fee, Installment or Immediate. For Retainer projects without Bill On Overage, the retainer billing line amount is used as the forecast and actual revenue for the period.

**Example.** 30 scheduled billable hours at 150: a Time & Expense project forecasts **4,500**; a Fixed Fee project forecasts **nothing** from those hours. A Retainer project of 5,000 per month without Bill On Overage shows **5,000** forecast and actual revenue for the month.

​

## Buttons & Components

### Compact Layout

The Billing Type record uses a compact layout that surfaces the Billing Type Name, Account Code (`Krow__Account_Code__c`), Billing Method (`Krow__Billing_Method__c`), and Owner in the highlights panel and in hover details.

### Advisory Bar

The Billing Type record page includes the Klient Advisory Bar. It opens on the Help Articles tab, which links to the Billing Types help article, and also offers a Release Notes tab and, for users with access, a Klient Advisory tab. The bar is shown only to users who have the Access to Klient Advisory Bar permission.

### Klient Projects Related List

The Billing Type record shows a Klient Projects related list of every project that uses this Billing Type, with the project name, Account, Billable, Currency, Invoiced Amount, Project Start Date, Project End Date, Project Type and Project Status. New projects cannot be created from this list.

​

---

# Related Articles

[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
