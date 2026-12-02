---
title: "Proficiency Rating"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXM5KAO"
keywords: "skill level, competency level, expertise level, beginner intermediate expert, how skilled is a resource, skill scale, rate a skill, proficiency percentage, skill rating levels, define skill levels"
---

# Proficiency Rating

> Reference for the Proficiency Rating object (Krow__Proficiency_Rating__c): named skill-proficiency levels stored as percentage values.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXM5KAO)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Buttons & Components](#buttons-components)

    - [Proficiency Rating Record Page](#proficiency-rating-record-page)
    - [Setup Wizard: Proficiency Ratings](#setup-wizard-proficiency-ratings)
    - [Proficiency Ratings Tab](#proficiency-ratings-tab)

- [Related Articles](#related-articles)

---

# Proficiency Rating Object - Klient PSA

The Proficiency Rating object stores the named levels used to express how skilled a resource is at a given skill, each expressed as a percentage value.

---

# Description

The **Proficiency Rating** object (`Krow__Proficiency_Rating__c`) represents a reusable rating level used to qualify a resource's competency on a skill. Each Proficiency Rating record carries a name (for example "Beginner", "Intermediate" or "Master") and a percentage value that quantifies that level. The Klient PSA setup wizard suggests five starting levels: Interested (0%), Beginner (25%), Intermediate (50%), Advanced (75%) and Master (100%). These records act as a shared reference list so that skill ratings across resources stay consistent.

The object is a simple configuration object: it is publicly visible, searchable, and supports the Bulk API, with a Read sharing model. It is used by **Project Resource Skill** records (the skills and certifications assigned to each Project Resource) to record how proficient that resource is at each skill. The rating's percentage is also used by the Resource Planner skill filter and by Compare Resources.

​

## Good to know

- Each Proficiency Rating is identified by its **Proficiency Rating Name** (the standard Name field) and a single **Proficiency Rating** percentage value.
- The **Proficiency Rating** percentage is stored with a precision of 18 and a scale of 2, so values can include up to two decimal places.
- Proficiency Ratings are intended as a **shared reference list**: define the set of levels once, then reuse them consistently when rating resources on skills.
- The object has a **Read** sharing model and is set to **Public** visibility, making the rating levels available across the org.
- The compact layout surfaces the **Proficiency Rating Name** and **Proficiency Rating** percentage, the two fields that define a rating.
- Deleting a Proficiency Rating does not delete the Project Resource Skills that use it; the **Proficiency Rating** field on those skills is simply cleared, and they then count as 0%.
- In the Resource Planner, you can filter resources by skill and by proficiency (less than, greater than, or between two percentages). When a resource holds the same skill more than once, their highest rating is used, and a skill with no rating counts as 0%. For example, with Beginner 25% and Advanced 75%, a resource who holds Java at both levels matches "Java greater than 50" and does not match "Java less than 40".
- Proficiency Ratings are an optional step of the Klient PSA setup wizard. You only need them if you have created Skills & Certifications and want to assign them to Project Resources.

​

## Data Model

The Proficiency Rating object is a reference object. Project Resource Skill records point to it to record how proficient a resource is at a skill. Proficiency Rating has no lookup fields of its own, and no other object looks up to it.

| **Child Object** | **API Name** | **Description** |
| --- | --- | --- |
| Project Resource Skill | Krow__Project_Resource_Skill__c | Lookup. Each Project Resource Skill can reference one Proficiency Rating through its **Proficiency Rating** field (`Krow__Proficiency_Rating__c`). The related list on the Proficiency Rating record is labelled **Project Resource Skills**. If the rating is deleted, the field on the skill is cleared. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Proficiency_Rating__c | ***Proficiency Rating*** | ***a3p*** | ***8*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Proficiency Rating Name | Text(80) | The level’s name, for example Beginner or Expert. Users pick it when they rate a resource’s skill or certification, and it shows next to that skill in the resource planners and on Compare Resources. |
| `Krow__Proficiency_Rating__c` | Proficiency Rating | Percent | How strong this level is, from 0% (no experience) to 100% (expert). The planners rank a resource’s skills by it, draw it as a bar out of 100 and use it in the skill filter. Enter 25 for 25%. A skill with no rating counts as 0%. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique identifier Salesforce gives this record when it is created. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns this record. Every user can see and pick any rating (org-wide Read Only); only the owner, or users with edit rights over the owner’s records, can change it. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The record’s currency. It appears only in orgs with multiple currencies turned on. Proficiency Ratings hold no money values, so it has no effect here. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. Salesforce sets it automatically. |
| `CreatedDate` | Created Date | Date/Time | The date and time this record was created. Salesforce sets it automatically. |
| `LastModifiedDate` | Last Modified Date | Date/Time | The date and time this record last changed, whether a user or an automated process made the change. Salesforce sets it automatically. |

​

## Buttons & Components

There are no custom buttons, links or quick actions on this object; use the standard **New**, **Edit**, **Clone** and **Delete** actions.

### Proficiency Rating Record Page

The Proficiency Rating record page shows the highlights panel, a **Details** tab with the record fields, the **Project Resource Skills** related list (the skill and Project Resource using this rating), and the Klient help panel, which links to this article.

### Setup Wizard: Proficiency Ratings

The Klient PSA setup wizard includes an optional **Proficiency Ratings** step. It lists your existing ratings, or suggests five starting levels (Interested 0%, Beginner 25%, Intermediate 50%, Advanced 75%, Master 100%) if none exist yet. You can rename levels, change their percentage, add or delete rows, and save them all at once.

### Proficiency Ratings Tab

Proficiency Ratings have their own tab, included in the Klient PSA apps. The **All** list view shows each rating's name and percentage.

​

---

# Related Articles

[Skill & Certification](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=skill-certifications-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
