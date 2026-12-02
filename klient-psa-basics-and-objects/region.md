---
title: "Region"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXh3KAG"
keywords: "territory, geographic area, sales territory, regional grouping, group projects by area, group resources by location, filter reports by geography, categorize projects geographically, area classification, regional reporting, business area, where projects are located"
---

# Region

> The Region object helps you classify and filter records in Klient views and reports by geographic region.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXh3KAG)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Buttons & Components](#buttons-components)
- [Field Dictionary](#fields)
- [Related Articles](#related-articles)

# Region

The Region object lets you classify projects and resources by geographic region so you can filter and report on records by region. Regions are optional: you can create as many as you like, or none at all.

The API name of this object is `Krow__Region__c`.

---

# Good to Know

- Four objects can point to a Region: Job Order, Project Resource, Klient Project and Revenue Recognition Detail. Each link is an optional lookup, so the Region field can be left blank on any of them.
- Deleting a Region does not delete the records that use it; the Region field on those Job Orders, Project Resources, Klient Projects and Revenue Recognition Details is simply cleared.
- The Region on a Revenue Recognition Detail is copied from its Klient Project when revenue recognition runs, and revenue recognition can be filtered by project Region.

---

# Data Model

The following child objects are related to this object:

| **Child Object** | **API Name** | **Relationship** |
| --- | --- | --- |
| Job Order | `Krow__Job_Order__c` | Optional Lookup, field Region (`Krow__Region2__c`) |
| Project Resource | `Krow__Project_Resources__c` | Optional Lookup, field Region (`Krow__Region__c`) |
| Klient Project | `Krow__Project__c` | Optional Lookup, field Region (`Krow__Region__c`) |
| Revenue Recognition Detail | `Krow__Revenue_Recognition_Detail__c` | Optional Lookup, field Region (`Krow__Region__c`) |

---

# Buttons & Components

**Region Record Page**
The Region record page shows the region’s details, related lists of the Project Resources and Klient Projects in that region, and an Advisory Bar in the sidebar that links to help articles about the Region object.

**Onboarding Wizard - Regions step**
Regions can be set up during onboarding in the optional Regions step of the Onboarding Wizard, where you can list and add Region records.

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Region Name | Text(80) | The name of the region, such as EMEA. Shown when picking a Region on a project or resource and in the Resource Planner and batch invoicing Region filters. Project baselines keep a copy, so renaming a region does not change older baselines. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique 18-character identifier for the region record. Set automatically and cannot be changed. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the region record; defaults to its creator. Regions are shared read-only by default, so only the owner, admins and users above the owner in the role hierarchy can edit or delete a region. |
| `IsDeleted` | Deleted | Checkbox | Ticked by Salesforce when the region is in the Recycle Bin. Not shown on page layouts. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Only present in orgs with multiple currencies enabled. Records the currency of the region record; defaults to the creating user’s currency. Klient PSA does not use a region’s currency in any calculation. |
| `CreatedDate` | Created Date | Date/Time | Date and time the region record was created. Set automatically. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the region record. Set automatically. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time a user last changed the region record. Set automatically. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the region record. Set automatically. |
| `SystemModstamp` | System Modstamp | Date/Time | Date and time the record was last changed by a user or by an automated system process. Used by Salesforce for syncing; not normally shown. |
| `LastActivityDate` | Last Activity Date | Date | The latest due date of a task or event logged against the region (activities are enabled on Region). Set automatically by Salesforce. |
| `LastViewedDate` | Last Viewed Date | Date/Time | When the current user last opened this region record. Set automatically; differs per user. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | When the current user last viewed this region or a record related to it. Set automatically; differs per user. |

---

# Related Articles

[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
