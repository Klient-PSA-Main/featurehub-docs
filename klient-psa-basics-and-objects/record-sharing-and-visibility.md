---
title: "Record Sharing and Visibility"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxprCAC"
keywords: "who can see records, organization wide defaults klient, private public read write access, record ownership, control record visibility, sharing settings for klient objects, cant see a record, grant access using hierarchies, external access community users, transfer record owner"
---

# Record Sharing and Visibility

> Learn more about the various settings and configurations that impact users' visibility of records in Klient.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxprCAC)*

---

##### Table Of Contents

- [Prerequisites](#BdZACADpVRW)

  - [Required Version](#BdZACAAadTe)
  - [User Permissions](#BdZACAl6Per)

- [Record Ownership](#BdZACAMeMtC)
- [Organization-wide Default Sharing Settings](#BdZACALQ7ol)
- [Access to Private Records](#BdZACALv87S)

  - [Related Records](#BdZACAvhcD0)
  - [Project Contributors](#BdZACAaE4qn)
  - [Global Projects](#BdZACAK6db1)
  - [Klient Tasks](#BdZACAnKFgD)
  - [Timesheets](#BdZACA5sn4Q)
  - [Expenses](#BdZACAExFBP)
  - [Time Off](#BdZACAdVvjR)

- [Additional Information](#BdZACATLXOO)

---

# Record Sharing and Visibility

Klient PSA relies on Salesforce functionalities to control who can see what. In a nutshell, a record’s visibility is driven by its ownership, paired with Organization-wide default sharing settings.

# Prerequisites

## Required Version

The concepts described in this article are available on all Klient versions.

## User Permissions

To edit your organization’s sharing and visibility settings, you need a **System Administrator** user profile.

# Record Ownership

Every object in Salesforce has an **Owner**, either directly or indirectly. The owner of a record always has access to that record. Typically, the user who creates a record is set as its owner by default. You can transfer ownership of a record to a different user by clicking the **change owner** icon next to the Owner field :

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSzH&d=%2Fa%2F4z000000Lv37%2FYTggNYsDGOjK9PgET.ugYLPJ22JH9rDXfcFQ0g45Vtk&asPdf=false)

> **Note:** Depending on your organization settings, the Owner field may not be visible on all object page layouts. A system administrator can follow the instructions in [this help article](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout) to add the Owner field to the desired page layout.

#
Organization-wide Default Sharing Settings

The **Organization-wide default sharing settings** let you specify the access level for each object in your Salesforce org:

- **Private:** Only the record owner can see it.
- **Public Read Only:** All records of this object can be viewed, but not edited, by any user.
- **Public Read/Write:** Users can view and edit all records of this object.

When you initially install Klient, the Organization-wide default sharing settings of the objects making up your Klient PSA solution are configured with our recommended settings. Read our [Recommended Organization-wide default sharing settings](https://krowsoftware.my.site.com/customer/s/article/Recommended-Organization-Wide-Default-Sharing-Settings) help article to view our recommendations.

To review and edit your organization’s sharing settings:

1. Go to **Setup > Sharing Settings**.
2. Under **Organization-Wide Defaults**, click **Edit**.
3. Review the settings for the desired objects:

  - The settings under **Default Internal Access** apply to users within your organization.
  - The settings under **Default External Access** apply to external users who do not belong to your organization. These are typically customer users who log into a site that you have created for them using Salesforce Experience Builder, such as a Community.
  - If **Grant Access Using Hierarchies** is checked, any user above the record owner in the role hierarchy automatically has access to the record. For additional information, read [Controlling Access Using Hierarchies](https://help.salesforce.com/s/articleView?id=sf.security_controlling_access_using_hierarchies.htm&type=5) on the Salesforce help site.

4. Click **Save** to confirm any changes made.

For additional information on Organization-wide default sharing settings, read the Salesforce help resources listed in the [Additional Information](#AdditionalInformation) section below.

# Access to Private Records

> **Note: **This section focuses on **Klient Project** records access. However, most of the concepts discussed below apply to any object whose Organization-wide default sharing setting is set to **Private**.

​

Klient recommends that **Klient Projects** be set to Private. This means that only the Project Owner can see and modify a Klient Project record. There are a few exceptions:

- Users with a **System Administrator** profile have a special permission to **View All Data** and can see every record within your environment.
- Users assigned the **Klient Admin** Permission Set Group have permission to*** *View All Klient Projects** through some of the managed permission sets making up the Group.

  - For detailed information on the access given to each Klient object by Klient Permission Sets, review our [Permission Sets Grid](https://docs.google.com/spreadsheets/d/1yRzooSVdZhCJ4UvJ1z_KqEvRSyhFB6cW/edit#gid=113283850). Look for columns containing **View All (V)** and **Modify All (M)** to understand who could have the ability to view or edit any record of a particular object.

- If you are using **Salesforce role hierarchy**, any user above the record owner in the role hierarchy automatically gains access to the record if **Grant Access Using Hierarchies** is checked for that object type, as explained above.

  - Note that Klient does not come with any pre-configured role hierarchy out-of-the-box.

You can verify who has access to a Klient Project record, and whether this access is read-only or read/write, by clicking the **Sharing **button on the record and selecting **Edit** in the popup window. If the sharing button is not available, a system administrator may add it to the page layout.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSzM&d=%2Fa%2F4z000000Lv3C%2FyDsxgjJucOdtmMSD.ALJpMlP5QyLiLeu.PDL8ARQb.Y&asPdf=false)

​

It is important to understand the distinction between **record access**, **object access** and **field access**, and the effects they have on each other:

- **Object access:** Determines whether the user may be allowed to access *any record* of the object.

  - For example, if a user is NOT granted access to the Invoice object, they would not be able to view any invoice record on the platform, even if they are assigned as record owner.

- **Record access:** Determines whether the user can access *a specific record* created in your environment.

  - For example, even if a user is granted read/write access to Klient Project objects, they still need to be assigned to a specific Klient Project record in order to view or edit it.

- **Field access:** Determines which *fields* within a given object the user is able to access.

  - For example, a user assigned to the **Klient_User_No_Currency** Permission Set Group with ownership of a specific Klient Project would still not be able to view or edit any of the record’s currency fields such as Budgeted Cost and Invoiced Amount.

For additional information, read [Viewing which users have access to a specific record](https://help.salesforce.com/s/articleView?id=sf.viewing_which_users_have_access_lex.htm&type=5) on the Salesforce help site.

## Related Records

A Klient Project has many related objects which can be grouped into two categories: those with a master-detail relationship to the project, and those that are simply related to it.

Records of an object with a **master-detail relationship** cannot exist on their own. They do not have a direct record owner; instead, they inherit the visibility settings of their parent record. Anyone with access to a given record will have the same access to records from objects that have a master-detail relationship with that record.

Klient Projects and Project Assignments are a good example of a master-detail relationship. You cannot create a standalone Project Assignment; it must be linked to a parent Klient Project, and any user who can see a Klient Project can also see the related Project Assignment records.

Objects that have a master-detail relationship with Klient Projects include:

- Project Assignment
- Project Billing (and Project Billing Lines)
- Project Baseline (and Baseline Tasks)
- Project Forecast

Objects that are simply **related **to Klient Projects, such as Timesheets, Invoices or Resource Utilization, typically follow the basic Salesforce sharing model where, if the object’s organization-wide sharing default setting is Private, only the record owner can see it. There are a few exceptions, which are covered below.

## Project Contributors

When a Project Resource is assigned to a Klient Project, they become a **Contributor **of that project. Klient automatically grants the user associated with a Project Contributor read/write access to the project and its tasks. As a result, records of objects that have a master-detail relationship to either the Klient Project or its Klient Tasks automatically become accessible to project contributors.

## Global Projects

If the **Global Project** field is checked on a Klient Project record, all resources can log time against that project without requiring a Project Assignment. While they can view the project and its tasks, use it in My Timesheets, and submit Expenses related to it, resources are not given access to the Global Project records themselves if your organization-wide sharing settings are set to **Private** for Klient Projects.

## Klient Tasks

Klient Tasks are typically **Private**. When a Project Resource is assigned to a project, Klient automatically gives the user associated with the resource read/write access to the project’s tasks. Records of objects that have a master-detail relationship to those Klient Tasks then automatically become accessible to the resource as well.

By default, the owner of a Klient Task record is the user who creates the task. However, as soon as resources are assigned, a task owner is set amongst those assigned resources. Again, by default, the first resource to be assigned is set as the owner, but this can be manually changed as other resources are assigned to the same task.

Klient offers a special custom setting that gives a task owner’s manager access to the Klient Task:

- Go to **Setup > Custom Settings > Klient User Configuration > Manage > Edit**.
- Check the box next to **Share Task With Manager**.
- Click **Save**.

When this setting is checked, the user who is the Manager of the Task Owner automatically gains visibility on the task. This sharing is dynamic: if you change the Manager of a user, access to the user’s existing task records will be removed from the previous manager and given to the new one. Similarly, changing the task owner will trigger access for the new owner’s manager and the removal of access for the previous owner’s manager.

## Timesheets

Timesheets are typically **Private**. The project owner normally cannot see the details of Timesheets that users are creating when logging time against their project. Klient offers custom settings to automatically give the project owner or the resource’s manager access to a timesheet when it is submitted for approval.

To edit those custom settings, go to **Setup > Custom Settings > Klient Timesheet Configuration > Manage > Edit**:

- **Share Timesheet with Project Manager: **If this setting is checked, the owner of the project specified on a Timesheet will gain access to the record when its approval status is set to Submitted. This sharing is not dynamic, meaning that changing a project’s Owner will not give the new owner access to existing timesheet records.
- **Share Timesheet with Manager: **If this setting is checked, the Manager of the user who owns the Timesheet (typically, the resource filling the timesheet) will gain access to the record when its approval status is set to Submitted. This sharing is not dynamic, meaning that changing a user’s Manager will not give the new manager access to existing Timesheet records.

##
Expenses

Expenses are typically **Private**. The project owner normally cannot see the details of Expense reports and related Expense Lines that are created by other users and associated with their project. Klient offers custom settings to automatically give the project owner or the resource’s manager access to Expenses and Expense Lines when the report is submitted for approval.

To edit those custom settings, go to **Setup > Custom Settings, Klient User Configuration > Manage > Edit**:

- **Share Expense with Project Manager:** If this setting is checked, the owner of the project specified on an Expense will gain access to the record when its approval status is set to Submitted. This sharing is not dynamic, meaning that changing a project’s Owner will not give the new owner access to existing expense records.
- **Share Expense with Manager:** If this setting is checked, the Manager of the user who owns the Expense (typically, the creator of the Expense) will gain access to the record when its approval status is set to Submitted. This sharing is not dynamic, meaning that changing a user’s Manager will not give the new manager access to existing Expense records.

##
Time Off

Time Off requests are typically **Private**. The manager of a user creating a Time Off request normally cannot see the details of Time Off requests created by the user. Klient offers a custom setting that gives the resource’s manager access to Time Off records once they are submitted for approval.

To edit this custom setting, go to **Setup > Custom Settings > Klient User Configuration > Manage > Edit** and check **Share Time-Off with Manager**. Then, the Manager of the user who owns a Time Off record (typically, the creator of the Time Off request) will gain access to the record when its approval status is set to Submitted. This sharing is not dynamic, meaning that changing a user’s Manager will not give the new manager access to existing Time Off records.

# [] Additional Information

Various strategies can be used to grant additional access to users who don’t automatically get the access they need to specific records. Mechanisms that define access include the following:

- Custom permission sets with **View All** or **Modify All **permissions
- Role hierarchies
- Sharing rules
- Manual sharing of records
- Apex sharing with flows

The following Salesforce help articles and trailheads explain how you can use these Salesforce tools in your Klient environment:

- [Sharing Settings overview](https://help.salesforce.com/s/articleView?id=sf.managing_the_sharing_model.htm&type=5)
- [Controlling access using hierarchies ](https://help.salesforce.com/s/articleView?id=sf.security_controlling_access_using_hierarchies.htm&type=5)
- [Sharing rules](https://help.salesforce.com/s/articleView?id=sf.security_about_sharing_rules.htm&type=5)
- [Manual sharing](https://help.salesforce.com/s/articleView?id=sf.granting_access_to_records.htm&type=5)
- [Apex sharing](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_bulk_sharing_creating_with_apex.htm)

# **​Related Articles**

[Recommended Organization-Wide Default Sharing Settings](https://krowsoftware.my.site.com/customer/s/article/Recommended-Organization-Wide-Default-Sharing-Settings)
