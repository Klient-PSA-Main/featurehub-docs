---
title: "Snap Workspace - Hidden Cost and Revenue Fields Fix - Release Notes - 51.14"
type: "Release Notes"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-11-11"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d1lp0AA"
keywords: "snap workspace, field-level security, hidden cost, hidden revenue, insufficient permissions, secure query, health score, Klient PSA - Snap permission set, no currency"
---

# Snap Workspace - Hidden Cost and Revenue Fields Fix - Release Notes - 51.14

> Before, a user without access to Snap cost or revenue fields saw no Snap Workspace data, only a permissions error. Now the Workspace loads, hides the cost or revenue figures they can't see, and leaves those terms out of 

*Release Notes · [Snap Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d1lp0AA)*

---

Release 51.14 — Fix

# Snap Workspace: Hidden Cost and Revenue Fields Fix

Before, a user without access to Snap cost or revenue fields saw no Snap Workspace data, only a permissions error. Now the Workspace loads, hides the cost or revenue figures they can't see, and leaves those terms out of the health score.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** To give a user the Snap Workspace without cost or revenue, assign a copy of the Klient PSA - Snap permission set with those fields removed; the shipped set grants them and can't be edited.

*Documentation updated: [Snap Workspace Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WXNKA2)*

*Release 51.14 — November 11, 2026*
