---
title: "Project and Task Templates"
type: "Help Article"
feature: ""
category: ""
published: "2026-04-15"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxgfCAC"
keywords: "project template, task template, create from template, reuse project structure, project and task templates, clone project assignments, copy assignment fields, project team clone, custom fields not copied"
---

# Project and Task Templates

> Set up templates that will help you create new Klient Projects and related Klient Tasks in only a few clicks.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxgfCAC)*

---

##### Table Of Contents

- [Overview](#KTLACAG2rR8)

  - [Project Templates and Task Templates](#KTLACAbaVIj)

- [Prerequisites](#KTLACAyvXtr)

  - [Required Version](#KTLACAKbof8)
  - [User Permissions](#KTLACAlodp2)
  - [Fields Sets and Custom Settings](#KTLACAWf9Y5)

- [Create Templates](#KTLACAcy5Uo)

  - [Create a Project Template](#KTLACAHd5Ar)
  - [Create a Task Template](#KTLACATD9Hb)

- [Share Templates](#KTLACAcXANW)
- [Use Templates](#KTLACAT14PI)

  - [Create a Klient Project from a Template](#KTLACAclJf3)
  -

- [Tips and Tricks](#KTLACAqjyId)
- [Related Articles](#KTLACAtO4Zf)

---

# Project and Task Templates

# Overview

As you create more and more projects in Klient, you might notice that some of them have a lot in common. For instance, many of your customer-facing projects probably have the same billing type, scheduling mode, currency, and so on. They might even have a very similar task architecture.

To help you accelerate the setup of new projects, Klient offers convenient **Project and Task Template **capabilities designed to eliminate repetitive work and unify your data structure. Instead of creating new Klient Projects and Klient Tasks from scratch, you can save common project configurations as templates and reuse them as many times as you need.

## Project Templates and Task Templates

When you clone a **Project Template**, a new Klient Project is created using the information added to the template: its populated project fields, its linked Klient Tasks and their related records, and its project team. Some records copy a fixed set of fields only. See [Fields Sets and Custom Settings](#Custom_setting) below for what is copied.

You also have the option to add **Task Templates** to a project. These are predefined Klient Task structures that do not include any project-level parameters. You can combine multiple Task Templates to create a single project, and even insert a Task Template into an existing Klient Project.

Read on to find out how to create your own Project and Task Templates, and how to use them when creating new Klient Projects.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To create and use templates, users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

## [Fields Sets and Custom Settings]

A **system administrator** can edit the following field sets to customize the fields that are cloned in templates:

- **Klient Project object:** The **Project Clone** field set determines which custom fields will be copied over to the new project when creating a project from a template.
- **Klient Task object:** The **Task Clone** field set determines which custom fields will be copied over to new tasks when creating a task template.
- **Project team:** When the template's project team is copied, each new Project Assignment receives the resource, role, user, cost rate, daily hours (Monday to Sunday) and project hours of the template assignment. Other Project Assignment fields, including your own custom fields, are not copied, and there is no clone field set for Project Assignment. If you need other assignment values on the new project, set them after import, for example with a record-triggered flow on Project Assignment.

The following **Klient Trigger** custom settings can also affect templates:

- **Disable Default Task Owner Assignment:** Checking this setting prevents Klient Tasks from automatically being assigned to the default owner upon creation, including when task templates are used.

# Create Templates

## Create a Project Template

Project Templates are created the same way you would create any other Klient Project:

1. Go to the **Klient Projects** tab and click **New** in the toolbar.
2. On the **New Project** form, fill out all the information you wish to include in your template.

  1. For more details on how to create a new project, read [Create a Klient Project](https://krowsoftware.my.site.com/customer/s/article/Create-a-Klient-Project).
  2. ***Note:** Some particularities apply to Project Templates whose **Default Scheduling Mode** is set to **Manual**. See [Scheduling Modes](https://krowsoftware.my.site.com/customer/s/article/Scheduling-Modes#GIWACAHs36I) for more details.*

3. Click **Save** to create the project.
4. On the **Klient Project Details** page, click the **Edit** button in the toolbar.
5. Scroll down to the **Configuration** section and check either (or both) of the following boxes:

  1. **Project Template:** You will be the only one who can use this template.
  2. **Public Template:** Other users will be able to use this template. See [Share Templates](#ShareTemplates.) below for more details.

![image (5).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CaVx&feoid=00N1P00000A2Spm&refid=0EMN300000HD0rd)

​

1. Click **Save**.

> **Note:** Once a Klient Project is marked as a Template, it will no longer appear in My Timesheets or in the Resource Planner, regardless of any existing Project or Task Assignment.

## Create a Task Template

A **Task Template** is a structure of Klient Tasks and subtasks that can be added to new and existing Klient Projects. Because Task Templates are considered as a group and not individually, they are defined at the Klient Project level.

​

You can create a Task Template from a regular Klient Project or from a Project Template. Here is how:

1. Navigate to the desired **Klient Project** or create a new one.
2. Click **Workspace** or **Kanban** in the toolbar.

  - [Click here](https://krowsoftware.my.site.com/customer/s/article/Create-Klient-Tasks-from-the-Project-Workspace) to learn how to create Klient Tasks from the **Project Workspace**.
  - [Click here](https://krowsoftware.my.site.com/customer/s/article/Create-Klient-Tasks-from-the-Project-Kanban) to learn how to create Klient Tasks from the **Project Kanban**.

![image (3).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CaVx&feoid=00N1P00000A2Spm&refid=0EMN300000HD0tF)

1. Create the desired **Klient Task structure** and add all the information you wish to include in your template.

  - Task Templates can include related records such as Task Assignments and Checklists, which will be cloned along the Klient Tasks when you use the template.

2. Go back to the **Klient Project Details** page an click the **Edit** button in the toolbar.
3. Scroll down to the **Configuration** section and check the **Task Template** box.
4. Click **Save**.

> **Note:** If the value of a custom field does not get carried over from a template to a new project or task, it might be because that field has not been added to the proper field set. See the [Custom Settings](#Custom_setting) section above for more details.

# [Share Templates]

The following visibility settings apply to the templates created in Klient:

- **Project Templates** are private. Only the project** Owner** can use this template to create new projects.

  - You can transfer the visibility of those templates to a different Project Resource by assigning them as the Owner of the template project.

- **Public Templates** can be used by any Project Resource linked to the Organization related to the template project.

  - If no Organization is specified in the template project, then anyone in your Klient environment with the required permissions can use the template.

- **Task **templates are accessible to anyone in your Klient environment with the required permissions to create new projects.

# Use Templates

## Create a Klient Project from a Template

Once your templates are all set, you can start using them to create new Klient Projects even faster.

1. Go to the **Klient Projects** tab and click **New** in the toolbar.
2. In the **Project Name** field, enter a significant name for your project.
3. Click on the **Import **Button.

![Import Button.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CaVx&feoid=00N1P00000A2Spm&refid=0EMN300000HD12v)

​

1. The** Import **button on the new project page will take you to the Import UI. Here you have the option to select from a project template, a task template, existing projects and Klient Marketplace template

![K - Clone Project-Task Template UI-Image - 2.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CaVx&feoid=00N1P00000A2Spm&refid=0EMN300000HD14X)

  1. Users can view the template or project details by clicking the name or the "i" icon.

![K - Clone Project-Task Template UI-Image - 4 (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CaVx&feoid=00N1P00000A2Spm&refid=0EMN300000HD169)

1. Users can add templates directly by clicking the "+" icon or the Add button.

Selected templates and projects will be shown as below which can be applied to the project.

![Screenshot 2024-07-19 161936.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CaVx&feoid=00N1P00000A2Spm&refid=0EMN300000HD17l)

1. You can re-order the template by drag and drop. The project header information will be retrieved from the first template
2. Click the **Apply to Project **button. The selected templates will be shown on the Project creation page.

![Screenshot 2024-07-19 161633.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CaVx&feoid=00N1P00000A2Spm&refid=0EMN300000HD19N)

1. Click **Save**

Upon project creation, all relevant project fields will be populated with the information from the template.

## Add Task Templates to a Klient Project

You can add Task Templates to an **existing project**:

1. On the Klient Project Details page, click **Insert Task Template** in the toolbar.

![rtaImage.jpg](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CaVx&feoid=00N1P00000A2Spm&refid=0EMN300000HD1HR)

1. Select one or several templates in the list of available Task Templates.
2. Click **Insert Template Into Project**.

A copy of the selected task structure(s) will be added to the Klient Project.

# Tips and Tricks

- The **Template Project** field of a Klient Project record indicates the name of the template used to create the project, if applicable.
- Since you can add **multiple Task Templates** to a single project, it is recommended to create several smaller Klient Task structures and combine them as needed, rather than building a complex framework that needs to be edited each time.
- If you add Task Assignments to a Task Template, it is highly recommended to use **Placeholder** resources, otherwise all projects and tasks created using the template will automatically be assigned to the designated Project Resources.
- **Updating** a Project or Task Template will have no effect on existing Klient Projects created from this template. The changes will only be reflected in projects created after the update.

# Related Articles

[Create a Klient Project](https://krowsoftware.my.site.com/customer/s/article/Create-a-Klient-Project)

[Create Klient Tasks from the Project Workspace](https://krowsoftware.my.site.com/customer/s/article/Create-Klient-Tasks-from-the-Project-Workspace)

[Create Klient Tasks from the Project Kanban](https://krowsoftware.my.site.com/customer/s/article/Create-Klient-Tasks-from-the-Project-Kanban)

[Klient Project - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Project-Object)

[Klient Task - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Task-Object)
