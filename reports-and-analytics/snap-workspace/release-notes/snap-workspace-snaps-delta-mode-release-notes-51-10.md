---
title: "Snap Workspace - Snaps Delta Mode - Release Notes - 51.10"
type: "Release Notes"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-07-17"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AihJKAS"
keywords: "delta mode, incremental snapshot, snap workspace, change capture, primary sync snapshot, last snapped, sync delta, Salesforce PSA, project snapshot refresh"
---

# Snap Workspace - Snaps Delta Mode - Release Notes - 51.10

> Snap Workspace adds Delta Mode: snapshots refresh incrementally, applying only the changes captured since the last run instead of rebuilding from source.

*Release Notes · [Snap Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AihJKAS)*

---

Release 51.10 — Update

# Snap Workspace: Incremental Mode for Snapshots

**What changed:** Snap Workspace snapshots can now refresh incrementally. Instead of rebuilding a project snapshot from source on every run, Delta Mode records what changed since the snapshot was last generated and applies only those changes, so scheduled refreshes stay fast and light as projects grow.

- Designate a project snapshot as its project's **primary sync snapshot**, and each refresh applies only the changes captured since it was last run instead of rebuilding from scratch.
- Every change to the underlying project data is captured with both its previous and updated values, so the snapshot stays accurate as hours are logged, work is re-scheduled or re-priced, and records are added or removed.
- A **Last Snapped** date on each snapshot marks the point every refresh continues from, so captured changes are never applied twice and never missed.
- The new **incremental **implementation only **supports **project-based snapshots.

#### 🚨 Upgrade Considerations 🚨

- **New field — Last Snapped (`Krow__Snap__c.Krow__Last_Snapped__c`):** a date watermark on each snapshot. Read and edit access is included in the **Klient PSA Snap (Klient_PSA_Snap)** permission set, so users assigned that permission set get access on upgrade with no manual field-level security step.
- **Opt in per run:** the **Create Daily Snaps** invocable action adds a **Set as Sync Delta (Primary)** option. Delta Mode and change capture apply only to projects whose snapshots are created with this **option enabled **— existing snapshots and existing snap-creation workflows are unaffected until you opt in.

**Learn more:** [Snap Workspace Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WXNKA2)

*Release 51.10*
