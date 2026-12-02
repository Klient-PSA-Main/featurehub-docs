---
title: "Practice"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXYzKAO"
keywords: "line of business, business unit, service line, practice area, department grouping, categorize projects, group projects by business line, filter by practice, classify resources, reporting segment"
---

# Practice

> The Practice object helps you classify and filter records (projects, resources) in Klient views and reports.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXYzKAO)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [Buttons & Components](#buttons-components)

  - [Practice Record Page](#practice-record-page)
  - [Practices step in onboarding](#onboarding-practices)
  - [Practices filter on the Snap Dashboard](#snap-dashboard-filter)

- [Related Articles](#related-articles)

# Practice

The Practice object lets you classify projects and resources into business practices (lines of business) so you can filter and report on records by practice.

The API name of this object is `Krow__Practice__c`.

---

# Good to Know

- Four objects can be linked to a Practice through an optional Practice lookup: Expense Line, Project Resource, Klient Project and Revenue Recognition Detail.
- Practices are optional. You can create as many as you like, or none at all, and they are used for reporting and filtering only; they do not change how projects, time or billing are calculated. You can create them in the Practices step of the Klient onboarding setup.
- Deleting a Practice does not delete the linked records. The Practice field on those Klient Projects, Project Resources, Expense Lines and Revenue Recognition Details is simply cleared.
- By default, all users can see every Practice record (Public Read Only); only the record owner and users with edit rights can change it.

---

# Data Model

The following objects have an optional Practice lookup to this object. All four are lookup relationships (not master-detail), so a record does not need a Practice and is kept if its Practice is deleted.

| **Child Object** | **API Name** |
| --- | --- |
| Expense Line | `Krow__Expense_Line__c` |
| Project Resource | `Krow__Project_Resources__c` |
| Klient Project | `Krow__Project__c` |
| Revenue Recognition Detail | `Krow__Revenue_Recognition_Detail__c` |

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Practice Name | Text(80) | The practice name (a business line, e.g. "Implementation"), picked in the Practice field on Klient Projects, Project Resources, Expense Lines and Revenue Recognition Details. Baselines and daily snapshots keep a text copy that renames do not change. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique 18-character Salesforce identifier of the practice record. Set automatically and cannot be changed. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the practice record; defaults to its creator. All users can see practices (Public Read Only), but only the owner and users with edit rights can change them. Not used in any calculation. |
| `IsDeleted` | Deleted | Checkbox | Ticked by Salesforce when the practice is in the Recycle Bin. Deleting a practice clears the Practice field on linked Klient Projects, Project Resources, Expense Lines and Revenue Recognition Details; baseline and snapshot text copies are kept. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The record currency, shown only in orgs with multiple currencies enabled. A practice holds no amounts, so Klient PSA does not use this value. |
| `CreatedDate` | Created Date | Date/Time | Date and time the practice record was created. Set automatically. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the practice record. Set automatically. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time the practice record was last changed by a user or process. Set automatically. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the practice record. Set automatically. |
| `SystemModstamp` | System Modstamp | Date/Time | Date and time the record was last changed by a user or by an automated system process. Used by Salesforce for syncing and indexing. |
| `LastActivityDate` | Last Activity Date | Date | The latest due date of a task or event logged against this practice (activities are enabled on Practice). Set automatically by Salesforce. |
| `LastViewedDate` | Last Viewed Date | Date/Time | When the current user last opened this practice record. Salesforce uses it for recently viewed lists. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | When the current user last viewed this practice or a record related to it. Salesforce uses it for recent items and search. |

---

# Buttons & Components

The Practice object has no custom buttons or quick actions; only the standard Edit button appears on the record page.

### Practice Record Page

The Practice record page shows the practice details in the main area with its related lists (Klient Projects and Project Resources) shown as grids, and an Advisory Bar in the side panel that opens on its Articles tab with a link to Practices help.

### Practices step in onboarding

The Klient onboarding setup includes an optional Practices step where you can list your practices, add rows with Create new, and save them with Save or Save & Next.

### Practices filter on the Snap Dashboard

The Snap Dashboard lets you filter its view by one or more Practices, so you can focus on projects and resources in a given practice.

---

# Related Articles

[Expense Line](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-line-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
