---
title: "Klient 48.8 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QuTKAU"
keywords: ""
---

# Klient 48.8 Release Notes

> This release presents several noteworthy product updates that you do not want to miss! ﻿Keep reading below to learn more about our revamped Team management features, improvements to the Resource Planner and Onboarding Wi

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QuTKAU)*

---

Released on: 9 November 2023

# Teams Enhancements

Get ready for a truly seamless experience when managing your teams in Klient!

We improved the synchronization between the **Team** and **Project Resource Team** objects to simplify team management. You can now add or remove team members directly from the corresponding **Team** or **Project Resource** record pages, and Klient makes all the necessary adjustments in the background.

Additionally, the **Team** field of the **Project Resource** object has been relabeled to **Primary Team** to better reflect the data it presents. We advise you to review the content of this field for your existing team resources.

For more details, read [Create and Manage Teams](https://klient.force.com/customer/s/article/Create-and-Manage-Teams).

# Assign Teams from the Task Side Panel

You can now instantly assign a team of resources to a project from the **Schedule** tab of the **Task Side Panel**. All you need to do is select the desired team in the **Add Resource** search bar, and Klient will automatically create Task Assignments for all the active Project Resources in the team.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000001sTdx&d=%2Fa%2FN30000001A5N%2FSE0N0ZC7mTtJXuNTyVkz1WuC3vi3zJEoP4.8BJiMDIE&asPdf=false)

# Maintain Resource Planner View State

Updating projects from the **Resource Planner** or the **Resource Plan** can sometimes cause the page to refresh to display new information. When this happens, Klient helps you stay focused on your work by saving the **view state**, so that you stay exactly where you are without needing to scroll back from the top of the page.

# Assign Tasks from the Resource Planner

It is now possible to assign tasks directly from the **Resource Planner** and the project-level **Resource Plan**!

The **Edit Project For Resource** popup – accessible by clicking the pencil icon next to a project or resource – now contains a new **Add Task Assignment** tab where you can select a Klient Task and specify all other required information to create the assignment.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000001sNf4&d=%2Fa%2FN30000001A6z%2F2PBj7UJBTPg49P14A7nTUo_bfYiQQLw305ggandS6EA&asPdf=false)

# Manual Scheduling Mode

Take control of your team's work schedules with the new **Manual scheduling mode**! When this mode is enabled for a Klient Project, you can make changes to its tasks and assignments without automatically updating the existing Task Assignments' dates and schedules, allowing you to fully take charge of your resources' assignment schedules.

***Note: Some configuration steps are required in order to use the Manual scheduling mode after upgrading. See our *[*Upgrade Considerations*](https://krowsoftware.my.site.com/customer/s/article/Scheduling-Modes#GIWACAsCK8s)* for more information.*

To learn more, read our [Scheduling Modes](https://klient.force.com/customer/s/article/Scheduling-Modes) help article.

# Invoice PDF Preview Page Now Generally Available

Our new **Invoice PDF Preview Page**, which was offered as a Beta feature since [release 48.3](https://krowsoftware.my.site.com/customer/s/release-notes?c__navigationid=613048347a30303030307361326835454141), is now officially available to all Klient users!

Accessible from any Invoice record, the **Preview PDF** page presents an HTML version of the Invoice, allowing you to review its content before generating the Invoice PDF. We also added options to download the PDF on your device, save it to the Invoice's related files or send it by email.

**Important Note:** If you notice a discrepancy in your invoices' sequential numbering after upgrading, you may need to adjust some custom settings. Read [Why is the numbering of my Invoice PDFs misaligned?](https://krowsoftware.my.site.com/customer/s/article/Why-is-the-numbering-of-my-Invoice-PDFs-misaligned) for full details.

Read [Send an Invoice PDF to Your Customer](https://klient.force.com/customer/s/article/Send-an-Invoice-PDF-to-Your-Customer) for more information.

# Onboarding Wizard Enhancements

The **Onboarding Wizard** is a key feature for users setting up their environment, which is why we always make sure it is the best it can be!

In this release, we present a few updates that make this tool easier to use, especially for new Klient users.

Read below to get all the details. For more information about the Onboarding Wizard, read [Set up Klient with the Onboarding Wizard](https://krowsoftware.my.site.com/customer/s/article/Onboarding-Wizard).

## Updated Introduction Page

We added some helpful information on the **Introduction Page**, which the very first page you see when you access the Onboarding Wizard. You can now read further details about the goal of the Wizard, the way it works and its mandatory steps. We also provide you with a link to download all our available **CSV templates** that will help you complete the Wizard faster.

## New Tab Order and Descriptions

We made some slight changes to the order of the Wizard's tabs so that your setup experience follows a more logical progression. We also moved the description of each tab from a tool tip to a more visible location directly under the header to offer you better guidance where you need it the most.

## Improved Options for Billing Types

The **Billing Types** tab of the Wizard now presents a clearer view of existing Billing Type records: as well as any Billing Methods available to create new ones.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002DhHP&d=%2Fa%2FN30000001VBR%2Fm4vutcVPLzeV65VrlitH.yxlbVfyNy7eDVXnHS8hdQs&asPdf=false)

Billing Types that are currently in use in at least one Klient Project are marked as **Active** and cannot be deleted.

The **Available Billing Methods** table now shows Billing Methods that have not yet been associated with a Billing Type.

## Display Inactive Project Roles

The **Project Roles** tab of the Wizard now displays all existing roles, including those set as **Inactive**. We also added an **Active** column to the table, where you can view and toggle the status of each role.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002E241&d=%2Fa%2FN30000001VGH%2FS0dmKltz_s0xvcOrxXGqDQhh75KuWlGF_EYt.SOHbow&asPdf=false)

## Display Active Status in Rate Cards Tab

Similarly, the **Rate Cards** tab now contains an **Active** column that indicates whether each Project Rate Card is currently active.

Additionally, when you click a Project Rate Card to view its **details**, a checkbox next to each role indicates the Active status of the role. You also have the possibility to add existing active roles to the Project Rate Card by selecting them in the **Available Project Rate Card Roles** list.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002DsBD&d=%2Fa%2FN30000001VHt%2Fl73dMy82ubLo.RkbWyPKw1o2MP2ltK9oG.hN1fyJuao&asPdf=false)

# Adjust WBS Column Width in Workspace

You can now adjust the width of the **Work Breakdown Structure (WBS)** column in the **Workspace**. This allows you to view the full content of the column, even in projects with a very intricate hierarchy.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000001sRVl&d=%2Fa%2FN30000001A8b%2FXrM6A1ceFZSLaJ2rAL3k1u_RzrsDjEBmlKIJJ7lJSVE&asPdf=false)

# Operation Fix It - v48.8

We are constantly improving our product and fixing issues found by our developers or communicated to our customer success team. Starting with Klient version 46 and continuing up to version 48, we are doing a correction blitz in our systems. This is the list of fixes brought to you with this release.

## "None" Picklist Value in Workspace Grid - C00005948

All picklist columns in the **Workspace Grid** now have an available **None** option. Selecting this value resets the corresponding field to a blank state.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N30000021Fdc&d=%2Fa%2FN30000001HV3%2FjVrSxrQ5QO2sbHURrPannsQqMOBOrN.CUXVoIw_JGws&asPdf=false)

## Displaying Zero Values in the Workspace Grid - C00010350

In order to be distinguishable from blank fields, **number fields** with a value of zero now display the number **0** in the **Workspace Grid**.

## Open the Schedule Tab by Double-clicking the Assignee Column in Workspace

Either single-clicking or double-clicking the **Assignee** column of the Workspace now opens the Task Side Panel directly in the **Schedule** tab.

## Hide Notes Field When Notes Are Disabled

The **Notes** field is now hidden from the **Task Side Panel** Time tab and from the **Quick Time Entry** tool when the custom setting Klient Timesheet Configuration > **Disable Notes** is enabled.

For clarity, we also updated the **help text** for this custom setting to the following:

*If checked, Notes icons will not be visible and users will not be able to add notes on My Timesheets, Mobile Timesheets, the Time tab of the Task Side Panel and the Quick Time Entry component.*

## Copy Timesheet from Previous Week with Edited Billable Status - C00010126

If you modify the **Billable status** of a Klient Task against which time has been logged, then use the **Copy From Previous Week** button on a Timesheet, newly created time entries now inherit the modified Billable status of the Klient Task.

## Remove Unassigned Tasks When Copying Timesheet From Previous Week - C00010061

When the **Display Assigned Tasks Only** custom setting is enabled, projects and tasks for which the resource's assignment was removed are no longer available on **My Timesheets** when the user clicks the **Copy From Previous Week** button.

## Editing Time Off and Recalculating Timesheet Splits - C00009896

**Timesheet Splits** are now automatically recalculated when the Start or End Date of a corresponding **unapproved Time Off** is modified. Furthermore, we added a validation rule to prevent users from editing Time Off records once they have been approved.

## New Assignment Rate Starting on Effective Date - C00009909

If a new **Assignment Rate** becomes effective in the middle of a week when a resource has already logged time against the related project, a new Timesheet row is now created for any additional hours to which the updated rate applies.

## Fixed Bold Text in Invoice PDF Preview Page

We fixed an issue that caused some of the text on the **Preview Invoice PDF** page to incorrectly appear in bold. The text formatting in the preview now accurately represents the appearance of the downloaded file.

## Project Status Report with Comma in Project Name - C00009889

We fixed an error that prevented users from generating a **Project Status Report** for Klient Projects whose name includes a comma. These can now be created without issue.

## Project Status Filter in Resource Planner - C00010154

We applied a fix to the **Project Status** filter of the **Resource Planner** so that all relevant search results are returned when capitalization is used.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N30000022zUU&d=%2Fa%2FN30000001JIL%2FYnIND6F3rHhU4NbGok4uqDu6LWyS9QZp89jjK3ZBjZo&asPdf=false)

## Adjust Alignment of Survey Question Low Label

To improve the appearance of questions in surveys and emails, we corrected the alignment of the **Low Label** for NPS-type Klient Survey Questions.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
