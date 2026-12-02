---
title: "Quickbooks Accounting Integration - Payment Sync Record Limit Fix - Release Notes - 51.12"
type: "Release Notes"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BN4XKAW"
keywords: "quickbooks payment sync, QBO payment import, missing payments QuickBooks, payment sync limit, last sync date, get payment from QB, accounting connector, Klient PSA"
---

# Quickbooks Accounting Integration - Payment Sync Record Limit Fix - Release Notes - 51.12

> Before, the scheduled QuickBooks payment sync stopped after 100 payments per run, so later payments never reached Klient. Now it imports every payment changed since the last run.

*Release Notes · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BN4XKAW)*

---

Release 51.12 — Fix

# Quickbooks Accounting Integration: Payment Sync Record Limit

Before, the scheduled QuickBooks payment sync stopped after 100 payments per run, so later payments never reached Klient. Now it imports every payment changed since the last run.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** payments skipped by earlier runs are not recovered automatically, so set the last sync date on the QuickBooks integration record back to before the missed payments and run the payment sync again (payments already in Klient are updated, not duplicated).

*Release 51.12 — October 7, 2026*
