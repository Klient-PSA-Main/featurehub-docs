---
title: "Generate Invoice - Invoice Lock Rule Status Change Fix - Release Notes - 51.12"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BOQPKA4"
keywords: "invoice total, roll-up, validation rule, invoice lock, draft status, field custom validation exception, line item total, fixed item total, generate invoice, Klient PSA"
---

# Generate Invoice - Invoice Lock Rule Status Change Fix - Release Notes - 51.12

> Before, if your org locks invoices with its own validation rule once they leave Draft, changing an invoice's status was rejected by that rule. Now the status change saves, because Klient rewrites invoice totals only when

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BOQPKA4)*

---

Release 51.12 — Fix

# Generate Invoice: Invoice Lock Rule Status Change Fix

Before, if your org locks invoices with its own validation rule once they leave Draft, changing an invoice's status was rejected by that rule. Now the status change saves, because Klient rewrites invoice totals only when they actually change.

*Release 51.12*
