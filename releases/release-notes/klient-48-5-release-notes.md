---
title: "Klient 48.5 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QpdKAE"
keywords: ""
---

# Klient 48.5 Release Notes

> With this release, we are adding new features and enhancements to our Kanban and Workspace interfaces. Read the notes below to learn more.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QpdKAE)*

---

Released on: 3 October 2023

# Kanban Enhancements and Fixes - Phase 2

As part of our continuous efforts to improve the features our users appreciate the most, we are proud to introduce some exciting enhancements to our **Project Kanban** and **Global Kanban**, as described below.

For more information, read [Project Kanban Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Kanban-Overview) and [Global Kanban Overview](https://krowsoftware.my.site.com/customer/s/article/Global-Kanban-Overview).

## Hide Empty Columns

A new **Hide Empty Columns** toggle has been added to the Kanban view options. When this toggle is enabled, columns without any cards in them will be removed from the board. You will then benefit from a cleaner view of your task cards.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Vrlrj&d=%2Fa%2F4z000000JsOd%2FZLYFCvMcndyAXVU3hZvT9oH5DVMoTORpIm14DFe4CUE&asPdf=false)

The **Hide Empty Columns** toggle status is not saved in presets. It will also disable automatically when you select a different **Group By** value or if there are no cards to display within the defined filter settings.

## Display Images on Kanban Cards

Images from **Formula fields** can now display directly on Kanban Cards. Simply add the desired field to the **Project Kanban Card Fields** or **Global Kanban Card Fields** field set to view the corresponding images.

![2023-10-11_12-40-46.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhqjv&d=%2Fa%2F4z000000JsVP%2Fi247NYJgHALBtj4.KR.szhNYZBXmr852GS8gTsc0GVY&asPdf=false)

***Note: Images that are over 38px high and 250px wide may appear truncated.*

## Lookup Field Support for Grouping

It is now possible to use **lookup fields** as columns for the Project and Global Kanban. To use a field as a grouping option, make sure that it is added to the **Kanban Grouping Options** field set as described above.

Lookup-type fields are marked with **(L)** in the **Group By** menu:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrlRf&d=%2Fa%2F4z000000JsOT%2FcPSwjHKOborvBT_3ZxAc9jl5ewll_CwtndJwSjgcZg0&asPdf=false)

When the selected grouping option is a lookup field, only values used in the visible Kanban cards will display as columns.

## New Grouping Options Field Set

We created the Klient Task field set **Kanban Grouping Options**, in which system administrators can specify which Klient Task fields are available in the **Group By** menu.

***Note: Only Picklist and Lookup type fields can be used as Kanban grouping options. Fields of other types added to this set will not appear in the Group By menu.*

## Relabeled Kanban-Related Field Sets

We updated the labels and descriptions of the following **Klient Task field sets**, which help define the content visible in the Project Kanban and Global Kanban:

| New Label | Previous Label | API Name | Description |
| --- | --- | --- | --- |
| Kanban New Task Form Fields | Project Task Board Add | <br>Krow__K_ProjectTaskBoard_Add | This field set controls the fields users see when creating a new Klient Task from the Kanban. Selected fields apply to both the Project Kanban and the Global Kanban. |
| Project Kanban Card Fields | Project Task Board Fields | Krow__K_ProjectTaskBoard_Fields | This field set controls the fields users can see on the Kanban cards of the Project Kanban. |
| Kanban Sorting Fields | Project Task Board-Sortfields | Krow__K_ProjectTaskBoard_SortFields | This field set controls the fields users can see under the Sort By option of the Kanban. Selected fields apply to both the Project Kanban and the Global Kanban. |
| Global Kanban Card Fields | Global Kanban Board Fields | Krow__Global_Kanban_Board_Fields | This field set controls the fields users can see on the Kanban cards of the Global Kanban. |

# New Icon for Milestone Payments

In the **Workspace Timeline** view, **Milestone Tasks** with a value in the **Milestone Payment** field are now represented with a **black diamond icon**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrrJv&d=%2Fa%2F4z000000JsP2%2FYKwVqKzA789aZ0K8bp7FPb8tEHXy0IzZ1hqUUY.hSuw&asPdf=false)

This will help you differentiate them from Milestone Tasks that do not include a payment, which are still indicated with a purple diamond.

To learn more, read [Milestone Tasks](https://krowsoftware.my.site.com/customer/s/article/Milestone-Tasks).

# Move Task from Workspace Grid Right-Click Menu

Thanks to this new feature, you can now move a Klient Task more easily in the **Project Workspace Grid**! Simply right-click the desired task name and click **Move Task**, then select the desired location in the project hierarchy.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrllX&d=%2Fa%2F4z000000JsOY%2FalkQc1Nlm9l3klgUpOXUjRX976TuZxsW7RmT40tM0jE&asPdf=false)

***Note: You cannot move tasks when filters are applied to the Workspace Grid view.*

Read [New Workspace Grid View](https://klient.force.com/customer/s/article/New-Workspace-Grid-View) for more details.

# Warnings for Disabled Features in Workspace

To maintain the integrity of the Work Breakdown Structure (WBS) in the Workspace, some features are **automatically disabled** when task filters are applied. For clarity purposes, when any filter other than **All Tasks** is in use, the disabled buttons and menus are now greyed out and we added messages to warn users that the feature is currently unavailable.

Here is a list of the features that are disabled when task filters are applied:

- Move Tasks via drag and drop in the Grid
- Move tasks from the right-click menu
- Expand/collapse subtask levels from the right-click menu
- Indent tasks
- Outdent tasks

To re-enable those features, select **All Tasks** in the Filter menu.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
