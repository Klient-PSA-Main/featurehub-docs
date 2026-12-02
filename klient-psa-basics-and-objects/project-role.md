---
title: "Project Role"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXCQKA4"
keywords: "job title, position, function, role picklist, project manager consultant developer role, resource role, task role, assign a role to a task, role-based filtering, add a new role, deactivate a role, list of roles, what role does someone have"
---

# Project Role

> Reference for the Klient PSA Project Role object (Krow__Krow_Role__c): a role with Name and Active flag, looked up by Klient Tasks and resources.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXCQKA4)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Buttons & Components](#bc)

    - [Advisory Bar](#ab)
    - [Related Lists](#rl)

- [Related Articles](#related-articles)

---

# Project Role Object - Klient PSA Basics

A Project Role represents a function or position (such as Project Manager, Consultant, or Developer) that a resource holds on a project. Roles are used on project resources, project and task assignments, tasks, rate cards, time entries and resource requests, and drive both resource planning and the bill rates used for invoicing.

---

# Description

The **Project Role** object (`Krow__Krow_Role__c`) is a lightweight configuration object that defines the set of roles available in your Klient PSA org. Each record names a single role and indicates whether it is currently active. Roles are referenced from many Klient PSA objects, most importantly Project Resources, Project Assignments, Task Assignments and Klient Tasks, and from Project Rate Card Roles and Resource Role Rates, where a role together with a rate card sets the bill rate used on time and expense projects. Roles also appear on time entries (Klient Task Time, Timesheet Detail, Timesheet Split), Resource Requests, Job Orders and Proposal Lines.

Because it is a reference object, the Project Role holds very little data of its own: a name and an active flag. Its value comes from being looked up by the records that use it.

​

## Good to know

- A Project Role is identified by its **Klient Role Name** (the record Name). This is the value users see when they pick a role on a related record.
- The **Active** checkbox marks whether a role is still in use. It is unchecked by default on new records. Deactivating a role rather than deleting it keeps the role on historical records (deleting a role clears it from the records that use it and deletes its Project Role Skills). Inactive roles cannot be selected as the Project Role of a Project Resource and are left out of the role lists in several Klient screens, but other role fields, such as the Role on a Klient Task or Project Assignment, still allow an inactive role to be picked.
- Klient Tasks reference a Project Role through their **Role** lookup field (`Krow__Role__c`), which is used for filtering and to indicate the type of resource the task is intended for.
- The object is searchable and report-enabled, so roles can be surfaced in list views, search results, and reports.
- Roles are not job titles and are not skills. Skills required for a role can be recorded as **Project Role Skills**, which belong to the role and are deleted with it.

​

## Data Model

The Project Role object is a reference object that is looked up by other Klient PSA records. The Project Role is the parent (master) of the Project Role Skill object, and is looked up by many other Klient PSA records. The following objects reference it:

| **Referencing Object** | **API Name** | **Description** |
| --- | --- | --- |
| Klient Task | `Krow__Task__c` | References a Project Role through its Role lookup field (`Krow__Role__c`) to categorize the task and support resource filtering. |
| Project Role Skill | `Krow__Project_Role_Skill__c` | Child of the Project Role (master-detail through its Project Role field, `Krow__Project_Role__c`). Lists the skills associated with the role; deleted when the role is deleted. |
| Project Resource | `Krow__Project_Resources__c` | References the resource’s default role through its Project Role field (`Krow__Project_Role__c`). Only active roles can be selected. |
| Project Assignment | `Krow__Project_Assignment__c` | References the role the resource holds on the project through its Role field (`Krow__Role__c`). |
| Task Assignment | `Krow__Task_Assignment__c` | References the role used for the task assignment through its Role field (`Krow__Role__c`). |
| Project Rate Card Role | `Krow__Krow_Rate_Card_Role__c` | References the role through its Role field (`Krow__Role__c`) to set the bill rate for that role on a rate card. |
| Resource Role Rate | `Krow__Resource_Role_Rate__c` | References the role through its Role field (`Krow__Role__c`) to set a rate for a resource in that role. |
| Klient Task Time | `Krow__Task_Time__c` | References the role under which the time was logged through its Project Role field (`Krow__Project_Role__c`). |
| Timesheet Detail | `Krow__Timesheet_Detail__c` | References the role for the timesheet line through its Project Role field (`Krow__Project_Role__c`). |
| Timesheet Split | `Krow__Timesheet_Split__c` | References the role for the timesheet split through its Project Role field (`Krow__Project_Role__c`). |
| Resource Request | `Krow__Resource_Request__c` | References the role being requested through its Project Role field (`Krow__Project_Role__c`). |
| Job Order | `Krow__Job_Order__c` | References the role for the job order through its Project Role field (`Krow__Project_Role__c`). |
| Proposal Line | `Krow__Proposal_Line__c` | References the role quoted on the proposal line through its Role field (`Krow__Role__c`). |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Krow_Role__c | ***Project Role*** | ***a1Z*** | ***9*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Klient Role Name | Text(80) | The name of the role, for example Project Manager or Senior Consultant. It is what people see when they pick a role on a Project Resource, assignment, rate card, time entry or resource request. Keep names unique: role searches match on the name. |
| `Krow__Active__c` | Active | Checkbox | Controls whether the role can be picked. Only active roles are offered in the Project Role lookup on Project Resources, the project, task and resource planners, a project’s rate card role list, Mass Timesheet Approvals and the role choice when logging time. Unticking hides the role there but does not change records already using it. Unchecked by default for roles created manually, so tick it; roles loaded by the onboarding CSV upload are ticked.<br>⚙ **Setting: controls whether the role is offered in role pickers, planners and time entry** |
| **Localization** |  |  |  |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Standard Salesforce field. It appears only in multi-currency orgs and holds the record’s currency. Project Role has no money fields, so Klient PSA does not use it here. Bill rates for a role are set on the rate card, not on the role. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique identifier for the Project Role record, set automatically. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the record. Project Roles are shared as public read-only, so everyone can see and pick every role whoever owns it. The owner (and users above them in the role hierarchy or with edit rights) can change it. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. Set automatically. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. Set automatically. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed this record. Set automatically. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last changed, by a user or by an automated process. Set automatically. |

​

## Buttons & Components

The Project Role record page has no custom buttons; only the standard Edit and Chatter actions are available.

### Advisory Bar

The **Advisory Bar** in the Project Role record page sidebar opens on the Help Articles tab and links to the Project Roles help article. It also gives access to Klient Advisory and Release Notes.

### Related Lists

The Project Role record page shows the Project Resources, Project Rate Card Roles and Project Assignments that use the role.

---

# Related Articles

[Project Rate Card Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-rate-card-role-object-reference&tab=helparticle)
[Project Assignment](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-assignment-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Task Assignment](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=task-assignment-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Timesheet Detail](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-detail-object-reference&tab=helparticle)
