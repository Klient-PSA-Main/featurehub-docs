---
title: "Generate Invoice - Double-Billing Fix - Release Notes - 51.12"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BOa5KAG"
keywords: "double billing, billed twice, duplicate invoice lines, timesheet split invoiced, bulk invoice generation, generate missing line items, invoice error status, sync result, all or nothing, approved time only, Klient PSA"
---

# Generate Invoice - Double-Billing Fix - Release Notes - 51.12

> Invoice generation no longer bills the same hours twice: if any time entry can't be confirmed, that invoice gets no lines and is flagged Error.

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BOa5KAG)*

---

Release 51.12 — Fix

# Generate Invoice: Double-Billing Fix

Invoice generation no longer bills the same hours twice: if any time entry can't be confirmed, that invoice gets no lines and is flagged Error.

- **Unconfirmed time entries:** before, they were billed anyway, then again on a later run; now, no lines are created until all are confirmed.
- **Incomplete invoices:** before, nothing showed they were incomplete; now, Status is Error and Sync Result names what blocked it.
- **Retrying:** before, there was no safe way to fill in missing lines; now, Generate Missing Line Items adds only what is missing.

![Two fields from a Klient PSA invoice record detail panel, each outlined in amber under a NEW IN 51.12 label. Status reads Error. Sync Result explains that three time entries could not be added to this invoice because of a validation error on a time record, that no line items were generated, and that Generate Missing Line Items should be used to retry.](https://klient.com/wp-content/uploads/2026/09/invoice-error-status-51-12.png)

![The action bar at the top of a Klient PSA invoice record showing Follow, Preview PDF, Invoice Workspace and Apply Prepayment, with the overflow arrow opened to reveal a menu whose first entry, Generate Missing Line Items, is outlined in amber and labelled NEW IN 51.12.](https://klient.com/wp-content/uploads/2026/09/generate-missing-line-items-51-12.png)

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** add the new Generate Missing Line Items action to your Invoice page layout, because upgrades don't change existing layouts; if you use custom permission sets, also give them the GenerateMissingLineItemsController Apex class.

*Documentation updated: [Generate Invoice Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU#feature-1-14)*

*Release 51.12*
