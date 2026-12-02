---
title: "51.15 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eVTJ0A2"
keywords: "release summary, 51.15, Klient PSA, what's new, upgrade, cheat sheet, Revenue Recognition, Revenue Recognition v2, Generate Invoice, Per-Line Invoice Tax, Project Assignments, Headcount, Region, Planned Cost"
---

# 51.15 — Release Summary

> Revenue Recognition v2, per-line invoice tax that matches QuickBooks and Xero, and Headcount and Region on assignments — see what's new in Klient PSA 51.15.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eVTJ0A2)*

---

## Klient PSA 51.15

Close the month by contract line, tax every invoice line to the cent, and say on each plan line how many people it stands for, where it is priced and what it costs.

## What's New

## About this release

Klient PSA 51.15 brings 1 new feature and 2 updates, with general availability planned for December 7, 2026. Revenue Recognition v2 rebuilds month-end revenue around contract lines, and per-line invoice tax makes Klient invoice totals match QuickBooks and Xero. All three have an admin step; see the Upgrade Cheat Sheet below.

### More new this release

#### [Revenue Recognition: Revenue Recognition v2](https://krowsoftware.my.site.com/featurehub/article?urlName=revenue-recognition-v2-release-notes-51-15)

Close the month by contract line: every amount is explained, posted with a trail and exported as a balanced journal.

#### [Generate Invoice: Per-Line Invoice Tax](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-per-line-invoice-tax-release-notes-51-15)

Invoice tax is now calculated and rounded on each line, so Klient totals match QuickBooks and Xero to the cent, and you can exempt a line, a customer or an expense type from tax.

#### [Project Assignments: Headcount, Region and Planned Cost Fields](https://krowsoftware.my.site.com/featurehub/article?urlName=project-assignments-headcount-region-planned-cost-fields-release-notes-51-15)

Three new fields let a plan say how many people a line stands for, which region it is priced for, and what a billing line costs: Headcount and Region on Project Assignment, Planned Cost on Project Billing Line.

## Upgrade Cheat Sheet

| Resource Management |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Project Assignments: Headcount, Region and Planned Cost Fields** — New Headcount and Region fields on Project Assignment, and Planned Cost on Project Billing Line. | Add Headcount and Region to the Project Assignment page layout, and Planned Cost to the Project Billing Line layout; none of the three is on a layout. |
| Billing & Financials |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Revenue Recognition: Revenue Recognition v2** — Close the month by contract line: every amount explained, posted with a trail and exported as a balanced journal. | On the Klient Utilities tab, run "Recalculate Invoiced Amount on contract lines" before the first invoice run. For automatic contract lines, clear Default Contract Grouping (Setup → Custom Settings → Klient Configuration; upgrades set it to Off), then run the contract line backfill on Klient Utilities. Add the RevRec* Apex classes to permission sets made in your org (the Billing And Invoicing sets include them). Users will notice: the first month can differ from the old page, because each contract line is now measured on its own. |
| Done N/A | **🚨 Generate Invoice: Per-Line Invoice Tax** — Tax is calculated and rounded on each invoice line, so totals match QuickBooks and Xero to the cent. | To use per-line tax, check Enable Per-Line Tax in Setup → Custom Settings → Klient Invoice (on for new installs); invoices created before keep their totals. To exempt whole invoices or customers, add the value Exempt to the Invoice Tax Type picklist, and add the new tax fields to your Account, Expense Type and invoice line layouts. Users will notice: on invoices calculated per line, a line's Tax % replaces the invoice rate instead of adding to it, totals can differ by a cent from the previous method, and QuickBooks holds an invoice with a message when it cannot tell which tax code to use. |
