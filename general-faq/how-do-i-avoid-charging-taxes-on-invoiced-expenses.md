---
title: "How do I avoid charging taxes on invoiced expenses?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIEgCAO"
keywords: "tax on expenses, sales tax expense, vat expense, non-taxable expense line, exclude tax from invoice, expense type tax, pre-tax amount, split invoice by tax, remove tax from invoiced expense, gst on expenses, tax percentage invoice line"
---

# How do I avoid charging taxes on invoiced expenses?

> **Expense Types** can be configured to offer tax options to users adding Expense Lines to an Expense report. If the **Include Tax** field is checked for the selected Expense Type, two new fields appear on the **Add Expen

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIEgCAO)*

---

## Question

How can I avoid charging taxes on billable expenses?

## Answer

**Expense Types** can be configured to offer tax options to users adding Expense Lines to an Expense report. If the **Include Tax** field is checked for the selected Expense Type, two new fields appear on the **Add Expense Line** component, allowing users to specify whether the Expense Amount includes tax or not, and to specify a Tax Amount.

Selecting **Including Tax** under Tax Type, implies that the Tax Amount is included in the Expense Amount you enter, and the Total Amount will be the same as the Expense Amount. If you select **Excluding Tax**, the Total Amount will be the sum of the Tax amount and the Expense Amount.

Based on the Tax Type and Tax Amount entered, Klient calculates a **Pre-Tax Amount** for the expense. This Pre-Tax Amount appears on a customer invoice for expenses that are marked as billable.

Customer Invoices have tax calculated on the total amount of **Invoice Expense Items** and **Invoice Additional Items**. When tax is applied to an invoice, all expense lines are therefore considered taxable. The option to adjust the Tax percentage of each invoice line currently only exists for Invoice Line Items and Invoice Fixed-Fee Items. This means that is is not currently possible to invoice non taxable expenses on an invoice that is taxable.

As a workaround, you can create **two invoices** for these projects: one that is taxable, and one that contains the non-taxable expenses. To split items between two invoices, manually exclude the items you don't want to keep on the taxable invoice by unchecking the Include box for the relevant Invoice Expense Items. The excluded lines will then be made available again to include on a second invoice where you can set the Tax percentage to zero.
