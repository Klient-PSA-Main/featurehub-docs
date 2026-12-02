---
title: "51.10 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-07-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AtBJKA0"
keywords: "release summary, 51.10, what's new, upgrade, cheat sheet, Snap Workspace, Delta Mode, incremental snapshots, Last Snapped, Remove Primary Snapshot"
---

# 51.10 — Release Summary

> Incremental snapshot refreshes with Delta Mode, plus one-click removal of a project's primary snapshot — see what's new in Klient PSA 51.10.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AtBJKA0)*

---

## Klient PSA 51.10

Snapshot refreshes turn incremental, and administrators can clear a project's primary snapshot designation without losing any data.

## What's New

## About this release

51.10 brings two Snap Workspace updates, both about how project snapshots stay current. Delta Mode is opt in per snapshot run — existing snapshots and existing snap-creation workflows keep their current behavior until you enable it.

### More new this release

#### [Snap Workspace: Incremental Mode for Snapshots](https://krowsoftware.my.site.com/featurehub/article?urlName=snap-workspace-snaps-delta-mode-release-notes-51-10)

Snapshots can now refresh incrementally. Instead of rebuilding a project snapshot from source on every run, Delta Mode records what changed since the snapshot was last generated and applies only those changes, so scheduled refreshes stay fast and light as projects grow. Every change is captured with both its previous and updated values, and a **Last Snapped** date marks the point each refresh continues from, so captured changes are never applied twice and never missed. The incremental implementation supports project-based snapshots.

#### [Snap Workspace: Remove Primary Snapshot from Projects](https://krowsoftware.my.site.com/featurehub/article?urlName=snap-workspace-remove-primary-snapshot-release-notes-51-10)

Administrators can remove the primary sync snapshot designation from a project — or from every project at once — without deleting any snapshot data. On the **Utilities** page, under **Batch Process**, pick a project and run **Remove Primary Snapshot**, or leave the project field empty to clear it everywhere. The snapshot and its captured daily data are preserved; only the primary / sync designation is removed.

## Upgrade Cheat Sheet

| Reports & Analytics |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Snap Workspace: Incremental Mode for Snapshots** — snapshots refresh incrementally, applying only the changes captured since the last run instead of rebuilding from source. | Opt in per run: enable **Set as Sync Delta (Primary)** on the **Create Daily Snaps** invocable action for the projects you want on Delta Mode — existing snapshots and existing snap-creation workflows are unaffected until you opt in. The new **Last Snapped** field (`Krow__Snap__c.Krow__Last_Snapped__c`) is already included in the **Klient PSA Snap** permission set, so no field-level security step is needed. |
