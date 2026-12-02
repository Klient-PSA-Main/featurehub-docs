---
title: "Split Task Assignments"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxYbCAK"
keywords: "split task assignment, reassign task, divide workload, partial reassignment, assign task to two people, cover leave of absence, split assignment button, share task between resources, reassign for a period, workspace split, reassign part of a task"
---

# Split Task Assignments

> You can split a Task Assignment if you want to assign it to a different Project Resource for only a part of its duration.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxYbCAK)*

---

##### Table Of Contents

- [Overview](#aedACAMgUo2)
- [Prerequisites](#aedACAVtN6o)

  - [Required Version](#aedACA9aGMI)
  - [User Permissions](#aedACA1Qm2c)
  - [Upgrade Considerations](#aedACAOQduD)
  - [Existing Data](#aedACAdV4a3)

- [How to Split Task Assignments](#aedACAHnOP7)

  - [Split a Specific Task Assignment](#aedACAdBwxp)
  - [Split all Task Assignments related to a Project Resource](#aedACAPpqYK)

- [Good to Know](#aedACA2W5FD)
- [Related Articles](#aedACAHw7IL)

---

# Split Task Assignments

# Overview

The availability of your resources can change over the course of a project, which might lead to tasks being reassigned, or even partially reassigned. When that happens, you have the option to **split Task Assignments** in order to divide the initial workload between two or more Project Resources.

For example, you assign a long-term project to Roxanne Green. Later, she announces that she will be taking a one-month leave of absence. Since the project is time-sensitive, instead of delaying the delivery date, you decide to reassign her work to Kenzie Sequoia, but only for the duration of Roxanne’s leave. You can easily do this by splitting Roxanne’s Task Assignments with Kenzie, following the procedure described in this article.

# Prerequisites

## Required Version

This feature is available as of Klient version 48.

## User Permissions

To split a Task Assignment, users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

## Upgrade Considerations

Before using this feature, customers migrating from a Klient version prior to v48 should take the following actions:

- The **Assignment Split** button may need to be added manually to the **Klient Project** page layout by a system administrator. [Click here](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions.

## Existing Data

In order to split a Task Assignment, you will need access to the following data in your Klient system:

- At least two active **Project Resources**
- At least one **Klient Task**
- At least one **Task Assignment** within that Klient Task

# How to Split Task Assignments

There are two distinct ways to split Task Assignments on the Klient platform:

- **Split a specific Task Assignment:** This can be done from the Project **Workspace**.
- **Split all task assignments related to a Project Resource:** Use the **Assignment Split** button on the **Klient Project** record’s detailed page to split all Task Assignments related to a specific Project Resource.

## Split a Specific Task Assignment

To split an individual Task Assignment from the Project **Workspace**:

1. Open the desired **Klient Project**.
2. Click the **Workspace** button in the top right corner.
3. In the Workspace:

  - In Grid view, click the pencil icon next to the desired Klient Task; or
  - In Chart view, double-click the row for the desired Klient Task.

4. In the Task Side Panel, go to the **Schedule** tab.
5. Click the **Dropdown Icon** next to the desired Task Assignment in the list and Select **Assignment Split**.

![2024-07-22_16-58-25.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GYZRx&d=%2Fa%2FN3000000e74P%2F8bZdppvj7ijhCw5s2CkKnfB9GBZagGEICPO25gpi1Ps&asPdf=false)

1. Fill out the **Split Task Assignment** form:

  - The **Assigned Resource** field should be populated with the Project Resource selected in the previous step and greyed out.
  - Under **New Resource**, select the Project Resource who will receive the split Task Assignment.
  - Select the **Split Start Date** and **Split End Date** of the period for which the Task Assignment will be transferred to the new resource.

2. Click **Split** to confirm.

You can now see a new Task Assignment in the list:

![Screenshot 2024-07-22 165941.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GYG9G&d=%2Fa%2FN3000000e761%2FgA194YCe5DMVkvNERmce3o_FOMZ7rf9rNSwMG7Jc29c&asPdf=false)

​

## Split all Task Assignments related to a Project Resource

If a Project Resource is assigned to multiple Klient Tasks within a project, you can split all their Task Assignments at once by making the split at the Project level from the **Klient Project detailed page**:

1. Open the desired **Klient Project**.
2. In the top right toolbar, click the **down arrow** to show more options, then select **Assignment Split**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GYLqU&d=%2Fa%2FN3000000dzy6%2Fu534V_7WhLrXHUCOKc1x8dYfiKa.cTsbgISUSD3U9d0&asPdf=false)

​

1. Fill out the **Split Task Assignment** form:

  - Under **Assigned Resource**, select the Project Resource whose Task Assignments you want to split.
  - Under **New Resource**, select a different Project Resource who will receive the split Task Assignment.
  - Select the **Split Start Date** and **Split End Date** of the period for which all matching Task Assignments will be transferred to the new resource.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GXsIN&d=%2Fa%2FN3000000ds0Y%2F_fDAYzzupNsLtFJKXIcobSZXZkoTKapLuG3Z2Tve.do&asPdf=false)

​

1. Click **Split** to confirm.

# Good to Know

- When you split one or several Task Assignments, a corresponding **Project Assignment** is automatically created for the newly selected Project Resource, if it does not already exist within the Project, with the following values:

  - The same **Bill Rate** as the original Project Resource’s Project Assignment
  - The same **Role** as the original Project Resource’s Project Assignment
  - The default **Cost Rate** of the new Project Resource
  - The **Start Date** and **End Date** defined when splitting the Assignment
  - The **Status** marked as **Booked**

- When you split one or several Task Assignments with a Project Resource that already has a Project Assignment for the Role, Task Assignment records are automatically created and linked to the existing Project Assignment.

  - The **Bill Rate** of the new Task Assignments is then taken from that existing Project Assignment. This could have an impact on projected revenues if the Bill Rate on the Project Assignment record for the new Project Resource differs from the original one.

- Multiple Project Assignments can be created when using the Assignment Split button to split all task assignments of a resource if the original Project Resource has **multiple Project Assignments for different roles**. This will only occur if the split date range covers Task Assignments of different roles.
- The Project Assignment and Task Assignment records created during an Assignement Split are not marked **Close Time Entry **even if the original Project Assignment and Task Assignment records were marked as such.
- The original Task Assignment Schedule will be transferred *as is *to the new resource. Scheduled hours within the split period will be transferred to the new Task Assignment **regardless of the new resource’s availability**, which may conflict with existing Time Off, Holidays, or regular work hours scheduled for the new resource. Make sure to verify availability before splitting the assignment and make manual adjustments as required.

# Related Articles

[Task Assignment - Object](https://krowsoftware.my.site.com/customer/s/article/Task-Assignment-Object)

[Project Assignment - Object](https://krowsoftware.my.site.com/customer/s/article/Project-Assignment-Object)
