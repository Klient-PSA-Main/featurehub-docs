---
title: "How does Klient PSA handle multi-currency invoicing?"
type: "FAQ"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KtxKAE"
keywords: "invoice in foreign currency, multi currency invoice, invoice eur project usd org, currency conversion on invoice, base currency equivalent invoice, transaction currency invoice, which currency does invoice use"
---

# How does Klient PSA handle multi-currency invoicing?

> How multi-currency invoicing works in Klient PSA.

*FAQ · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KtxKAE)*

---

## Question

How does Klient PSA handle multi-currency invoicing?

## Answer

Klient PSA inherits currency settings from your Salesforce org. When generating invoices, the currency is determined by the project or account currency.

The Invoice Workspace displays both the transaction currency and the base currency equivalent for multi-currency orgs. PDF generation and accounting integrations all respect the invoice currency.

For example, if a project is set to EUR but your org's base currency is USD, the invoice will show amounts in EUR with a USD equivalent in the workspace for reporting purposes.

# How does Klient PSA handle multi-currency invoicing?

Klient PSA inherits currency settings from your Salesforce org. When generating invoices, the currency is determined by the project or account currency.

The Invoice Workspace displays both the transaction currency and the base currency equivalent for multi-currency orgs. PDF generation and accounting integrations all respect the invoice currency.

For example, if a project is set to EUR but your org's base currency is USD, the invoice will show amounts in EUR with a USD equivalent in the workspace for reporting purposes.
