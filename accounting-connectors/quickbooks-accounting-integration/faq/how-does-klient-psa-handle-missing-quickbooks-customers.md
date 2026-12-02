---
title: "How does Klient PSA handle missing QuickBooks customers?"
type: "FAQ"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-03-11"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JY5KAM"
keywords: "customer auto-creation, QuickBooks customer matching, QB Customer ID, invoice posting"
---

# How does Klient PSA handle missing QuickBooks customers?

> Klient PSA automatically searches for or creates QuickBooks customers when posting invoices.

*FAQ · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JY5KAM)*

---

## Question

How does Klient PSA handle QuickBooks customers that don't exist yet when posting an invoice?

## Answer

Klient PSA automatically searches QuickBooks for a matching customer by name when posting an invoice. If no match is found, it creates the customer in QuickBooks automatically. You can also pre-populate the QB Customer ID field on the Salesforce Account record to skip name matching entirely. For example, if you post an invoice for 'Acme Corp' and that customer doesn't exist in QuickBooks, Klient creates it automatically before posting the invoice.

Klient PSA automatically searches QuickBooks for a matching customer by name when posting an invoice. If no match is found, it creates the customer in QuickBooks automatically. You can also pre-populate the QB Customer ID field on the Salesforce Account record to skip name matching entirely. For example, if you post an invoice for 'Acme Corp' and that customer doesn't exist in QuickBooks, Klient creates it automatically before posting the invoice.
