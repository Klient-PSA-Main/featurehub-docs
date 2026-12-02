---
title: "How do I export journals when invoices are booked in another system (deferred clearing and unbilled reclass)?"
type: "FAQ"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBrB0AU"
keywords: "revenue journal export, invoices booked in another system, deferred revenue clearing account, unbilled revenue reclass, reversing journal, Account Code Mapping, NetSuite, QuickBooks Online, Xero, Sage Intacct"
---

# How do I export journals when invoices are booked in another system (deferred clearing and unbilled reclass)?

> In Export journal, tick "Invoices are booked in another system" to book all recognition against Deferred revenue, and optionally add the unbilled revenue reclass.

*FAQ · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBrB0AU)*

---

## Question

How do I export journals when invoices are booked in another system (deferred clearing and unbilled reclass)?

## Answer

Ask your administrator to set it once for the whole org: an Account Code Mapping with Klient Object = **Revenue Recognition**, Klient Field API Name = **INVOICES_BOOKED_ELSEWHERE** and Account Code = **Yes**. Use it when your invoices reach the ledger from another system, not from Klient. The **Export journal** dialog then shows, read-only, "Invoices are booked in another system: all recognition is booked against Deferred Revenue." It is not a choice you make per export.

- Every recognized amount then debits **Deferred Revenue** and credits Revenue. Deferred Revenue works as the clearing account: the other system's invoices credit it, so its balance is billed minus recognized.
- To show earned-but-not-billed revenue as an asset at the period end, also tick **Add the unbilled revenue reclass on the Rev Rec Date (reverse it the next day)** (available only when invoices are booked in another system). The file gets one extra entry per currency on the Rev Rec Date, journal **RECLASS_{yyyyMMdd}_{currency}**: debit Unbilled Revenue, credit Deferred Revenue, for what each contract earned beyond what was billed, netted per contract.
- Klient exports only the reclass entry; its memo says to reverse it on the next day. Book that reversal in your accounting system, for example as an auto-reversing journal.

GL accounts: you need Account Code Mapping rows for REVENUE and DEFERRED_REVENUE. UNBILLED_REVENUE is needed only when you add the reclass.

**Question:** How do I export journals when invoices are booked in another system (deferred clearing and unbilled reclass)?

**Answer:**

Ask your administrator to set it once for the whole org: an Account Code Mapping with Klient Object = **Revenue Recognition**, Klient Field API Name = **INVOICES_BOOKED_ELSEWHERE** and Account Code = **Yes**. Use it when your invoices reach the ledger from another system, not from Klient. The **Export journal** dialog then shows, read-only, "Invoices are booked in another system: all recognition is booked against Deferred Revenue." It is not a choice you make per export.

- Every recognized amount then debits **Deferred Revenue** and credits Revenue. Deferred Revenue works as the clearing account: the other system's invoices credit it, so its balance is billed minus recognized.
- To show earned-but-not-billed revenue as an asset at the period end, also tick **Add the unbilled revenue reclass on the Rev Rec Date (reverse it the next day)** (available only when invoices are booked in another system). The file gets one extra entry per currency on the Rev Rec Date, journal **RECLASS_{yyyyMMdd}_{currency}**: debit Unbilled Revenue, credit Deferred Revenue, for what each contract earned beyond what was billed, netted per contract.
- Klient exports only the reclass entry; its memo says to reverse it on the next day. Book that reversal in your accounting system, for example as an auto-reversing journal.

GL accounts: you need Account Code Mapping rows for REVENUE and DEFERRED_REVENUE. UNBILLED_REVENUE is needed only when you add the reclass.
