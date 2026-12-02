---
title: "How do I export revenue recognition as a journal to NetSuite, QuickBooks Online, Xero or Sage Intacct?"
type: "FAQ"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBft0AE"
keywords: "revenue journal export, export journal, NetSuite, QuickBooks Online, Xero, Sage Intacct, custom format, Account Code Mapping, mark as exported, deferred revenue, unbilled revenue"
---

# How do I export revenue recognition as a journal to NetSuite, QuickBooks Online, Xero or Sage Intacct?

> Select posted lines, click Export journal, pick the format, check the Balanced preview and download with Mark as exported so nothing is exported twice.

*FAQ · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBft0AE)*

---

## Question

How do I export revenue recognition as a journal to NetSuite, QuickBooks Online, Xero or Sage Intacct?

## Answer

On the Revenue Recognition page, expand **Posted for {period}**, tick the posted lines and click **Export journal**.

1. Choose the **Format**: **NetSuite**, **QuickBooks Online**, **Xero**, **Sage Intacct**, **Generic**, or one of your custom formats.
2. Choose **Detailed** or **Summarized** lines, and the currency, date and separator options.
3. Check that the **Preview** says **Balanced**.
4. Keep **Mark as exported** ticked and download the CSV file.

To avoid booking revenue twice, leave **Which transactions** on **Not exported only**: lines already exported are left out. If you include them again, they keep their journal ID so your accounting system can reject the duplicate.

Before the first export, an admin sets up the GL accounts in **Account Code Mappings** (Klient Object = Revenue Recognition; REVENUE, DEFERRED_REVENUE and UNBILLED_REVENUE). A custom format is one Account Code Mapping row per column.

If your invoices are booked in another system, an admin sets the org setting once (Account Code Mapping **INVOICES_BOOKED_ELSEWHERE**, Account Code = Yes) so every recognized amount debits Deferred Revenue; you can then tick **Add the unbilled revenue reclass on the Rev Rec Date (reverse it the next day)**. UNBILLED_REVENUE is then needed only for the reclass.

Limits: Detailed takes up to 800 transaction lines and 4,000 rows per export, Summarized up to 3,000 transaction lines. Re-export with the same Detailed or Summarized choice as the first time: switching changes the journal IDs, so the lines would be booked twice. Lines posted before release 51.15 are never exported.

**Question:** How do I export revenue recognition as a journal to NetSuite, QuickBooks Online, Xero or Sage Intacct?

**Answer:**

On the Revenue Recognition page, expand **Posted for {period}**, tick the posted lines and click **Export journal**.

1. Choose the **Format**: **NetSuite**, **QuickBooks Online**, **Xero**, **Sage Intacct**, **Generic**, or one of your custom formats.
2. Choose **Detailed** or **Summarized** lines, and the currency, date and separator options.
3. Check that the **Preview** says **Balanced**.
4. Keep **Mark as exported** ticked and download the CSV file.

To avoid booking revenue twice, leave **Which transactions** on **Not exported only**: lines already exported are left out. If you include them again, they keep their journal ID so your accounting system can reject the duplicate.

Before the first export, an admin sets up the GL accounts in **Account Code Mappings** (Klient Object = Revenue Recognition; REVENUE, DEFERRED_REVENUE and UNBILLED_REVENUE). A custom format is one Account Code Mapping row per column.

If your invoices are booked in another system, an admin sets the org setting once (Account Code Mapping **INVOICES_BOOKED_ELSEWHERE**, Account Code = Yes) so every recognized amount debits Deferred Revenue; you can then tick **Add the unbilled revenue reclass on the Rev Rec Date (reverse it the next day)**. UNBILLED_REVENUE is then needed only for the reclass.

Limits: Detailed takes up to 800 transaction lines and 4,000 rows per export, Summarized up to 3,000 transaction lines. Re-export with the same Detailed or Summarized choice as the first time: switching changes the journal IDs, so the lines would be booked twice. Lines posted before release 51.15 are never exported.
