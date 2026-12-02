---
title: "Generate Invoice - Invoice Date on the Generate Invoice Page and API - Release Notes - 51.14"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-11-11"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d98H0AQ"
keywords: "generate invoice, invoice date, backdate invoice, due date, payment terms, Generate Invoices API, Salesforce invoicing, Klient PSA"
---

# Generate Invoice - Invoice Date on the Generate Invoice Page and API - Release Notes - 51.14

> You can now choose the Invoice Date when you generate invoices, so month-end and backdated invoices carry the right date and a Due Date that follows from it. Before, every invoice was dated the day it was generated.

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d98H0AQ)*

---

Release 51.14 — Update

# Generate Invoice: Choose the Invoice Date

You can now choose the Invoice Date when you generate invoices, so month-end and backdated invoices carry the right date and a Due Date that follows from it. Before, every invoice was dated the day it was generated.

- On the Generate Invoice page, pick the **Invoice Date** next to **End Date** before you click **Create Invoices**. It starts at today's date, and any date works, including one before the End Date for prepaid work.
- In a Flow, the **Generate Invoices API** action now accepts an optional **Invoice Date**. Leave it blank and invoices are dated today, so existing Flows work as before.
- The Due Date is calculated from the Invoice Date and the Payment Terms, and milestone and % Complete lines on the invoice take the same date.

![Generate Invoices page in Klient PSA with the search criteria Search By Project, Start Date 09/01/2026, End Date 09/30/2026, and the Invoice Date field highlighted and set to the month-end date 09/30/2026, followed by Search For, Approval Status and Region](https://klient.com/wp-content/uploads/2026/10/generate-invoice-r4-invoice-date-field-search-panel.png)

*Learn more: [Generate Invoice Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU)*

*Release 51.14 — November 11, 2026*
