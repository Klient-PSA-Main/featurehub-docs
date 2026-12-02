---
title: "Quickbooks Accounting Integration - Expense Line Grouping - Release Notes - 51.12"
type: "Release Notes"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMurKAG"
keywords: "QuickBooks expense grouping, accounting expense items grouping, QBO expense lines, group expenses by project, group expenses by expense type, invoice expense items, QuickBooks Online invoice, Sage Intacct expense grouping, Klient PSA"
---

# Quickbooks Accounting Integration - Expense Line Grouping - Release Notes - 51.12

> Before, QuickBooks Online received one line per expense item, however the invoice was set up. Now it follows the Accounting Expense Items Grouping field on the invoice, with two QuickBooks-only options: Project and Type.

*Release Notes · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMurKAG)*

---

Release 51.12 — Update

# Quickbooks Accounting Integration: Expense Line Grouping

Before, QuickBooks Online received one line per expense item, however the invoice was set up. Now it follows the Accounting Expense Items Grouping field on the invoice, with two QuickBooks-only options: Project and Type.

- **Project** posts one summary expense line named for the project.
- **Type** posts one line per Expense Type, A to Z. Items with no Expense Type go on one last line named "Expense".
- Only the number of lines changes. Each grouped line posts a quantity of 1 at the group total, so the invoice total stays the same.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** if you don't post invoices to QuickBooks Online, deactivate the Project and Type values of Accounting Expense Items Grouping, because only QuickBooks uses them (*Setup → Object Manager → Invoice → Fields & Relationships → Accounting Expense Items Grouping → Values*).

*Learn more: [Quickbooks Accounting Integration Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JRdKAM)*

*Release 51.12 — October 7, 2026*
