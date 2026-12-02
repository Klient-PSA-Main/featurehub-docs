---
title: "Why is my invoice showing a zero total amount?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3ECAW"
keywords: "invoice zero amount, invoice total 0, blank invoice amount, invoice no line items, async invoice generation delay, invoice not calculating, invoice amount missing, refresh invoice total, apex jobs invoice generation, empty invoice total"
---

# Why is my invoice showing a zero total amount?

> The majority of orgs are configured with the custom setting ***Klient Configuration*** > ***Enable Generate Invoice In Async Mode*** which makes the invoice generation process run in an async mode. What that means is tha

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL3ECAW)*

---

## Question

Why is my invoice showing a zero total amount?

## Answer

The majority of orgs are configured with the custom setting ***Klient Configuration*** > ***Enable Generate Invoice In Async Mode*** which makes the invoice generation process run in an async mode. What that means is that the invoice items are created after the parent invoice has been generated. Klient does not control the speed of this process. While this is usually very fast, it could happen that there is a delay in the creation of the invoice items if Salesforce is experiencing a performance degradation or if you have already a list of pending apex jobs being processed.
Because the invoice amount is a rollup of the invoice items amounts, you could get 0$ invoices until the UtilityBatch and updateInvoicedAmountAsync processes have finished running.

If you open an Invoice right after generating it and see that there aren't any Invoice Line Item, Invoice Fixed Fee Item or Invoice Expense Item, give it a minute or two and refresh the page. This will usually be enough time for all the invoice items to be created and reflected in the Invoice total amount.

Users with proper access can also go to Setup > Apex Jobs and review the current workload in your system and see if the invoice-related jobs have completed.
