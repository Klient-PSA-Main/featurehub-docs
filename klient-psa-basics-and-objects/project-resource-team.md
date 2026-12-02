---
title: "Project Resource Team"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXQvKAO"
keywords: "team membership, add a resource to a team, assign someone to a team, put a person on a team, resource groups, multiple teams, which teams is a resource on, primary team, main team, team roster, junction linking resource and team, staffing groups"
---

# Project Resource Team

> Junction object linking a Project Resource to a Team, supporting multi-team membership with a Primary flag and derived team context fields.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXQvKAO)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)

- [Related Articles](#related-articles)

---

# Project Resource Team

The Project Resource Team object associates a Project Resource with a Team, allowing a single resource to belong to one or several teams within Klient PSA.

---

# Description

The **Project Resource Team** object (`Krow__Project_Resource_Team__c`) is a junction object that links a **Project Resource** (`Krow__Project_Resources__c`) to a **Team** (`Krow__Team__c`). Each record represents one resource's membership in one team, so a resource can be a member of multiple teams and a team can include multiple resources.

Records are identified by an auto-number Name in the format `RT-{00000000}`. The **Primary** flag designates a resource's main team. When a membership is marked Primary, Klient PSA automatically copies that team into the **Primary Team** field on the Project Resource and unticks Primary on the resource's other memberships.

​

## Good to know

- A **Project Resource** can be a member of several **Teams**; each membership is stored as a separate Project Resource Team record.
- The **Primary** checkbox identifies the resource's main team among its memberships.
- A resource cannot be added to the same team twice. Saving a duplicate shows the error "<Resource> is already part of the <Team> team."
- Memberships stay in step with the **Primary Team** field on the Project Resource. Setting or changing a resource's Primary Team creates (or marks as Primary) the matching Project Resource Team record. Marking a membership Primary updates the resource's Primary Team. Unticking Primary, or deleting the Primary membership, clears it.
- When a **Team** or a **Project Resource** is deleted with the Klient PSA **Delete** button in Salesforce Classic, its Project Resource Team records are deleted along with it. If it is deleted any other way, the **Team** or **Project Resource** field is simply cleared, leaving an empty membership record.

​

## Data Model

The Project Resource Team object is a junction between Project Resource and Team. Below are the objects it relates to:

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Project Resource | `Krow__Project_Resources__c` | The resource whose team membership this record represents. Referenced through the Project Resource lookup. |
| Team | `Krow__Team__c` | The team the resource belongs to. Referenced through the Team lookup. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Project_Resource_Team__c | ***Project Resource Team*** | ***a*** | ***10*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Project Resource Team Name | Auto Number (RT-{00000000}) | The auto-generated reference for this team membership, in the format RT-00000001. It cannot be edited and does not name the resource or team; see the Project Resource and Team fields for that. |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The resource who is a member of the team. A resource can belong to several teams (one record per team) but cannot be added to the same team twice. Records are also created automatically when you set a resource’s Primary Team. |
| `Krow__Team__c` | Team | Lookup(Team) | The team the resource belongs to. Klient PSA uses membership when you filter or assign by team, and picks the team’s Team Lead as task assignment owner only if the Team Lead is a member of that team. |
| `Krow__Primary__c` | Primary | Checkbox | Marks this team as the resource’s main team, kept in step with Primary Team on the Project Resource. Ticking it sets the resource’s Primary Team to this team and unticks the resource’s other memberships; unticking it, or deleting the ticked membership, clears Primary Team. Changing Primary Team on the resource ticks the matching membership (creating it if needed) and unticks the rest. Defaults to unticked.<br>⚙ **Setting: Kept in sync with Primary Team on the Project Resource** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Globally unique record identifier. |
| `OwnerId` | Owner ID | Lookup(User,Group) | User or queue that owns this record. The object’s default sharing is Read, so everyone can see memberships and the owner (and those above them) can edit them. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The record currency in a multi-currency org. Not used by Klient PSA on this object, which holds no amounts. |
| `CreatedById` | Created By ID | Lookup(User) | User who created this record. For memberships created automatically from a resource’s Primary Team, this is the user who saved the resource. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last changed, by a user or by Klient PSA automation (for example Primary being unticked when another team becomes primary). |

​

---

# Related Articles

[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Team](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=team-object-reference&tab=helparticle)
