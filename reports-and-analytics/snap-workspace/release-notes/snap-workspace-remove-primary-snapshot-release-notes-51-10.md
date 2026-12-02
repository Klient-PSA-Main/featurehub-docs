---
title: "Snap Workspace - Remove Primary Snapshot - Release Notes - 51.10"
type: "Release Notes"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-07-17"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AiivKAC"
keywords: "remove primary snapshot, primary sync snapshot, snap workspace, delta mode, utilities batch process, sync delta, admin utility, Salesforce PSA"
---

# Snap Workspace - Remove Primary Snapshot - Release Notes - 51.10

> Administrators can remove the primary sync snapshot designation from one project or all projects, on the Utilities page, without deleting any snapshot data.

*Release Notes · [Snap Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AiivKAC)*

---

Release 51.10 — Update

# Snap Workspace: Remove Primary Snapshot from Projects

**What changed:** Administrators can now remove the primary sync snapshot designation from a project — or from every project at once — without deleting any snapshot data.

- On the **Utilities** page, under **Batch Process**, pick a project and run **Remove Primary Snapshot** to clear its primary sync snapshot designation. Leave the project field empty to clear it for every project that currently has one.
- The snapshot and its captured daily data are preserved — only the primary / sync designation is removed. The project stops accruing incremental (delta) change tracking until a primary snapshot is designated again.
- A confirmation prompt guards the action, and a message reports how many projects were updated.

**Learn more:** [Snap Workspace Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WXNKA2)

*Release 51.10*
