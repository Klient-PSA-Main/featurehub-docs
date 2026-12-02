---
title: "Can I report on the WBS numbers shown in the Project Workspace?"
type: "FAQ"
feature: "Project Workspace"
category: "Project Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cGq90AE"
keywords: "WBS report, work breakdown structure report, WBS field, WBS column, report on WBS, project task order, task order report, project workspace WBS"
---

# Can I report on the WBS numbers shown in the Project Workspace?

> No, the WBS numbers in the Project Workspace cannot be added to a Salesforce report, because they are calculated on screen and are not stored on Klient Task.

*FAQ · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cGq90AE)*

---

## Question

Can I report on the WBS numbers shown in the Project Workspace?

## Answer

No, the WBS numbers in the Project Workspace cannot be added to a Salesforce report, because they are calculated on screen and are not stored on Klient Task.

The Project Workspace works the numbers out from the task hierarchy, in the order tasks are shown, and recalculates them when you move, add, delete or sort tasks. The **Grid Columns** (`Krow__Gantt_New_Task_Fields`) field set controls the columns available in the grid, but WBS is built into the grid, so it is not in that field set. Adding a field to a field set does not make it reportable.

To report on tasks in the same order as the Workspace, sort the report by **Project Task Order** (`Krow__Project_Task_Order__c`) on Klient Task. It holds a single sequence number, for example 7, rather than a dotted number such as 1.2.3.

If you need the dotted number itself, an administrator can create a custom report type on **Klient Tasks** with **Klient Task Section Junctions** and add **Work Breakdown Structure** (`Krow__wbs__c`). Filter on the Klient Task Section's **Klient Project** not being blank and its **Section Type** being blank, so that only project rows remain. This stored value is less reliable than the grid:

- it restarts at 1 in each task section;
- it is refreshed only when someone reorders tasks in the Workspace (drag and drop, **Move Task**, **Add Task Above**, **Add Task Below**, indent, outdent, paste, Shift+Enter or Ctrl+Enter), so tasks added another way, such as imported, cloned or created from a template, stay blank until the next reorder;
- it can be out of date after tasks are deleted.

Question: Can I report on the WBS numbers shown in the Project Workspace? Answer:

No, the WBS numbers in the Project Workspace cannot be added to a Salesforce report, because they are calculated on screen and are not stored on Klient Task.

The Project Workspace works the numbers out from the task hierarchy, in the order tasks are shown, and recalculates them when you move, add, delete or sort tasks. The **Grid Columns** (`Krow__Gantt_New_Task_Fields`) field set controls the columns available in the grid, but WBS is built into the grid, so it is not in that field set. Adding a field to a field set does not make it reportable.

To report on tasks in the same order as the Workspace, sort the report by **Project Task Order** (`Krow__Project_Task_Order__c`) on Klient Task. It holds a single sequence number, for example 7, rather than a dotted number such as 1.2.3.

If you need the dotted number itself, an administrator can create a custom report type on **Klient Tasks** with **Klient Task Section Junctions** and add **Work Breakdown Structure** (`Krow__wbs__c`). Filter on the Klient Task Section's **Klient Project** not being blank and its **Section Type** being blank, so that only project rows remain. This stored value is less reliable than the grid:

- it restarts at 1 in each task section;
- it is refreshed only when someone reorders tasks in the Workspace (drag and drop, **Move Task**, **Add Task Above**, **Add Task Below**, indent, outdent, paste, Shift+Enter or Ctrl+Enter), so tasks added another way, such as imported, cloned or created from a template, stay blank until the next reorder;
- it can be out of date after tasks are deleted.
