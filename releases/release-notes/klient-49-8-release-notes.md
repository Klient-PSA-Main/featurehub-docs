---
title: "Klient 49.8 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002YnBKAU"
keywords: ""
---

# Klient 49.8 Release Notes

> We’re excited to introduce new features that streamline task management and enhance user experience. Enjoy drag-and-drop checklist items, an expanded description column, and a redesigned, Kanban menu bar. Missing timeshe

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002YnBKAU)*

---

Released on: August 6, 2024

# Checklist Reordering

Introducing enhancements to our **checklist **component on task side panel: **Drag-and-Drop functionality! **This new capability enables users to easily rearrange checklist items, providing a more intuitive and flexible user experience. Simply drag and drop items to reorder them within a checklist.

Additionally, the **description column** has been expanded to 2/3 of the component width, providing more space to view and manage task details.

When a checklist item is **completed**, its description will now be **strikethrough**, making it easier to distinguish between completed and pending tasks.

![ezgif-5-1c7df85e7d.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000EnKDh&d=%2Fa%2FN3000000EfuX%2FVk6IlSKizZa.Fc_gpfQ8paBHK82lX2qbGIg2emtjmGo&asPdf=false)

# Kanban Menu Bar Redesign

**Kanban menu bar** on both the Global and Project Kanban has been redesigned. Users will now be able to experience an enhanced menu bar design that focuses on a user-friendly and visually appealing interface that adapts seamlessly, ensuring an improved navigation experience.

Additionally, some cosmetic improvements have been done to **add new task, load more tasks and load all tasks** buttons.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000EnAKn&d=%2Fa%2FN3000000EfrJ%2FDObJtyNBJJmCFVT14NBzMl1xi1GY6hGjfYXku_nCoLM&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000EnLMb&d=%2Fa%2FN3000000Efsv%2F2YGy2AxARIoEvTgoFWeYzqQ_QHSYmaWYd0T5siw8hjo&asPdf=false)

# My Timesheet - Comments Mode & Hide Weekends

We are excited to introduce a new toggle on the **My Timesheet page** called **"Comments Mode"** that allows users to view and update all timesheet comments in a consolidated mode. Previously, navigating and updating timesheet comments individually was cumbersome and time-consuming. With this new streamlined approach, users can easily access and manage all timesheet comments in a single view, significantly improving efficiency and enhancing the overall user experience.

This toggle can be made available on My Timesheet page via Klient Timesheet Configuration custom setting called** “Enable Comments Mode in My Timesheet”.**

Additionally, a new toggle to hide weekend columns from My Timesheet page called "**Hide Weekends**" is now available. If custom setting **Exclude Timesheet Weekends** is True, this toggle will be shown as ON by default.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000EnYbb&d=%2Fa%2FN3000000EgDt%2Fd7HCEgKKX3wbe6VPWZoBBNgzVrwTW.mEYAYkOxvRfL8&asPdf=false)

# Placeholder Resource Custom Image

Users can now upload a **customized image to placeholder resources **using the **Upload Placeholder Image button on project resource**. Previously, the default placeholder was a generic blue person icon, which could be confusing and inefficient for differentiating between different roles or categories. With this new feature, users can now replace the blue person icon with custom images or alternative colors, enhancing visual identification and usability across various interfaces. Enjoy a more personalized and efficient interface experience today!

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000EnLOD&d=%2Fa%2FN3000000Efw9%2F6EIhr4ri9xieOkbxTk4y2dYx.2rEoN8.m4.n0MTzR6E&asPdf=false)

# Workspace - Right Click Shortcut Legends

We are pleased to introduce a new feature that enhances user experience and productivity by providing convenient access to keyboard navigation shortcuts within the workspace. Users can now **right-click on the workspaceGrid **and select **"Shortcut Legends"** to view available shortcuts. This feature allows users to efficiently navigate and interact with the workspace, improving workflow efficiency and reducing reliance on mouse input. Enjoy a more streamlined and productive workspace experience today!

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000EnLRR&d=%2Fa%2FN3000000Efxl%2F3DrwFhb.sPf98BI18qplcDnG1gvae2..8G2H1llkyd8&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000EnFHE&d=%2Fa%2FN3000000EfzN%2Fa9a5mrEB9qW0TateVPRdIsWvYehR8AdGJnf2PHedPNs&asPdf=false)

# Workspace - Shift/Ctrl + Arrow Enhancements

Introducing new keyboard shortcuts to enhance navigation and indentation within the workspace grid, improving user efficiency and workflow. Users can now quickly move between lines using the keyboard by holding **CTRL **along with the **UP or DOWN arrow keys **to select or deselect multiple lines.

Additionally, to efficiently structure content, **pressing the RIGHT arrow key while holding SHIFT will indent** the selected lines, and **pressing the LEFT arrow key while holding SHIFT will outdent **them. If a task filter is applied, attempting to use these shortcuts will display a message: "This option is disabled due to a task filter being applied."

# Workspace Shift + Enter WBS ordering

We are pleased to announce new features that enhance task creation and dependency management within the workspace. Users can now efficiently organize tasks by **pressing SHIFT + ENTER to create a new task directly underneath the currently selected task**, maintaining the same level of hierarchy with sequential WBS numbering.

Additionally, when creating a new task via SHIFT + ENTER, the + icon, or any other method (e.g., Ctrl+Enter), if a dependency between tasks is about to be broken, users will see a confirmation message: "You are about to break the link between 2 tasks. Continue or Cancel."

# Mileage Expenses currency logic and display

The** Expense Lightning Web Component** (LWC) now considers the **expense rate** record for the expense type to display the correct currency symbol and distance measurement. For example, if the expense rate record is set to GBP 0.099 per mile, the LWC will display "£0.099 per mile."

For **Mileage Expense Types**, the currency in the Expense LWC Currency picklist is now automatically set based on the **currency of the Expense Rate** record. For instance, if the Expense Rate for the selected Mileage Expense Type is in CAD, the picklist will display CAD, and users will not be able to change this currency.

Additionally, a **help bubble** has been added next to the Currency picklist field when a Mileage Expense Type is selected. This bubble informs users that the currency of mileage expenses reflects the currency defined for the selected Expense Type and suggests selecting a different Expense Type if the currency appears incorrect.

An error message will be displayed when saving an Expense Rate record if its currency does not match the currency of its parent Expense Type record: "The currency of the Expense Rate must match the currency of the related Expense Type."

Users are also restricted from changing the currency of a mileage expense type if there are related expense rate records or existing expense lines. The error message for this scenario is: "The currency of the Expense Type cannot be changed because it has related Expense Rate or Expense Line records."

Lastly, if there are no Expense Rates for a Mileage expense type, it will not appear in the Expense Type dropdown on the Expense Line LWC.

# Missing Timesheet Notification

**Missing Timesheet Notifications Apex Action **is now availableallowing admins to send email notifications to project resources who missed submitting their timesheets. This feature enables setting up a weekly notification schedule via a flow.

**Global Action for On-Demand Notifications:** A new LWC component is now available that can be invoked via Global action to send weekly missing timesheet notifications. Users can specify the week start date and time zone, with validations in place to prevent selecting future dates.

**Log Email as Activity:** When an email notification is sent to a project resource, it is now logged as an activity in the related list of the Project resource.

To learn more, read[ Missing Timesheet Notification](https://klient.force.com/customer/s/article/Missing-Timesheet-Notification)

# Operation Fix it v49.8

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Bug when using the "Include" checkbox on Invoice Fixed-Fee Item - C-00011624

When an **Invoice Fixed-Fee **item that is related to a **milestone task** is modified so that the **Include **checkbox field is changed from FALSE to TRUE, the **Invoiced? **checkbox field of the related Klient task is now also updated to **TRUE**

## Error when attempting to sync Klient Invoice to QuickBooks - C-00011936

The integration now supports posting invoices to Quickbooks accounts containing **up to 2,000 customers**.

## Remove the hard coded ":fixed fee" text on QB Invoice lines description - C-00011755

We no longer append "**:fixed fee**" to the description of a Quickbooks invoice line that is created from an Invoice Fixed Fee Item. The description of the line now only shows **Fixed fee** if the Invoice Fixed Fee item does not have any description

## Revenue Recognition List Filter - C-00011131

In the **revenue recognition **page, projects where Current to Recognize = 0 are now filtered out.

## Sum of hours on My Timesheet's PAS Component - C-00011398

The **Total** column in **My Projects component** on My Timesheet page now correctly displays the total in read-only.

## Timesheet missing add rows and save button - C-00011885

When custom setting **"Allow new Time Entry After Submit" = TRUE**, all buttons are hidden except 'Submit' and user cannot continue adding time to their timesheet.

## Workspace filter error on 'contains' operator - C-00011554

**Workspace **now displays all tasks where the selected value is selected in the multi-select field when operator = **"Contains" **

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
