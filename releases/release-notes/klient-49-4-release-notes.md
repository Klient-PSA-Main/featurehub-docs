---
title: "Klient 49.4 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002RFRKA2"
keywords: ""
---

# Klient 49.4 Release Notes

> Our latest release introduces features designed to make your workflows efficient. Seamlessly identify and address rejected timesheet splits on My Timesheet page, while adding new full-screen viewing option in the Resourc

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002RFRKA2)*

---

Released on: 20 May 2024

# Enhanced My Timesheet Usability: Visual Cue for Rejected Timesheet Splits

Instantly spot rejected timesheet splits with red cell color on My Timesheet page, streamlining re-submission for seamless user experience. When custom settings **'Mass Timesheet Approval By Split**' and** 'Enable Split Approval Process' **are enabled , the rejected Timesheet cells will display a **red **background color.

We've made it even easier for you to understand why a split was rejected. Simply hover over the red cells, and voilà! The approver comments will pop up, giving you all the details you need to quickly address and resubmit your Timesheet via **'Re-submit Rejected Times'** button.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000BTYGI&d=%2Fa%2FN3000000BT0H%2FfzFe11MB1JE4Jg7eMw8ecl2IFGOTDe1kLiFX_fzWPfg&asPdf=false)

# Introducing Full-Screen Viewing for Resource Planner

Unlock a more immersive workspace with a **full-screen** viewing option in the **Global & Project Resource Planner**, empowering users to manage resources with ease

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000BTdNr&d=%2Fa%2FN3000000BT1t%2FBbxgHUG37GUzDldUVPq68ZbBsHzK_He22vW_Ynxt4fo&asPdf=false)﻿

# Workspace: Enhanced Right-Click Menus for Improved User Experience

Revitalize your Workspace experience with a visually refined and functionally** enhanced right-click menu**, boosting productivity and satisfaction through improved aesthetics and usability

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000BTeIK&d=%2Fa%2FN3000000BT3V%2F2aWmmiZz1kFH4BSphkgsTyiPWITVZHIZmnpADHLnGyI&asPdf=false)

﻿![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000BTRL9&d=%2Fa%2FN3000000BT57%2FxBtrUQ3Jmf1Z.9eoeZ7SkjWxlbhPNs5SGpM9W0SpNIw&asPdf=false)

# Emoji and Spell Check in Workspace

You can now add a little fun to our projects by inserting Emoji in text fields directly from the **Workspace**! Also, you now get the ability to use spell check while in edit mode in task name.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000BTGkl&d=%2Fa%2FN3000000BT6j%2FivFdTIEQpAIeXR7QmElv6Xf8Mcv5RIsyYLVdorzmvnw&asPdf=false)

# Categorize Project & Task Templates

You can now assign a category to your project and task templates using the new **Template Category** field on the Project object to better organize templates. Additionally, a new Rich Text Area field called **Template Details** is also available on the Project object allowing you to add more details to the templates.

**Note: **A system administrator must add the new fields to the Klient Project page layout to make them visible in your environment. [Click here](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions.

# Operation Fix It - v49.4

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## "Copy from Schedule" in My Timesheets - C00011459

When using **Copy from Schedule** button in My Timesheet, Scheduled Hours where Task's **Close Time Entry = True** will now be excluded

## Date format Consistency on My Timesheet for English Locale - C00011445

Date format on the **TAS component** in My Timesheet page is now consistent with the date format shown in **My Timesheet **main component when user locale is English (Canada)

## Archived Project Filter Consistency - C00011360

In **Global Kanban**, archived projects filter will now also show archived template projects, similar to **Global Workspace**

## Expected Revenue on Klient Project - C00010965

When** Bottom-Up planning** is true on project, the **Expected Revenue** field on project and task will only be calculated for **Billable **task, i.e. only for the tasks where Billable = True

## Field Name update on Resource Planner Pop up menu - C00011483

Previously, when scheduling tasks from the Scheduled view in the Resource view on** Global Resource Planner**, the label incorrectly displayed as "Project" instead of "Task." The label now accurately reflects the scheduled item as "**Task**," providing users with a more intuitive and accurate scheduling experience

## Deleting Project Assignment record redirection - C00011402

When user deletes the **Project Assignment **record, they will be **redirected **to the related **Project **page

## New Project Button from Proposal - C00011380

Updated the help text and description of** Create New Project **button on Proposal object to ***deprecated***

## New Task Assignment - Tasks with "Close Time Entry" - C00011411

Task where **Close Time Entry = True** will now be **visible **when creating new Task Assignment on the Resource Planner and Resource Plan.

## Unsaved changes warning message - C00011440

Fixed the issue where users were not getting message "All unsaved changes will be lost for X Tab. Are you sure you want to continue?" when updating information in **side task panel** and without saving and closing it

## Alignment of Time Entries Modal on Timesheet Approval Page - C00011349

Alignment of the **Time Entries Modal** on** Timesheet approval** page is now fixed

## Project Forecast - Duplication Recurring - C00011407

When **Project Forecasting** is ran for same month, **Actual hours** are accurate and not duplicated if PBL exists for the same month.

## Project Forecast - Approved Billable Hours - C00011407

**Approved Billable Hours **are now **not **considered in the field **"Actual"** when project type = Retainer, Recurring or Fixed Fee.

## Project Forecast - Milestone Payment - C00011407

The milestone payment now remains in the **forecasted revenues** even once completed if the milestone's Due date and completion date are in the same month.

## Project Forecasts /Billing Types/Retainer-Recurring - C00011217

When Billing Type = Retainer or Recurring,** Forecast Revenue** will now only consider PBL and Milestone (Same as invoice)

## QuickTime, Project and Task selected values reset when selecting a lookup - C00011461

Project and Task selected values **do not reset **when populating a **lookup **field value on **Quick Time Entry** component

## Assignment UI - Error with Subtotals & Right Click - C00011493

Fixed the issue with **subtotals **throwing an error earlier and Right Clicking on Grid after Right clicking on **Assignment UI** now shows the right context menu

## Workspace Side Panel dates not refreshing after TA is added/deleted - C00011154

**Task side panel** dates now automatically **refresh **when we add/remove TAs and that impacts the task's dates

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
