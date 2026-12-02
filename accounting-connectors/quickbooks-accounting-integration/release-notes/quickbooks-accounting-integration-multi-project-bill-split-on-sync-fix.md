---
title: "Quickbooks Accounting Integration - Multi-Project Bill Split on Sync Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av53KAC"
keywords: "quickbooks integration, QBO bill sync, multi-project bill, expense report split, accounting system bill id, vendor bill, project mapping, accounting connector, Klient PSA"
---

# Quickbooks Accounting Integration - Multi-Project Bill Split on Sync Fix - Release Notes - 51.11

> A QuickBooks bill spanning several projects now creates one expense report per project, instead of a single report with no project.

*Release Notes · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av53KAC)*

---

Release 51.11 — Fix

# Quickbooks Accounting Integration: Multi-Project Bill Split on Sync

**Fixed:** A QuickBooks bill whose lines are assigned to several QuickBooks projects now creates one expense report per project, with any lines that have no project grouped into a report of their own, instead of a single expense report with no project at all.

#### 🚨 Upgrade Considerations 🚨

- Re-syncing a bill that was imported before upgrading updates its existing expense report and creates additional reports for the other projects on that bill.
- The **Accounting System Bill Id** on those reports changes from the QuickBooks bill ID alone to the bill ID plus the QuickBooks project ID. Update any reports, list views, or integrations that match on this field.
- Lines mapped to an archived project are grouped into a report with a blank **Project**.

*Release 51.11 — August 20, 2026*
