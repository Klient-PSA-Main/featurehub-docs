---
title: "Klient 50.3 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000005pRhKAI"
keywords: ""
---

# Klient 50.3 Release Notes

> This release brings a host of valuable enhancements focused on improving scheduling, usability, and collaboration. A new time-based scheduling method has been introduced in the Resource Planner, offering greater flexibil

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000005pRhKAI)*

---

Released on: April 25, 2025

# 💡🚨'Project Import Wizard' for Adding Templates to Existing Projects- C- 00012103

The **Insert Task Template** button has been relabelled and replaced with **Project Import Wizard** on the project layout. This enhancement allows users to add templates to existing projects through an improved, guided experience.

![Screenshot 2025-04-14 at 3.52.39 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000YwkBu&d=%2Fa%2FN3000008QpdN%2FftTOOtCjYEQEc6lDzMuLTNedX6D52maVmrRGEFX_vqk&asPdf=false)

![Screenshot 2025-04-14 at 3.53.57 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000YwgZb&d=%2Fa%2FN3000008Qpez%2FS8k5XCPeCmzuKi1gE_f4iFDA3hZlvpRbDAzi4CBbVNs&asPdf=false)

# Linking Timesheet Splits to Task Assignment & Task Assignment Schedule

This release introduces two new fields—**Task Assignment Schedule** and **Task Assignment**—on the Timesheet Split object and layout, so when creating a Timesheet Split, the system will automatically attempt to find a matching TAS (Task Assignment Schedule) record based on timesheet date, task, resource, and role; if exactly one matching TAS is found, the Timesheet Split is updated with the associated TAS and TA (Task Assignment). If no TAS is found, the process continues to look for a matching TA record and updates the split if exactly one match exists. If neither is found, the Timesheet Split is simply saved as usual.

﻿When editing a Timesheet Split and changing either the Task or Role, the system will clear the TAS and TA lookups and re-run the matching process described above. Additionally, history tracking has been enabled for the hours field in TAS to provide better visibility and auditability of changes.

![dfbfdb.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000aga0y&d=%2Fa%2FN30000099mBW%2F4MaoWLz8ic2TQEqozEa0UWACaqIFOlQXS6ynT2ahMfc&asPdf=false)

We also added a button on Project** "Link Timesheet Split to TA/TAS"** which can be used to link Timesheet Splits of an existing project toTask assignment and Task assignment schedule

# Resource Planner - Time Based Scheduling

Introduced enhancements to the TAS/PAS scheduling platform, featuring a new "Time-Based Scheduling" tab alongside the renamed "Standard Scheduling" tab. Users can now seamlessly switch between legacy and new scheduling methods, choosing the approach that best fits their needs.

-  The new scheduling view allows users to input total hours and distribute them per day, per week, per month, or per quarter, with editable start and end dates that dynamically update scheduling calculations.
- The system automatically detects and excludes holidays and non-working days from hour allocations, and users can enable or disable this consideration with a dedicated "Consider Time Off/Holidays" checkbox, which is enabled by default.
- When "Per Week" is selected, a detailed "Resulting Schedule" appears, showing the weekly breakdown of allocated hours that updates in real time with any changes.

﻿These updates provide greater flexibility and transparency, helping users efficiently plan and distribute work hours across their desired timeframes.

![Screenshot 2025-04-24 101639.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Zm1CC&d=%2Fa%2FN3000008mLYb%2FhUOJW82hKAdl6PvnNuFi4087BdUFF.6XlQzO7TiMnyo&asPdf=false)

# Improve It v50.3

## 💡Workspace Assignment View Enhancement: Visual Separators Between Project Assignments- C- 00011795

We've improved the Workspace Assignment View by adding visual separators between different Project Assignments (PAs). This enhancement makes it easier to distinguish and navigate between project resources, providing a clearer and more organized user experience.

![Screenshot 2025-04-11 at 8.11.18 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEi&feoid=00N1P00000A2Spm&refid=0EMN300000MmAbV)

## 🔥💡My Timesheet - Persistent Toggle Settings- C- 00012073

The My Timesheet page now remembers all toggle states. User preferences are saved in the configuration, ensuring consistent toggle behavior across sessions and actions on the page.

![Screenshot 2025-04-10 at 12.39.33 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000YnX2c&d=%2Fa%2FN3000008Nc6P%2F_wqE4M8kIOxvBZe5SYpmrg95P7p7YbWWTzE3sE8ZyRo&asPdf=false)

## Workspace - RTA Field Auto-Save Behavior Aligned with Salesforce Behavior

RTA fields within the Workspace now support auto-save functionality when updated through the modal popup. This enhancement ensures that changes to RTA fields are automatically saved without requiring manual intervention. Users can now make quick edits confidently, knowing their updates are preserved seamlessly.

![Screenshot 2025-04-16 at 3.34.51 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEi&feoid=00N1P00000A2Spm&refid=0EMN300000N0oxF)

## 🔥My Schedule - Enhanced Preset Management

Users can now more easily manage their custom scheduling views in the My Schedule on Home Page. With this update, users have the ability to **Save As, Rename, and Delete** their personal presets—except for the default "My Schedule" preset, which remains protected. Personal presets in the My Schedule page are fully independent and do not affect or interfere with Global or Project Planner presets. Additionally, sharing options for these presets are intentionally disabled, ensuring that presets created in the My Schedule page remain private and user-specific.

![Screenshot 2025-04-24 121038.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Zlpiu&d=%2Fa%2FN3000008mLSA%2FnI9J5SUphYtlF_xKOyTENDsqNDhxaaVu7kaigRuwmSg&asPdf=false)

## Workspace - Default Left Alignment for RTA, Text & Text Area Fields

Rich Text Area, Text, and Text Area fields in the Workspace Grid are now left-aligned by default, whether wrapped or unwrapped, unless a custom alignment is specified.

![Screenshot 2025-04-11 at 8.04.50 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000YnwKO&d=%2Fa%2FN3000008NsxZ%2FHMFImcMCRZ_8QN5kAvO7A06ptie8O55o5IaZD47aMVA&asPdf=false)

## 🔥Workspace & Resource Planner - Share Presets: New Internal and External Visibility Options

Two new sharing options — **Internal** and **External** — have been added to Share Presets in both Workspace and Resource Planner.

- *Internal*: Only internal project resources can view the preset.
- *External*: Only external project resources (with a Community Plus license) can view the preset.
- A help text icon has also been added to clarify these visibility rules.

![Screenshot 2025-04-19 at 11.52.37 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ZPe7l&d=%2Fa%2FN3000008d7mb%2FQllTUWIA.Aq9K.CQuDisoYkSouF9bsxsVvgN0_IpTdc&asPdf=false)

## 💡New Project - Rate Card Selection: Alphabetical Sorting- C- 00013178

The Rate Card selection dropdown in the New Project Creation UI has been improved for better usability. Rate Cards are now displayed in alphabetical order, making it easier for users to quickly find and select the appropriate option during project setup.

![Screenshot 2025-04-14 at 3.43.25 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Ywads&d=%2Fa%2FN3000008Qpgb%2FTrn9YAbDro29BOpixeZpMZUOYoWRBX.SVXMoP_JoCzM&asPdf=false)

## Resource Planner - Display Actual Hours

A new enhancement has been introduced to improve the visibility of actual logged hours. When the **Display Actual Hours** toggle is ON, the system will display the logged hours of the resource directly in the summary row of planner. Depending on which toggle is enabled, the display format will now show: **Clock icon – Logged Hours – Regular Hours (Scheduled/Planned) – Percentage (%).** This format makes it easy for users to quickly compare actual logged time against scheduled or planned hours, providing clearer insight into resource utilization and performance at a glance.

## Resource Planner - Dual Display of Hours and Percentages for Enhanced Tracking

With this update, when both the **See in %** and **See in Hours** toggles are activated, the system will now display both hours and percentages at the project and task levels, providing a comprehensive view of resource allocation. These enhancements offer users greater flexibility and insight, allowing for more precise tracking and easier analysis of actual versus planned work across multiple views.

![Screenshot 2025-04-24 120330.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Zm7iz&d=%2Fa%2FN3000008mMCv%2FYc6pDzCHE1HMT6hc9nfsMwsDoXONhzOqfr58235wIrU&asPdf=false)

## 🔥Workspace: Auto-Rescheduling of Linked Tasks on Start/Due Date Update

Tasks with predecessor links in the Workspace will now automatically reschedule dependent tasks when their start or due dates are updated. This brings consistent behavior across the Workspace, aligning with the existing auto-scheduling functionality in Timeline View.

# Operation Fix it v50.3

## Project Status Report Button Error with Custom Field Configuration- C- 00012842

Resolved an issue where the Project Status Report button would throw an error if a custom field was set in the `Actual_API_Name__c` configuration. The system now correctly handles dynamic field additions when generating the report.

## Resource Planner - Correct Indentation for Projects without tasks - C - 00013301

A bug has been fixed where projects without any associated tasks were incorrectly displayed as indented in the project view.

## 🚨New Project Layout: Added Completion % Method and Bottom-Up Planning Options

The New Project page layout now includes the **Completion % Method** and **Bottom-Up Planning** fields. These additions provide greater control over project setup and planning preferences directly from the project creation screen.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
