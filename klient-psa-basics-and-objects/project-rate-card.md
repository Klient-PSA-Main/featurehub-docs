---
title: "Project Rate Card"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXNhKAO"
keywords: "rate sheet, pricing table, price list, standard rates, default bill rates, hourly rates by role, apply rates to a project, reusable pricing, rate template, set project pricing, billing rate table, rate schedule"
---

# Project Rate Card

> Reference for the Project Rate Card object (Krow__Krow_Rate_Card__c): a reusable set of billing rates applied to projects to populate Bill Rates on assignments.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXNhKAO)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Buttons & Components](#buttons-components)

    - [Project Rate Card Record Page](#project-rate-card-record-page)
    - [Setup Wizard – Project Rate Cards & Roles](#setup-wizard-rate-cards)

- [Related Articles](#related-articles)

---

# Project Rate Card - Klient PSA Basics

A Project Rate Card is a reusable set of billing rates that can be applied to a Klient Project to automatically populate Bill Rates on Project Assignments.

---

# Description

The **Project Rate Card** object (`Krow__Krow_Rate_Card__c`) represents a named, reusable collection of billing rates in Klient PSA. A Project Rate Card groups together a set of rates by Project Role, allowing the same rate structure to be applied consistently across one or more Klient Projects.

Each Project Rate Card holds its individual rate lines through its child **Project Rate Card Role** records. A Project Rate Card is applied to a project through the **Rate Card** field on the Klient Project. When a Project Assignment is created, or its Role is changed, the Bill Rate is taken from the rate card line whose Project Role matches the assignment’s Role. If no line matches, the Bill Rate comes from the resource’s own Bill Rate. When you change the Rate Card on a project, Klient PSA recalculates the rates on that project’s existing Project Assignments, Task Assignments and time entries that are not yet approved. This runs in the background.

​

## Good to know

- A Project Rate Card holds its individual rate lines through child **Project Rate Card Role** records, with one rate line per Project Role. Rate lines belong to their rate card, so deleting a Project Rate Card also deletes its Project Rate Card Roles.
- When a Project Rate Card is selected in the **Rate Card** field of a Klient Project, its role rates set the **Bill Rate** on Project Assignments when they are created and when their Role changes. Changing the Rate Card on a project also recalculates rates on the project’s existing Project Assignments, Task Assignments and time entries that are not yet approved. This runs in the background.
- The **Active** flag controls whether a Project Rate Card is in use. When a Project Rate Card is marked inactive, the Bill Rates will not be populated when creating new Project Assignments.
- The Project Rate Card supports multiple currencies through the standard **Currency ISO Code** field, so rate cards can be maintained per currency in a multi-currency org.
- A Project Rate Card created from the record page starts with **Active** unticked. Tick Active before you use it: an inactive rate card does not set any Bill Rates. The Rate Card field on a Klient Project suggests only active rate cards by default. Rate cards created in the Klient PSA setup wizard are made active automatically.

​

## Data Model

The Project Rate Card object organizes billing rates for reuse across projects. The table below lists its related objects:

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Project Rate Card Role | `Krow__Krow_Rate_Card_Role__c` | Master-Detail (field: Klient Rate Card). Defines an individual rate line on the Project Rate Card, mapping a Project Role to its billing rate. |
| Klient Project | `Krow__Project__c` | Lookup (field: Rate Card). Each Klient Project can reference one Project Rate Card, and one rate card can be used by many projects. The rate card’s role rates set the Bill Rates on the project’s assignments. Projects using the rate card appear in the Klient Projects related list. If the rate card is deleted, the Rate Card field on those projects is cleared. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Krow_Rate_Card__c | ***Project Rate Card*** | ***Krow*** | ***9*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Project Rate Card Name | Text(80) | The name of the Project Rate Card, for example "Standard 2026" or "Public Sector". This is the name you search for and pick in a project’s Rate Card field, so make it easy to recognise. |
| `Krow__Active__c` | Active | Checkbox | Controls whether Klient PSA uses this Project Rate Card. Only active rate cards are offered in a project’s Rate Card field, and only an active card supplies role bill rates: on new Project Assignments or Role changes, new Task Assignments with no Bill Rate, time logged on global projects, and the Update Project Rate Card utility. Unticking Active leaves existing bill rates unchanged. Default: unticked (cards made in the setup wizard are ticked).<br>⚙ **Setting: offers the card on projects and supplies role bill rates; default unticked** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique Salesforce ID of this Project Rate Card, set automatically. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns this Project Rate Card. Sharing for this object is Private, so the owner, and anyone the record is shared with, controls who can see the card and its bill rates. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Multi-currency orgs only. The currency of the bill rates on this Project Rate Card; all its role lines use the same currency. When a rate is applied to a Project Assignment on a project in another currency, it is converted to the project’s currency. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. Set automatically. |
| `CreatedDate` | Created Date | Date/Time | The date and time this record was created. Set automatically. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed this record. Set automatically. |
| `LastModifiedDate` | Last Modified Date | Date/Time | The date and time this record was last changed. Set automatically. |

​

## Buttons & Components

### Project Rate Card Record Page

The Project Rate Card record page shows a **Details** tab with the **Project Rate Card Name** and **Active** fields. It also has two related lists. **Project Rate Card Roles** shows each rate line with its Role and Bill Rate. **Klient Projects** shows the projects that use this rate card, with their Account, Status, % Complete, hours logged and amounts. A help panel on the page links to the Project Rate Card help article. The record actions are the standard **Edit** and **Delete**. There are no custom buttons.

### Setup Wizard – Project Rate Cards & Roles

The Klient PSA setup wizard has an optional **Project Rate Cards & Roles** step. In this step you can create, clone and edit Project Rate Cards. For each card you enter a **Rate Card Name** and, in multi-currency orgs, a **Currency**. You then add a **Bill Rate** for each Project Role. Rate cards saved here are marked Active automatically, and their rate lines use the rate card’s currency.

​

---

# Related Articles

[Project Rate Card Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-rate-card-role-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
