---
title: "Klient 47.0.1 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QWHKA2"
keywords: ""
---

# Klient 47.0.1 Release Notes

> This Spring release is bringing exciting new functionalities.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QWHKA2)*

---

Released on: 22 February 2023

# Remove Unworked Scheduled Hours

Gain more control over your resource scheduling. At the press of a button, you can now remove unworked scheduled hours and make those hours available for rescheduling, either for a resource or for an entire task.

To learn more, read our Help Article: [Remove Unworked Scheduled Hours](https://klient.force.com/customer/s/article/Remove-Unworked-Scheduled-Hours)

# Resource Planner Presets & Billable Toggle

**Presets**, a user-favourite feature, are now availablein the **Resource Planner**. Resource Planner Presets are a game changer that will save you heaps of time as you easily alternate between the views and filters you need to work efficiently.

Plus, you can now easily switch your lens with our new **Billable Project Toggle Button.**

## Billable Toggle

When the **Billable Projects** toggle button is enabled, only projects marked as **Billable** will appear in the Resource Planner.

## ![image (60).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000ReRlc&d=%2Fa%2F4z000000Luq8%2FR8mum4cUuKvzSnsY9yku5zluypsXiHlAUf3JZI5G4ks&asPdf=false)

## Presets

You can now easily save multiple Resource Planner views with the **Preset** functionality. Previously, you could only save one set of filters at a time, but with Presets, the filters, scale, view, and every other option that controls the display of the Resource Planner are also saved, including the new Billable Projects toggle!

A new Preset menu has been added to the Resource Planner toolbar so that you can **Save** new presets, use **Save As** to create a new preset from an existing one, or **Rename** and **Delete** existing presets. Create multiple presets and easily switch views with a single click!

![image (61).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000ReRsO&d=%2Fa%2F4z000000LuqD%2FU3J_MXihaUhn6xrA1uWehSdq0E2GPBb_bUXIA8JFasc&asPdf=false)

# Kanban Tasks & Project Filters

We are bringing back **My Work!** Streamline task management with our new **Kanban filtering options**. Display Klient Tasks owned by you or assigned to you, across one project or all, and save your filter preferences as Presets for quick access. To top it off, you can now also filter the Global Kanban by Project attributes!

Filtering options have been added to both **Global** and **Project Kanbans**, offering you a lot more flexibility:

- The new **My Tasks** default filter displays the Klient Tasks owned by the user or assigned to them.
- The new **My Work** default filter displays the Klient Tasks assigned to the user.
- New options are now available when creating **custom Task filters**:

  - All Tasks
  - Owned by Me
  - Assigned to Me
  - Owned and Assigned to Me

- On the Global Kanban, it is now possible to create custom filters using **Klient Project** fields in addition to Klient Task fields.

Known Issues: The new ownership filtering options also display when creating custom Task filters in the project Workspace but aren't fully supported yet in the Workspace (coming in v48!) and may return errors if used.

# Generate Invoice PDF API

Effortlessly generate and store PDF invoices with our new invocable APEX action. You can now create one or several invoice PDFs in one click or within a Salesforce Flow.

To learn more, read our article: [How can I generate Invoice PDFs for multiple invoices at once?](https://klient.force.com/customer/s/article/How-can-I-generate-Invoice-PDFs-for-multiple-invoices-at-once)

# Chatter in Task Side Panel

You can now access Chatter directly from the Workspace and Kanban Task Side Panel.

## Chatter tab now consistently showing in the Task Side Panel

The **Chatter** tab is now available in the Task Side Panel when it is opened from the Workspace. A new setting has also been added to the **Klient User Configuration** custom settings to hide the Chatter tab from the Task Side Panel. When **Disable Chatter Display** is checked, the Chatter tab is hidden from the Task Side Panel, whether the Task Side Panel is accessed from the Workspace, the Kanban, or any other interface.

# Operation Beautify - Invoice PDF

Invoices have never looked this good! With our latest enhancements to Invoice PDFs, you get professional-looking and polished invoice PDFs with improved formatting and layout. This new Invoice format is available as a **beta feature** and requires some configuration if you decide to opt in.

[Click here](https://klient.force.com/customer/s/article/How-can-I-try-the-new-beta-invoice-PDF-layout) to find out how to opt in and start using our new Invoice PDF layout.

![2023-02-22_11-02-46.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000SbuMF&d=%2Fa%2F4z000000Qmpv%2FQTnL7VSpYmRkwIJnp_M6ipX_TMR_E7NvbIczwSX4P8g&asPdf=false)

# Operation Streamline Part 2

As part of our Performance Path development efforts, we are streamlining the way to operate Klient. You can now benefit from an enhanced project management experience with an improved layout, clearer help text, and optimized fieldsets in our latest update to the **Klient Project** page.

Please note that, if you are upgrading from an earlier Klient version, you may need to replicate the layout manually. Learn more reading [How do I know if I am using Klient-managed Lightning Record Pages?](https://klient.force.com/customer/s/article/How-do-I-know-if-I-am-using-Klient-managed-Lightning-Record-Pages)

# Operation Fix it - V47

We are constantly improving our product and fixing issues found by our developers or communicated to our customer success team. Starting with Klient version 46 and continuing up to version 48, we are doing a correction blitz in our systems. This is the list of fixes brought to you with this release.

## Fixed Project Forecast currency issue when multi-currency is enabled - C00004774

Project Forecast records now use the same currency as the related Klient Project when the multi-currency setting is enabled.

## New Validation rule on Project Assignment to prevent swapping the Project Resource - C00005497

We introduced a validation rule that prevents swapping the Project Resource of a Project Assignement when time has already been logged against the Project Assignment.

## Schedule Project Resources on partial Time Off days - C00006229

It is now possible to schedule task hours on days when a Project Resource has a few hours of Time Off and a few hours of remaining availability. Previously, no time could be scheduled on days where a Time Off existed, even if that Time Off only amounted to a partial work day as per the Work Schedule of the Project Resource.

## Fixed the Scheduling Mode picklist in the Task Side Panel of the Resource Planner - C00006244

When changing the Scheduling mode of a task assignment from **Normal** to **Fixed Effort** from the Resource Planner, the Hours field becomes locked to prevent adding invalid data.

## Resource Role Rates now properly considered when updating a Project Rate Card

When using Resource Role Rates to indicate role-specific Cost Rates, Klient now retrieves the correct Cost Rate from the corresponding Resource Role Rate record whenever the Project Rate Card is changed or updated, or when running the **Update Rate Card on Project** Utility.

## Template Projects are now showing in the All Projects view of the Global Workspace - C00006957

The **All Projects** filtered view of the new Global Workspace now includes Klient Projects that are marked as Templates.

## Required fields from Project Details field set now enforced - C00006954

The **Project Details** field set controls the fields that are shown when creating a new project. Previously, fields defined as required in this field set could be left blank during project creation. Required fields from the field set are now enforced. They are marked with a familiar * symbol, and return an error if left blank when the Save button is clicked.

**Known limitation:** Required fields are not enforced for newly created Klient Projects when record types are used.

## Add Expense Line component now supports percentages - C00006990

Custom percentage fields are now fully supported when added to the **Expense Line Edit **field set that controls the fields shown on the **Add Expense Line** component.

## Fixed a currency code issue on Get Xero Payment - C00006959

## Scheduled Hours field now deprecated on Timesheets - C00006913

The **Scheduled Hours** field of the Timesheet object (Krow__Timesheet__c.Krow__Scheduled_Hours__c) has been relabeled to **Deprecated**. Visibility of the Deprecated field has also been removed from all Klient Permission Sets.

## Revenue Recognition Detail currency now matching Contract Line currency - C00007105

When a **Revenue Recognition Detail** record is created, the Currency of the new record is not set to the Currency of the related **Contract Line** record.

## Fixed display issues when creating and editing Global Kanban Task filters

## Fixed display issues in the new Global Workspace - C00007265

The values of picklist fields and formula fields with images now display properly when they are added as columns to the **Global Workspace** grid.

## Fixed loading issues in Resource Planner - C00007305

The Resource Planner now loads properly for organizations with hundreds of active Project Resources. However, for optimal performance, we still recommend using filters to limit the number of resources shown in the Resource Planner to less than 500.

## Fixed Quick Time Entry when a Minimum Total Hours is configured - C00007030

You can now use the **Quick Time Entry** component when a value is set for the **Min Total Hours** custom setting (available under Klient Timesheet Configuration).

## Fixed assignment errors with inactive Project Rate Card - C00007276

Errors were previously showing when a task assignment was created on a project where the associate Project Rate Card was no longer active. The error has been removed and the Task Assignment now uses the Bill Rate from the relevant Project Assignment, if any, or remains empty if no defined Bill Rate is found.

## Fixed assignment errors with Project Rate Card visibility - C00007276

Errors were previously showing when a Task Assignment was created by a user who did not have access to the Project Rate Card associated with the project. Klient now proceeds with the creation of the Task Assignment even though the user doesn't have read access to the related Project Rate Card.

## Email Invoice Button deprecated - C00007378

The **Email Invoice** button functionality has been removed since version 40 (we're working on a brand new solution to easily send invoice PDFs by email!) but the button remained available, leading to a page stating "No Longer Available". We've relabeled the Email Invoice button to now show **Deprecated**. Customers upgrading from an earlier version will need to manually remove the Deprecated button from the Invoice page layout.

## Fixed the output parameter of Invoice Generation API - C00007709

When there is no invoice found, the error message was incorrectly returned in the Invoice ID output parameter instead of the Message output parameter.

## Ability to submit expenses on global projects - C00007727

Security has been adjusted to allow users who have the ability to create expenses to log expenses on global projects.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
