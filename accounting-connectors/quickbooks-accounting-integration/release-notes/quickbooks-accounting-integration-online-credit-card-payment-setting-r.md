---
title: "Quickbooks Accounting Integration - Online Credit Card Payment Setting - Release Notes - 51.9"
type: "Release Notes"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-06-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASxVKAW"
keywords: "QuickBooks invoice sync, online credit card payment, AllowOnlineCreditCardPayment, QuickBooks Online, QBO invoice, payment settings, Salesforce QuickBooks integration"
---

# Quickbooks Accounting Integration - Online Credit Card Payment Setting - Release Notes - 51.9

*Release Notes · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASxVKAW)*

---

Release 51.9 — Fix

# QuickBooks Accounting Integration: Configurable Credit Card Payment on Synced Invoices

**Fixed:** Invoices synced to QuickBooks Online previously had online credit card payments turned on automatically — the option was hardcoded on, with no way to change it. It is now controlled by a custom setting, so synced invoices follow your organization's payment policy instead of always allowing credit card payments.

#### 🚨 Upgrade Considerations 🚨

- **Before this release** there was no custom setting — invoices synced to QuickBooks Online always had online credit card payments enabled (hardcoded on).
- **This release adds a custom setting** on the QuickBooks Integration Detail that controls whether synced invoices allow online credit card payments. [XXX — exact custom setting label and default value to verify]
- After upgrading, review this custom setting and set it to match your organization's payment policy.

*Release 51.9 — July 17, 2026*
