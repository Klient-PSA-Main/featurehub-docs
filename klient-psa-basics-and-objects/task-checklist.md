---
title: "Task Checklist"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXqjKAG"
keywords: "to do items on a task, checklist that drives task completion, subtask checklist, check all items to complete a task, task checklist fields, sort order for checklist items, is completed checkbox, add a checklist to a task"
---

# Task Checklist

> The Task Checklist object lets you add to-do (checklist) items to a Klient Task, optionally driving task completion when all items are checked.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXqjKAG)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Buttons & Components](#buttons-components)
- [Field Dictionary](#fields)
- [How Calculated Fields Work](#calc)
- [Related Articles](#related-articles)

# Task Checklist

The Task Checklist object adds to-do (checklist) items to a Klient Task. When the task’s **Enable Task Completion from Checklists** box is ticked, the task’s **% Complete** is recalculated automatically as the share of checklist items that are completed (for example, 3 of 4 items checked sets the task to 75%).

The API name of this object is `Krow__Task_Checklist__c`.

---

# Good to Know

- This is a detail record in a master-detail relationship with **Task**; it inherits sharing and ownership from its parent and is deleted with it.
- The record `Name` is system-generated (auto-number, format TC-0000).
- When an item is marked **Is Completed**, **Completed On** is set to today and **Completed By** to the current user (unless already filled in). Unticking the item clears both fields.
- When **Enable Task Completion from Checklists** is ticked on the task, **% Complete** is recalculated whenever a checklist item is added, deleted, or ticked/unticked.
- When recurring tasks are generated, the checklist items of the original task are copied to each new occurrence.

---

# Data Model

This object is the detail side of a master-detail relationship with Klient Task (`Krow__Task__c`), through the **Klient Task** field (`Krow__Krow_Task__c`). On the task, the items appear in the **Task Checklists** related list. **Completed By** (`Krow__Completed_By__c`) is a lookup to User identifying who ticked the item. The object has no child objects of its own.

---

# Buttons & Components

**Checklist (Task record page and task panel)**

Checklist items are managed from the Checklist tab on the Klient Task record page and in the task edit panel (Gantt, Resource view, My Work, Project Board). Type in **Add Checklist** and press Enter to create an item; tick the box to complete it (completed items are struck through and show Completed By); use the pencil to edit the description, the X to delete it, and drag items to reorder them (saved as Sort Order). A **Hide Completed** toggle hides ticked items. The tab shows a counter of checklist items.

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Task Checklist Name | Auto Number | Reference number given automatically to each checklist item, in the format TC-0001. It cannot be edited. The wording of the item is held in Description, not here. |
| `Krow__Description__c` | Description | Long Text Area(32768) | The text of the checklist item, as shown in the task’s Checklist tab. An item with a blank description is not saved. It is carried over by template-based projects, Gantt copy and paste, recurring tasks and project export/import. |
| `Krow__Sort_Order__c` | Sort Order | Number(4, 0) | Position of the item in the task’s checklist, set when you drag items into a new order. Newly added items have no Sort Order and are listed last until the list is reordered.<br>⚙ **Set by Klient PSA when checklist items are dragged into a new order** — [How it works](#calc-order) |
| **Relationships** |  |  |  |
| `Krow__Krow_Task__c` | Klient Task | Master-Detail(Task) | The task this checklist item belongs to. Required and set automatically when you add an item from the task’s Checklist tab; it cannot be moved to another task. Access follows the task, and deleting the task deletes its items. |
| `Krow__Completed_By__c` | Completed By | Lookup(User) | The user who ticked the item as done; shown as "<date> by <name>" in the Checklist tab. Filled only when an existing item is ticked, not when an item is created already ticked.<br>⚙ **Set when Is Completed is ticked; cleared when it is unticked** — [How it works](#calc-stamps) |
| **Scheduling & Dates** |  |  |  |
| `Krow__Completed_On__c` | Completed On | Date | The date the item was ticked as done. Filled only when an existing item is ticked, not when an item is created already ticked.<br>⚙ **Set when Is Completed is ticked; cleared when it is unticked** — [How it works](#calc-stamps) |
| `Krow__ClonedCreatedDate__c` | ClonedCreatedDate | Date/Time | Keeps copied checklists in their original order: holds the creation date and time of the item it was copied from. Blank on items added by hand. Not meant to be edited.<br>⚙ **Set when checklist items are copied from a template or source task** — [How it works](#calc-order) |
| **Configuration & Behavior** |  |  |  |
| `Krow__Is_Completed__c` | Is Completed | Checkbox | Ticked when the checklist item is done. Defaults to unticked. Ticking it fills Completed On and Completed By; unticking clears them. If the task has Enable Task Completion from Checklists ticked, the task’s % Complete is set to the share of its checklist items that are completed. Open items also drive the checklist indicator in the Gantt and the open-item count on the task panel.<br>⚙ **Setting: Drives task % Complete when Enable Task Completion from Checklists is ticked on the task** — [How it works](#calc-complete) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Unique Salesforce identifier for the checklist item, set automatically on creation. |
| `IsDeleted` | Deleted | Checkbox | Salesforce ticks this when the checklist item is in the Recycle Bin. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Present only in orgs with multiple currencies enabled. Because checklist items are details of a task, the currency always follows the parent task and cannot be set separately. Checklist items hold no amounts, so it has no effect. |
| `CreatedDate` | Created Date | Date/Time | Date and time the checklist item was created. Items with no Sort Order are listed in the Checklist tab in the order they were created. |
| `CreatedById` | Created By ID | Lookup(User) | User who created the checklist item. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time the checklist item was last changed, including ticking, unticking or reordering. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last changed the checklist item. If a completed item has no Completed By, the Checklist tab shows this user’s name instead. |
| `SystemModstamp` | System Modstamp | Date/Time | Date and time the record was last changed by a user or by an automated system process. Used by Salesforce internally. |

---

# How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA, or change the parent task when they are ticked.

### 1. Task % Complete from the checklist

When the parent task has **Enable Task Completion from Checklists** ticked, Klient PSA sets the task’s **% Complete** to completed items ÷ total items × 100. It recalculates whenever a checklist item is added, deleted, or ticked/unticked in Is Completed. Tasks without that setting are not affected.

| **Change on the checklist** | **Recalculates % Complete?** |
| --- | --- |
| Item added or deleted | Yes |
| Is Completed ticked or unticked | Yes |
| Description edited | No |
| Items dragged into a new order (Sort Order) | No |

**Example.** A task with Enable Task Completion from Checklists ticked has 4 checklist items. Tick 1 → % Complete = **25**. Tick a second → **50**. Delete one of the open items → 2 of 3 complete → **66.67**. Untick both → **0**.

Is Completed also drives the Gantt’s checklist indicator (no checklist, open items, or all items completed) and the count of open items on the task panel. The Checklist tab can hide completed items.

### 2. Completed On and Completed By

When Is Completed changes from unticked to ticked on an existing item, Completed On is set to today and Completed By to the user making the change, unless a value is supplied in the same save. Unticking clears both. An item created already ticked (for example by a data load) gets neither unless they are supplied. If a completed item has no Completed By, the Checklist tab shows the Last Modified By user instead.

**Example.** Anna ticks "Send kickoff agenda" on 12 March: Completed On = **12 March**, Completed By = **Anna**, and the Checklist tab shows "12 March by Anna". Ben unticks it the next day: both fields are **cleared**. Ben ticks it again on 14 March: Completed On = **14 March**, Completed By = **Ben**.

### 3. Checklist order: Sort Order and ClonedCreatedDate

The Checklist tab lists items by Sort Order (blank values last), then by ClonedCreatedDate, then by Created Date. When you drag an item to a new position, every item shown is renumbered 1, 2, 3 from the top and saved. New items are created with no Sort Order, so they sit at the bottom until the list is reordered. ClonedCreatedDate holds the creation date of the source item when a checklist is copied, so copied items keep their original order.

**Example.** A task has items A (Sort Order 1), B (2), C (3) and a new item D (blank). D shows **last**. Drag D to the top: D = **1**, A = **2**, B = **3**, C = **4**.

### 4. What is copied with a checklist

| **How the task is created** | **Is Completed, Completed On, Completed By** | **Sort Order** | **ClonedCreatedDate** |
| --- | --- | --- | --- |
| Project from a template, task templates applied, recurring tasks generated | Copied from the source item | Copied | Set to the source item’s Created Date |
| Task copied and pasted in the Gantt | Unticked, blank | Copied | Blank |
| Project export and import | Unticked, blank | Blank | Blank |

Description is copied in every case.

**Example.** A template task has 3 items, 1 of them ticked. A project created from the template gets the same 3 items with that 1 **already ticked**, carrying the template’s Completed On and Completed By. The same task pasted in the Gantt gets 3 items, **all unticked**, in the same Sort Order.

---

# Related Articles

[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
