---
title: "Klient 41.0.3 Release Notes "
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI2fCAG"
keywords: ""
---

# Klient 41.0.3 Release Notes 

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI2fCAG)*

---

##### Table Of Contents

- [Table of Contents](#USdACAa75Lr)
- [Release Notes](#USdACANkBPS)
- [Improvements](#USdACAqUrgo)

  - [Assign Resources directly in Workspace](#USdACAK7WSP)
  - [Mass Actions (Delete tasks, Change assignee, Update status)](#USdACAhKarw)
  - [Kanban Board](#USdACAaVYiv)
  - [Kanban Board - Filters & Presets](#USdACAFgTUN)
  - [Other Improvements & Updates](#USdACAF1MC9)
  -
  - [Known Issues](#USdACA0OEby)

- [Installation URL](#USdACAMZR4S)

---

# Klient 41.0.3 Release Notes

# Table of Contents

**Release NotesImprovementsBug FixesKnown Issues
Installation URL**

---

# Release Notes

Several improvements and new features have been added to the Workspace & Kanban Board in this release version focusing on easy task management and improving efficiency of our users

# Improvements

## Assign Resources directly in Workspace

- New `Assignees` column is now available to view/assign resources without needing to leave Workspace
- User has the ability to show/hide the `Assignees` column, similar to other columns in grid
- On clicking within the Assignees column, schedule tab is opened on the right side panel

![ka04z000000PqJ6AAK-image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045QyU)

![ka04z000000PqJ6AAK-image (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045QyZ)

## Mass Actions (Delete tasks, Change assignee, Update status)

- Now, you can select multiple tasks in the Grid with `CTRL Keyboard + mouse Left Click` to perform actions in bulk

  - Trash - Use trash icon available in the workspace controls to delete tasks
  - Change Assignee - Use change assignee icon in the workspace controls to update task owner and contributors
  - Update Status - Use update status icon in the workspace controls to update task status

![ka04z000000PqJ6AAK-image (2).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qye)

![ka04z000000PqJ6AAK-image (3).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qyj)

![ka04z000000PqJ6AAK-image (4).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qyo)

![ka04z000000PqJ6AAK-image (5).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qyt)

## Kanban Board

- New tab called `Kanban Board` is now available so you can implement Kanban to manage work at personal and organizational level
- By default, all tasks are shown irrespective of the project
- You can apply filters to the tasks to see and manage relevant tasks based on My Work, specific project, specific users etc.

![ka04z000000PqJ6AAK-image (6).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qyy)

## Kanban Board - Filters & Presets

- Filters can now be applied to your Kanban Board! You can choose from the standard list of filters to quickly filter out relevant tasks as required per your use case or create your own custom filters

![ka04z000000PqJ6AAK-image (7).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qz3)

![ka04z000000PqJ6AAK-image (8).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045Qz8)

- Use presets to save your Kanban “view” as needed. Presets will save the filters along with other settings of the Kanban Board such as Group By, Sort By and Sort Order![ka04z000000PqJ6AAK-image (9).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9r&feoid=00N1P00000A2Spm&refid=0EM4z0000045QzD)

## Other Improvements & Updates

- `Project GANTT` button on the Project is now renamed to `Workspace`
- By default `Sync Project/Task Schedules` & `Sync Dates` fields on the Project will be 'True'
- Creating new task from the Grid in Workspace will default the `Billable` flag value based on the Billable flag value of the project
- Export button in the Workspace is now no longer available
- `Task name` max character allowed length is now limited to 80 in Grid. User will be prevented to type more than 80 characters
- UI improvements and cosmetic updates have been done to the predecessor tab in the task side panel in Workspace
- Consistency to the delete (trash) icon in the task side panel
- Remove Assignee option is available in schedule tab in the task side panel

## Bug Fixes

- Case [00005484](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z52E8AAJ/view): Project status mapping page is now available
- Case [00005499](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z57f9AAB/view): Permission issue of not being able to generate an invoice using Platform license is now fixed
- Issue with slack time showing by default in the workspace chart is now fixed
- Issue with information not loading on the `Edit Task Schedule Window` in the task side panel is now fixed
- Issue with not being able to save updates to the `Task Schedule Window` in the task side panel is now fixed
- Issue with not being able to save `Contstraint Type` field value in Workspace Grid is now resolved
- Issue with not being able to add a new expense line record when a new expense type is used is now resolved
- System now prevents user to add the same resource with same role to the same task
- Issue with page loading continuously when lag field is edited in the Predecessor tab in Workspace side panel is now fixed
- Issue with not being able to add a new filter in Kanban Board while using a `Console App` is fixed
- `Component error modal` on saving a filter in Kanban Board is fixed
- Issue with Workspace Grid view going `blank white` while editing the right side task panel is fixed
- Issue with not being able to `Generate Vendor Invoice` is fixed
- Issue of page loading continuously after deleting filter In Kanban Board is fixed
- Issue with tasks reordering when saving from right side task panel in Workspace is fixed

​

## Known Issues

- Workspace page needs to be reloaded if a filter which is used in an existing preset is deleted and user switches from this preset to another

# Installation URL

Contact Klient Support if you would like to upgrade to this version.
