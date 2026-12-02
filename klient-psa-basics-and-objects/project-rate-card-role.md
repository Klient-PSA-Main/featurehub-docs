---
title: "Project Rate Card Role"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXKTKA4"
keywords: "role billing rate line, bill rate per role, set the rate for a role, rate line item, add a role to a rate card, per-role pricing, hourly rate by role, rate row, role rate entry"
---

# Project Rate Card Role

> Reference for the Project Rate Card Role object (Krow__Krow_Rate_Card_Role__c): a master-detail child of Project Rate Card linking a Role to a Bill Rate.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXKTKA4)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)

- [Related Articles](#related-articles)

---

# Project Rate Card Role - Klient PSA Basics

A Project Rate Card Role links a single Role to a Project Rate Card and defines the Bill Rate that should apply for that role on the rate card.

---

# Description

The **Project Rate Card Role** object (`Krow__Krow_Rate_Card_Role__c`) is a detail record of a **Project Rate Card**. Each record associates one Role with the parent rate card and stores the Bill Rate to be charged for time delivered under that role. Together, the rate card and its roles let you maintain role-based billing rates that can be applied consistently across projects.

Because this object is the detail side of a master-detail relationship with the Project Rate Card, its records inherit sharing and ownership from the parent rate card and are deleted when the parent rate card is deleted.

​

## Good to know

- A Project Rate Card Role is a **master-detail child** of the Project Rate Card. The parent Klient Rate Card is required, and the child record cannot be reparented to a different rate card.
- The **Role** field is a lookup to the Project Role object and is optional. Use it to identify which role the Bill Rate applies to on the rate card.
- The **Bill Rate** captures the billing rate (in the record currency) for the associated role on this rate card.
- Records are named automatically using the **RR-{0}** auto-number format; there is no editable Name field.
- Because sharing is **controlled by the parent** rate card, the object has no separate owner; access follows the parent Project Rate Card.

​

## Data Model

The Project Rate Card Role is the detail side of a master-detail relationship with the Project Rate Card. Its key parent and related objects are:

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Project Rate Card (Parent) | `Krow__Krow_Rate_Card__c` | The master record. Each Project Rate Card Role belongs to exactly one Project Rate Card and inherits its sharing and ownership. |
| Project Role | `Krow__Krow_Role__c` | The role referenced by the Role lookup. Identifies which role the Bill Rate applies to on the rate card. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Krow_Rate_Card_Role__c | ***Project Rate Card Role*** | ***a0Q*** | ***9*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Krow__Krow_Rate_Card__c` | Klient Rate Card | Master-Detail (Project Rate Card) | The Project Rate Card this role rate belongs to. Required. Access to the role rate follows access to the rate card, and the role rate cannot be moved to a different rate card once saved. Rates on this line are only picked up while the parent rate card has Active ticked.<br>⚙ **Setting: Rates only apply when the parent Project Rate Card is Active** |
| `Krow__Role__c` | Role | Lookup(Project Role) | The Project Role this bill rate is for. Klient PSA matches it to the Role on Project Assignments and Task Assignments, and to the Project Role on Global Project time entries, to pick up the Bill Rate. List each role only once per rate card; if a role appears twice, which rate is used is not predictable. A line with no Role is never used. On projects with a Rate Card, role pickers list only active roles on the card.<br>⚙ **Setting: Matched against assignment and time-entry roles to select the Bill Rate** |
| `Krow__Bill_Rate__c` | Bill Rate | Currency(16, 2) | The hourly bill rate for this role, copied (converted to the project currency) onto matching assignments and Global Project time. Edits do not flow through; run the Update Rate Card utility or re-select the project’s Rate Card. |
| **Standard System Fields** |  |  |  |
| `Name` | Klient Rate Card Role Name | Auto Number (RR-{0}) | The record number Salesforce assigns automatically, in the format RR-1, RR-2 and so on. It cannot be edited. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Multi-currency orgs only. The currency of the Bill Rate on this line. Klient PSA converts from it to the project’s currency when the rate is copied. Lines created on the onboarding rate card screen take the currency chosen there. |
| `Id` | Record ID | ID | The unique Salesforce ID of this record. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last changed, by a user or by an automated process. |

​

---

# Related Articles

[Project Rate Card](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-rate-card-object-reference&tab=helparticle)
[Project Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-roles-object-reference&tab=helparticle)
