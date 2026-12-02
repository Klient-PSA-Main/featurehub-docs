---
title: "Klient 48.3 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QmPKAU"
keywords: ""
---

# Klient 48.3 Release Notes

> This new Klient version presents exciting new features, including improvements to the Global and Project Kanban, further enhancements of our Survey features, the ability to send Project Status Reports directly from the i

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QmPKAU)*

---

Released on: 22 August 2023

# Kanban - Enhancements and Fixes

We are constantly striving to improve our platform in order to streamline your daily activities. In this release, we focused on the **Project Kanban** and **Global Kanban** interfaces, introducing the following improvements.

For more information, read [Project Kanban Overview](https://klient.force.com/customer/s/article/Project-Kanban-Overview) and [Global Kanban Overview](https://klient.force.com/customer/s/article/Global-Kanban-Overview).

## Editable fields on Kanban cards

Certain fields are now editable directly from the Kanban. Users with the appropriate permissions can edit **Picklists**, **Dates**, **Numbers**, **Text** fields and **Checkboxes** added to Kanban Cards.

## Move Task button

With the new **Move Task** button, available on any Task Card in the Kanban, you can easily change the position of a Klient Task within the project hierarchy. Simply select the desired parent in the task hierarchy, and your Task will be moved instantly.

## Time Icon color change

The **Time icon** is now always visible in the bottom right corner of Kanban Cards. The icon will turn **blue** if at least one time entry has been logged against the task; otherwise, it will remain **grey**.

## New Issue field on Klient Task object

We added the **Issue** lookup field to the Klient Task object, which references the Issue record at the origin of the Task, when applicable. This field can now be added to Kanban cards for tracking or filtering purposes.

## Task Side Panel - Sub-Task Details field set

With the new **Sub-Task Details** field set of the **Klient Task** object, you can determine which fields are visible in the **Sub-Task tab** of the Task Side Panel as well as in the Sub-Task creation form.

## Task Side Panel - Read-Only fields

We improved the appearance of **read-only fields**, including formula fields, in the Task Side Panel, so that users can clearly know what information they can edit.

## Task Side Panel - Tab settings

We updated the **Klient User Configuration** custom settings pertaining to tab visibility in the Task Side Panel so that they are applied consistently across the platform. This means that, whether you are accessing the panel from the Kanban or the Workspace, it will open on the the tab selected as **Default**, and any tab set to **Disable** will be hidden.

***Note: The Predecessor tab remains available in the Workspace only, and the Files tab remains available in the Kanban only.*

For full details about custom settings affecting the Task Side Panel, read [Task Side Panel Overview](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview).

# Survey - Enhancements and Fixes

Gather feedback more efficently in order to make well-informed business decisions! For this release, we worked hard on improving Klient's **Survey** feature, and we are proud to introduce the enhancements and fixes described below.

For more information, read [Configure Klient Surveys](https://krowsoftware.my.site.com/customer/s/article/Configure-Klient-Surveys) and [Create a Klient Survey](https://krowsoftware.my.site.com/customer/s/article/Create-a-Klient-Survey).

## Embed NPS/CSAT Question Directly in Survey Email

To simplify the process for survey responders and improve answer rates, you can now **embed a question** directly in the survey email! Just specify which question you wish to include when creating the survey and use a Visualforce email template containing our new question component. The recipients will be able to save time by answering the question directly from their inbox!

## Customizable Scale Labels for NPS Questions

It is now possible to modify the Low and High labels for NPS Survey Questions. While the default values remain **Not at all likely** and **Extremely likely**, you can now easily adapt the wording to fit your question.

**Uprade Consideration:** Users upgrading from a prior Klient version need to enable **Read** permissions for these two new fields in the **Survey Site Guest User** profile. See [Configure Klient Surveys](https://krowsoftware.lightning.force.com/lightning/r/Knowledge__kav/ka04z000000Hs2RAAS/view) for more details.

## Picklist Response Field added to Report Type - C00008501

The Klient Survey Answer object field **Picklist Response** is now available for use in the report type **Surveys with Survey Responses with Survey Question Responses**.

# Send Project Status Report by Email

Thanks to the new **Send Email** button added to the Preview screen, you can send **Project Status Reports** effortlessly to customers and stakeholders. All you need to do is select an email template and one or several contacts; the PDF will be sent as an attachment and saved as a related file on the record.

We also fixed an issue that prevented ampersands (&) and other special characters from displaying properly in the Project Status Report's Task lists.

To learn more, read [Create and Share a Project Status Report](https://krowsoftware.my.site.com/customer/s/article/Create-and-Share-a-Project-Status-Report).

# Invoice PDF Preview Page

A new and improved **Preview Invoice PDF** page is now available as a Beta feature!

Accessible from the Invoice record, the new **Preview PDF** page allows you to see an HTML version of the Invoice where you can easily review the content. From this page, you can then effortlessly download the Invoice PDF on your device, save it to the Invoice's related files or send it by email.

We also reinstated some customization options that were available on earlier Klient versions:

- Add, remove and reorder the fields in the **Invoice Fieldset** to customize the Invoice PDF header.
- Use the **Klient Invoice** custom setting **Font Size** to define the size of all text contained in the Invoice PDF.﻿

At the moment, this feature is only available as a **Beta release**. Click [here](https://klient.force.com/customer/s/article/How-can-I-try-the-new-beta-invoice-PDF-layout) for detailed instructions on how to try it out in your organization.

**Known Issues:** Some text may appear in bold when previewing the Invoice PDF within Salesforce. However, it displays normally in the downloaded PDF.

# New Buttons on Resource Planner and Project Resource Plan

Additional view options are now available on the **Resource Planner** and Project-level **Resource Plan** thanks to these new buttons:

- **Expand/Collapse All:** Instantly expand or collapse all available rows of the Planner.
- **Load More:** The look of this button, which allows you to load additional rows in the Planner, has been updated for clarity purposes.

  - ***Note: The Load More button is hidden when all available rows are visible.*

- **Refresh:** Make sure you are viewing the latest data thanks to this new button that refreshes the screen without modifying your current view state.

# Refresh Button on Workspace

With the new **Refresh** button accessible from the Workspace header, you can easily view the latest data for all visible fields in the Project Workspace or Global Workspace.

***Note: This feature is only offered in the New Workspace, available as of Klient v43.7. Read our instructions if you wish to add the *[*New Project Workspace*](https://krowsoftware.my.site.com/customer/s/article/How-can-I-try-the-new-Project-Workspace)* and the *[*New Global Workspace*](https://krowsoftware.my.site.com/customer/s/article/How-can-I-try-the-new-Global-Workspace)* to your environment.*

# Operation Fix It - V48.3

We are constantly improving our product and fixing issues found by our developers or communicated to our customer success team. Starting with Klient version 46 and continuing up to version 48, we are doing a correction blitz in our systems. This is the list of fixes brought to you with this release.

## Renamed Project filter in Global Workspace - C00008734

For clarity purposes, the Global Workspace predefined project filter **Archive Projects** has been renamed **Archived Projects**.

## Data from custom text fields now showing in New Workspace - C00009885

We fixed an issue that prevented data from displaying properly in the New Workspace when columns are added to the Grid.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
