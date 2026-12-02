---
title: "Expense Rate"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXFdKAO"
keywords: "mileage rate, per-mile rate, per-km rate, reimbursement rate, distance rate, rate per unit, mileage reimbursement, effective-dated rate, cents per mile"
---

# Expense Rate

> Reference for the Expense Rate object (Krow__Expense_Rate__c): the per-unit rate applied to an Expense Type, optionally scoped to a Project and effective-dated.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXFdKAO)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Buttons & Components](#buttons-components)

    - [Expense Rate Record Page](#expense-rate-record-page)

- [Related Articles](#related-articles)

---

# Expense Rate Object - Klient PSA Basics

An Expense Rate defines the per-distance rate (per Mile or per Km) used to calculate the amount of mileage expense lines for a given Expense Type, optionally scoped to a specific Klient Project.

---

# Description

The **Expense Rate** object (`Krow__Expense_Rate__c`) stores the per-distance rate used for mileage expenses. When a user enters an expense line for an Expense Type whose Category is **Mileage/Fuel**, Klient PSA offers that type’s active Expense Rates, the user picks the **Rate Unit** (Mile(s) or Km(s)) and enters a **Distance**, and the **Rate** is multiplied by the Distance to give the expense amount. The rate used is copied onto the expense line, so later changes to an Expense Rate do not change lines already entered. Each Expense Rate is a detail record of an **Expense Type** and can optionally be restricted to a single Klient Project. A Mileage/Fuel Expense Type that has no Expense Rate is not offered in the expense entry screen.

Because the object uses a Master-Detail relationship to Expense Type, the sharing and ownership of each Expense Rate is controlled by its parent Expense Type. Records are identified by an auto-numbered name in the format `ER{0000}`.

​

## Good to know

- Each Expense Rate belongs to one **Expense Type** through a required Master-Detail relationship. Deleting the parent Expense Type also deletes its Expense Rates.
- The **Rate Unit** picklist offers **Mile(s)** (default) and **Km(s)**, making the object well suited to mileage reimbursement scenarios where the Rate is expressed per distance unit.
- The **Rate** field is a Currency with three decimal places, allowing precise per-unit rates.
- An Expense Rate can be scoped to a specific Klient Project via the **Project** lookup. Leave Project blank for a general rate that applies to all projects. When an expense is recorded against a project that has its own rate for the Expense Type, that project rate is used in place of the general rate. The rate is copied onto the expense line when the line is entered; existing expense lines are not updated when an Expense Rate changes.
- The **Start Date** is required and records when the rate came into use. It is not used to choose which rate applies: to change a rate, deactivate the old Expense Rate (untick **Active**) and create a new one, or edit the Rate directly. Expense lines already entered keep the rate they were saved with.
- The **Active** checkbox (default checked) controls whether the rate is offered when entering mileage expenses. Inactive rates are ignored.
- The record name is system-generated as an Auto Number (`ER{0000}`) and cannot be edited.
- Expense Rates are only used by Expense Types whose Category is **Mileage/Fuel**. A Mileage/Fuel Expense Type needs at least one Expense Rate to appear in the expense entry screen. Expense Rates are created from the **Expense Rates** related list on the Expense Type, or by the Klient PSA setup wizard when you configure mileage expense types.
- In multi-currency orgs, the currency of an Expense Rate must match the currency of its Expense Type. Saving a rate in a different currency shows the error "The currency of the Expense Rate must match the currency of the related Expense Type". Once a Mileage/Fuel Expense Type has Expense Rates or Expense Lines, its currency can no longer be changed.

​

## Data Model

The Expense Rate object is a detail record of the Expense Type object and references the Klient Project object. Its key related objects are:

| **Related Object** | **API Name** | **Relationship** | **Description** |
| --- | --- | --- | --- |
| Expense Type | `Krow__Expense_Type__c` | Master (parent) | The Expense Type this rate applies to. Master-Detail parent that controls sharing and ownership of the Expense Rate. Rates appear in the Expense Rates related list on the Expense Type. |
| Klient Project | `Krow__Project__c` | Lookup (optional) | The Klient Project the rate is scoped to. When an expense is recorded against this project, this rate is used in place of the general rate. If the project is deleted, the Project field is cleared. Optional. |
| Expense Line | `Krow__Expense_Line__c` | No direct relationship (value copied) | Mileage expense lines store the rate used in their own Expense Rate field, together with Rate Unit and Distance. The value is copied from the Expense Rate when the line is entered, so there is no link back to the Expense Rate record. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Expense_Rate__c | ***Expense Rate*** | ***a1z*** | ***13*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Expense Rate Name | Auto Number (ER{0000}) | The system-generated reference for the Expense Rate record (for example ER0001). It cannot be edited. |
| `Krow__Expense_Type__c` | Expense Type | Master-Detail(Expense Type) | The Expense Type this rate belongs to. Required and cannot be changed after save; sharing comes from the Expense Type. Only Mileage/Fuel Expense Types use rates, and one only appears in the Lightning Add Expense Line list once it has a rate. |
| `Krow__Project__c` | Project | Lookup(Klient Project) | Optional. Makes this a project-specific rate. When a user enters a mileage expense on the classic expense line page, Klient PSA uses the active rate for the chosen Rate Unit whose Project matches the Project on the Expense Report; if there is none, it uses the active rate with no Project. Leave blank for your standard rate. If the project is deleted, this field is cleared and the rate becomes a standard rate.<br>⚙ **Setting: Project-specific rate: overrides the standard rate for expenses on the matching Project** |
| `Krow__Active__c` | Active | Checkbox | Only active rates are offered when users enter mileage expenses; untick to retire a rate without deleting it. Ticked by default. Existing expense lines keep the rate they were saved with.<br>⚙ **Setting: Only Active rates are used on expense lines** |
| **Rate Details** |  |  |  |
| `Krow__Rate__c` | Rate | Currency(18, 3) | Amount per mile or kilometre (see Rate Unit), in the Expense Type’s currency, to 3 decimals. It is copied to the expense line, where Expense Amount = Distance × Rate (e.g. 120 × 0.655 = 78.60). Later changes do not update saved lines. |
| `Krow__Rate_Unit__c` | Rate Unit | Picklist | The distance unit the Rate is per: Mile(s) (default) or Km(s). The units of the active rates are the choices users see when entering a mileage expense, and the chosen unit is saved on the line. Keep one active rate per unit (per Project). |
| `Krow__Start_Date__c` | Start Date | Date | Required. Records when the rate took effect, for reference only: Klient PSA does not use it to choose a rate, so an active rate applies to all expenses whatever their date. Untick Active on the old rate when a new one takes over. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | Lookup() | Globally unique Salesforce identifier for the record. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of the Rate in multi-currency orgs. It must match the parent Expense Type’s currency or the save is blocked, and it sets the currency of mileage lines that use it. The Expense Type’s currency is then locked. |
| `CreatedById` | Created By ID | Lookup(User) | User who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last modified this record. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When a user last modified this record. |

​

## Buttons & Components

### Expense Rate Record Page

Expense Rates use the **Expense Rate Record Page** in the Klient PSA Lightning apps. It shows the standard highlights panel, a **Details** tab and related lists. There are no custom buttons or actions on this object; use the standard **New**, **Edit**, **Clone** and **Delete** buttons. New Expense Rates are usually created from the **Expense Rates** related list on the Expense Type record, which shows Name, Project, Active, Start Date, Rate and Rate Unit, sorted by Start Date.

​

---

# Related Articles

[Expense Type](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-type-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
