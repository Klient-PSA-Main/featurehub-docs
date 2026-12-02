---
title: "Klient 43.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI1rCAG"
keywords: ""
---

# Klient 43.2 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI1rCAG)*

---

##### Table Of Contents

- [Table of Contents](#KZQACABfXUO)
- [Release Notes](#KZQACAypGBh)
- [New Features](#KZQACAlaMxz)

  - [Global Workspace Improvements](#KZQACAn4AiZ)

    - [Configuration Considerations](#KZQACAaMHvW)

  - [Expense Line LWC](#KZQACAENmTL)

    - [Configuration Considerations](#KZQACAMlhGb)

  - [Back on popular demand!](#KZQACApjY2r)

    - [Configuration Considerations](#KZQACAhsV5J)

  - [Other Improvements & Updates](#KZQACAvYH41)
  -

- [Installation URL](#KZQACALlGyX)

  - [Known Issues](#KZQACAibeOZ)

---

# Klient 43.2 Release Notes

# Table of Contents

**Release NotesNew FeaturesBug FixesKnown Issues
Installation URL**

---

# Release Notes

This release introduces new enhancements to Global Workspace, Expense Line LWC Mobile and fixes several issues and bugs

# New Features

## Global Workspace Improvements

  - New tab called `Global Workspace` is introduced to access Workspace from all projects context
  - New icons have been added to the Grid in Global Workspace allowing you to now open tasks and project detail page just by one click

![ka04z000000PqGQAA0-image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9x&feoid=00N1P00000A2Spm&refid=0EM4z0000045R0f)

  - Project and task filters have been de-coupled in Global Workspace allowing you to filter separately on Project fields and Task fields

![ka04z000000PqGQAA0-image (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9x&feoid=00N1P00000A2Spm&refid=0EM4z0000045R0k)

​

### Configuration Considerations

Give access to `Global Workspace` tab in relevant permission sets for user to access this new tab

---

## Expense Line LWC

  - Users now have the ability to save mileage distance using Expense Line LWC

    - `Distance` field is now available at the Expense Line object and users have ability to enter value for distance

### Configuration Considerations

  - To add this feature, the following must be added to respective page layouts, and permissions must be granted to users

**Object**: Krow__Expense_Line__c

**Field**: Krow__Distance__c

  - Case [00005946](https://krowsoftware.lightning.force.com/lightning/r/5004z00001dhrmOAAQ/view): Only active Expenses Type now show on Expense Line LWC
  - Users now have ability to control which fields appear on Expense Line LWC components via fieldset called Expense Line Edit
  - Expense Line LWC is now fully supported on mobile devices - android and iOS

    - User can add details to expense lines
    - User can upload expense receipts directly from their mobile app

![ka04z000000PqGQAA0-image (2).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9x&feoid=00N1P00000A2Spm&refid=0EM4z0000045R14)
![ka04z000000PqGQAA0-image (5).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9x&feoid=00N1P00000A2Spm&refid=0EM4z0000045R1O)
![ka04z000000PqGQAA0-image (6).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9x&feoid=00N1P00000A2Spm&refid=0EM4z0000045R1T)

​

---

## Back on popular demand!

  - Import Expenses feature is now back in this version
  - Project Status page is also back in this version

    - For best user experience, following should be checked to TRUE in `Project Settings` custom setting

![ka04z000000PqGQAA0-image (7).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9x&feoid=00N1P00000A2Spm&refid=0EM4z0000045R1Y)

​

### Configuration Considerations

To add this feature, access to following pages should be granted to users:

  - ImportExpensesPage
  - ProjectStatusReport

​

---

## Other Improvements & Updates

  - Default slider position of `Default` view in `Workspace` has been adjusted and moved towards center of the page
  - Case [00005271](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z3oYPAAZ/view): Custom validation rules are now supported in mobile timesheet
  - Case [00005620](https://krowsoftware.lightning.force.com/lightning/r/5004z00001cCuylAAC/view): `Invoiced` field of `Klient Project` object has an updated help text
  - Filter component now allows to edit existing applied fields filters rows without needing to remove them

## Bug Fixes

  - Case [00004946](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2NpUAAV/view): Positioning of timeline has been adjusted so Task Name on the `Default` view in Workspace is not Cut Off when Workspace is loaded
  - Case [00005257](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z3jwgAAB/view): Error while dragging a Task Assignment in the Resource Planner, Scheduled View, Week view is now resolved
  - Case [00005290](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z3wbRAAR/view): The visibility of work week day’s on Task Assignment Schedule Edit window is now handled properly
  - Case [00005440](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z4i9nAAB/view): `My Approvals` picklist option is no longer available in the Approval Status field on Mass Timesheet Approval page when custom setting `Mass Timesheet Approval By Split` is ON
  - Case [00005573](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z5bvDAAR/view): Proper validations are now in place on Mobile Timesheet so user who does not have a PA for a project is not able to choose the same Project to enter time
  - Case [00005714](https://krowsoftware.lightning.force.com/lightning/r/5004z00001cEV42AAG/view): Better handling of comments pop-up to view comments on My Timesheet
  - Case [00005716](https://krowsoftware.lightning.force.com/lightning/r/5004z00001cEW9lAAG/view): Task Assignment Schedule Edit window now accepts 0.5 increments in `Total Hours` field
  - Case [00005827](https://krowsoftware.lightning.force.com/lightning/r/5004z00001cFzBMAA0/view): User custom settings `Default to Task Time Tab` or `Default to Task Schedule Tab` are now respected
  - Case [00005851](https://krowsoftware.lightning.force.com/lightning/r/5004z00001cjSCBAA2/view): Issue with Project Owner not being able to see timesheets of other resources under his project is now fixed
  - Case [00005902](https://krowsoftware.lightning.force.com/lightning/r/5004z00001ckBsCAAU/view): Task Assignment Booking status from workspace task scheduling is now respected in Resource Planner
  - Case [00005937](https://krowsoftware.lightning.force.com/lightning/r/5004z00001dhfXiAAI/view): Roadmap on KORG community now works
  - Case [00005978](https://krowsoftware.lightning.force.com/lightning/r/5004z00001diIZzAAM/view): `Owner` field is added to Project Detail fieldset so it will appear on new project creation page
  - Case [00005982](https://krowsoftware.lightning.force.com/lightning/r/5004z00001diKhOAAU/view): Insert Permission error when cloning a project from template with `Klient User` Permission Set is now resolved
  - Case [00005983](https://krowsoftware.lightning.force.com/lightning/r/5004z00001diKiMAAU/view): Error when inserting task template with `Klient User` Permission Set is now resolved
  - Case [00005985](https://krowsoftware.lightning.force.com/lightning/r/5004z00001diLGcAAM/view): Error while creating a Project Assignment in Assignment UI from Workspace with `Klient User` Permission Set is now resolved
  - Case [00005990](https://krowsoftware.lightning.force.com/lightning/r/5004z00001diU9wAAE/view): Issue opening up the Resource Planner with `Klient User` Permission Set is now resolved
  - Case [00006002](https://krowsoftware.lightning.force.com/lightning/r/5004z00001diZ8zAAE/view): Issue with not being able to Delete a Timesheet record in My Timesheet using `Klient User` Permission Set is now resolved
  - Case [00006003](https://krowsoftware.lightning.force.com/lightning/r/5004z00001diZCXAA2/view): Issue with not being able to create a new timesheet record in My Timesheet without having Edit Permission on Task is now resolved
  - Case [00006006](https://krowsoftware.lightning.force.com/lightning/r/5004z00001diZtkAAE/view): Issue with Proposal Line Discount reverting back to 0 is now resolved
  - Sequence of tasks now retain their order when using insert task template flow

​

# Installation URL

Contact Klient Support if you would like to upgrade to this version.

​

​

## Known Issues

  - When expense line is added using expense line LWC on mobile, user needs to refresh the related list to see newly created expense line
  - Expense Date field width sometimes get cut-off in Expense LWC Component on mobile (iOS limitation)
  - Selecting multiple files to upload using Expense Line LWC component is not currently supported (Android limitation)

​

​
