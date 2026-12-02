---
title: "Why does my invoice fail to sync with a Revenue GL Account error?"
type: "FAQ"
feature: "Accounting Seed Accounting Integration"
category: "Accounting Connectors"
published: "2026-06-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGebKAG"
keywords: "accounting seed, revenue gl account, account code, billing type, malformed id, error"
---

# Why does my invoice fail to sync with a Revenue GL Account error?

> The Account Code on your Billing Type must be the record ID of the Accounting Seed Revenue GL Account, not the GL account number or name.

*FAQ · [Accounting Seed Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGebKAG)*

---

## Question

Why does my invoice fail to sync with a Revenue GL Account error?

## Answer

The Account Code on your Billing Type must be the Salesforce record ID of the Accounting Seed Revenue GL Account, not the GL account number or name. For example, entering a code like 4100: Services causes a malformed ID error because Accounting Seed expects the record ID of the revenue account. Update the Account Code to the record ID and re-post the invoice.

Question: Why does my invoice fail to sync with a Revenue GL Account error? Answer: The Account Code on your Billing Type must be the Salesforce record ID of the Accounting Seed Revenue GL Account, not the GL account number or name. For example, entering a code like 4100: Services causes a malformed ID error because Accounting Seed expects the record ID of the revenue account. Update the Account Code to the record ID and re-post the invoice.
