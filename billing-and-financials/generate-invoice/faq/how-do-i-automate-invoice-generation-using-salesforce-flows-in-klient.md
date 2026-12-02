---
title: "How do I automate invoice generation using Salesforce Flows in Klient PSA?"
type: "FAQ"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KvZKAU"
keywords: "automate invoice generation flow, scheduled invoice creation, generate invoice invocable action, auto create invoices monthly, invoice pdf automation flow, generateinvoiceapi parameters, event driven invoicing, chain invoice and pdf flow"
---

# How do I automate invoice generation using Salesforce Flows in Klient PSA?

> How to use the GenerateInvoiceAPI invocable action to automate invoicing with Salesforce Flows.

*FAQ · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KvZKAU)*

---

## Question

How do I automate invoice generation using Salesforce Flows in Klient PSA?

## Answer

Use the GenerateInvoiceAPI invocable action in your Flow. It accepts parameters for start date, end date, project IDs, account IDs, organization, approval status, and email notification preferences. The API returns the generated invoice ID or an error message.

For PDF generation, use the separate GenerateInvoicePdfAPI invocable action. This can be chained after invoice generation in the same Flow to automatically create and attach PDFs.

For example, you could build a scheduled Flow that generates invoices for all active T&M projects on the first of each month and emails the PDFs to the billing contacts.

# How do I automate invoice generation using Salesforce Flows in Klient PSA?

Use the GenerateInvoiceAPI invocable action in your Flow. It accepts parameters for start date, end date, project IDs, account IDs, organization, approval status, and email notification preferences. The API returns the generated invoice ID or an error message.

For PDF generation, use the separate GenerateInvoicePdfAPI invocable action. This can be chained after invoice generation in the same Flow to automatically create and attach PDFs.

For example, you could build a scheduled Flow that generates invoices for all active T&M projects on the first of each month and emails the PDFs to the billing contacts.
