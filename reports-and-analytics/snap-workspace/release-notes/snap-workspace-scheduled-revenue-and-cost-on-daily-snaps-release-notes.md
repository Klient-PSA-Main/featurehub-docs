---
title: "Snap Workspace - Scheduled Revenue and Cost on Daily Snaps - Release Notes - 51.10.1"
type: "Release Notes"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-07-22"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AoefKAC"
keywords: "Snap Workspace, Daily Snaps, scheduled revenue, scheduled cost, Salesforce PSA reporting"
---

# Snap Workspace - Scheduled Revenue and Cost on Daily Snaps - Release Notes - 51.10.1

> Scheduled Revenue and Scheduled Cost now populate correctly on Daily Snaps, matching a full rebuild.

*Release Notes · [Snap Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AoefKAC)*

---

Release 51.10.1 — Fix

# Snap Workspace: Scheduled Revenue & Cost on Daily Snaps

**Fixed:** Scheduled Revenue and Scheduled Cost now populate correctly on Daily Snaps — daily cost is calculated from each day's hours and cost rate, and scheduled revenue is included for all billing types — so incremental daily-snap updates match a full rebuild.

#### 🚨 Upgrade Considerations 🚨

- Daily Snaps created before this release keep their previous Scheduled Revenue and Scheduled Cost values. To correct existing data, delete the existing Daily Snaps and run the Create Snap job once to perform a full rebuild — this regenerates all Daily Snaps with the corrected values. Daily Snaps created or updated after the rebuild remain correct automatically.

*Release 51.10.1*
