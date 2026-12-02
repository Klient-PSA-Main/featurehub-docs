---
title: "Generate Invoice - Project Currency on Multi-Currency Invoices Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AutlKAC"
keywords: "generate invoice, invoice currency, project currency, multi-currency, base currency, use project currency for billing, billing organization, batch invoice, Klient PSA"
---

# Generate Invoice - Project Currency on Multi-Currency Invoices Fix - Release Notes - 51.11

> Invoices for projects in a different currency are now created in the project currency instead of the organization base currency in multi-currency orgs.

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AutlKAC)*

---

Release 51.11 — Fix

# Generate Invoice: Project Currency on Multi-Currency Invoices

**Fixed:** In multi-currency organizations where the billing organization has **Use Project Currency for Billing** selected, generated invoices are now created in the project's currency instead of defaulting to the organization's base currency.

#### 🚨 Upgrade Considerations 🚨

- **Use Project Currency for Billing** is selected by default on the billing organization, so most multi-currency organizations are affected by this change.
- Invoices generated after upgrading use the project's currency. Invoices generated before upgrading keep the currency they were created with and are not corrected automatically.
- Review any invoices generated in the organization's base currency that should have used the project's currency, and reissue them if needed.

*Release 51.11 — August 20, 2026*
