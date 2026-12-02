---
title: "What is the difference between a prepayment and a retainer in Klient PSA?"
type: "FAQ"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LBhKAM"
keywords: "prepayment vs retainer, upfront deposit vs recurring retainer, retainer billing type, retainer overage billing, what is a retainer klient, monthly retainer setup, advance payment vs retainer, difference deposit retainer"
---

# What is the difference between a prepayment and a retainer in Klient PSA?

> Explains the difference between prepayments and retainers in Klient PSA.

*FAQ · [Prepayments](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LBhKAM)*

---

## Question

What is the difference between a prepayment and a retainer in Klient PSA?

## Answer

A prepayment is a lump-sum advance payment collected before work begins, tracked via the Krow__Prepayment__c object and applied as credits against future invoices. A retainer is a billing type on Project Billing that sets a recurring fixed amount with optional overage billing.

Prepayments reduce invoice totals directly by creating negative credit line items (Krow__Invoice_Additional_Item__c). Retainers define a billing schedule through Krow__Project_Billing__c records with recurring periods.

For example, if a client pays $10,000 upfront before a project starts, that is a prepayment. If a client pays $2,000 per month for ongoing services with overage billing for extra hours, that is a retainer.

# What is the difference between a prepayment and a retainer in Klient PSA?

A prepayment is a lump-sum advance payment collected before work begins, tracked via the Krow__Prepayment__c object and applied as credits against future invoices. A retainer is a billing type on Project Billing that sets a recurring fixed amount with optional overage billing.

Prepayments reduce invoice totals directly by creating negative credit line items (Krow__Invoice_Additional_Item__c). Retainers define a billing schedule through Krow__Project_Billing__c records with recurring periods.

For example, if a client pays $10,000 upfront before a project starts, that is a prepayment. If a client pays $2,000 per month for ongoing services with overage billing for extra hours, that is a retainer.
