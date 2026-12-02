---
title: "Klient 42.1.1 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkD8CAK"
keywords: ""
---

# Klient 42.1.1 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkD8CAK)*

---

##### Table Of Contents

- [Table of Contents](#QHIACA1vvQ6)
- [Release Notes](#QHIACAuZDwp)
- [Improvements](#QHIACAQVuwN)

  - [Cosmetic Updates of Task Side Panel](#QHIACA0pV8t)
  - [Keyboard Navigation in Workspace](#QHIACAcVCS3)
  - [Other Improvements & Updates](#QHIACAySYQk)
  -
  - [Known Issues](#QHIACAZslyT)
  - [Upgrade from <v41](#QHIACA77zHe)

- [Installation URL](#QHIACAPi0UC)

---

# Klient 42.1.1 Release Notes

# Table of Contents

**Release NotesImprovementsBug FixesKnown Issues
Installation URL**

---

# Release Notes

This release focuses on `Workspace` component improvements and has numerous bug fixes and enhancements

# Improvements

## Cosmetic Updates of Task Side Panel

- Task side panel now has better padding, borders and color highlights of the field labels in the `Detail` tab

![ka04z000000XxfIAAS-image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9t&feoid=00N1P00000A2Spm&refid=0EM4z0000045QzX)

​

​

- Task side panel now has better padding, borders and color highlights of the field labels in the `Time` tab

![ka04z000000XxfIAAS-image (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9t&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qzc)

## Keyboard Navigation in Workspace

- Keyboard navigation is now improved so users can easily enter and update values inline for `Number` and `Date` type fields using keyboard
- On Pressing `Enter` right side panel no longer opens for `text` type fields and user is able to start inline editing. However, if `Enter` is pressed on a `Rich Text Area` type field the side panel will open
- On Pressing `Enter` on Assignee column, `Assignee` tab on the right side panel will open
- `CTRL + ENTER` now creates a new child task when using `Workspace` Grid
- `SHIFT + ENTER` now creates a new sibling task when using `Workspace` Grid
- Pressing `Enter` key now starts inline editing instead of opening the right side panel for `text` type fields
- Pressing UP/DOWN arrow keys on Keyboard while inline editing a cell in `Grid` do not cancel inline editing anymore

## Other Improvements & Updates

- `Workspace` Grid view now properly handles display of `Rich Text Area` fields
- `Workspace` Grid view now properly handles special characters such as `&``, “ , []` etc.
- `Description` column gets updated real-time in `Grid` when updates to the same field are done in the Task Side Panel in `Workspace`
- For better performance of the `Kanban Board` system level filter has been applied to `exclude` tasks from `Archived` and `Template` projects when Kanban Board component is loaded and `Standard Filters` are used
- On creating a new project, `Sync Dates` and `Sync Project/Task Schedule` fields default to `TRUE`
- Users can now select multiple files to upload using the Expense LWC component. Uploaded files also show in the upload window![ka04z000000XxfIAAS-image (2).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9t&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qzh)
- `Bill Rate` field is added to the `Project Resource` page layout
- `Proficiency` tab is now added to the `Klient Config` app
- On the Project Page, page tabs `Planner` and `Workspace` are now removed. Users are advised to use buttons on the Project to invoke these components
- Klient Project Fieldset called `Project Detail` is updated
- New text (255) field called `Next Step` is added to Klient Project & Klient Task object
- Klient Project field called `Project Type` has updated picklist values (`Customer` & `Internal`)
- Updates have been done to Klient Project Page Layout
- Klient Task fieldset called `Gantt New Fields` is now renamed to `Grid Columns` and is updated

## Bug Fixes

- Case [00005008](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2gf7AAB/view): Issue with `Task Assignments` getting linked to the same `Project Assignment` when multiple roles for the same resource exist has been fixed. Now `Task Assignments` get linked to the respective `Project Assignment` even if same resource has been assigned multiple roles
- Case [00005503](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z59BLAAZ/view): Expense line upload improvements for Expense LWC component
- Case [00005477](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z4zxVAAR/view): Issue of `Time Off Splits` not getting created if no Holiday Schedule dates exist is fixed
- Case [00005496](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z57V9AAJ/view): Issue with `Workspace` component not loading on the Proposal page is fixed
- Issue with bar chart not getting created instantly on the `Workspace` Chart when creating a new task in Grid is fixed
- Issue with `Due Date` not getting updated for the Parent Task on the Grid when update is made in the task side panel in `Workspace` is fixed
- Issue with Task Status not getting updated on the Grid when completing all checklist tasks in `Workspace` is fixed
- Issue with filters not removing when remove all filters option is chosen in the `Filter` Component is fixed
- Multiple `Uncaught Type` error issues while using `Workspace` are now fixed
- Issue with not being able to send survey from the Project is fixed
- Issue with not being able to open survey link is fixed

  - Ensure Read permission is given to Krow__Survey_Response__c object, Krow__Krow_Project__c and Krow__Project_Owner__c fields of Krow__Survey_Response__c object in Klient Guest User Permission Set

​

## Known Issues

- Workspace page reloads twice when switching `presets`
- Rich Text Area fields do not render `Numbers, Bullets and Next line` properly in `Workspace`. This shall be fixed in subsequent release

## Upgrade from <v41

Note - If you are upgrading from a version <v41 of Klient PSA app to this version, please expect the following changes along with the changes mentioned in [Klient Upgrade Procedure](https://klient.quip.com/bBUYAgtCkDaE)

- Project GANTT is rebranded to Workspace

  - Label of the button is updated

- LWC Board is rebranded to Kanban Board

  - New tab called `Kanban Board` is now available so you can implement Kanban to manage work at personal and organizational level
  - ![ka04z000000XxfIAAS-image (3).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9t&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qzr)

# Installation URL

Contact Klient Support if you would like to upgrade to this version.

​

​
