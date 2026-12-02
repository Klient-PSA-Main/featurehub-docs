---
title: "Team"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXPJKA4"
keywords: "a group of resources, assign a team to a project, team lead as default task owner, project resource team membership, staff resources collectively, team object fields, named group of resources, add members to a team"
---

# Team

> A Team groups Project Resources together for collective assignment to project work, with an optional Team Lead acting as the default task owner.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXPJKA4)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Buttons & Components](#buttons-components)

    - [Team Record Page](#team-record-page)
    - [Delete](#delete)

- [Related Articles](#related-articles)

---

# Team Object - Klient PSA Basics

A Team groups Project Resources together so they can be assigned to project work as a single unit, with an optional Team Lead acting as the default task owner.

---

# Description

The **Team** object (`Krow__Team__c`) represents a named group of Project Resources in Klient PSA. Teams make it easier to organize resources and assign them to project work collectively rather than one at a time.

Each Team can designate a **Team Lead**. When the whole Team is assigned to a task from the project workspace and the task has no **Task Assignment Owner** yet, the Team Lead becomes the task’s Task Assignment Owner (and the task owner, if the Team Lead is linked to a user). This only happens when the Team Lead is also a member of the Team, is an active Project Resource, and any linked user is active. Membership is defined through the **Project Resource Team** junction object, which links individual Project Resources to the Team.

​

## Good to know

- A Team is made up of one or several **Project Resources**, linked through the **Project Resource Team** junction object.
- The **Team Lead** becomes the task’s **Task Assignment Owner** when the whole Team is assigned to a task from the project workspace, provided the task has no Task Assignment Owner yet, the Team Lead is also a member of the Team, and the Team Lead (and its user, if any) is active.
- The Team Lead is a lookup to a **Project Resource**, so the lead must already exist as a Project Resource record.
- Teams can be assigned to project work as a single unit, which speeds up resourcing compared to assigning resources individually.
- A Project Resource can be added to the same Team only once. Adding them again shows the error "<Resource> is already part of the <Team> team."
- When a membership is marked **Primary**, that Team is copied to the Project Resource’s **Primary Team** field, and any other membership of that resource is un-marked as Primary. A resource has only one primary Team.
- Reporting is not enabled on the Team object, so Teams cannot be used as the primary object of a custom report type out of the box.

​

## Data Model

The Team object groups Project Resources for collective assignment. Below are its related objects:

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Project Resource Team | `Krow__Project_Resource_Team__c` | Child (Lookup via the Team field). Junction object linking individual Project Resources to a Team to define its membership; shown on the Team under the Team Members tab. |
| Project Resource | `Krow__Project_Resources__c` | Child (Lookup via the Primary Team field). Each Project Resource can point to one Team as its Primary Team; filled automatically when a membership is marked Primary. |
| Project Resource | `Krow__Project_Resources__c` | Parent (Lookup via the Team Lead field). Shown on the Project Resource as the Teams related list. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Team__c | ***Team*** | ***a1a*** | ***8*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Team Name | Text(80) | The name of the Team, as entered. This is the name you search for when assigning a whole Team to a task and when filtering the Resource Planner or Task Planner by Team. |
| `Krow__Team_Lead__c` | Team Lead | Lookup(Project Resources) | The Project Resource who leads this Team. When the whole Team is assigned to a task in the project workspace and the task has no Task Assignment Owner yet, the Team Lead becomes the Task Assignment Owner (and the task owner, if linked to a user). This only happens when the Team Lead is also a member of the Team, is active, and any linked user is active. Resource Planner and Task Planner Team filters always include the Team Lead.<br>⚙ **Setting: Sets the default task owner when the whole Team is assigned to a task** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | Lookup() | Globally unique record identifier. |
| `OwnerId` | Owner ID | Lookup(User,Group) | User or queue that currently owns this Team record. Teams are readable by all users; the owner (and users above them in the role hierarchy) can edit it. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of this record. Only present in orgs with multiple currencies enabled. Teams hold no amounts, so this has no effect in Klient PSA. |
| `CreatedById` | Created By ID | Lookup(User) | User who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When a user or automation last modified this record. |

​

## Buttons & Components

### Team Record Page

The Team record page shows the Team’s highlights at the top, a **Team Members** tab listing the Team’s Project Resource Team records (members), and a sidebar with a **Details** tab (Team Name, Team Lead and system information) and a **Klient Advisor** tab with help content for the Team object.

### Delete

In Salesforce Classic, deleting a Team also deletes all of its Project Resource Team (membership) records, then returns you to the Teams list. In Lightning Experience the standard Delete is used: the Team is deleted and its membership records remain with the Team field left blank.

​

---

# Related Articles

[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Project Resource Team](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-team-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
