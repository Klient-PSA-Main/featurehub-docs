---
title: "Build a Project Estimate Using Proposals"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL8nCAG"
keywords: "create a statement of work, estimate project cost, build a proposal, sow generation, project quote and estimate, proposal lines and milestones, present estimate to customer, refresh proposal from project, forecast cost revenue timeline"
---

# Build a Project Estimate Using Proposals

> Estimate the scope, cost, revenue, and duration of your project, present this estimate to your customer and use it as a baseline to track the evolution of your work.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL8nCAG)*

---

##### Table Of Contents

- [Overview](#EdbACAVLuS9)
- [Prerequisites](#EdbACAEOrYm)

  - [Required Version](#EdbACAR1WtV)
  - [User Permissions](#EdbACAy3wqr)
  - [Existing Data](#EdbACAga2Mp)

- [Create a Proposal](#EdbACARQfIx)

  - [Understanding the Proposal](#EdbACAeERe5)

- [Related Articles](#EdbACAhhPZr)

---

# Build a Project Estimate Using Proposals

# Overview

You can use Klient to build **Proposals**, which effectively estimate the cost of a project and define the appropriate numbers to present to your customer. Proposals use data from a Klient Project and its related records – namely, Klient Tasks, Task Assignments and Rate Cards – to generate an estimate of the project’s cost, revenue, and timeline. Proposals contain all the information you would typically find in a Statement of Work.

In this article, you will learn how to leverage your existing project data and the Proposal object to build a detailed estimate with everything your customer wants to know about the project you are proposing to deliver.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To create a Proposal in Klient, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

##
Existing Data

In order to create a Project Estimate, you will need the following data in your Klient system:

- At least one active Klient Project with related Klient Tasks
- Task Assignments for the relevant Project Resources

#
Create a Proposal

1. From a **Klient Project** details page, locate the **Proposals** related list and click **New**.

![User-added image](https://krowsoftware.file.force.com/sfc/dist/version/renditionDownload?rendition=ORIGINAL_Gif&versionId=0684z00000OgZzV&operationContext=DELIVERY&contentId=05T4z00001HVVVD&page=0&d=/a/4z000000UuXh/LV7gleyVGwAYCaml016xYswB2._P7Bt2v3Ahzf1W97M&oid=00D1a000000ZDhf&dpt=null&viewId=)

1. On the next screen, add the relevant information (all fields are optional), and click **Save**.

You will then be redirected to the details page of the newly created Proposal record. At this point, the proposal is almost empty. Click **Refresh from Project** to import the details of the associated Klient Project into the Proposal. You may need to refresh the tab to see the updated data.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OgZw2&d=%2Fa%2F4z000000UuXN%2FSyxpAx2OrGT9.sdZgnaVka5.Nw9cMwCWc89jrdSdY8c&asPdf=false)

##
Understanding the Proposal

Refreshing a Proposal from its related Klient Project creates new **Proposal Lines**. Klient uses details from Project Assignments and Milestones Tasks to generate those Proposal Lines.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OgZw7&d=%2Fa%2F4z000000UuXS%2F05ufMl8AxSVt1Syo.oEv0CnPQ0NMV6o3QuFNsAmxhQw&asPdf=false)

**A. Milestone Tasks**
Each Milestone Task of the associated project creates a matching Proposal Line where the **Unit **valueis set to **Milestone**. The Total Amount of each Proposal Line is taken from the Milestone Payment defined for the Milestone Task.

**B. Project Assignments**
Each Project Assignment of the associated project creates a matching Proposal Line where the **Unit** value is set to **Hours**. The **Total Amount** of each of these Proposal Lines represents the number of hours the resource is scheduled to work on the project multiplied by the **Bill Rate** of that Project Resource, as defined on the Project Assignment record.

The **Project Workspace** tab shows you the same information you would find on the Klient Project’s Workspace. It’s a convenient place to add missing tasks, or to adjust Milestone payments or assigned hours.

Any edits made from the Project Workspace tab of a Proposal are directly applied to the Klient Project. However, changes to the Klient Project don’t automatically update the Proposal, even if they are done through the Project Workspace tab of the Proposal itself. You must click **Refresh from Project** to adjust the Proposal after changes are done on the associated Klient Project.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OgZwM&d=%2Fa%2F4z000000UuXX%2FNSQdgopO4Y6LQML2aaiWTCFQS.DmARmuM_SDGAOKd2c&asPdf=false)

​

The Proposal Details tab contains some useful information such as the **Expected Revenue**, which represents the sum of the Proposal Lines’ **Total Amount** fields, or the **Start and End dates** directly taken from the corresponding Klient Project dates.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OgZwR&d=%2Fa%2F4z000000UuXc%2FuUA_2MUtOTyOJQq1MXm9_DThtC6jVuGrx8LPowEGM84&asPdf=false)

​

Once your Proposal is complete, and especially once it has been approved by your customer, we recommend that you create a **Baseline** for your Klient Project. A Baseline represents a snapshot of your project at a specific point in time that you can use to compare your project with the initial quote as it evolves.

# Related Articles

[Workspace Chart View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Chart-View)
[Milestone Tasks](https://krowsoftware.my.site.com/customer/s/article/Milestone-Tasks)
[Create a Project Baseline](https://krowsoftware.my.site.com/customer/s/article/Create-a-Project-Baseline)
