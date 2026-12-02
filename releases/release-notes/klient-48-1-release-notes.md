---
title: "Klient 48.1 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QjBKAU"
keywords: ""
---

# Klient 48.1 Release Notes

> This release includes exciting new features such as the ability to export the Workspace Gantt, new save options for the Task Side Panel as well as enhancements to our Advisory Bar and Onboarding Wizard. We also made mino

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QjBKAU)*

---

Released on: 30 June 2023

# Advisory Bar Enhancements

Following the limited release of our **Advisory Bar** earlier this year, we are now extending the scope and capabilities of this helpful tool so that all Klient users can benefit from it!

The Advisory Bar is a **Lightning Web Component** that conveniently helps you get the support you need directly from the Klient interface. By browsing its different tabs, you can:

- Find curated **help articles** based on the page you are on
- Watch helpful **video tutorials** from our K-University professors
- Contact a **Klient Advisor** through the Case creation form *(Admin users only)*
- View **Release Notes** and be notified when a new Klient version is available

The Advisory Bar is available out of the box on select Klient pages, with a customizable theme. Read [Configure the Advisory Bar](https://krowsoftware.my.site.com/customer/s/article/Configure-the-Advisory-Bar) to learn more.

# Workspace Export

You can now **export the New Workspace Gantt View** to multiple file formats, including **CSV**, **PNG**, **MS Project**, and **PDF**, for seamless collaboration and communication with external partners. Simply click the new Export button on the desired Workspace and select a format to instantly generate the file.

**Note:** You need to enable the **Klient Configuration** Custom Setting **Allow Gantt Export** in order to use this feature. Please note that using the Export feature requires sharing your Project data with a third party for processing purposes.

# Task Side Panel - Save Feature Improvements

Manage your tasks more efficiently and stay on top of your to-do list thanks to these improvements to the **Task Side Panel's Save options**:

- We increased the visibility of the **Save** button by putting an additional button in the panel header.
- When you open a new Task in the side panel, a **warning message** displays to make sure you don't accidentally lose unsaved changes.
- New **keyboard shortcuts** allow you to Save, Close, or Save and Close the panel, or even Delete the Task.

To learn more, read [Task Side Panel Overview](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview).

# Further Enhancements to the Onboarding Wizard

We made additional improvements to the Onboarding Wizard so that the tool is clearer and easier to navigate, thus accelerating your onboarding journey.

- Our new and improved **Advisory Bar** now displays curated help articles based on the tab you are viewing.
- The Wizard's home page now provides more information about the tool, so that you know what to expect.
-  Users added to the **Klient Admin** permission set group can download CSV templates available from the Onboarding Wizard.

  - Simply click any **Upload CSV** button within the Wizard, then select **Download CSV Template** to begin downloading.

- If you have already created **Billing Types** in your environment, the Wizard now shows all existing records when you load the Billing Types screen.
- **Holiday Schedules** and **Holiday Dates** are no longer mandatory as part of the Onboarding Wizard.
- We edited the headers to indicate more clearly whether each object is **mandatory or optional**.

To learn more, read [Setup Klient with the Onboarding Wizard](https://krowsoftware.my.site.com/customer/s/article/Onboarding-Wizard).

# New Workspace - Enhancements and Fixes

As part of our efforts to deliver an outstanding user experience, we made the improvements below to the **New Workspace**.

To add the New Workspace to your environment, read our help resources on the [New Project Workspace](https://krowsoftware.my.site.com/customer/s/article/How-can-I-try-the-new-Project-Workspace) and the [New Global Workspace](https://krowsoftware.my.site.com/customer/s/article/How-can-I-try-the-new-Global-Workspace).

## Workspace Task shortcut on Community - C00008454

**Community users** can now access Klient Task records from the Project Workspace by clicking the shortcut icon on the left end of any task row.

## Prevent column order changes while the Workspace is loading

To avoid potential errors, we added a process that prevents users from changing the order of columns while the Workspace is loading.

## Loading the Archived Projects filter on Global Workspace - C00008508

To optimize loading time, we edited the Global Workspace **Archived Projects** filter view so that all Klient Projects are collapsed by default.

## Grid View limitations when filters are applied

To prevent issues with the hierarchy of subtasks, when one or several filters are applied in the new Workspace Grid View, you cannot click and drag Klient Tasks to reorder them, indent/outdent them, or expand/collapse levels using the right-click menu.

## Hide Other Project Columns on Project Workspace

Users can no longer add Klient Project fields as columns when viewing the New Project Workspace in Grid view.

# Operation Fix it - V48.1

We are constantly improving our product and fixing issues found by our developers or communicated by our customer success team. Starting with Klient version 46 and continuing up to version 48, we are doing a correction blitz in our systems. This is the list of fixes brought to you with this release.

## Fixed the Created Date formatting issue in the Workspace - C00008102

## Warning message when deleting multiple Klient Tasks - C00007192

When deleting a parent Task and its subtasks from the Project Workspace, the warning message now indicates the **total number** of Klient Tasks about to be deleted to avoid confusion.

## Roles added to Rate Cards in the Onboarding Wizard - C00008740

We updated the Onboarding Wizard's **Rate Card** edit interface to show more clearly which active Roles are included in the Rate Card and which ones are available to add.

## Onboarding Wizard Back to List button - C00008839

We added a **Back to List** button in Onboarding Wizard tabs that show multiple interfaces. After clicking on a record to view or edit its details, you can now click that button to return to the main object list.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
