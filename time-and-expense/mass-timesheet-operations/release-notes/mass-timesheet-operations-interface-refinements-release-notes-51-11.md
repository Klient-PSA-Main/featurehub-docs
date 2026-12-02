---
title: "Mass Timesheet Operations - Interface Refinements - Release Notes - 51.11"
type: "Release Notes"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av3RKAS"
keywords: "mass timesheet operations, split editor, notes column, column resize, column width, ellipsis, tab visibility, lightning component tab, klient psa app"
---

# Mass Timesheet Operations - Interface Refinements - Release Notes - 51.11

> The Split Editor Notes column can now be narrowed below its content width, and the Mass Timesheet Operations tab now ships in the Klient PSA and Klient Lightning apps.

*Release Notes · [Mass Timesheet Operations](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av3RKAS)*

---

Release 51.11 — Fix

# Mass Timesheet Operations: Interface Refinements

**Fixed:** Two refinements to the Mass Timesheet Operations interface based on early-adopter feedback — column widths in the Split Editor now behave as expected, and the tab is available in the Klient apps without setup.

- The **Notes** column in the Split Editor can now be narrowed below its content width. Long notes truncate with an ellipsis and the column resizes live as you drag, so the columns that matter fit on screen without horizontal scrolling.
- The **Mass Timesheet Operations** tab is now included in the Klient PSA and Klient (Lightning) apps, so it appears without an administrator adding it to the app first.

#### 🚨 Upgrade Considerations 🚨

- Users still need the tab made visible to them — assign the **Klient Mass Timesheet Operations** permission set, which grants tab visibility along with the object and field access the interface needs.
- The tab is a Lightning component tab, so it is not available in the Salesforce Classic app. The existing Mass Timesheet Approval page remains there.

*Release 51.11 — August 20, 2026*
