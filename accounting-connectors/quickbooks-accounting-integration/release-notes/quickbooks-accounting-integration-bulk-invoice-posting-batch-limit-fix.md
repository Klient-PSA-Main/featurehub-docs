---
title: "Quickbooks Accounting Integration - Bulk Invoice Posting Batch Limit Fix - Release Notes - 51.12"
type: "Release Notes"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BN9NKAW"
keywords: "bulk post invoices QuickBooks, QBO batch limit, 30 invoices QuickBooks, mass update invoices posted, invoices missing in QuickBooks, batch request rejected, callout limit invoice posting, accounting connector, Klient PSA"
---

# Quickbooks Accounting Integration - Bulk Invoice Posting Batch Limit Fix - Release Notes - 51.12

> Before, posting more than 30 invoices to QuickBooks at once was rejected, leaving them marked Posted in Klient but missing from QuickBooks. Now they post in batches of 30.

*Release Notes · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BN9NKAW)*

---

Release 51.12 — Fix

# Quickbooks Accounting Integration: Bulk Invoice Posting Batch Limit

Before, posting more than 30 invoices to QuickBooks at once was rejected, leaving them marked Posted in Klient but missing from QuickBooks. Now they post in batches of 30.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** invoices that never reached QuickBooks are not retried automatically, so sync them again.

*Release 51.12 — October 7, 2026*
