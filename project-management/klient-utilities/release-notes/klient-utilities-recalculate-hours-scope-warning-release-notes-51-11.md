---
title: "Klient Utilities - Recalculate Hours Scope Warning - Release Notes - 51.11"
type: "Release Notes"
feature: "Klient Utilities"
category: "Project Management"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av9tKAC"
keywords: "klient utilities, recalculate hours, sync time rollup, time rollup, last modified by, confirmation dialog, project rollup, batch, Klient PSA"
---

# Klient Utilities - Recalculate Hours Scope Warning - Release Notes - 51.11

> Recalculate Hours now asks you to confirm, explaining it may reprocess every project flagged for time rollup and record you as last modifier.

*Release Notes · [Klient Utilities](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av9tKAC)*

---

Release 51.11 — Fix

# Klient Utilities: Recalculate Hours Scope Warning

**Fixed:Recalculate Hours** no longer runs without warning — on both the project record and the **Klient Utilities** page it now asks you to confirm, explaining that the system may also reprocess every other project flagged for time rollup and will record you as the last modifier on those projects and tasks.

#### 🚨 Upgrade Considerations 🚨

- This release adds the warning only. **Recalculate Hours** still reprocesses every project where **Sync Time Rollup** is selected, and still records the person who ran it as the last modifier on those projects and tasks — including records they do not otherwise have access to.
- Users will see a new confirmation dialog with **Continue** and **Cancel** before Recalculate Hours starts. Choose **Cancel** if you only intended to recalculate one project.
- Last-modifier entries written by earlier runs are not changed.

*Release 51.11 — August 20, 2026*
