---
title: "Resource Planner - Quick Start Guide"
type: "Quick Start Guide"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xsXKAQ"
keywords: "resource planner quick start, getting started, resource allocation, PAS, TAS, planned view, scheduled view, utilization, availability, create assignment, swap resource, compare resources"
---

# Resource Planner - Quick Start Guide

> Learn how to plan, schedule, and manage resource allocation across your project portfolio using the Resource Planner in Klient PSA. Covers 10 tasks from accessing the planner to comparing resources.

*Quick Start Guide · [Resource Planner](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xsXKAQ)*

---

Quick Start Guide

# Resource Planner

Learn how to plan, schedule, and manage resource allocation across your project portfolio using the Resource Planner in Klient PSA.

### In This Guide

- [1. Access the Resource Planner](#access)
- [2. Understand Planned vs. Scheduled Views (PAS and TAS)](#views)
- [3. Read the Display — Groupings and Colors](#display)
- [4. Filter, Find Resources, and Save Views](#filter)
- [5. Create a Project or Task Assignment](#create)
- [6. Swap Assignee](#swap)
- [7. Manage and Reschedule Assignments](#manage)
- [8. Plan Changes Without Saving Them](#draft)
- [9. Compare Resources](#compare)
- [10. Quick Reference](#quick-reference)
- [11. Troubleshooting](#troubleshooting)

---

## 1. Access the Resource Planner

1. Click the **App Launcher** (grid icon)
2. Search for **Resource Planner**
3. Click to open

The Resource Planner displays an interactive planning grid with resources as rows and time periods as columns.

You can also access the Resource Planner from a Klient Project record by clicking the **Resource Plan** button, or use the **My Schedule** component on Home Page for a personal view of your own assignments and schedule.

![Screenshot of the Resource Planner showing the main grid interface with toolbar controls at top, resource names on left, and schedule blocks](https://klient.com/wp-content/uploads/2026/06/resource-planner-q1-main-interface-toolbar-grid-scaled.png)

## 2. Understand Planned vs. Scheduled Views (PAS and TAS)

### Planned View (PAS)

Shows Project Assignment Schedule hours — high-level allocation at the project level.

### Scheduled View (TAS)

Shows Task Assignment Schedule hours — task-level work assignments.

### How PAS and TAS Relate

The **Sync Schedules** field controls one-way sync: TAS → PAS. PAS changes do NOT flow to TAS. Always schedule at the TAS level.

### Utilization View

Shows percentage-based utilization metrics with color coding.

### Availability View

Shows remaining capacity after scheduled work. Capacity reflects any Resource Schedule that applies to those dates, so a resource on a temporary four-day week shows 32h rather than their standard 40h:

![Resource Planner Availability view showing weekly capacity changing from 40 hours to 32 hours to 30 hours as different Resource Schedules apply](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs6-availability-effective-hours.png) ![Screenshot of the Resource Planner toolbar highlighting the four view toggle buttons and timeline selector with Day Week Month Quarter](https://klient.com/wp-content/uploads/2026/06/resource-planner-q2-view-toggle-bar-timeline.png)

## 3. Read the Display — Groupings and Colors

### Groupings

- **Resource View** — Resources as primary rows, projects as children
- **Project View** — Projects as primary rows, resources as children
- **Project Role** — Resources grouped by role

### Color Coding

- **Project Status Colors** — Configurable via Color Mapping tab
- **Assignment Status Colors** — Pipeline, Soft Booked, Booked, Closed
- **Utilization/Availability Thresholds** — Green (on target), Yellow (below range), Red (above range)

## 4. Filter, Find Resources, and Save Views

Click **Filters** to filter by Resource, Project, Project Owner, Project Type, Project Status, Project Assignment Status, Account, Team, Queue, Project Role, Skill, Region, Practice, Location, and Scheduled Utilization %. Use visibility toggles: See in Hours, See in %, Billable Project Only, Display Actual Hours, Hide Completed Projects, Hide Completed Tasks, Hide Empty Rows, Hide Placeholders, Hide 0 Hours, and Hide Weekends. Save views as **Presets**.

In the **Skill(s)** filter you can combine skills with **AND**/**OR** logic and set a **Proficiency** rule per skill (Any, Greater than, Less than, or Between a percentage). For example, find resources who have *Apex AND French*, or who have *Salesforce rated above 80%*. AND binds tighter than OR, so *Apex AND French OR PMP* means *(Apex AND French) OR PMP*. Your skill logic and proficiency rules are saved with the view when you save a Preset. (Available in the Global, project-scoped, and My Resource Planner; the Resource Request Planner and Compare Resources match any selected skill.)

## 5. Create a Project or Task Assignment

1. Click an empty cell at the intersection of a resource row and date column
2. Select the **Project** and **Project Role**
3. Set **Start/End Date** and **Hours**
4. Check **Distribute Evenly** to auto-spread hours
5. Click **Save**

### Time-Based Scheduling

Enter a single **Hours** figure and a **Schedule Frequency** — **Per Day**, **Per Week**, **Per Month** or **Per Quarter** — and the system auto-calculates the daily hours from the resource’s Work Schedule. Available in both the **Planned** and **Scheduled** views, on the **Time Based Scheduling** tab of the **New Schedule** modal. **Start Time** and **End Time** are offered in **Scheduled** view only.

### Temporary Schedule Changes

Daily hours come from the resource's **Work Schedule** by default. When a resource works different hours for a limited period — a four-day week for one quarter, or reduced hours over a season — an administrator adds a **Resource Schedule** on the Project Resource record with a **Start Date**, an **End Date**, and the hours for each day. Inside that window the planner uses those hours; outside it, the Work Schedule applies again. If you change a Resource Schedule for dates that already have assignments, ask your administrator to run the recalculation utility — existing schedules are not recalculated automatically.

![Resource Schedules related list on a Project Resource showing three date-ranged schedules with Start Date, End Date and daily hours, and the New button](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs1-project-resource-related-list.png)

### Seeing which schedule applies

When you add a schedule from the Resource Planner, the **New Schedule** modal shows a read-only **Existing Resource Schedule for this period** panel listing any Resource Schedule that overlaps the dates you picked, with its hours for each day. It appears on both the **Standard Scheduling** and **Time Based Scheduling** tabs and updates when you change the dates. If the panel is not shown, no Resource Schedule covers those dates and the resource's Work Schedule applies.

![Time Based Scheduling tab showing the Resource Work Schedule baseline above the Existing Resource Schedule for this period panel](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs5-existing-rs-panel-timebased.png) ![Screenshot of the assignment creation dialog showing project selection, role, hours, and the Distribute Evenly checkbox and scheduling options](https://klient.com/wp-content/uploads/2026/07/resource-planner-q3-create-assignment-dialog-distribute-evenly-scaled.png)

## 6. Swap Assignee

1. Click an existing assignment block
2. Select the **Swap Resource** tab
3. Search for the replacement resource
4. The new resource inherits the existing schedule
5. Click **Save**

## 7. Manage and Reschedule Assignments

**Inline:** Click any cell to edit hours. **Drag-and-drop:** Move blocks to new dates. **Right-click:** Move, Re-assign, Delete, Group, Ungroup, Delete Group.

## 8. Plan Changes Without Saving Them

Draft mode lets you try scheduling changes on the planner and see their effect before anything is written to your records.

1. Click the **Draft** toggle in the toolbar. A banner appears reading **Draft mode — changes are local until you save**
2. Schedule, move, edit, reassign or delete as you normally would. Each change is held on screen, and the banner counts how many are **unsaved**
3. Watch the utilization and availability figures as you work. They include your pending changes, so over-scheduling warnings reflect the scenario you are building
4. Click the **unsaved** counter to review what you have staged. Each entry has its own **Discard** button
5. Click **Undo**, or press Ctrl+Z, to reverse your most recent change
6. When the scenario looks right, click **Save** to apply every staged change
7. To leave without keeping anything, click **Exit** and confirm

### What to Expect

Filters and presets are locked while a draft is open. Save or exit first if you need to change them.

You can open the planner straight into draft mode by adding `?draft=1` to the planner URL.

If one of your changes is rejected when you save, the planner clears the draft and reloads. Changes that were already applied are kept, and the rejected one needs to be redone.

## 9. Compare Resources

1. From Resource Request Planner, click **Compare Resources**
2. Review side-by-side cards showing skills, availability, work schedule, current load
3. Click **Propose** (tentative) or **Book** (confirmed)

![Screenshot of the Compare Resources feature showing two resource cards side by side with skills, availability, and action buttons](https://klient.com/wp-content/uploads/2026/07/resource-planner-q4-compare-resources-propose-book.png)

## 10. Quick Reference

| Action | How |
| --- | --- |
| Access Resource Planner | App Launcher → Resource Planner |
| Switch views | Planned / Scheduled / Utilization / Availability in toolbar |
| Change timeline | Day / Week / Month / Quarter |
| Create assignment | Click empty grid cell or drag across date range |
| Edit schedule | Click a grid cell to edit hours inline |
| Move assignment | Drag block to new date |
| Reassign | Right-click → Reassign |
| Swap resource | Click assignment → Swap Resource tab |
| Compare resources | Resource Request Planner → Compare Resources |
| Give a resource temporary hours | Project Resource record → Resource Schedules → New (Start Date, End Date, daily hours) |
| Check which schedule applies to a date range | New Schedule modal → Existing Resource Schedule for this period |
| Export | Export → PDF or PNG |

## 11. Troubleshooting

#### Project or resource not showing

Clear all filters, verify active Project Assignment exists, disable Hide Empty Rows, check Date Reside settings.

#### Holidays or Time Off not appearing

Holiday Schedule records may have expired date ranges — renew annually.

#### A resource's capacity looks wrong for one period only

Check the **Resource Schedules** related list on the Project Resource record. A Resource Schedule whose range covers those dates replaces the Work Schedule entirely for that period — including days it leaves blank, which count as non-working. If a Resource Schedule was changed or removed, ask an administrator to run **Recalculate Resource Schedule** on the Utilities page; existing assignment schedules are not recalculated automatically.

#### Cannot edit schedules (read-only)

Check Enable Read Only Mode Resource Planner in user configuration or Klient User Read Only permission set.
