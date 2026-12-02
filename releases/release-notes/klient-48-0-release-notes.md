---
title: "Klient 48.0 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QfxKAE"
keywords: ""
---

# Klient 48.0 Release Notes

> This major release introduces exciting new features such as the ability to split a Task Assignment, added capabilities to our Close Time Entry feature, the mapping of Account codes and Tax Types with Xero, enhancements t

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QfxKAE)*

---

Released on: 24 May 2023

# Task Assignment Split

Enhance your project management capabilities with our new **Task Assignment Split** feature! Re-assign part of an assignment to a new Project Resource based on a date range, in order to gain more control and flexibility over your team's workload distribution. Task Assignments Splitis a powerful tool for situations where you need to assign the work to a different resource, but only for a portion of the original assignment period.

Read our [Split Task Assignments](https://krowsoftware.my.site.com/customer/s/article/Split-Task-Assignments) help article to find out more about this feature.

# Close Time Entry

Say goodbye to inaccurate time tracking and hello to streamlined project management with our new time entry closing feature, which ensures your team's efforts are logged against the right task.

New **Close Time Entry** checkbox fields have been added to different objects in order to hide records from My Timesheet and prevent users from logging time. Checking this box at different levels will serve different purposes:

- **Task Assignment:** Prevents one specific Project Resource from logging time against a specific Klient Task.
- **Project Assignment:** Prevents one specific Project Resource from logging time against a Klient Project.
- **Klient Task:** Prevents all Project Resources from logging time against a specific Klient Task.

# Customer Permission Set Group

We are excited to announce the Beta release of a new Klient Permission Set group! With the **Klient Customer Permission Set group**, your customers can now access Klient features within a Community.

This new Permission Set group includes the following Permission Sets:

- Klient Project Management Customer
- Klient Billing and Invoicing Customer

Users added to this group will have access to the following features:

- Klient Projects
- Klient Tasks
- Project Workspace
- Invoices

**Contact our support team** to try out this Beta feature before its general release! For more details on this Permission Set Group, review Klient’s [Permission Set Grid](https://docs.google.com/spreadsheets/d/1ZyTIclkIeKP1loL3TDosqlaNP5U5kK_t/edit#gid=113283850&range=A1).

# Enhance Project Status Report

Take your project status reporting efforts to the next level!

You can now add images and rich text to your status reports, and customize the tasks showcase. creating stunning visual representations of your team's progress. You also have better control of the fields displayed in the report, including its header.

Read our [Project Status Report](https://klient.force.com/customer/s/article/Create-and-Share-a-Project-Status-Report) help article to learn more.

If you need help setting up the report for your environment, read [Configure the Project Status Report](https://klient.force.com/customer/s/article/Configure-the-Project-Status-Report).

**IMPORTANT UPGRADE CONSIDERATION:** If you are upgrading from an earlier Klient version, note that hard-coded fields previously appearing in the Project Status Report's header will not be automatically added to the **Project Summary** field set. Please verify the content of this field set and add the desired fields as needed. Read [Configure the Project Status Report](https://klient.force.com/customer/s/article/Configure-the-Project-Status-Report) for more details.

# Xero Account Code Mapping & Tax Type

Streamline your accounting workflow and save time with our latest Xero integration update:

- Use** Account Code Mapping** directly on Invoice items or Vendor Invoice items to override the default account codes which grants the added flexibility that each individual lines are automatically routed to the correct GL account in Xero.
- New **Tax Type** picklists allow you to optionally override the tax type of each individual invoice item. The selected tax type must be valid for the selected account code. If no tax type is specified, Xero will take the default tax type for the account code.

# Enhancements to the Onboarding Wizard

Thanks to these improvements to our Onboarding Wizard, setting up your Klient environment is now a piece of cake!

- Define **invoice formatting settings** to give your customers a unified invoicing experience.
- Easily navigate through the wizard using new **keyboard shortcuts**.
- Track **Skills** and **Proficiency Ratings** from within the Wizard.
- Instantly access support resources, articles and videos from our integrated **Advisory bar**.

To learn more, read our help article about the [Onboarding Wizard](https://krowsoftware.my.site.com/customer/s/article/Onboarding-Wizard).

# Operation Fix it - V48

We are constantly improving our product and fixing issues found by our developers or communicated by our customer success team. Starting with Klient version 46 and continuing up to version 48, we are doing a correction blitz in our systems. This is the list of fixes brought to you with this release.

## Negative values are no longer saved on My Timesheets - C00007321

## Closed and Archived assignments hidden from the TAS component in My Timesheets - C00007806

Task lines no longer appear in the TAS component of My Timesheets if they are related to closed Task Assignments, closed Project Assignments, archived Klient Projects, or records marked as Closed for Time Entry.

## Closed Task Assignments hidden from My Timesheets - C00006891

If a Task Assignment is marked as **Closed for Time Entry**, the corresponding Klient Task will no longer be available in **My Timesheets** for the related Project Resource.

## Log Time component now hidden from unassigned Project Resources - C00007003

Project Resources who do not have a Project Assignment for a specific Klient Project are now unable to load the **Log Time** component on related Klient Tasks.

## Fixed a validation preventing Task Owner to log time - C00008018

We fixed a validation that was preventing the task owner from logging time when another resource had a Task Assignment that was Closed for time entry.

## Added validation rule when editing Project Assignments - C00007657

When changing the **Role** of a Project Assignment from its Details page, you will now see an error message if a Project Assignment with this newly selected Role already exists for the related Project Resource.

## Fields now sorted alphabetically in the Workspace Task filter drop-down menu - C00007426

## Fixed issue with Dates in the Invoice Workspace - C00007672

The Date fields in the **Invoice Workspace** now match the corresponding dates for each Invoice Line Item on the Invoice.

## Fixed scheduling issue in the Task Side Panel - C00007769

Task Assignments now save properly when created from the **Task Side Panel**, by clicking the **calendar icon** in the **Schedule tab**.

## Fixed Global Resource Planner display inconsistencies - C00008148

In Project view, the Global Resource Planner now displays the same Project list in **Hr** and **%** modes, including when filters and presets are applied.

## Fixed the display of LwcCreateNotes component - C00007644

The Notes Body displayed in the **LwcCreateNotes** component is now cut off according to the size of the layout so that the action icons remain visible.

## Fixed the tracking of Expenses and Timesheet Splits added to a Vendor Invoice - C00008092

The **Vendor Paid** field of Expense Items and Timesheet Splits now gets automatically checked when these expenses and time entries are included on a Vendor Invoice. This ensures that these expenses and time entries will not be added to subsequent Vendor Invoices once they have been included on a Vendor Invoice.

## Contract Line Item Invoiced Amount now matches Project Invoiced Amount - C00007682

The **Invoiced Amount** field of a **Contract Line Item** record now updates accordingly when line items are un-included or re-included on a related Invoice, so that it matches the Invoiced Amount field on the corresponding Klient Project.

## Invoice PDF enhancements

We made various minor improvements to the layout of the **Invoice PDF** to ensure that your customers always receive a clear, professional-looking document.

## Klient User can now search for resources within Resource Requests - C00006740

The **Klient User** permission set now includes **Read** permission on the **Project Role Skills** object as well as on its **Skill & Certification** field, allowing the user to search for resources when using Ressource Requests.

## Resource Request Status update - C00006783

The **Status** field of Resource Requests and Project Assignments now updates accordingly when a Project Resource is proposed or booked.

## Error Messages added to Survey configuration - C00003620

When creating or editing a Survey, an error message now displays, as applicable, to inform you of any invalid data you may have entered in a field.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
