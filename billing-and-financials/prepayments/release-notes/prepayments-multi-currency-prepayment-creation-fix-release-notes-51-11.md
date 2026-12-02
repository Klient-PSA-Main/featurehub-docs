---
title: "Prepayments - Multi-Currency Prepayment Creation Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AuSLKA0"
keywords: "prepayments, multi-currency, currency mismatch, prepayment creation fails, silent failure, currency picklist, CurrencyIsoCode, Klient PSA, Salesforce multi-currency"
---

# Prepayments - Multi-Currency Prepayment Creation Fix - Release Notes - 51.11

> Creating a prepayment in a multi-currency organization no longer fails silently when the Klient currency value and the Salesforce currency disagree.

*Release Notes · [Prepayments](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AuSLKA0)*

---

Release 51.11 — Fix

# Prepayments: Multi-Currency Prepayment Creation Fix

**Fixed:** In organizations using multiple currencies, creating a prepayment no longer fails without explanation when the Klient currency value and the Salesforce currency disagree — the currency is copied only when it is an available choice on the new record, and any error that does occur is now shown instead of being hidden.

#### 🚨 Upgrade Considerations 🚨

- Klient keeps its own **Currency** list on records such as projects, invoices, organizations and prepayments, separate from the currencies activated in Salesforce. If a currency you use is missing from a record's Klient **Currency** list, that field is now left empty rather than blocking the save.
- Check that every currency your team works in appears in the **Currency** list on each of these records, and add any that are missing. These lists are not updated automatically when you activate a currency in Salesforce.

*Release 51.11 — August 20, 2026*
