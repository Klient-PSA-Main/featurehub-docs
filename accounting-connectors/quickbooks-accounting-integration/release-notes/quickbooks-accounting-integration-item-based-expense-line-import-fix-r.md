---
title: "Quickbooks Accounting Integration - Item-Based Expense Line Import Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av6fKAC"
keywords: "quickbooks integration, QBO expense import, item based expense line, product category, accounting system expense type id, expense type mapping, get expense from purchase, get expense from bill, Klient PSA"
---

# Quickbooks Accounting Integration - Item-Based Expense Line Import Fix - Release Notes - 51.11

> Expenses imported from QuickBooks companies that categorize purchase lines by Item or Product now include their expense lines and amounts.

*Release Notes · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av6fKAC)*

---

Release 51.11 — Fix

# Quickbooks Accounting Integration: Item-Based Expense Line Import

**Fixed:** Expenses imported from a QuickBooks company that categorizes purchase lines by Item or Product now include their expense lines and amounts, for both **Get Expense from Purchase** and **Get Expense from Bill**, instead of arriving with no lines and a $0.00 amount.

#### 🚨 Upgrade Considerations 🚨

- If your QuickBooks company categorizes purchase lines by Item or Product, set **Accounting System Expense Type Id** on each Expense Type to the QuickBooks **Item ID**. The field description and help text have been updated to reflect this.
- Imported lines whose Item is not mapped to an Expense Type are still created, but their **Expense Type** is left blank.
- Expenses imported before upgrading keep their empty lines and $0.00 amounts. Re-run the sync for those transactions to bring the lines in.

*Release 51.11 — August 20, 2026*
