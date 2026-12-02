---
title: "Create and Manage Teams"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000004RpKAI"
keywords: "group resources, build a team, add team members, organize resources into teams, team lead assignment, assign work to a team, filter planner by team, resource groups, manage team membership, create resource team, staffing teams"
---

# Create and Manage Teams

> Find out more about managing your resources in Klient using our Team features.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000004RpKAI)*

---

##### Table Of Contents

- [Overview](#YaBACAiP7e7)
- [Prerequisites](#YaBACAF69Do)

  - [Required Version](#YaBACArgQQk)
  - [Upgrade Considerations](#YaBACAvBWy7)
  - [User Permissions](#YaBACA9gAUR)
  - [Existing Data](#YaBACAnSbhf)

- [Create a New Team](#YaBACAlUbvK)

  - [Create a Team](#YaBACANUGuo)
  - [Add Team Members](#YaBACAs2cAe)

    - [From the Team Record Page](#YaBACAGDWtl)
    - [From the Project Resource Record Page](#YaBACA6JbwM)

  - [Manage Teams](#YaBACAkUCXb)

    - [Team Lead](#YaBACAz5YLq)
    - [Primary Team](#YaBACAK9Xwp)
    - [Remove a Team Member](#YaBACAZoLeu)
    - [Assign a Klient Task to a Team](#YaBACACBh6A)

  - [Related Articles](#YaBACAroBJz)

---

# Create and Manage Teams

# Overview

The same way you split members of your organization into different work clusters, Klient lets you create **Teams** for your Project Resources.

In Klient, the Team object is simply a way to group resources based on a common purpose. For example, you could create teams based on roles, divisions of your organization or even specific long-term projects.

Grouping resources into teams can have many benefits, such as:

  - Reflecting the structure of your organization more accurately in your Klient environment
  - Assigning projects and tasks to all members of a team at once
  - Filtering the Resource Planner to view team members

​

Keep reading to find out how to create and manage your teams in Klient.

-
-

# Prerequisites

## Required Version

This feature is available on all Klient versions. However, some elements presented in this article may not be available on versions prior to **Klient v48.8**. See the **Notes for earlier Klient versions** below for more details.

​

## Upgrade Considerations

Before using this feature, customers upgrading Klient from a version prior to **v48.8** should take the following actions:

  - Review existing **Team** records, if any, to make sure all appropriate resources have been properly added as** Project Resource Team** records and that there are no duplicates.
  - Some page layouts may need to be updated in order to display the proper information. [Click here](https://klient.force.com/customer/s/article/How-Should-I-Configure-My-Environment-to-Use-Teams) for detailed instructions.

## User Permissions

To create teams and add Project Resources to them, users need to be added to the **Klient Admin** Permission Set Group.

-
-

## Existing Data

In order to add members to a team, you will need access to at least one **Project Resource** record in your Klient system.

​

# Create a New Team

There are two main steps to follow when putting a team together in Klient: create a new Team record, then add all desired Project Resources to the team.

-
-

## Create a Team

  1. In the **App Launcher**, search for `Teams`.
  2. Click the **New** button in the Team list view toolbar.
  3. Enter the desired name in the **Team Name** field.

    - ***Note:** The Team Name will be visible to other Klient users in your environment.*

  4. Optionally, select a Project Resource to be the **Team Lead**.

    - Read [Team Lead](#TeamLead) below for more details.

  5. Click **Save**.

​

You will be taken to the Team’s record page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002S9ws&d=%2Fa%2FN30000001k5d%2FmddPKeK_t7pIaP9o.PHQ_Nr0Puy0KouNgTTHkkrkDzI&asPdf=false)

As you can see in the **Team members** section, there is currently nobody in your new team. You must now add Project Resources.

-
-

## Add Team Members

When you add a resource to a team, Klient creates a **Project Resource Team** record in the background that establishes a link between the selected Team and Project Resource records. This is how the system keeps track of the members of each team. It also allows you to add the same resource to multiple teams. When you do so, one Project Resource Team record is created for each team to which you add the resource.

There are two ways to add members to a team: either from the Team’s record page or from the Project Resource’s record page. You can find the desired record page by typing its name in the top search bar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002SAg9&d=%2Fa%2FN30000001k7F%2FfoMXpD_6MfUvN9HtYHJWWV6HwOJwHMbkHWBR2euU9SM&asPdf=false)

​

### From the Team Record Page

  1. Go to the **Project Resource Teams** section and click the **New** button in the header:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002S4KY&d=%2Fa%2FN30000001kAT%2FKh23s7nzp8RL2twCJ1TGWB5bLN3e_HI4Z7bRvUweIto&asPdf=false)

  1. In the popup window, enter the name of the desired resource in the **Project Resource** field.

    - The **Team** field should be pre-populated with the selected team’s name.

  2. Check the **Primary** box if you want this team to be the resource’s primary team.

    - Read [Primary Team](#PrimaryTeam) below for more details.

  3. Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002S6vm&d=%2Fa%2FN30000001kC5%2Flxu3q0C1w2dSbiUtI0k2s_u4RTXjpTTxNTwqIwJnuCc&asPdf=false)

​

Repeat this process to add as many resources as desired to your team. Each time you add a resource, they will appear on the Team record page, as a new row in the **Project Resource Teams** section:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002SBgv&d=%2Fa%2FN30000001kDh%2Ftf0oiIjmjRIoMsSME8h9Tz__GXwIxxCKBOLJwuZp18U&asPdf=false)

​

### []From the Project Resource Record Page

You can specify a Project Resource’s **Primary team** directly on their record page:

  1. Open the desired **Project Resource** record page.
  2. In the **Details** tab, click the **pencil icon** next to the **Primary Team** field and select the desired team.
  3. Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002S4Z3&d=%2Fa%2FN30000001kFJ%2FPc84aSA_VPs8cHpYPojRnB76XtdGRQg0pF1WITOXRdo&asPdf=false)

​

As of Klient 48.8, when you populate the **Primary Team** field for a Project Resource, a **Project Resource Team** record is automatically created in the background and set as Primary. If the resource already had a primary team, this other team’s primary status will be removed, but the resource will remain a part of the team.

​

> **Note:** To avoid duplicates, no new Project Resource Team record is created if the resource was already added to the team.

​

If you want to add the resource to other teams, you can do so by hovering over the **Project Resource Teams** related list in the top section of the page, then clicking **New** in the list header:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002SBiX&d=%2Fa%2FN30000001kGv%2FqCaYJzo1jFTqCL7ttkwAMmSZBAM7NttBdfJYvT71oYc&asPdf=false)

​

This will launch the Project Resource Team creation form. Enter the name of the desired team in the **Team **field and click **Save**. The new team will be represented as an additional row in the Project Resource Teams related list.

-
-

# Manage Teams

## []Team Lead

Optionally, you can designate one member of the team to be the **Team Lead**. When you assign a Klient Task to a team, the Team lead is automatically set as **Task Owner**.

To select a team lead, simply go to the corresponding Team record page and enter the desired resource’s name in the **Team Lead** field.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002SBfK&d=%2Fa%2FN30000001kLl%2FYV.5rXGiGbRPMAhcBUJSXxBFH2x5npTfsMGMGAgET1s&asPdf=false)

​

> **Note:** Setting a resource as Team Lead does not automatically add them to the team.

​

You can only set one lead per team. If you remove the resource marked as Team Lead from the team, no replacement will be set by default and the Team Lead field will become blank.

-
-

## []Primary Team

Each Project Resource can have one team set as their **Primary team**. This is defined by entering the desired team’s name in the **Primary Team** field of a Project Resource record, [as described above](#FromProjectResourceRecordPage).

Setting a team as primary at the Project Resource level automatically updates the corresponding Project Resource Team record, and vice-versa. Similarly, removing a team’s name from the **Primary Team** lookup field will un-check the **Primary** box on the related Project Resource Team record.

You can also update the Project Resource Team record directly by opening it from the Team or Project Resource record page. Then, simply click the **Primary** checkbox to set the related team as the Primary team for the related Project Resource:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002S11j&d=%2Fa%2FN30000001kSD%2FikgmdXigc1Fe.gAnZnFKOZ6oMkRdISAb_hnQjtDGByM&asPdf=false)

​

> **Note:** If a resource already has another team defined as their Primary, checking the box will automatically un-check the Primary box on the other team’s Project Resource Team record.

​

A single team can be defined as Primary for multiple resources, but each resource can only have one Primary team.

-
-

## Remove a Team Member

Removing a resource from a team is as easy as adding one:

  1. Open the relevant **Team** record page.
  2. In the **Project Resource Teams** related list, locate the row with the Project Resource you want to remove.
  3. Click the **arrow icon** at the end of that row and select **Delete**.

This will delete the corresponding Project Resource Team record, thus removing the resource’s link with the team. Similarly, if you delete an entire team, all related Project Resource Team records will be deleted automatically.

-
-

## Assign a Klient Task to a Team

> **Notes for earlier Klient versions:** This feature is only available in Klient v48.8 and later versions.

​

When managing a project, you can save time by assigning a task to several resources at once. The process is very similar to assigning an individual resource:

-

  1. From the **Project Workspace**, select the desired Klient Task.
  2. Click the **Change Resource** button in the toolbar.
  3. In the popup, type the name of each resource you want to add in the **Contributors** field, then select them from the results.
  4. Click **Save**.

-
- ![The Choose Assignees popup with the Contributors field open, several selected resources listed as chips below it, the Add To Existing Contributors option checked, and the Save button](https://klient.com/wp-content/uploads/2026/07/project-workspace-choose-assignee-modal-scaled.png)

For a more detailed view, you can also assign your team from the **Schedule** tab of the **Task Side Panel**:
-

  1. From the Workspace or Kanban, open the **Task Side Panel** for the desired Klient Task.
  2. Go to the **Schedule** tab.
  3. In the **Add Resource** field, type the team’s name and select it.

[Click here](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview#fDNACAkpzlW) for more details about assigning tasks from the Task Side Panel.

Teams are represented with a multiple people avatar in the search results:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002S61N&d=%2Fa%2FN30000001kTp%2F.uNsnicKpGdcTDo1lbd_DVZB2w7QGUlAnXK_F6EcczM&asPdf=false)

​

When you assign a task to a team, Klient automatically creates a **Task Assignment** for each active team member who is not already assigned to the task. If those resources were not already assigned to the related Klient Project, a **Project Assignment** is also created.

​

> **Note:** Once a team is assigned, each Task Assignment record behaves independently from the others. In other words, editing or deleting the assignment of a team member will not have any effect on the rest of the team’s assignments.

​

If the Klient Task already had a **Task Owner** at the time the team is assigned, this value will remain unchanged. Otherwise, the resource marked as **Team Lead** will be automatically set as Task Owner. If the team does not have a designated Team Lead or if the Team Lead is not a member of the team, the resource who has been on the team the longest will be the Task Owner.

-
-

# Related Articles

[Team - Object](https://klient.force.com/customer/s/article/Team-Object)

[Project Resource Team - Object](https://klient.force.com/customer/s/article/Project-Resource-Team-Object)

-
