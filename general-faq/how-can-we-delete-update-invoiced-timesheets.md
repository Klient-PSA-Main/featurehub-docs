---
title: "How can we delete/update invoiced timesheets?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIPPCA4"
keywords: "edit invoiced timesheet, update timesheet after invoicing, unlock invoiced time, invoiced flag timesheet split, uncheck include invoice line item, unapprove a timesheet, correct billed time, delete invoice line item, make timesheet editable again, timesheet locked by invoice, revise invoiced hours"
---

# How can we delete/update invoiced timesheets?

> When you generate an invoice, it seeks out Timesheet Splits and generates Invoice Line Items which stamps the information from the splits and keep track of the split via a lookup. It also updates the Splits to set its In

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIPPCA4)*

---

## Question

How can we delete/update invoiced timesheets?

## Answer

When you generate an invoice, it seeks out Timesheet Splits and generates Invoice Line Items which stamps the information from the splits and keep track of the split via a lookup. It also updates the Splits to set its Invoiced flag to TRUE making it understandably hard to edit since we need to keep data consistency with Invoice Line Items.

To edit the Timesheet Splits, you first need to uncheck the 'Include' flag on the Invoice Line Item. This will in turn update the related timesheet splits invoiced flag back to FALSE.

You can then unapproved the Timesheet Splits parent Timesheet and make the whole timesheet editable again.
Once edited and approved, those timesheet splits will be available for invoicing again.

The original (and now unincluded) Invoice Line Item will still be listed under the original invoice for information only and since its not included it will not be accounted for. You could safely delete this Invoice Line Item since it is no longer relevant and more importantly, no longer matches the data from the now updated Timesheet Split.

We rarely recommend tampering with invoices. Deleting the invoice and creating it from scratch from updated Timesheet Splits is always the safer option to ensure data consistency.
