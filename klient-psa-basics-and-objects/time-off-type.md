---
title: "Time Off Type"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXXNKA4"
keywords: "categories of time off, vacation sick leave type, include in utilization checkbox, classify an absence, time off type configuration, does pto count in utilization, set up leave types, statutory holiday type, per type utilization setting"
---

# Time Off Type

> Configuration object that classifies time-off categories and controls whether each type is counted in resource utilization.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXXNKA4)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Buttons & Components](#buttons-components)
  - [Validation Rules](#validation-rules)

- [Related Articles](#related-articles)

---

# Time Off Type - Klient PSA Basics

A Time Off Type defines a category of time-off (such as Vacation, Sick Leave, or Holiday) and controls whether records of that type are factored into resource utilization.

---

# Description

The **Time Off Type** object (`Krow__Time_Off_Type__c`) is a configuration object used to classify the different kinds of time-off your resources can take. Each Time Off Type carries a single setting that determines whether time-off records of that type are included in the resource utilization calculation.

This object lets administrators decide, per type, whether a given category of absence is counted in the Time-off Hours of a resource's utilization records.

​

## Good to know

- The **Include in Utilization** checkbox is the core setting on this object. When checked, time-off records of this type are included in resource utilization calculations.
- The **Include in Utilization** field defaults to checked (true) on new Time Off Type records.
- Time Off Type is a lightweight configuration object: it is searchable and supports sharing, but does not enable Activities, Feeds, History tracking, or Reports.
- The **Time Off Type Name** must exactly match a value of the **Type** picklist on Time Off records (out of the box: Vacation and Sick). Klient PSA links a Time Off record to its Time Off Type by this name, not by a lookup, so a name such as Sick Leave or Statutory Holiday has no effect unless the same value exists in the Type picklist.
- If no Time Off Type records exist at all, every approved time-off record is counted in utilization, whatever its type. As soon as one Time Off Type exists, only types with **Include in Utilization** checked are counted, and time off whose type has no matching Time Off Type record is left out.
- Only approved time-off records are counted in the **Time-off Hours** of the resource's Resource Utilization records.
- Changing **Include in Utilization** does not update existing utilization records straight away; it takes effect the next time utilization is recalculated for the resource.
- Time Off Types can also be created, edited and deleted from the **Time Off Types** step of the Klient PSA onboarding wizard.

​

## Data Model

The Time Off Type object is a standalone configuration object. It has no custom child objects.

Time Off Type is not connected to other objects by a lookup. Instead, it is matched by name to the **Type** picklist on Time Off (`Krow__Time_Off__c`). The **Time Off Type** field on Timesheet Split (`Krow__Timesheet_Split__c`) is a text formula showing that same picklist value.

| **Child Object** | **API Name** | **Description** |
| --- | --- | --- |
| No child objects are defined for this object. |  |  |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Time_Off_Type__c | ***Time Off Type*** | ***a1a*** | ***8*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Time Off Type Name | Text | The name of the time off type (for example, Vacation or Sick). Time Off records link to their Time Off Type by name, not a lookup: the Type on a Time Off record must match this name exactly, or Include in Utilization is not applied to it. |
| `Krow__Include_In_Utilization__c` | Include in Utilization | Checkbox | Controls whether time off of this type counts in resource utilization. When ticked, hours of Time Off records whose Type matches the Time Off Type Name are added to Time-off Hours on Resource Utilization and Project Assignment Utilization, and so count toward Billable Utilization Including PTO. Defaults to ticked. If no Time Off Type records exist, all time off counts. A change applies at the next utilization recalculation.<br>⚙ **Setting: controls which Time Off hours count in utilization (matched by Time Off Type Name)** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Unique Salesforce identifier for this record, set automatically. |
| `OwnerId` | Owner ID | Lookup(User,Group) | User or queue who owns this record. Time Off Types are visible to all users (org-wide default Read Only); the owner and admins can edit them. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The record’s currency, present only in multi-currency orgs. It has no effect on Time Off Types, which hold no amounts. |
| `CreatedById` | Created By ID | Lookup(User) | User who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last changed, whether by a user or by the onboarding wizard. |

​

## Buttons & Components

This object uses the standard Salesforce record actions (New, Edit, Clone, Delete, View); there are no custom buttons or quick actions.

The Time Off Type record page includes the Klient PSA help sidebar (Advisory Bar), which links to this article and related guidance.

Time Off Types can also be managed in bulk from the **Time Off Types** step of the onboarding wizard: add a row with **Create new**, set the name and **Include in Utilization**, delete rows, and click **Save & Next**.

​

## Validation Rules

No active validation rules are defined on this object.

---

# Related Articles

[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Time Off](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=time-off-object-reference&tab=helparticle)
