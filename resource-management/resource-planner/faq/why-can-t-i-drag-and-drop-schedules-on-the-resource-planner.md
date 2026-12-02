---
title: "Why can’t I drag and drop schedules on the Resource Planner?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czNR0AY"
keywords: "drag and drop not working resource planner, cannot move schedule bar, drag disabled planner, one user cannot drag and drop, edge drag and drop planner, resource planner read only mode, cannot resize schedule, drag schedule utilization view, my schedule read only"
---

# Why can’t I drag and drop schedules on the Resource Planner?

> Drag and drop works only in the Planned and Scheduled views, at the Dy, Wk and Mo scales, and only when the planner isn’t read-only for you.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czNR0AY)*

---

## Question

Why can’t I drag and drop schedules on the Resource Planner?

## Answer

Drag and drop works only in the Planned and Scheduled views, at the Dy, Wk and Mo scales, and only when the planner isn’t read-only for you.

Dragging a schedule is turned off:

- in the Utilization and Availability views;
- at the **Hr** scale (view by hours in a day), where you can only draw a new schedule;
- on actual-hours bars and on read-only bars such as summary rows;
- on a row for a role with no resource yet (“Assign a resource to this role before moving its schedule.”);
- while a cell is being edited;
- when the planner is read-only for you: **Enable Read Only Mode Resource Planner** (Krow__Enable_Read_Only_Mode_Resource_Planner__c) in Klient User Configuration, or on My Schedule, the Klient User Read Only permission set group or **Enable Editable My Schedule** (Krow__Enable_Editable_My_Schedule__c) unchecked in Klient Configuration (unchecked by default).

You can’t resize a bar by dragging its edge; change its dates or hours instead.

If one user can’t drag while colleagues can, first check that they have no Klient User Configuration record of their own with **Enable Read Only Mode Resource Planner** checked. If not, the cause is usually their browser: try another browser or a private window, turn off browser extensions, and clear the browser cache.

For example, Jan can’t drag schedules in Edge while his colleagues can. In an InPrivate window with extensions off, dragging works, so he turns his extensions back on one at a time to find the one that blocks it.

Question: Why can’t I drag and drop schedules on the Resource Planner? Answer:

Drag and drop works only in the Planned and Scheduled views, at the Dy, Wk and Mo scales, and only when the planner isn’t read-only for you.

Dragging a schedule is turned off:

- in the Utilization and Availability views;
- at the **Hr** scale (view by hours in a day), where you can only draw a new schedule;
- on actual-hours bars and on read-only bars such as summary rows;
- on a row for a role with no resource yet (“Assign a resource to this role before moving its schedule.”);
- while a cell is being edited;
- when the planner is read-only for you: **Enable Read Only Mode Resource Planner** (Krow__Enable_Read_Only_Mode_Resource_Planner__c) in Klient User Configuration, or on My Schedule, the Klient User Read Only permission set group or **Enable Editable My Schedule** (Krow__Enable_Editable_My_Schedule__c) unchecked in Klient Configuration (unchecked by default).

You can’t resize a bar by dragging its edge; change its dates or hours instead.

If one user can’t drag while colleagues can, first check that they have no Klient User Configuration record of their own with **Enable Read Only Mode Resource Planner** checked. If not, the cause is usually their browser: try another browser or a private window, turn off browser extensions, and clear the browser cache.

For example, Jan can’t drag schedules in Edge while his colleagues can. In an InPrivate window with extensions off, dragging works, so he turns his extensions back on one at a time to find the one that blocks it.
