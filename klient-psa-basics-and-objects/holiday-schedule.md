---
title: "Holiday Schedule"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXdpKAG"
keywords: "holidays, company holidays, public holidays, statutory holidays, bank holidays, holiday calendar, non-working days, days off, observed holidays, holiday list"
---

# Holiday Schedule

> A Holiday Schedule is a collection of holidays observed by your company, stored as individual Holiday Date records.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXdpKAG)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Buttons & Components](#buttons-components)
- [Field Dictionary](#fields)
- [Related Articles](#related-articles)

# Holiday Schedule

A Holiday Schedule is a named collection of the holidays observed by your organization, stored as individual Holiday Date records and applied to resources' availability.

The API name of this object is `Krow__Holiday_Schedule__c`.

---

# Good to Know

- Holiday Dates belong to a Holiday Schedule (master-detail): deleting a Holiday Schedule also deletes its Holiday Dates. Organizations (through the **Default Holiday Schedule** field) and Work Schedules (through the **Holiday Schedule** field) only look up to a Holiday Schedule; if the Holiday Schedule is deleted, those fields are simply cleared.
- A resource's holidays come from the Holiday Schedule selected on their Work Schedule. Each Holiday Date reduces that resource's available hours on that day (a Holiday Date can carry Hours Worked for a partial holiday).
- Add Holiday Dates well in advance: work already planned on a day that later becomes a holiday can leave resources over-allocated on that date.
- Holiday Schedules and their Holiday Dates can also be created in the optional **Holiday Schedules & Dates** step of the Klient onboarding wizard, which offers a CSV template for loading many Holiday Dates at once.

---

# Data Model

The following objects are related to this object:

| **Related Object** | **API Name** | **Relationship** |
| --- | --- | --- |
| Holiday Dates | `Krow__Holiday_Dates__c` | Child (master-detail, through the Holiday Schedule field). Shown in the Holiday Dates related list, newest date first. Deleted together with the Holiday Schedule. |
| Organization | `Krow__Organization__c` | Child (lookup, through the Default Holiday Schedule field). Shown in the Organizations related list. Cleared if the Holiday Schedule is deleted. |
| Work Schedule | `Krow__Work_Schedule__c` | Child (lookup, through the Holiday Schedule field). Not shown as a related list on the Holiday Schedule page. Cleared if the Holiday Schedule is deleted. |

---

# Buttons & Components

**Holiday Schedule Record Page**

The Holiday Schedule record page shows the standard highlights panel and record details, the Holiday Dates related list (newest date first), the Organizations related list (Organizations that use the schedule as their Default Holiday Schedule), and a side panel with help articles about Holiday Schedules. The only record button is the standard Edit button; there are no custom buttons or actions on this object.

Work Schedules that use a Holiday Schedule are not shown as a related list on this page by default; open the Work Schedule to see which Holiday Schedule it uses.

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Holiday Schedule Name | Text(80) | The name of the holiday schedule, for example "UK Bank Holidays 2026". It is what you pick when you link a schedule to an Organization (Default Holiday Schedule) or a Work Schedule (Holiday Schedule), so say which country, region or year it covers. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique 18-character Salesforce identifier of this holiday schedule, set automatically when the record is saved. Useful for data imports and reports; it cannot be changed. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the holiday schedule. Holiday schedules are shared read-only with everyone in the org by default, so the owner (and users above them in the role hierarchy or with edit rights) is who can change or delete it. |
| `IsDeleted` | Deleted | Checkbox | Ticked by Salesforce when the holiday schedule is in the Recycle Bin. Deleting a schedule also deletes its Holiday Dates and clears it from any Organization (Default Holiday Schedule) and Work Schedule (Holiday Schedule) that used it. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Only present when multiple currencies are enabled in your org. Salesforce fills it with the creating user’s currency. A holiday schedule holds no money values, so Klient PSA does not use this field. |
| `CreatedDate` | Created Date | Date/Time | Date and time the holiday schedule was created. Set automatically by Salesforce. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the holiday schedule. Set automatically by Salesforce. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time a user last saved a change to the holiday schedule. Adding or changing its Holiday Dates does not change this value. Set automatically by Salesforce. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the holiday schedule. Set automatically by Salesforce. |
| `SystemModstamp` | System Modstamp | Date/Time | Date and time the record was last changed by a user or by an automated system process. Used mainly by integrations to detect changes. |
| `LastActivityDate` | Last Activity Date | Date | The latest due date of a task or event logged against the holiday schedule (activities are enabled on this object). Blank if none. Set automatically by Salesforce. |
| `LastViewedDate` | Last Viewed Date | Date/Time | When you last opened this holiday schedule. Specific to each user; blank if you have only seen it in a list. Set automatically by Salesforce. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | When you last opened this holiday schedule or a record linked to it (for example picked it in a lookup). Specific to each user. Set automatically by Salesforce. |

---

# Related Articles

[Holiday Dates](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=holiday-dates-object-reference&tab=helparticle)
[Organization](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=organization-object-reference&tab=helparticle)
[Work Schedule](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=work-schedule-object-reference&tab=helparticle)
