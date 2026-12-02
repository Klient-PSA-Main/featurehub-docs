---
title: "Create Custom Permission Set Groups"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJ9FCAW"
keywords: "custom permission set group, restrict user permissions, timesheet only access, create a ps group, bundle permission sets, limit klient access for vendors, custom persona permissions, klient all apex classes permission, tailored permissions"
---

# Create Custom Permission Set Groups

> Find out how to create your own Permission Set groups tailored to the specific needs of your organization.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJ9FCAW)*

---

##### Table Of Contents

- [Overview](#ENXACAhcqR7)
- [Prerequisites](#ENXACAXgLdI)

  - [Required Version](#ENXACAdgHKf)
  - [User Permissions](#ENXACAFjkjm)

- [How to Configure](#ENXACAvMBZt)

  - [Example](#ENXACAh9Fvq)
  - [Create a Permission Set Group](#ENXACAIuHdM)
  - [Add Permission Sets to a Group](#ENXACAroirQ)

- [Related Articles](#ENXACAOuWUS)

---

# Create Custom Permission Set Groups

# Overview

In Salesforce, **Permission Set (PS) Groups** bundle permission sets together to make user permissions easier to manage and assign. By creating PS groups that correspond to your most common user profiles, you can quickly assign all required permissions in one click instead of adding permission sets one by one.

Klient offers four PS Groups based on different user personas:

- Klient User
- Klient User No Currency
- Klient User Read Only
- Klient Admin

If you need more specific permissions than those provided by Klient’s default PS groups, you can create your own customized PS groups comprising the desired combination of permissions.

​

> **Note:** Custom PS groups may need to be updated manually when performing certain Klient upgrades in the future.

**Important warning:** Custom Permission Set Groups should contain Permission Sets for each of the modules found in any of the above Personas. The implementation of custom Permission Set Group also requires thorough testing to ensure the viability of the users’ actions and related data updates. Your team will be responsible for the full testing of your custom Permission Set Groups. Only out-of-the-box Permission Set Groups are tested by the Klient product team.

# Prerequisites

## Required Version

Klient Permission Set Groups are available as of Klient version 43.7.

## User Permissions

To create custom permission set groups, the user needs the following User Permission:

- Manage Profiles and Permission Sets

# How to Configure

## Example

Roxanne Green frequently appoints vendors to do work for her organization, Brainstorm Box. She wants those vendors to log their worked hours in Klient PSA, but she doesn’t want them to have access to other project management and billing tools on the platform.

In other words, Roxanne’s vendors will only use **My Timesheet** features of Klient, which require these three permission sets:

- Klient Execution And Delivery User No Currency
- Klient Execution And Delivery Default Tabs
- Klient All Apex Classes and VF pages

> **Note:** Within Klient PSA, custom PS groups should always include the **Klient All Apex Classes and VF pages** permission set.

Since the existing Klient PS groups are not restrictive enough, she should create her own custom group to assign vendors.

## Create a Permission Set Group

You can create new PS groups from the **Setup** page of your Klient account.

1. Select **Permission Set Groups** in the left side panel (use the Quick Find search tool to find it quickly).
2. Click **New Permission Set Group** in the top right corner.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMNN&feoid=00N1P00000A2Spm&refid=0EM4z0000047vo4)

1. Enter a **Label** and a **Description** (optional), then click **Save**.

![image (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMNN&feoid=00N1P00000A2Spm&refid=0EM4z0000047vo9)

​

The PS Group will be added to the list and you will be taken to its detailed page.

## Add Permission Sets to a Group

Newly created PS groups do not contain any permissions, so the next step is to add the desired permission sets.

1. From the PS group detailed page, go to the **Permission Sets** section and select **Permission Sets in Group**.
2. Click **Add Permission Set**.
3. In the list, check the boxes for the desired permission sets, then click **Add**.

> **Note:** Within Klient PSA, custom PS groups should always include the **Klient All Apex Classes and VF pages** permission set.

![image (2).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMNN&feoid=00N1P00000A2Spm&refid=0EM4z0000047voJ)

1. Click **Done** to confirm.

Once the permission sets have been added, the PS group’s status will change to **Updated**, with the **Last Modified By** field showing the time of your latest edits.

![image (3).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMNN&feoid=00N1P00000A2Spm&refid=0EM4z0000047voO)

# Related Articles

[Salesforce - Permission Set Groups](https://help.salesforce.com/s/articleView?id=sf.perm_set_groups.htm&type=5)
[Klient Permission Set Groups](/articles/Knowledge/Klient-Permission-Set-Groups)
