---
title: "Klient Permission Set Groups"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIjUCAW"
keywords: "which permission set group, klient user vs admin, permission set group personas, assign permissions klient, psg differences, licensing personas, read only permission group, customer permission set group, module permissions, permission set grid, what access does each group have, permission group breakdown, community tab visibility, community list view not visible, klient project tab community, customer community profile tab, permission sets, new permission sets, which permission sets, dashboard permission sets, klient insights permission sets"
---

# Klient Permission Set Groups

> Our permission set groups based on user profiles help you assign and manage access to your organization's data in a few clicks.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIjUCAW)*

---

##### Table Of Contents

- [Prerequisites](#FHNACAp72sV)

  - [Required Version ](#FHNACA3alhk)

- [Permission Set Groups](#FHNACADW4Su)

  - [Klient User](#KlientUser)
  - [Klient User No Currency](#KlientUserNoCurrency)
  - [Klient User Read Only](#KlientUserReadOnly)
  - [Klient Admin](#KlientAdmin)
  - [Klient Customer](#FHNACAuH3e5)
  - [How to Assign Permission Set Groups](#FHNACAwXYkv)
  - [Modules](#FHNACAjo3uV)

    - [Estimate & Forecasts ](#FHNACA3HJz1)
    - [Project Management](#FHNACAJ3mYs)
    - [Execution & Delivery](#FHNACAyCpIl)
    - [Billing & Invoicing](#FHNACAs6ebu)

  -
  - [Related Articles](#FHNACA8CeIP)

---

# Klient Permission Set Groups

In an effort to improve flexibility, control, ease of onboarding and ongoing maintenance on its platform, Klient is now offering five **Permission Set (PS) Groups** based on different personas. When upgrading to **Klient v43.7** or later from an prior version, you must make sure that all your users are assigned to one of these PS Groups.

Klient recommends using its PS Groups as is, but it is possible to add custom permission sets to make additional custom fields visible to users assigned to these PS Groups. You can also create custom PS Groups to mix and match the permission sets that fit your needs. [Click here](https://krowsoftware.my.site.com/customer/s/article/Create-Custom-Permission-Set-Groups) to learn more about custom permission set groups.

# Prerequisites

## **Required Version**

Klient Permission Sets Groups are available in Klient version 43.7 and later.

---

​

Please note that following the addition of our new PS Groups in release v43.7, we will no longer be maintaining the **Klient User (Krow_User), Klient Admin (Krow_Admin), Klient Guest User (Krow_Guest_User), Klient Survey Scheduler (Klient_Survey_Scheduler) and Klient Minimum Permission Set (Krow_Mini_Permission) **legacy permission sets. As such, all current customers will need to migrate to the new PS Groups to benefit from future upgrades. In Setup, the labels of these legacy permission sets end with (Deprecated), except Klient Guest User. They are not the same as the **Klient Billing And Invoicing User (Klient_PS4_User)** and **Klient Billing And Invoicing Admin (Klient_PS4_Admin)** permission sets, which are current and included in the groups below.

To learn more about Permission Set Groups, here are some good resources provided by Salesforce:

  - [Permission Set Groups Trailhead](https://trailhead.salesforce.com/content/learn/modules/permission-set-groups)
  - [Permission Set Groups Help](https://help.salesforce.com/s/articleView?id=sf.perm_set_groups.htm&type=5)

​

# Permission Set Groups

For a detailed breakdown of permissions in each of Klient’s Permissions Sets, please review our [Permission Sets Grid](https://docs.google.com/spreadsheets/d/1ZyTIclkIeKP1loL3TDosqlaNP5U5kK_t/edit?usp=sharing&ouid=111653283806226925567&rtpof=true&sd=true).

In the lists below, each permission set is shown by its label followed by its API name in brackets, as shown on the permission set’s page in Setup. For example, **Klient Billing And Invoicing Admin (Klient_PS4_Admin)**. In metadata and API tools, the same names carry the Krow namespace prefix, for example Krow__Klient_PS4_Admin.

From Klient 51.13, every group except Klient Customer also includes one of the three Klient Insights dashboard permission sets, so users who hold a Klient group can use Klient Insights without another assignment. See [Klient Insights - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-insights-admin-guide) for what each one allows.

## []**Klient User**

Users assigned to this group are the **default users** of Klient. They have standard permissions to use the application. Klient recommends assigning this to most of your internal resources who will be using Klient on a daily basis.

### **Permission Sets included**

  - Klient Billing And Invoicing User (Klient_PS4_User)
  - Klient Estimate And Forecast User (Klient_PS1_User)
  - Klient Project Management User (Klient_PS2_User)
  - Klient Execution And Delivery User (Klient_PS3_User)
  - Klient Billing And Invoicing Default Tabs (Klient_PS4_Default_Tabs)
  - Klient Estimate And Forecast Default Tabs (Klient_PS1_Default_Tabs)
  - Klient Project Management Default Tabs (Klient_PS2_Default_Tabs)
  - Klient Execution And Delivery Default Tabs (Klient_PS3_Default_Tabs)
  - Klient All Apex Classes and VF pages (Klient_All_Apex_Classes_and_VF_pages)
  - Klient PSA - Dashboards Creator (Klient_Dashboard_Creator) — Klient 51.13 and later

​

## []**Klient User No Currency**

Users assigned to this group have almost identical permissions to the Klient User PS Group, with the exception that they cannot view the **currency fields** throughout the application. Klient recommends assigning this to users who should not have access to sensitive financial information such as rates or margins.

###
**Permission Sets included**

  - Klient Billing And Invoicing User No Currency (Klient_PS4_UserNoCurrency)
  - Klient Estimate And Forecast User No Currency (Klient_PS1_UserNoCurrency)
  - Klient Project Management User No Currency (Klient_PS2_UserNoCurrency)
  - Klient Execution And Delivery User No Currency (Klient_PS3_UserNoCurrency)
  - Klient Billing And Invoicing Default Tabs (Klient_PS4_Default_Tabs)
  - Klient Estimate And Forecast Default Tabs (Klient_PS1_Default_Tabs)
  - Klient Project Management Default Tabs (Klient_PS2_Default_Tabs)
  - Klient Execution And Delivery Default Tabs (Klient_PS3_Default_Tabs)
  - Klient All Apex Classes and VF pages (Klient_All_Apex_Classes_and_VF_pages)
  - Klient PSA - Dashboards Creator (Klient_Dashboard_Creator) — Klient 51.13 and later

> **Note: **This user does not have access to Expenses. If users within this PS Group need to view or create **Expense reports**, you can create a new custom permission set that gives permissions to create, view, edit and delete Expense Reports and Expense Lines, and add it to the PS Group.

​

## []**Klient User Read Only**

Users assigned to this group cannot modify any data in Klient, they only have read access to the records. Klient recommends assigning this group to users who will need to consume the data without having to enter or modify anything themselves, such as executives or external consultants.

###
**Permission Sets included**

  - Klient Billing And Invoicing Read Only (Klient_PS4_RO)
  - Klient Estimate And Forecast Read Only (Klient_PS1_RO)
  - Klient Project Management Read Only (Klient_PS2_RO)
  - Klient Execution And Delivery Read Only (Klient_PS3_RO)
  - Klient Billing And Invoicing Default Tabs (Klient_PS4_Default_Tabs)
  - Klient Estimate And Forecast Default Tabs (Klient_PS1_Default_Tabs)
  - Klient Project Management Default Tabs (Klient_PS2_Default_Tabs)
  - Klient Execution And Delivery Default Tabs (Klient_PS3_Default_Tabs)
  - Klient All Apex Classes and VF pages (Klient_All_Apex_Classes_and_VF_pages)
  - Klient PSA - Dashboards Viewer (Klient_Dashboard_Viewer) — Klient 51.13 and later

###
**Recommended custom settings**

  - Klient User Configuration:

    - Enable Read Only Mode Gantt → checked
    - Enable Read Only Mode Resource Planner → checked

​

## []**Klient Admin**

Users assigned to this group are considered “power users” and can view and modify almost all the records in Klient. Klient recommends assigning this group only to trusted administrators that will need to configure and maintain Klient on a daily basis.

###
**Permission Sets included**

  - Klient Advisory Bar - Access to Klient Advisory Tab (Klient_Advisory_Bar)
  - Klient Billing And Invoicing Admin (Klient_PS4_Admin)
  - Klient Estimate And Forecast Admin (Klient_PS1_Admin)
  - Klient Project Management Admin (Klient_PS2_Admin)
  - Klient Execution And Delivery Admin (Klient_PS3_Admin)
  - Klient Billing And Invoicing Admin Tabs (Klient_PS4_Admin_Tabs)
  - Klient Estimate And Forecast Admin Tabs (Klient_PS1_Admin_Tabs)
  - Klient Project Management Admin Tabs (Klient_PS2_Admin_Tabs)
  - Klient Execution And Delivery Admin Tabs (Klient_PS3_Admin_Tabs)
  - Klient Billing And Invoicing Default Tabs (Klient_PS4_Default_Tabs)
  - Klient Estimate And Forecast Default Tabs (Klient_PS1_Default_Tabs)
  - Klient Project Management Default Tabs (Klient_PS2_Default_Tabs)
  - Klient Execution And Delivery Default Tabs (Klient_PS3_Default_Tabs)
  - Klient All Apex Classes and VF pages (Klient_All_Apex_Classes_and_VF_pages)
  - Klient PSA - Dashboards Admin (Klient_Dashboard_Admin) — Klient 51.13 and later

> **Note:** This user will be able to see all your financial information.

##
**Klient Customer**

> **Note:** This Permission Set Group is only available in Klient v48 and later versions.

​

Users assigned to this group are customers of your organization. The Klient Customer Permission Set Group is intended to be assigned to community users who need a read-only access to project details, including invoices. The community still needs to be configured if you want your customers to have access to the relevant records.

> **Note:** Unlike the other Klient permission set groups, Klient Customer does not include the Default Tabs permission sets, so it does not make any Klient tab visible. To show a Klient object’s list view or tab in your community — Klient Projects, for example — make that object’s tab visible (**Default On** or **Default Off**, not **Hidden**) on your community users’ profile, or in a permission set assigned to them.

###
**Permission Sets Included**

  - Klient Project Management Customer (PS2_Customer)
  - Klient Billing And Invoicing Customer (PS4_Customer)
  - Klient All Apex Classes and VF pages (Klient_All_Apex_Classes_and_VF_pages)

#
How to Assign Permission Set Groups

For customers migrating from a version prior to v43.7:

  - For each user that has the legacy **Klient User (Krow_User)** permission set, we recommend to:

    1. Remove **Klient User** from the Permission Set Assignments in their **User Setup** page.
    2. Add **Klient User permission set group** to the Permission Set Group Assignments in their **User setup** page.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000UGnLl&d=%2Fa%2F4z000000Qn3O%2FPjGCKSvIZCTPdSnTtQMbt5wiL6tZx1B_ibM_eIZduww&asPdf=false)

  - For each user that has the legacy **Klient Admin (Krow_Admin)** permission set, we recommend to:

    1. Remove **Klient Admin** from the Permission Set Assignments in their User setup page.
    2. Add **Klient Admin** permission set group to the Permission Set Group Assignments in their User setup page.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000UGnLv&d=%2Fa%2F4z000000Qn3T%2FpaA2tQKDSIS2lHUP8sWy6uXjTn1YjLB1npDqMVontS4&asPdf=false)

#
Modules

Our Permission Sets are based on Klient’s different modules. Each set provides the same permissions for every module, however, it is possible to create more granular, module-specific PS Groups as required.

If you wish to customize your PS Groups, read below for more information about the main features available through each Klient module.

## Estimate & Forecasts

  - This module will help you unify your Sales & Operations departments through the collaboration for accurate project scoping and revenue forecasting.
  - The main features to which you will have access in this module are Proposals, Project Workspace, Projects, Rate Cards, Project Billings, Global Resource Planner, Project Resource Plan, and Project Forecast.

##
Project Management

  - This module will help you structure your work using a flexible framework and establish processes that foster consistency and high quality.
  - The main features to which you will have access in this module are: Project Workspace, Resource & Project Planner, Projects, Tasks, Project & Task Assignments, Baseline, Timesheets, Expenses, Timesheet Approval, Project Billings, Rate Cards, Klient Surveys, Skills & Certifications, and Resource Utilizations.

##
Execution & Delivery

  - This module will help you build a consistent workflow that empowers your employees with tools that make them more efficient and productive.
  - The main features to which you will have access in this module are Kanban, Timesheets, Expenses, Time Offs, Task Checklists, Risks, and Issues.

##
Billing & Invoicing

  - This module will help you collect all invoicing data, create bills for any type of project, quickly generate invoices and produce a consistent cash flow.
  - The main features that you will have access to in this module are Invoices, Vendor Invoices, Payments, Project Billings, Billing Types, Service Contracts, Purchase Orders, and Revenue Recognition.

​

#

# Related Articles

[Create Custom Permission Set Groups](https://krowsoftware.my.site.com/customer/s/article/Create-Custom-Permission-Set-Groups)
[Recommended Organization-Wide Default Sharing Settings](https://krowsoftware.my.site.com/customer/s/article/Recommended-Organization-Wide-Default-Sharing-Settings)
