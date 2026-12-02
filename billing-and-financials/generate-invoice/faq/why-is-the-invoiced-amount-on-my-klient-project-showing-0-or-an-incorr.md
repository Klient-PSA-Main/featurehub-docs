---
title: "Why is the Invoiced Amount on my Klient Project showing $0 or an incorrect total?"
type: "FAQ"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-11-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KnVKAU"
keywords: "project invoiced amount showing 0, invoiced total wrong, recalculate invoiced amount, invoice rollup not updating, invoiced amount incorrect multi currency, project total doesn't match invoices, refresh invoiced amount, additional line items not included in invoiced amount, remaining to be invoiced, manual invoice not counted, include checkbox additional item"
---

# Why is the Invoiced Amount on my Klient Project showing $0 or an incorrect total?

> Troubleshooting guide for incorrect Invoiced Amount on Klient Projects.

*FAQ · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KnVKAU)*

---

## Question

Why is the Invoiced Amount on my Klient Project showing $0 or an incorrect total?

## Answer

The Invoiced Amount field on the Project (Krow__Project__c.Krow__Invoiced_Amount__c) is a rollup that recalculates when invoices are created, modified, or deleted. In multi-currency orgs, conversion rate changes can cause discrepancies.

To fix it, run the Invoiced Amount recalculation utility from [XXX - verify exact location/button name in the UI]. This recalculates the project-level totals based on current invoice data.

# Why is the Invoiced Amount on my Klient Project showing $0 or an incorrect total?

The Invoiced Amount on a Klient Project is calculated from the project's invoices: the subtotal of every invoice linked to the project, after the invoice discount. It updates on its own whenever an invoice linked to the project is created, changed or deleted. If it looks too low or shows $0, check these in order:

- **Additional line items are not included.** When you add an Invoice Additional Item by hand, its **Include** checkbox is unticked. Only ticked items count toward the invoice's Additional Amount, its Invoice Subtotal and the project's Invoiced Amount. Write-off and prepayment lines are created with **Include** already ticked, so it is easy to assume every line counts. Open the invoice, edit each additional item in the Invoice Additional Items related list, tick **Include** and save. The project's Invoiced Amount updates as each one is saved.
- **The invoice is not linked to the project.** Only invoices whose **Project** field is filled in count toward that project. An invoice created for the account alone does not.
- **Multi-currency orgs:** amounts in another currency are converted to the project's currency, so a change in exchange rates can make the total differ slightly from the sum of the invoices.

If the amount is still wrong after these checks, contact Klient Support with the project and invoice names.
