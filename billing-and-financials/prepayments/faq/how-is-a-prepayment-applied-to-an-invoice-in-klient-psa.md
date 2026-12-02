---
title: "How is a prepayment applied to an invoice in Klient PSA?"
type: "FAQ"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LDJKA2"
keywords: "apply prepayment to invoice, use prepayment credit, deduct prepayment from invoice, apply prepayment button steps, prepayment as invoice credit, reduce invoice with prepayment, invoice additional item credit"
---

# How is a prepayment applied to an invoice in Klient PSA?

> How to apply a prepayment credit to an invoice in Klient PSA.

*FAQ · [Prepayments](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LDJKA2)*

---

## Question

How is a prepayment applied to an invoice in Klient PSA?

## Answer

Use the "Apply Prepayment" quick action on the Invoice record. In step 1, select a prepayment with available balance from the dropdown. In step 2, review the invoice subtotal and enter the prepayment amount to apply.

Klient creates an Invoice Additional Item (Krow__Invoice_Additional_Item__c) as a negative credit that reduces the invoice total. The prepayment balance updates automatically after application.

For example, if an invoice subtotal is $5,000 and you apply $2,000 from a prepayment, the remaining invoice amount becomes $3,000 and the prepayment balance decreases by $2,000.

# How is a prepayment applied to an invoice in Klient PSA?

Use the "Apply Prepayment" quick action on the Invoice record. In step 1, select a prepayment with available balance from the dropdown. In step 2, review the invoice subtotal and enter the prepayment amount to apply.

Klient creates an Invoice Additional Item (Krow__Invoice_Additional_Item__c) as a negative credit that reduces the invoice total. The prepayment balance updates automatically after application.

For example, if an invoice subtotal is $5,000 and you apply $2,000 from a prepayment, the remaining invoice amount becomes $3,000 and the prepayment balance decreases by $2,000.
