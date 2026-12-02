---
title: "Skill & Certification"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXnVKAW"
keywords: "staff resources by skill, resource capabilities and certifications, proficiency rating, skill object in klient, plan by skill, resource skills fields, onboarding wizard skills import, search resources by skill, project role skill and task skill, competency based staffing, inactive resource skills, deactivated resource skill, Project Resource Skill inactive"
---

# Skill & Certification

> The Skill & Certification object identifies the skills and certifications of your team members so you can plan resources more efficiently.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXnVKAW)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [Buttons & Components](#buttons-components)
- [Related Articles](#related-articles)

# Skill & Certification

The Skill & Certification object is the list of all skills and certifications available in your organisation, such as a technical skill, a software, a language or a certification. Each skill is assigned to a team member, with an optional proficiency rating, through a Project Resource Skill record, so you can find and staff the right people by capability. The Skill & Certification record itself holds only the skill name; it holds no proficiency and no link to a resource.

The API name of this object is `Krow__Resource_Skills__c`.

---

# Good to Know

- It is the parent of 3 related child objects: Project Resource Skill, Project Role Skill, Task Skill. Each links to the skill through a lookup, so deleting a skill clears that link on the child records rather than deleting them.
- Deactivating a Project Resource does not delete or hide their Project Resource Skill records. The links stay in place, so the **Project Resource Skills** list on a Skill & Certification record still shows resources that are no longer active. To take an inactive resource off a skill’s list, delete their Project Resource Skill records. If the person is reactivated later, their skills must be added again.
- Skills & Certifications must be created before they can be used to staff or filter resources. Administrators and resource managers build them (as Skill & Certification records) most easily via the **Onboarding Wizard → Skills/Certifications** step (an optional step), which also supports bulk import from a CSV file.
- **Create Proficiency Ratings first.** Proficiency Ratings define the proficiency levels a skill can use, and must exist before skills can be assigned to resources with a proficiency. The proficiency is optional on the assignment.
- Only after skills are assigned to resources can they be used to search for and staff resources by capability in the **Resource Planner** and **Resource Requests**.

---

# Data Model

The following child objects link to this object through a lookup field (**Project Skill** on Project Resource Skill, **Skill & Certification** on Project Role Skill and Task Skill). Skill & Certification has no lookup fields of its own.

| **Child Object** | **API Name** |
| --- | --- |
| Project Resource Skill | `Krow__Project_Resource_Skill__c` |
| Project Role Skill | `Krow__Project_Role_Skill__c` |
| Task Skill | `Krow__Task_Skill__c` |

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Skill & Certification Name | Text(80) | The skill or certification name. People search and filter by it in the Resource Planner and Resource Request Planner. Renaming it updates it everywhere; deleting it clears it from linked resources, roles and tasks. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique 18-character ID that Salesforce assigns to the record. It cannot be changed. Use it to refer to a specific skill in reports, data loads and integrations. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the skill; by default its creator. Skills are Public Read Only, so everyone can see and use every skill; the owner mainly decides who can edit or delete it. |
| `IsDeleted` | Deleted | Checkbox | Salesforce ticks this when the record has been deleted and moved to the Recycle Bin. You normally only see it in data exports or API queries. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The record’s currency. This field only exists in orgs with multiple currencies turned on. Skills have no amounts, so Klient PSA does not use this field. |
| `CreatedDate` | Created Date | Date/Time | The date and time the record was created. Salesforce sets it automatically. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the record. Salesforce sets it automatically. |
| `LastModifiedDate` | Last Modified Date | Date/Time | The date and time a user or process last changed the record. Salesforce sets it automatically. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the record. Salesforce sets it automatically. |
| `SystemModstamp` | System Modstamp | Date/Time | The date and time a user or an automated system process last changed the record. Salesforce sets it automatically. Integrations use it to find changed records. |
| `LastViewedDate` | Last Viewed Date | Date/Time | The date and time the current user last opened this record. It is blank if they have never opened it. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | The date and time the current user last viewed this record or another record related to it. |

---

# Buttons & Components

**Advisory Bar**

The Skill & Certification record page shows the Klient Advisory Bar, which opens help articles and videos about skills and certifications without leaving the page. The same bar appears on the Skills/Certifications step of the Onboarding Wizard. The record page otherwise uses the standard Salesforce actions (such as Edit); Klient PSA adds no custom buttons to this object.

---

# Related Articles

[Project Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-roles-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Proficiency Rating](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=proficiency-ratings-object-reference&tab=helparticle)
