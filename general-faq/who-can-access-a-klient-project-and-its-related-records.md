---
title: "Who can access a Klient Project and its related records?"
type: "FAQ"
feature: ""
category: ""
published: "2026-11-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLQ8CAO"
keywords: "record visibility, sharing settings, org-wide defaults, owd, who can see projects, private records, view all data, permission set group access, role hierarchy access, project contributor access, master-detail sharing, share timesheet with manager, recalculate sharing, global project access, why can't a user see the project, insufficient access rights on cross-reference id, project assignment error"
---

# Who can access a Klient Project and its related records?

> **Every user needs a Klient license to see Klient data.** Whatever the sharing settings, a user without a Klient license sees no Klient object and no Klient record. The one exception is the Public Project Workspace, whic

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLQ8CAO)*

---

## Question

Who can access a Klient Project and its related records?

## Answer

**Every user needs a Klient license to see Klient data.** Whatever the sharing settings, a user without a Klient license sees no Klient object and no Klient record. The one exception is the Public Project Workspace, which shares a read-only view of a project workspace through a web page that needs no login.

Klient PSA relies on Salesforce functionalities to control who can see what. In a nutshell, record visibility is driven by record ownership, paired with **Organization-wide default sharing settings**.

The Organization-wide default sharing settings let you specify, for each object in your Salesforce org, if access to the records is **Private**, meaning that only the record owner can see it, **Public Read Only**, so that they can be viewed by any user, or **Public Read/Write** if users can also edit the records.

When you first install Klient, our recommended settings are automatically set for the Organization-wide default sharing settings of the objects making up your Klient PSA solution. [This article lists our recommended settings](https://krowsoftware.my.site.com/customer/s/article/Klient-Permission-Set-Groups) for customers running on version 40+ of Klient (scroll to the section **Modifications to the Organization-Wide Default Sharing Settings**).

Klient recommends that Klient Projects be set to **Private**. This means that only the project owner can see and modify a project record. There are a few exceptions:

- Users with a **System Administrator** profile have a special permission to **View All Data** and can see all Klient Project records.
- Users assigned to the **Klient Admin** Permission Set Group have permission to **View All Klient Projects** through some of the managed permission sets making up the Klient Admin Permission Set Group. [This Permission Sets Grid](https://docs.google.com/spreadsheets/d/1yRzooSVdZhCJ4UvJ1z_KqEvRSyhFB6cW/edit#gid=113283850) provides an overview of the access each Klient Permission Set gives to each Klient Object. Look for columns containing View All (V) and Modify All (M) to better understand who could be given the ability to view any record of a particular object.
- If you are using Salesforce role hierarchy, any **user above the record owner** in the role hierarchy automatically gains access to the Klient Project record. Note that Klient does not come with any pre-configured role hierarchy out of the box.

While we are focusing on Klient Project records access, most of the concepts discussed here also apply to other objects where the Organization-wide default sharing setting is set to Private. See **Setup > Sharing Settings > Organization-Wide Defaults** to review the sharing settings of your org. Additional help articles on sharing settings can be found at the bottom for additional details on Organization-wide default sharing settings.

You can verify who has access to a project, and whether this access is read-only or read/write by clicking the **Sharing **button on the project record. If the sharing button isn't available, a system administrator can add it to the Klient Project page layout. This Salesforce help article contains additional information on [Viewing which users have access to a specific record.](https://help.salesforce.com/s/articleView?id=sf.viewing_which_users_have_access_lex.htm&type=5)

**Related Records Access**
A Klient Project has many related objects which can be grouped into two separate categories: objects with a master-detail relationship to the project, and those that are simply related to the project. You cannot create an individual record of an object that has a master-detail relationship; it must be created through the parent object. It also does not have a record owner, and inherits its visibility from the parent record. Anyone who can view or view/edit a Klient Project will therefore be able to view or view/edit the records that have a master-detail relationship with the project. That's the case of **Project Assignments**, for example: it is not possible to create a Project Assignment unless it is linked to a parent project, and anyone who can see a project can also see the Project Assignment record on the project. These objects that have a master-detail relationship with Klient Projects include:

- Project Assignment
- Project Billing (and Project Billing Lines)
- Project Baseline (and Baseline Tasks)
- Project Forecast

Other objects that are simply related to Klient Projects, such as Invoices or Resource Utilization, typically follow the basic Salesforce sharing model where, if the object's organization-wide sharing default is set to Private, only the record owner can see. There are a few exceptions, which are covered below.

**Project Contributor Access**
When a project resource is assigned to a project, Klient automatically gives read and edit access to the project and all its tasks to the users associated with assigned Project Resources. As a result, records of objects that have a master-detail relationship with the Klient Project or any Klient Task automatically become accessible to the project contributors.

**IMPORTANT:** There is a distinction between record accessibility, object accessibility, and field accessibility. While a user can be given read/write access to a record, that user is only able to actually edit the record if their permissions (from assigned Permission Sets and/or Permission Set Groups) include the ability to Edit the object. The user also won’t see any of the record’s fields he has not been given access to. Users assigned the Klient_User_No_Currency Permission Set Group, for example, cannot see any of the currency fields on the project and task records they have access to.

If an assigned user cannot edit a project, or gets “insufficient access rights on cross-reference id” when adding a resource to it, check the project’s **Sharing** button: each assigned user should appear with the reason **Project Contributor**. If they do not, the project owner or an administrator can click **Recalculate Sharing** on the project record. Klient then rebuilds that access from every project assignment that has an active user. If the button is not on your Klient Project page layout, an administrator can add it.

**Global Project Access**
Global Projects are a special type of project that do not require resources to have a Project Assignment in order to log time on such projects. While the Global Projects can be viewed and used on My Timesheets and on Expenses, resources don't have access to the project records themselves if your organization-wide sharing settings are set to Private for Klient Projects.

**Klient Task Access**
Klient Tasks are typically Private. When a project resource is assigned to a project, Klient automatically gives read/write access to the project’s tasks to the user associated with the assigned resources. Records of objects that have a master-detail relationship to Klient Tasks automatically become accessible to the project contributors.

Klient offers a special setting that gives a task owner's manager access to the task:
**Setup > Custom Settings > Klient User Configuration > Share Task with Manager**
When this setting is checked, the user who is the Manager of the user owning a Task automatically gains visibility on the task. By default, the owner of a task record is the user who creates the task. However, as soon as resources are assigned to the task, a Task owner is set amongst those assigned resources. The first resource assigned to the task is set as the owner by default, but this can be changed as other resources as assigned to the same task. This sharing is dynamic, meaning that changing the Manager of a user will give access to existing task records to the user’s new Manager and remove access for the previous manager. Changes to the task owner also trigger access for the new owner’s manager and the removal of access for the previous owner’s manager.

**Timesheet Access**
Timesheets are typically **Private**. This means that the project owner cannot see the details of the Timesheet created by users who log time against their project. Klient offers special settings to give access to a Timesheet to the project owner or their manager when the timesheet is submitted for approval.

**Setup > Custom Settings > Klient Timesheet Configuration > **Share Timesheet with Project Manager
When this setting is checked, the owner of the project specified on a Timesheet will be given access to the Timesheet record when its approval status is set to **Submitted**. This sharing is not dynamic, meaning that later changing the owner of a project will not transfer Timesheet record access to the new project owner.

**Setup > Custom Settings > Klient Timesheet Configuration > **Share Timesheet with Manager
When checked, the Manager of the user owning the Timesheet (typically the resource filling the timesheet) will be given access to the Timesheet record when its approval status is set to **Submitted**. This sharing is not dynamic, meaning that later changing the Manager of a user will not transfer Timesheet record access to the user’s new Manager.

**Expenses Access**
Expenses are typically **Private**. This means that the project owner cannot see the details of the Expense reports and/or Expense Lines users are creating and associating to their project. Klient offers special settings to give access to Expenses and Expense Lines to the project owner or their manager when the expense is submitted for approval.

**Setup > Custom Settings > Klient User Configuration > **Share Expense with Project Manager
When this setting is checked, the owner of the project related to an Expense or Expense line will be given access to the Expense or Expense Line record when its approval status is set to **Submitted**. This sharing is not dynamic, meaning that later changing the project owner will not transfer Expense and Expense Line record access to the new project owner.

**Setup > Custom Settings > Klient User Configuration > **Share Expense with Manager
When this setting is checked, the Manager user owning the Expense or Expense Line (typically the resource creating the Expense or adding Expense Lines to it) will be given access to the Expense and Expense Lines records when its approval status is set to **Submitted**. This sharing is not dynamic, meaning that later changing the Manager of a user will not transfer Expense and Expense Line record access to the user’s new Manager.

**Time Off Access**
Time Off requests are typically **Private**. This means that the manager of a user creating a Time Off request cannot see the details of the Time Off requests users are creating. Klient offers a special setting to give access to Time Off records to the user’s resource manager when the Time Off record is submitted for approval.

**Setup > Custom Settings > Klient User Configuration > **Share Time-Off with Manager
When this setting is checked, the Manager of the user owning the Time Off record (typically the resource creating the Time Off request) will be given access to the Time Off record when its approval status is set to **Submitted**. This sharing is not dynamic, meaning that later changing the Manager of a user will not transfer Time Off record access to the user’s new Manager.

**More on sharing and visibility**
Various strategies can be used to grant additional access to users who don’t automatically get access to the records they need, such as the role hierarchy, sharing rules, custom permission sets that include View All or Modify All, manual sharing, and even automated Apex sharing through flows. To learn more about these Salesforce sharing tools read the Salesforce help articles below:

[Sharing Settings overview](https://help.salesforce.com/s/articleView?id=sf.managing_the_sharing_model.htm&type=5)
[Controlling access using hierarchies ](https://help.salesforce.com/s/articleView?id=sf.security_controlling_access_using_hierarchies.htm&type=5)
[Sharing rules](https://help.salesforce.com/s/articleView?id=sf.security_about_sharing_rules.htm&type=5)
[Manual sharing](https://help.salesforce.com/s/articleView?id=sf.granting_access_to_records.htm&type=5)
[Apex sharing](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_bulk_sharing_creating_with_apex.htm)
