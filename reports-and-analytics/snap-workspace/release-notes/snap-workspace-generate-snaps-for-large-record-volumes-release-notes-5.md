---
title: "Snap Workspace - Generate Snaps for Large Record Volumes - Release Notes - 51.7"
type: "Release Notes"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AI25KAG"
keywords: "snap generation fails large data, daily snaps not generating big volume, snap generation error many records, generate snaps heap limit, snaps fail 10000 records, bulk snap generation fails, snap workspace large dataset error, daily snap generation timeout"
---

# Snap Workspace - Generate Snaps for Large Record Volumes - Release Notes - 51.7

*Release Notes · [Snap Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AI25KAG)*

---

Release 51.7 — Fix

# Snap Workspace: Generate Snaps for Large Record Volumes

**Fixed:** Snap generation no longer fails when creating Daily Snaps for very large record sets. Snaps are now inserted in heap-safe chunks across chained background jobs, so generation completes reliably well beyond the previous ~10,000-record ceiling.

*Release 51.7*
