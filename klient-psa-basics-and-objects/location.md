---
title: "Location"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXU9KAO"
keywords: "office, site, workplace, branch, where a resource is based, physical location, add a location, office list, onboarding wizard locations, work site, place of work"
---

# Location

> Reference for the Klient PSA Location object (Krow__Location__c): a lightweight reference record storing a location name, created via the Onboarding Wizard.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXU9KAO)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Buttons & Components](#bc)

    - [Location Record Page](#lrp)
    - [Onboarding Wizard - Locations (optional)](#owl)

- [Related Articles](#related-articles)

---

# Location - Klient PSA Basics

A Location is a simple reference record that identifies a physical place or office where your organization operates. Locations are optional, are typically set up during onboarding, and can be linked to Project Resources, Klient Projects and Job Orders for reporting and filtering.

---

# Description

The **Location** object (`Krow__Location__c`) is a lightweight reference object used to capture the physical locations or offices relevant to your Klient PSA implementation. Each Location record stores a single descriptive name and can be selected on Project Resources, Klient Projects and Job Orders to show where a resource or project is based.

Locations are commonly created through the Klient PSA **Onboarding Wizard**, where administrators enter the list of locations their organization uses. Because the object holds only a name, it is intended as a configuration/reference list rather than a transactional object.

​

## Good to know

- The **Location** object stores only a single meaningful field — the **Location Name**. There are no custom configuration fields on the object.
- Locations are typically created and maintained from the **Onboarding Wizard** (the **Locations (optional)** step), where multiple locations can be entered, edited, and removed at once. The step is optional: you can have as many locations as you like, or none at all.
- The object's organization-wide sharing default is **Public Read Only**, so all users can view Location records while edit access is controlled by permissions.
- **Field History Tracking**, **Activities**, and **Reports** are enabled on the object, while Chatter Feeds are disabled.
- Locations are reference data: they are intended to be selected or referenced from other records rather than carrying transactional information of their own.
- **Resource Planner filter:** the **Location(s)** filter on the Resource Planner narrows the planner to the active Project Resources based at the Locations you pick.
- **Sage Intacct:** if your org syncs Klient Projects to Sage Intacct, the name of the Location on the project is sent as the project's Intacct location, in place of the default company ID. Make sure the Location name matches the location ID in Intacct.

​

## Data Model

The Location object is a reference object. It has no fields that point to other objects, but Project Resources, Klient Projects and Job Orders can each be linked to a Location through their Location lookup field.

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Project Resource | `Krow__Project_Resources__c` | Lookup (field: **Location**, `Krow__Location__c`; related list: **Project Resources**). Shows where a resource is based and is used by the Resource Planner **Location(s)** filter. If the Location is deleted, the field is cleared. |
| Klient Project | `Krow__Project__c` | Lookup (field: **Location**, `Krow__Location__c`; related list: **Klient Projects**). Shows where a project is delivered. If the Location is deleted, the field is cleared. |
| Job Order | `Krow__Job_Order__c` | Lookup (field: **Location**, `Krow__Location2__c`; related list: **Job Orders**). If the Location is deleted, the field is cleared. |
| Application | `Krow__Application__c` | Not a relationship: the **Location** formula field on an Application shows the Location name of the Application's Project Resource. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Location__c | ***Location*** | ***a1a*** | ***9*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Location Name | Text(80) | Name of the office or site (e.g. "London"), searched by the planner Location filters. Keep names unique and exact: the resource CSV import matches Locations by name, and the Sage Intacct sync sends it as the project’s location ID. |
| `CurrencyIsoCode` | Location Currency | Picklist | Standard Salesforce currency field, present only when multi-currency is enabled in your org. Defaults to the creating user’s currency. Location has no amount fields, so Klient PSA does not use this value for any calculation. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique identifier for the Location record, set automatically. Use it when importing Projects or Resources with a data loader to fill their Location lookup. |
| `OwnerId` | Owner ID | Lookup(User,Group) | User or queue that owns the Location. Locations are Public Read Only by default, so everyone can see and use them, but only the owner (and users above them or with edit-all access) can edit them. Not used by any other Klient PSA logic. |
| `CreatedById` | Created By ID | Lookup(User) | User who created the Location. Set automatically by Salesforce. |
| `CreatedDate` | Created Date | Date/Time | Date and time the Location was created. Set automatically by Salesforce. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last changed the Location. Set automatically by Salesforce. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time the Location was last changed, whether by a user, automation or an integration. Set automatically by Salesforce. |
| `LastActivityDate` | Last Activity Date | Date | Latest task due date or event date logged against the Location. Blank unless someone logs activities on Locations; Klient PSA does not use it. |

​

## Buttons & Components

The Location object has no custom buttons, links or quick actions; only the standard **Edit** action appears on the record.

### Location Record Page

The Lightning record page for Location shows the record highlights and details, the **Project Resources** and **Klient Projects** related lists, and the **Klient Advisory Bar** in the side panel, which opens on help articles for the Location object.

### Onboarding Wizard - Locations (optional)

The Locations step of the **Onboarding Wizard** lists existing Locations in an editable table. Use **Create new** to add a row and the delete icon to remove one. **Save** stores your changes; **Save & Next** stores them and moves to the next step; **Previous** returns to the Regions step. The Klient Advisory Bar can be shown or hidden beside the table.

​

---

# Related Articles

[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
