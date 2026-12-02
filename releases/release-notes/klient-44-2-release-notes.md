---
title: "Klient 44.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJDlCAO"
keywords: ""
---

# Klient 44.2 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJDlCAO)*

---

##### Table Of Contents

- [Enhancements](#NSBACApy1nL)

  - [Global Workspace Enhancements](#NSBACA6vMlv)
  - [My Timesheet TAS/PAS Component Enhancements](#NSBACAKxcsh)
  - [Other Enhancements](#NSBACAsFq5Z)

- [Installation URL](#NSBACAY6Po5)

---

# Klient 44.2 Release Notes

The following Release Notes introduce all the new features and enhancements made available for Klient v44.2 and all internal versions released since Klient v44.

# Enhancements

## Global Workspace Enhancements

The Global Workspace now brings feature parity with the Project Workspace and supports the following:

- **Editable Grid:** Project and Task fields can now be edited within the project edit mode.
- **Editable Timeline:** The timeline can be edited from within the project edit mode.
- **Drag & Drop:** Task drag and drop is supported within the project edit mode.

### Known Issues

- The **Collapse button** is not working as expected to collapse all projects and tasks.
- The **Duration** field value is not calculated as expected during the initial load if the project’s tasks are not all loaded.
- Changing a task’s date by dragging the task in Chart view throws an exception.

## My Timesheet TAS/PAS Component Enhancements

- The **TAS Component** on My Timesheet page is now read-only.
- Hover text was added to the PAS/TAS columns on My Timesheet to clarify their content.
- My Timesheet **TAS Component** now displays all Task Assignments where time is scheduled for the selected week. Previously, only those tasks already added to the timesheets were shown in the TAS Component.
- On My Timesheet, the PAS/TAS and PAS/TAS Component toggle can now be hidden using the **Enable Task Assignment Schedule On Timesheet** field on **Klient Timesheet Configuration** custom settings. The Enable Project Schedule On Timesheet custom setting was also renamed **Enable Project Assignment Schedule On TS**.

## Other Enhancements

- When the custom setting **Mass Timesheet Approval By Split** is enabled, Timesheet grouping is done by Timesheet Role; when the setting is disabled, the grouping is done by Resource Role.
- User interface improvements were done to the **% Actual Workday** scheduling mode on the **Task Assignment Schedule** edit screen.
- Adjustments were made to the Post-Install Script:

  - In the **Klient TimesheetConfiguration** custom settings, **Enable Project Schedule On Timesheet** is now set to TRUE.
  - In the **Klient TimesheetConfiguration **custom settings, **Timesheet Admin** is now set to FALSE.
  - In the **Klient UserConfiguration **custom settings, **Project Admin** is now set to FALSE.

- Permissions to access and write to Klient Metadata object were added to all Klient Permission Sets.
- Duplicate Resource Utilization Records are no longer created. Also, Klient Trigger Disable Resource Utilization custom setting is now defaulted to TRUE.
- Deleting Time entered from the Tasks’ Right Side Panel now also deletes the Time Entry from My Timesheet.

# Installation URL

Contact Klient Support if you would like to upgrade to this version.
