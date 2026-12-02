---
title: "Generate Invoice - Invoiced Amount Now Includes Unlinked Invoice Lines - Release Notes - 51.7.1"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-06-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ALKvKAO"
keywords: "invoiced amount, invoice line items, timesheet split, generate invoice, project metrics, actual vs budgeted, imported invoices, manual invoices, billing"
---

# Generate Invoice - Invoiced Amount Now Includes Unlinked Invoice Lines - Release Notes - 51.7.1

> Invoiced Amount now counts invoice line items not linked to a timesheet split, so project Actual vs Budgeted reflects manual and imported invoices.

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ALKvKAO)*

---

Release 51.7.1 — Fix

# Generate Invoice: Invoiced Amount Now Includes Unlinked Invoice Lines

**Fixed:** The Invoiced Amount on a project now includes invoice line items that are not linked to a timesheet split — such as manually-created or imported invoice lines — so a project's Actual amount reflects every invoiced line, and those manually-entered amounts are no longer overwritten when a new invoice is generated.

#### 🚨 Upgrade Considerations 🚨

- After upgrading, the Invoiced Amount on projects with unlinked invoice line items (manually-created or imported) will recalculate to include those lines, which may change the Actual vs Budgeted figures shown in project metrics.
- If you previously set the Invoiced Amount manually as a workaround for imported invoices, review those projects — the value is now calculated automatically and your manual override is no longer needed.

*Release 51.7.1*
