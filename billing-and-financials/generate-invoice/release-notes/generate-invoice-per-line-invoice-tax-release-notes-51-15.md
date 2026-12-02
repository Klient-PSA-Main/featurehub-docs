---
title: "💡 Generate Invoice - Per-Line Invoice Tax - Release Notes - 51.15"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eVRh0AM"
keywords: "invoice tax, per-line tax, tax exemption, GST QST, VAT, QuickBooks tax, Xero tax, Salesforce invoicing"
---

# 💡 Generate Invoice - Per-Line Invoice Tax - Release Notes - 51.15

> Invoice tax is now calculated and rounded on each line, so Klient totals match QuickBooks and Xero to the cent, and you can exempt a line, a customer or an expense type from tax.

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eVRh0AM)*

---

Release 51.15 — Update

# Generate Invoice: Per-Line Invoice Tax

Invoice tax is now calculated and rounded on each line, so Klient totals match QuickBooks and Xero to the cent, and you can exempt a line, a customer or an expense type from tax.

- **Exempt a line:** set its Tax % Override or Tax 2 % Override to 0, or give it an exempt Tax Type (EXEMPTOUTPUT, ZERORATEDOUTPUT or NONE).
- **Customer tax:** Tax Type, Tax % and Tax 2 % on the Account replace the Organization rates on that customer's invoices. Tax Type Exempt makes every line 0%.
- **Expense Type default:** a Tax Type set on the Expense Type is copied to new invoice expense lines, so non-taxable expenses arrive tax-free.

Where to find it: the tax fields on the Account, the Expense Type and each invoice line (time, fixed fee, expense and additional items).

**Users will notice:** on invoices calculated per line, a line's Tax % now replaces the invoice rate instead of adding to it, totals can differ by a cent from the previous method, and QuickBooks holds an invoice with a message when it cannot tell which tax code to use.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** to use per-line tax, check Enable Per-Line Tax in Setup → Custom Settings → Klient Invoice (on for new installs); invoices created before keep their totals.
- **Admin action:** to exempt whole invoices or customers, add the value Exempt to the Invoice Tax Type picklist, and add the new tax fields to your Account, Expense Type and invoice line layouts.

*Learn more: [Generate Invoice Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU)*

*Release 51.15 — December 7, 2026*
