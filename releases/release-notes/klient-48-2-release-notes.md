---
title: "Klient 48.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QknKAE"
keywords: ""
---

# Klient 48.2 Release Notes

> This version resolves minor bugs found in prior versions of Klient.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QknKAE)*

---

Released on: 17 July 2023

# Operation Fix It - V48.2

We are constantly improving our product and fixing issues found by our developers or communicated to our customer success team. Starting with Klient version 46 and continuing up to version 48, we are doing a correction blitz in our systems. This is the list of fixes brought to you with this release.

## Top row values no longer rounded up in the Resource Planner - C00003474

The **Resource Planner** now displays exact values up to 2 decimal places in its top rows for all views when **Display Decimals On Planner** is checked in the Klient Configuration custom settings.

## Updated Klient Execution and Delivery User No Currency permission set - C00008115

Users with the **Klient Execution and Delivery User No Currency** Permission Set are now able to log time in My Timesheets.

## Auto-selecting the Project/Task field search box in My Timesheets - C00008554

When creating a new time entry in **My Timesheet**, clicking on **Select Project** or **Select Task** now auto-selects the search box if the **Klient Timesheet Configuration** custom setting **Enable Project Typeahead** is checked. As a result, you can immediately start typing the desired Klient Project or Klient Task name without having to manually select the field.

## Holiday Hours now included in Total Planned Hours - C00006851

When using the **Resource Planner** in Planned Monthly view, each Project Resource's **Total Planned Hours** (in the top row) now take into account any Holiday Hours included in the resource's Work Schedule.

## Klient Admins can update Project Status Mapping values - C00007704

Users added to the **Klient Admin** permission set group can now update the settings found in the **Project Status Mapping** tab.

## Logging hours against Global Projects on Mobile Timesheet - C00007827

We fixed an issue that was preventing Klient users from saving Time Entries related to **Global Projects** when using the **Mobile Timesheet** app.

## Fixed QuickBooks Get Payment scheduled batch job - C00007882

We corrected a small issue in the **QBPaymentSyncBatch** scheduled batch job so that it can be used to import payments into Klient from a linked QuickBooks account.

## Fixed issue with Contact Roles not being added to Scheduled Survey Recipients list - C00007972

When creating a **Klient Survey Schedule**, the Survey Recipients list now populates correctly when a user chooses to send the survey to Contacts with a specific Role, even after the Contact Role label is modified.

## Hold For Billing field on Mobile Timesheet - C00007987

We removed the **Hold For Billing** field from the **Mobile Timesheet Detail** field set of the **Timesheet Detail** object. To add this field to your Mobile Timesheet, check **Enable Hold for Billing** in the **Klient Invoice** custom settings.

## Added missing fields for Klient Tasks created from Task Side Panel Repeat tab - C00008096

When using the **Repeat** feature to create recurring Task Assignments, the fields below, which were previously left blank, are now auto-populated with the following information:

- **Project:** The Klient Project associated with the related Project Assignment
- **User:** The User related to the Project Resource for the assignment
- **Bill Rate:** The Bill Rate associated with the related Project Assignment
- **Cost Rate: **The Cost Rate associated with the related Project Assignment

## Fixed Over-scheduling warning in Task Side Panel - C00008108

A warning now displays as expected when the **Klient User Configuration** custom setting **Warn on Over-Scheduling** is enabled and a user tries to schedule a Project Resource through the Task Side Panel for more hours than they are available.

## Updated help text for Copy Time Entries custom setting - C00008282

We added some clarifications to the help text for the **Klient Timesheet Configuration** custom setting **Copy Time Entries**. It now reads as follows:

*If checked, time entries from the previous week will be copied over when clicking the Copy from Previous Week button on My Timesheets or TAS hours will be copied over when using Copy from Schedule button.*

## Notes Required custom setting for My Timesheets - C00008439

Users are no longer to save Timesheet entries with an empty **Notes** field if the **Klient Timesheet Configuration** custom setting **Notes Required** is enabled.

## Mandatory End Date for Project Billing Lines added to Retainer projects - C00008477

We added a validation rule to verify that an **End Date** is specified on Project Billing Lines manually added to Klient Projects whose Billing Type is set to Retainer. This helps ensure that the corresponding Invoice Fixed-Fee Item is populated with the Project Billing Line data.

## Fixed Formula for Margin % (Logged) - C00008124

The formula for the Klient Project field **Margin % (Logged)** has been updated to reflect the changes made to the **Margin (Logged)** field in [Release 47.3](https://krowsoftware.my.site.com/customer/s/article/Klient-43-7-Release-Notes#PfdACA3Xx8A). The field value is now calculated as follows:

(Billable Amount (Logged) - (Total Cost Amount (Logged) + Non-Billable Expense Cost (Logged) ) ) / Billable Amount (Logged)

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
