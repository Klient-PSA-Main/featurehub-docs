---
title: "Klient 49.3 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002RAbKAM"
keywords: ""
---

# Klient 49.3 Release Notes

> We are proud to bring you this latest Klient release, which comprises exciting new features! This version introduces the all-new Klient Preload global action, the possibility to export the Resource Planner, improvements 

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002RAbKAM)*

---

Released on: 30 April 2024

# Klient Preload Global Action

Improve your environment's performance in just one click with the all-new **Klient Preload**!

This new Global Action was designed to improve the platform's loading speed during your entire work day. It opens all essential Klient tabs at once in your Salesforce environment so that your data is pre-loaded in the system and readily available throughout your session.

Simply launch it from the **Global Actions** menu:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ASbri&d=%2Fa%2FN3000000AV7N%2FflmURrZoqni0o2HNz6FcBM.Y0p8XECjN9tJ7fQvw3dU&asPdf=false)

To learn more, read [How should I use the Klient Preload Global Action](https://klient.force.com/customer/s/article/How-should-I-use-the-Klient-Preload-Global-Action).

# Resource Planner Export

You can now export the global **Resource Planner** and the project-level **Resource Plan** in PDF and PNG formats.

With this new feature, it is now easier than ever to share your project planning with external stakeholders. Simply configure the view as desired, then click the new **Export** button to select a format.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000009gfb4&d=%2Fa%2FN30000009ee9%2Fzy5AgOkpKsW6HWyrn9z5bA1yd6ZxDogKo1tfd6vmVtU&asPdf=false)

# Timesheet Custom Settings Improvements

Enjoy a worry-free timesheet experience thanks to our latest improvements to custom settings that affect the behavior of **My Timesheets**!

Read below for more details.

## Allow New Time Entry After Submit

When the **Klient Timesheet Configuration** custom setting **Allow New Time Entry After Submit** is disabled, users can no longer edit a timesheet or add new rows after it has been submitted on **My Timesheets**.

Consequently, if the setting is unchecked, submitting a Timesheet disables the following buttons:

- Save
- Submit
- Add Row
- Copy from Previous Week
- Copy from Schedule

## Display Timesheets By Alpha On Load

We have renamed the **Klient Timesheet Configuration** custom setting**Display Timesheets By Alpha When Saved** to **Display Timesheets By Alpha On Load **and updated its behavior.

To improve overall system performance, when this setting is enabled, time entries are now reordered alphabetically upon loading of the **My Timesheets** tab, instead of being reordered whenever the timesheet is saved. Rows are sorted alphabetically by project name, then by task name.

# Operation Fix It - v49.3

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Default Summary Colors in Resource Planner - C00010253

In the **Resource Planner**, the **Summary Color Setting tool** now displays the **Percentage Range** values as they are saved in the current Preset. When changes are made, clicking the **Reset** button will restore the saved preset values.

If no preset is applied, then the hard-coded default values are indicated. In this case, the **Reset** button will restore these hard-coded system defaults.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000A35dK&d=%2Fa%2FN3000000A3Xh%2FRdwXN13TiiUjW.erXRIEUgrpt1DRMFQ7bF.27dNGjWw&asPdf=false)

Read [Resource Planner Overview](https://krowsoftware.my.site.com/customer/s/article/Resource-Planner-Overview#SummaryColorSetting) for additional information.

## Display Cards Moved in Kanban Column after Clicking Load All Tasks - C00010859

When a user clicks the **Load All Tasks** button at the bottom of a column in the **Project or Global Kanban**, task cards moved to the column now display instantly, without the need to click the **Load All Tasks** button again.

## Disable New Task Icon While Workspace is Loading - C00010916

To prevent duplicate issues in the **Project Workspace**, the **+ icon** used to create a new Klient Task is now disabled while the interface is updating or refreshing. It becomes available again once the page is fully loaded.

## Description Field in Project Status Report - C00011112

The content of the **Klient Project** field **Description** now displays as expected on the **Project Status Report** site and PDF, including any formatting and line breaks.

## Column Width in Task Side Panel Schedule Tab - C00011155

We adjusted the width of the **Start Date** and **End Date** columns in the **Schedule** tab of the **Task Side Panel** so that the date displays fully when the selected date format is **YYYY-MM-DD**.

## Create Event from Time-Off User-Specific Setting - C00011171

When the **Klient User Configuration** custom setting **Create Event from Time-Off** is enabled for a specific user, **Calendar Events** are now created from this user's approved **Time Offs**, even if the setting is disabled at the organization level.

## Display Task Start and End Time in Resource Planner - C00011178

When using the **Resource Planner** in **Hourly view**, Task Assignments with a defined **Start Time** and **End Time** now display in the corresponding hourly cells.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000A2WVw&d=%2Fa%2FN3000000A2oX%2FmEgzUFGHJCggbAMLbW7B3OdLFSSuZdaf32AS.r6Uqmo&asPdf=false)

## Workspace Columns for Read-Only Users - C00011193

The columns defined in the **Klient User Configuration **custom setting **Gantt Columns** are now properly reflected for users who view the **Workspace** in read-only mode without a configured preset.

## Planned Utilization for Placeholder Resources - C00011231

In **Resource Utilization** records, we edited the formula that determines the **Planned Utilization** so that it is now calculated the same way whether a Project Resource is marked as a **Placeholder** or not.

This change affects 3 fields of the Resource Utilization object, which are now calculated as follows:

**Planned Utilization %**

Planned Hours / (Work Week Hours * Target Utilization)

**Planned Utilization % - Hard**

(Planned Hours - Soft Booked Hours (Planned)) / (Work Week Hours * Target Utilization)

**Planned Utilization % - w/o Pipeline**

(Planned Hours - Pipeline Hours (Planned)) / (Work Week Hours * Target Utilization)

## Timeline Default to Current Date on Workspace - C00011284

When the **Timeline or Gantt** view is loaded on the **Workspace**, the displayed date range is now centered by default on the **current date** instead of the Project Start Date.

## Fixed Task Assignees for Klient Tasks Made from Templates - C00011291

We updated the mechanism behind the creation of Klient Tasks from **Project and Task Templates** to ensure that any Klient Task with no assignee specified in the template is now assigned to the newly created Klient Project's **Owner**.

## Single-Spaced Invoice PDF - C00011292

To make the document easier to read, the content of the **Invoice PDF** is now single-spaced instead of double-spaced.

## Estimated Revenue At Completion for Fixed Effort Klient Tasks - C00011299

We fixed a minor bug that caused a miscalculation of the **Estimated Revenue At Completion** field when a Klient Task's **Scheduling Mode** was updated to **Fixed Effort**. The field is now unaffected by changes to the Scheduling Mode, as expected.

## Klient Guest User Permission Set - C00011319

The configuration of your environment's guest user profile is now much quicker and easier thanks to the **Klient Guest User** Permission Set.

This Permission Set defines all the object and field permissions required to grant external users access to your **Klient Surveys** and **Project Status Reports**. As a result, you can simply assign it to your **Guest User** profiles instead of manually editing their permissions.

**Important Upgrade Considerations:**

Users upgrading from an earlier Klient version should assign the **Klient Guest User** permission set to all their Guest User profiles so that these profiles' permissions are updated with future releases. Read [Configure Klient Surveys](https://krowsoftware.my.site.com/customer/s/article/Configure-Klient-Surveys#ICeACAMlqIM) and [Configure the Project Status Report](https://krowsoftware.my.site.com/customer/s/article/Configure-the-Project-Status-Report#SiteGuestUserProfile) to learn more.

For full details on the permissions included in the **Klient Guest User** Permission Set, review our [Permission Sets Grid](https://docs.google.com/spreadsheets/d/1ZyTIclkIeKP1loL3TDosqlaNP5U5kK_t/edit?usp=sharing&ouid=111653283806226925567&rtpof=true&sd=true).

## Time-Off Split Creation over Weekends - C00011322

We fixed an issue that was preventing **Time-Off Splits** from being created when the related Time Off includes a day for which the Work Schedule stated a **null value**. Time-Off Splits are now created for all days within the Time Off where the Work Schedule indicates at least one hour.

## Ampersand Support - C00011324 & C00011294

We fixed a minor bug on the **Klient Project creation form** that prevented text values containing an ampersand (&) from being saved in the new record. Those values can now be added as expected.

Ampersands are now also displaying properly on the **Project Status Report**.

## Fixed Color Change in Task Side Panel RTA Fields

We implemented a minor fix in the **Task Side Panel** so that the text color no longer changes when a user selects a rich text field to edit its content.

## Delete Multiple Tasks from Workspace Right-Click Menu

It is now possible to delete multiple Klient Tasks at once from the **Project and Global Workspace** right-click menu.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000A5hEj&d=%2Fa%2FN3000000A5kn%2FCVkSXcM_bkLmz_wzMv4gG.b7ymznFFw0wEPn0wupclE&asPdf=false)

**﻿*Note: The selected tasks will not be deleted if hours have been logged against one or several of them.*

## Expand Rich Text Fields from Task Side Panel

**Rich Text fields** added to the Task Side Panel now have an **Expand** button which opens the field in a popup, allowing you to view the content in a larger area as you make changes.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000009kz8N&d=%2Fa%2FN30000009jPJ%2Fu3I3.d.irR2pZDDAZ7TZzs9Uyh_g2vE2yu7nPsBZqTA&asPdf=false)

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
