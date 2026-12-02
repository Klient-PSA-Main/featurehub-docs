---
title: "My Timesheet - Save With No Changes Stuck Loading Fix - Release Notes - 51.7"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-06-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFYrKAO"
keywords: "timesheet stuck loading, save button spinning forever, page frozen after saving timesheet, loading overlay won't go away, timesheet screen greyed out, can't click anything after save, save with no changes hangs, my timesheet not responding, blank loading screen, save button stays disabled"
---

# My Timesheet - Save With No Changes Stuck Loading Fix - Release Notes - 51.7

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFYrKAO)*

---

51.7 Release — Fix

# My Timesheet: Save With No Changes Stuck Loading Fix

**Fixed:** Clicking **Save** on a My Timesheet that has no unsaved changes no longer leaves the page stuck on the loading/block panel.

#### What was happening

When a user opened an already-saved timesheet and clicked **Save** without making edits, the page kept showing the loading overlay. The save-completion handler hid the block panel and re-enabled the Save button — but the bubbled document-level click listener (`tsDisableActions`) ran in the **same tick** and re-showed the block panel, leaving it visible forever.

### The fix

The Save re-enable call is now deferred to the next tick with `setTimeout(0)`, so `tsDisableActions` fires first and the block panel is hidden last. Same pattern as `Timesheet.page:148` and other re-enable paths already in the file.

**No new fields, settings, or permissions. No upgrade action required.**

*Release 51.7*
