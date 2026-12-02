---
title: "How do I split one project's billing lines onto two invoices in the same month?"
type: "FAQ"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-11-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ehRF0AY"
keywords: "split invoice, two invoices same month, separate invoices same project, un-include billing line, split project billing lines, split billing lines into two invoices, second invoice same project, project billing line separate invoice, invoice part of the billing lines"
---

# How do I split one project's billing lines onto two invoices in the same month?

> Generate Invoice creates one invoice per project per run. Separate the lines by date range, or Un-Include them and run Generate Invoice again for a second invoice.

*FAQ · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ehRF0AY)*

---

## Question

How do I split one project's billing lines onto two invoices in the same month?

## Answer

Generate Invoice creates one invoice per project each time you run it. It adds every Project Billing Line that is not yet invoiced and whose **Date** falls within the **Start Date** and **End Date**. A billing line cannot be assigned to a particular invoice, so you choose what goes on each invoice in one of two ways.

If the lines have different dates, run Generate Invoice twice for the project, with date ranges that separate them, for example the 1st to the 15th and then the 16th to the end of the month. Each run creates its own invoice.

If the lines share a date, or you want to pick them, generate the invoice for the whole period as usual. Open it, and in the **Invoice Workspace** select the billing lines you want on the second invoice in the **Fixed Fee** section and click **Un-Include**. They no longer count toward this invoice’s total, and their Project Billing Lines are no longer marked **Invoiced**. Run Generate Invoice again for the same project and dates: it creates a second invoice with only those lines.

Each run also picks up any other item on the project that is still uninvoiced in its date range, such as time or expenses approved since the first run. The lines you un-included stay visible on the first invoice, unticked. Leave them unticked: including them again puts the amount back on the first invoice as well.

Question: How do I split one project's billing lines onto two invoices in the same month? Answer:

Generate Invoice creates one invoice per project each time you run it. It adds every Project Billing Line that is not yet invoiced and whose **Date** falls within the **Start Date** and **End Date**. A billing line cannot be assigned to a particular invoice, so you choose what goes on each invoice in one of two ways.

If the lines have different dates, run Generate Invoice twice for the project, with date ranges that separate them, for example the 1st to the 15th and then the 16th to the end of the month. Each run creates its own invoice.

If the lines share a date, or you want to pick them, generate the invoice for the whole period as usual. Open it, and in the **Invoice Workspace** select the billing lines you want on the second invoice in the **Fixed Fee** section and click **Un-Include**. They no longer count toward this invoice’s total, and their Project Billing Lines are no longer marked **Invoiced**. Run Generate Invoice again for the same project and dates: it creates a second invoice with only those lines.

Each run also picks up any other item on the project that is still uninvoiced in its date range, such as time or expenses approved since the first run. The lines you un-included stay visible on the first invoice, unticked. Leave them unticked: including them again puts the amount back on the first invoice as well.
