---
title: "Quickbooks Accounting Integration - Expense Report Project Link on Bill Sync Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av1pKAC"
keywords: "quickbooks integration, QBO bill sync, expense report project, project owner, expense approval routing, vendor bill, accounting connector, Klient PSA"
---

# Quickbooks Accounting Integration - Expense Report Project Link on Bill Sync Fix - Release Notes - 51.11

> Expense reports created by the QuickBooks bill sync are now linked to their project, so they appear on the project and can route to the Project Owner.

*Release Notes · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av1pKAC)*

---

Release 51.11 — Fix

# Quickbooks Accounting Integration: Expense Report Project Link on Bill Sync

**Fixed:** Expense reports created by the QuickBooks bill sync are now linked to the project referenced on the bill's lines, so the report appears on the project record and its **Project Owner** field is populated for approval routing.

#### 🚨 Upgrade Considerations 🚨

- Expense reports created by earlier bill syncs are not updated by this fix. Their **Project** and **Project Owner** fields stay blank.
- Those reports will not appear on their project or route for approval until someone sets the **Project** field on them.
- Review expense reports imported from QuickBooks bills before upgrading if any are still waiting for approval.

*Release 51.11 — August 20, 2026*
