---
title: "Expense Type"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXHFKA4"
keywords: "expense category, type of expense, travel meals mileage category, reimbursable category, expense codes, spending limit, receipt required setting, billable default, expense categories setup"
---

# Expense Type

> Reference for the Krow__Expense_Type__c configuration object: fields controlling expense category behavior, limits, billable/reimbursable defaults, tax, and accounting codes.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXHFKA4)*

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

# Expense Type

An Expense Type defines a category of expense (such as Travel, Meals, or Mileage) that can be selected when entering an Expense Line, along with the default behavior, limits, and accounting codes that apply to it.

---

# Description

The **Expense Type** object (`Krow__Expense_Type__c`) is a configuration object that defines the categories of expenses available to users when they record costs in Klient PSA. Each Expense Type controls how the expense behaves on the Expense Line, including whether a receipt is required, whether the amount is billable or reimbursable by default, whether tax is captured, and the spending limit that applies.

Expense Types also carry the accounting codes used to synchronize expenses with external accounting systems such as Xero, QuickBooks, and Sage, and can be tied to a default Product used by the Sage Intacct and Sage integrations.

​

## Good to know

- Only Expense Types marked as **Active** are available for selection when creating a new Expense Line.
- The **Billable Default** picklist (Billable / Not Billable) determines the default billable treatment applied when the Expense Type is selected on an Expense Line.
- When **Default to Reimbursable** is checked, selecting the Expense Type automatically checks the Reimbursable field on the Expense Line.
- When **Include Tax** is checked, the Expense Line shows the Tax Type, Tax Amount and Total Amount fields so tax can be captured separately from the pre-tax amount.
- The **Limit** field sets a maximum amount for expenses recorded under this Expense Type.
- The **Category** picklist has one value, Mileage/Fuel. When an Expense Type with this category is selected, the Expense Line asks for a distance and calculates the amount from the Expense Type’s Expense Rate. A Mileage/Fuel Expense Type is only offered on the Expense Line once it has at least one Expense Rate.
- The **Account Code** and **Reimbursable Account Code** fields map the Expense Type to the corresponding ledger accounts in external accounting systems. If the Reimbursable Account Code is left blank, the Account Code value is used for reimbursable expenses.
- In a multi-currency org, the currency of a Mileage/Fuel Expense Type cannot be changed once it has related Expense Rate or Expense Line records. Saving shows: "The currency of the Expense Type cannot be changed because it has related Expense Rate or Expense Line records".
- An Expense Type cannot be deleted while any Expense Line uses it. Deleting an Expense Type also deletes its Expense Rates.

​

## Data Model

The Expense Type is a configuration object. Each Expense Line must reference an Expense Type, Expense Rates belong to an Expense Type, and an Expense Type can point to a default Product. Its key relationships are shown below:

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Product | `Product2` | The default Product associated with this Expense Type via the Default Product lookup, used by the Sage Intacct and Sage integrations. |
| Expense Line | `Krow__Expense_Line__c` | Each Expense Line must reference an Expense Type through its required Expense Type lookup (related list: Expense Lines). The Expense Type cannot be deleted while Expense Lines use it. |
| Expense Rate | `Krow__Expense_Rate__c` | The per-unit rates (for example per mile, optionally per project) used by Mileage/Fuel Expense Types. Linked by a master-detail relationship (related list: Expense Rates), so rates are deleted with their Expense Type. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Expense_Type__c | ***Expense Type*** | ***a1Z*** | ***19*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Expense Type Name | Text | The name of the expense type (for example Airfare, Hotel or Mileage). This is the name people pick from when they add an expense line, and it is also sent as the line description or memo when expenses are synced to Xero or Sage Intacct. |
| `Krow__Active__c` | Active | Checkbox | Controls whether the expense type can be chosen on new or edited expense lines. Only active expense types appear in the Expense Type list on the expense entry screens. Ticked by default. Untick it to retire an expense type without deleting it; existing expense lines that already use it are not changed.<br>⚙ **Setting: Only active Expense Types can be selected on expense lines** — [How it works](#calc-select) |
| `Krow__Category__c` | Category | Picklist | Marks the expense type as a mileage/fuel type. The only value is Mileage/Fuel; leave it blank for ordinary expenses. With Mileage/Fuel, expense entry asks for a distance and rate unit and calculates the amount from this type’s active Expense Rates, and the type is only offered once it has an Expense Rate. In multi-currency orgs its currency is locked once it has Expense Rates or Expense Lines.<br>⚙ **Setting: Mileage/Fuel switches expense entry to distance × rate** — [How it works](#calc-mileage) |
| `Krow__Billable_Default__c` | Billable Default | Picklist | Sets the starting value of the Billable? tick box on an expense line when this expense type is selected. Billable ticks it, Not Billable unticks it, and blank leaves Billable? as it was. The user can still change Billable? on the line afterwards.<br>⚙ **Setting: Pre-fills Billable? on the expense line** — [How it works](#calc-select) |
| **Expense Behavior** |  |  |  |
| `Krow__Default_to_Reimbursable__c` | Default to Reimbursable | Checkbox | When ticked, the Reimbursable? tick box on an expense line is ticked when this expense type is selected; when unticked, Reimbursable? is cleared. The user can still change it on the line. This matters for accounting sync: only reimbursable lines are sent to QuickBooks and Xero as the resource’s expense bill or claim.<br>⚙ **Setting: Pre-fills Reimbursable? on the expense line** — [How it works](#calc-select) |
| `Krow__Receipt_Required__c` | Receipt Required | Checkbox | When ticked, an expense line of this type cannot be saved from the expense entry screens unless a receipt file is attached; the user is asked to attach one. Ticked by default. Untick it for types that don’t need receipts (for example per diems or mileage). Checked by the entry screens only, so lines created by import, API or accounting sync are not checked.<br>⚙ **Setting: Blocks saving an expense line without an attached receipt** — [How it works](#calc-select) |
| `Krow__Include_Tax__c` | Include Tax | Checkbox | When ticked, the expense entry screen shows the tax fields for lines of this type (Tax Type, Tax Amount and Total Amount) so users can record tax separately; the classic screen pre-sets Tax Type to Including Tax. When unticked, no tax fields are shown. Unticked by default.<br>⚙ **Setting: Shows tax fields on the expense line** — [How it works](#calc-tax) |
| `Krow__Display_Merchant__c` | Display Merchant | Checkbox | When ticked, the Merchant field is shown on the expense entry screen for lines of this type. When unticked it is hidden. Unticked by default.<br>⚙ **Setting: Shows the Merchant field on the expense line** — [How it works](#calc-select) |
| `Krow__Max_Amount__c` | Limit | Currency(16, 2) | The highest Expense Amount allowed on a single expense line of this type. Saving a line with a larger amount fails with ’The amount entered is greater than the maximum allowable for this expense type.’ Leave blank for no limit. The limit applies per line, not to the total of an expense report.<br>⚙ **Setting: Expense lines above this amount cannot be saved** — [How it works](#calc-limit) |
| **Accounting & Integration** |  |  |  |
| `Krow__Default_Product__c` | Default Product | Lookup(Product) | The Product used for this expense type by the Sage Intacct and Sage integrations: its Product Code is sent as the item on Intacct expense reports, and Sage uses it on invoice and vendor invoice lines. Cleared if the Product is deleted. |
| `Krow__Account_Code__c` | Account Code | Text | The account code for expenses of this type, used instead of the integration’s default expense account when syncing to Sage Intacct, QuickBooks, Xero or Sage (expense reports, bills/claims, invoiced expense lines). Blank uses the default. |
| `Krow__Reimbursable_Account_Code__c` | Reimbursable Account Code | Text | An alternative account code used only when reimbursable expense lines are sent to Xero or QuickBooks as the resource’s bill or claim. If blank, the Account Code is used, then the integration’s default expense account. |
| `Krow__Accounting_System_Expense_Type_Id__c` | Accounting System Expense Type Id | Text | Matches this expense type to expenses imported from your accounting system: the QuickBooks Account ID (or Item ID if purchase lines use Items) for Purchases and Vendor Bills, or the Sage Intacct expense type. Use each ID on one expense type only. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | Lookup() | Salesforce’s unique identifier for this expense type record. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns this expense type record. Not used by Klient PSA logic. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of this expense type in a multi-currency org, used for the Limit amount. For a Mileage/Fuel expense type it cannot be changed once the type has Expense Rates or Expense Lines. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When a user last modified this record. |

## How Calculated Fields Work

The Expense Type settings marked **⚙** in the Field Dictionary change how the expense entry screens behave for lines of that type. They apply when the expense type is **selected** on a line; changing a setting later does not change existing expense lines.

### 1. What happens when an expense type is selected

| **Setting** | **Effect on the expense line** |
| --- | --- |
| Active | Only active expense types appear in the Expense Type list. Unticking hides the type; existing lines keep it. |
| Billable Default | Billable ticks **Billable?**, Not Billable unticks it, blank leaves it as it was. |
| Default to Reimbursable | Ticked ticks **Reimbursable?**; unticked clears it. Only reimbursable lines are sent to QuickBooks and Xero as the resource’s bill or claim. |
| Display Merchant | Shows or hides the Merchant field. |
| Receipt Required | The line cannot be saved from the entry screens without an attached receipt. Imports, API and accounting sync are not checked. |

Billable Default and Default to Reimbursable are starting values only: the user can change Billable? and Reimbursable? on the line, and they are not re-applied on save.

**Example.** Expense type Hotel: Billable Default = Billable, Default to Reimbursable ticked, Receipt Required ticked. A user adds a line and selects Hotel: Billable? and Reimbursable? are ticked. The user unticks Billable? and it stays unticked when saved. Saving without attaching a receipt is stopped with a request to attach the expense receipt.

### 2. Mileage/Fuel expense types

When Category is Mileage/Fuel, the user enters a **Distance** and a rate unit instead of an amount, and the Expense Amount is calculated from the expense type’s active Expense Rates:

- **Which rate:** an active rate whose Project matches the expense report’s project is used first; otherwise the first active rate of the expense type.
- **Amount** = Distance × Rate, with the rate rounded to 3 decimals.
- **No rate, no mileage:** on the Lightning expense entry screen a Mileage/Fuel type is only offered once it has an Expense Rate; without an active rate the distance panel is not shown.
- **Currency lock:** in a multi-currency org, the currency of a Mileage/Fuel expense type cannot be changed once it has Expense Rate or Expense Line records.

**Example.** Expense type Mileage has two active rates: 0.585 per Mile(s) with no project, and 0.650 per Mile(s) for Project Apollo. A user enters 120 miles on an expense report for another project: Expense Amount = 120 × 0.585 = **70.20**. The same 120 miles on an Apollo expense report = 120 × 0.650 = **78.00**.

### 3. Include Tax

When Include Tax is ticked, the entry screen shows the tax fields (Tax Type, Tax Amount, Total Amount); the classic screen pre-sets Tax Type to Including Tax. On the expense line:

| **Tax Type** | **Total Amount** | **Pre-Tax Amount** |
| --- | --- | --- |
| Including Tax | Expense Amount | Total Amount − Tax Amount |
| Excluding Tax | Expense Amount + Tax Amount | Total Amount − Tax Amount |

**Example.** Expense Amount 120, Tax Amount 20. Including Tax: Total Amount = **120**, Pre-Tax Amount = **100**. Excluding Tax: Total Amount = **140**, Pre-Tax Amount = **120**.

### 4. Limit

Limit is checked by a validation rule on the expense line, so it applies to every save, including imports and API. The line is rejected when its Expense Amount is **greater than** the Limit, with the message "The amount entered is greater than the maximum allowable for this expense type." An amount equal to the Limit is allowed. The Limit applies to each line, not to the total of an expense report; leave it blank for no limit.

**Example.** Limit 100. A line of 100.00 saves; a line of 100.01 is rejected. Three lines of 90.00 on the same expense report all save (270 in total) because each line is checked on its own.

​

## Buttons & Components

**Expense Type Record Page**

The Expense Type record page shows a highlights panel with the Edit action, a Details tab, and the Klient Advisory Bar, which gives quick access to Help Articles and Release Notes for this object. Below the details, the Expense Rates related list (Name, Project, Active, Start Date, Rate, Rate Unit) lets you add rates with New, and the Expense Lines related list (Name, Project, Billable, Reimbursable, Expense Date, Expense Amount, Invoiced) shows every expense recorded against this type; Expense Lines cannot be created from here. New Expense Types are created with the standard New button on the Expense Types list view. No custom buttons, links or quick actions are defined on this object.

​

## Validation Rules

No validation rules are defined on the Expense Type object.

---

# Related Articles

[Expense Line](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-line-object-reference&tab=helparticle)
[Expense Rate](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-rate-object-reference&tab=helparticle)
