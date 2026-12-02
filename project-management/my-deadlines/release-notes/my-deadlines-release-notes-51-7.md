---
title: "My Deadlines - Release Notes - 51.7"
type: "Release Notes"
feature: "My Deadlines"
category: "Project Management"
published: "2026-06-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABBtKAO"
keywords: "My Deadlines, task management, deadline tracking, Salesforce PSA, project tasks, Klient PSA, bug fixes, dynamic column fieldset, My Deadline Columns"
---

# My Deadlines - Release Notes - 51.7

*Release Notes · [My Deadlines](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABBtKAO)*

---

Release 51.7 — Improvements

# My Deadlines

New personalization, quick-add, and color-coding enhancements for your deadline view

#### What's New

Release 51.7 brings a set of enhancements to **My Deadlines**, your personal, deadline-driven task view in Klient PSA. Tasks remain organized into color-coded time buckets — **No Due Date**, **Overdue**, **Today**, **This Week**, **Next Week**, and **Later** — navigable from a single row of interactive pills that display live task counts. This release adds new personalization on top of that: you can now choose which columns appear in the task table, save those choices as named presets, and add new tasks without leaving the page.

### Key Enhancements

- **Pill Navigation** — A row of color-coded pills (**All**, **No Due Date**, **Overdue**, **Today**, **This Week**, **Next Week**, **Later**) instantly filters the task table and displays a live count for each bucket, so you always know exactly where your workload stands.
- **Column Picker** — Choose which fields appear in your task table using the built-in column picker. Your selection is backed by the **My Deadline Columns** FieldSet on the Task object, and admins can add fields to that FieldSet post-upgrade to expose additional columns. Save your layout as a named preset and it will be restored on your next visit.
- **Quick-Add with Project Assignment** — Create tasks inline directly from the **My Deadlines** page. As you type a task name, a project typeahead picker appears so you can assign the task to a project immediately — no navigation required.
- **Template Task Exclusion** — Project and task templates are automatically excluded from **My Deadlines**, ensuring your list contains only real, actionable work items.

My Deadlines overview showing pill navigation with task counts and grid table

#### Access

**App Launcher** → **My Deadlines**

### Dynamic Column FieldSet

Admins can add Task fields to the My Deadlines table by including them in the `Krow__My_Deadline_Columns` FieldSet on the Task object. The My Deadlines query automatically picks up the FieldSet members and adds them to its query, and the columns render alongside the built-in ones. The FieldSet is optional — if it is missing, the query is unchanged from before. No new settings or permissions are required.

### Bug Fixes

- **Total count is now correct when searching.** The "All" count was falling back to the server-side total whenever the cached client-side count was `0`, so a search that filtered everything out still showed the unfiltered count. The cached value is now respected even when it is `0`.
- **Newly created tasks now appear immediately** after quick-add. A new `getCurrentUserProjectResourceId` lookup runs at component initialization so the quick-add task is created with the correct owner resource (the current user's Project Resource) instead of an empty owner that filtered it out of the list.
- **Due-section colors now apply to gear-icon columns.** Extra/custom columns now take their background and text color from the row's due section (Overdue, Today, This Week, etc.) instead of always falling back to the gray default.
- **No more stale counts on load.** Each bucket (Overdue, Today, This Week, Next Week, Later, No Due Date) now updates its task list, counts, and filters before flipping its loaded flag, eliminating a render race where the UI briefly showed counts from the previous load.

#### 🚨 Upgrade Considerations 🚨

- **New FieldSet — My Deadline Columns (`Krow__My_Deadline_Columns`)** on the Task object (`Krow__Task__c`) deploys automatically with the package upgrade. It is optional — when absent, the My Deadlines query is unchanged — and requires no new settings or permissions.
- After the upgrade, admins can add fields to the **My Deadline Columns** FieldSet to expose additional columns in the column picker for all users.
- Two new Apex methods — `getMyDeadlineColumnConfig` and `searchProjectsForTask` — are included in the package and deploy automatically; no manual steps are required.

*Release 51.7 — June 22, 2026*
