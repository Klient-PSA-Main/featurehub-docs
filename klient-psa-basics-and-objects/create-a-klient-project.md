---
title: "Create a Klient Project"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3TCAW"
keywords: "create project, new klient project, start a project, project object, new project form, import project template, project fields, set up project, add a project, project details field set, create customer project, make a project"
---

# Create a Klient Project

> Discover the key elements of the Klient Project object and create the basic structure of your project.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3TCAW)*

---

##### Table Of Contents

- [Overview](#EHUACAdovZ8)
- [Prerequisites](#EHUACAXk986)

  - [Required Version](#EHUACAkS7WL)
  - [User Permissions](#EHUACANgUnt)

- [Navigate to Klient Projects](#EHUACA9HHsX)
- [Related Articles](#EHUACAbSLkw)

---

# Create a Klient Project

# Overview

Project management is one of the key features of Klient, and at the center of it all is a custom object called the **Klient Project**. In most cases, a majority of the actions you perform in Klient will be based off a Klient Project.

Klient Projects are very adaptable. They can be internal or customer-facing, billable or not, and they have a large number of fields where you can add as little or as much information as you need to make your work efficient.

You can think of the Klient Project as a box where you store every element related to your project. This box has many “compartments” – for tasks, assignments, worked hours, expenses, etc. – but what you put inside it is entirely up to you.

We will look at every component of the project in later chapters. For now, let’s focus on creating a new Klient Project.

# Prerequisites

## Required Version

This feature is available on all Klient versions. Klient v49.7 introduces a new interface to import projects and tasks, and assignments notifications by email.

## User Permissions

To create a Klient Project, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

# Navigate to Klient Projects

Access the Klient Projects tab via the App Launcher:

1. Click the **nine dots icon** in the top left corner to open the **App Launcher**.
2. Type `Klient Projects` in the search bar.
3. In the search results, under **Items**, select **Klient Projects**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HNAdA&d=%2Fa%2FN3000001066T%2FMypoqslaiPRPJPuTnrZb.Mlbx6MbgA_0Snjgjs9RYD4&asPdf=false)

​

# Create a Klient Project

Now, let’s create a new Klient Project! First, click the **New** button in the top right corner of the Klient Projects tab:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HNh8v&d=%2Fa%2FN30000010685%2FuodC4CTOHzizuxpzHlADZvYjb43l4jeRYecobFlj4sc&asPdf=false)

You will be taken to the **New Project form** screen:

![Screenshot 2024-07-22 160008.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HNVzN&d=%2Fa%2FN3000001069h%2Fz9HMsbzExAUq.2cvXfHKiH00y0R93F88SwGR_pCjyjY&asPdf=false)

> **Note:** The fields described in this article are part of the default fieldset controlling the New Project form that is created for you when you first install Klient. Your System Administrator can customize this fieldset. As a result, the fields you see may vary from this list.

​

Here, you can fill in all the fields that are relevant to your project:

- **Import button: **This buttonwill take you to the Import UI.

  - The **Import UI **is designed to simplify the process of importing project and task templates into your new projects.
  - The Import UI has 4 tabs allowing users to find templates or projects as applicable. Users can also easily choose the template or project based on their category.
  - To learn more about creating and using templates, read [Project and Task Templates](https://krowsoftware.my.site.com/customer/s/article/Project-and-Task-Templates).
  - **Note for earlier Klient versions:** The Import button is available on Klient v49.7 and later versions.

- **Project Name:** This will be used to identify the project throughout the platform, so make sure to pick a meaningful name. As a best practice, we recommend including the name of the customer in the project name (or a meaningful abbreviation of it). This is particularly helpful when you have many projects with similar names.

  - Project Name is the only **mandatory field** on this page. All other fields below are optional and can be edited at a later stage.

- **Project Owner:** By default, the Project Resource associated with the logged-in user will be defined as Owner, but you can select a different Project Resource by typing their name.
- **Project Team**: You can select one or several Project Resources who will be working on the project. Project Assignment records will be created for all the Project Resources selected here.
- **Notify by Email**: If you check this box, users assigned to the project with the **Project Team** field will receive an email informing them of this new assignment. **Note for earlier Klient versions:** The Notify by Email functionality is available on Klient v49.7 and later versions.
- **Account:** Select the customer associated with this project.
- **Project Type:** The two default options of this customizable picklist are **Internal** and **Customer**.
- **Billable:** If you check this box, you will be able to generate and send invoices to the customer selected under **Account**.
- **Billing Type:** Select the Billing Type that determines how to calculate the amounts to be billed for this project.

  - Billing Types are defined as part of the Onboarding Wizard; available options may vary.
  - To learn more, read our [Billing Types - Object](https://krowsoftware.my.site.com/customer/s/article/Billing-Type-Object) help article.

- **Rate Card:** Select a Project Rate Card that sets the different Bill Rates for the various roles Project Resources can have on this project.

  - Project Rate Card records are created as part of the Onboarding Wizard; available options may vary.
  - To learn more, read our [Project Rate Card - Object](https://krowsoftware.my.site.com/customer/s/article/Project-Rate-Card-Object) help article.

- **Currency:** Select the currency for all amounts within this Klient Project.
- **Project Start Date:** Indicate when the work on the project is expected to start. This is the date on which the assigned Project Resources will be able to start logging time on their timesheets.
- **Project Status:** By default, this field will be set to **Not Started**, but you can pick a different value here.
- **Description:** Enter some information to help Users understand the nature and scope of the project.
- **Estimated Project Hours:** Enter the number of work hours the project is expected to take to complete. This will come in useful when creating Project Assignments and tracking progress.
- **Expected Revenue:** Enter the estimated revenue of this project.
- **Budgeted Cost:** Enter the estimated cost of this project.
- **Default Scheduling Mode:** Select the Scheduling Mode that will be used by default for all Task Assignments within this Klient Project.

  - The scheduling mode can be manually edited for each Klient Task within the Klient Project.
  - To learn more, read our help article on [Scheduling Modes](https://krowsoftware.my.site.com/customer/s/article/Scheduling-Modes).

- **Global Project:** If this box is checked, all Project Resources will see be able to log time against this Klient Project in their timesheet whether they have a Project Assignment or not. It is not recommended to have billable projects marked as Global Projects.

When you are ready, click **Save** in the top right corner to create your Klient Project.

​

> **Note:** If you are cloning the Klient Project from a template or using Task Templates, the creation process may take a few minutes.

​

Once the project is created, you will be taken to the Klient Project page, from where you will be able to add tasks and assign Project Resources.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HNfv8&d=%2Fa%2FN300000106BJ%2FixJA90Yb_4BOz_T2fejVfbk8hrRwlqHZh1dOnSyvC88&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HN3Wf&d=%2Fa%2FN3000000zuYN%2FdZNFcUkEBRrls3_IJjeGDHRHSIOsLXm0JVwD8FpqKAY&asPdf=false)

# Related Articles

[Klient Project - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Project-Object)
