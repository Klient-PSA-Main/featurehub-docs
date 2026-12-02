---
title: "How does the prepayment balance calculation work in Klient PSA?"
type: "FAQ"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-10-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LI9KAM"
keywords: "prepayment balance calculation, credit amount debit amount balance, prepayment depleted zero, update balance quick action, how prepayment balance works, remaining prepayment amount, prepayment balance wrong recalculate"
---

# How does the prepayment balance calculation work in Klient PSA?

> How prepayment Credit, Debit, and Balance amounts are calculated.

*FAQ · [Prepayments](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LI9KAM)*

---

## Question

How does the prepayment balance calculation work in Klient PSA?

## Answer

The Balance Amount (Krow__Balance_Amount__c) is a formula field calculated as Debit Amount + Credit Amount. Debit Amount (Krow__Debit_Amount__c) is the total prepayment invoiced to the account: the sum of the Invoice Fixed-Fee Items linked to the prepayment with Is Prepayment? checked (positive value). Credit Amount (Krow__Credit_Amount__c) is the total applied against invoices: the sum of the Invoice Additional Items linked to the prepayment with From Prepayment? checked (negative value).

When the balance reaches zero, the prepayment is fully used. If the amounts look wrong, for example after you delete an invoice that a prepayment was applied to, use the Update Balance quick action on the prepayment record to recalculate them.

For example, if a $10,000 prepayment has $4,000 applied to invoices: Debit Amount = $10,000, Credit Amount = -$4,000, Balance Amount = $6,000.

# How does the prepayment balance calculation work in Klient PSA?

The Balance Amount (Krow__Balance_Amount__c) is a formula field calculated as Debit Amount + Credit Amount. Debit Amount (Krow__Debit_Amount__c) is the total prepayment invoiced to the account: the sum of the Invoice Fixed-Fee Items linked to the prepayment with Is Prepayment? checked (positive value). Credit Amount (Krow__Credit_Amount__c) is the total applied against invoices: the sum of the Invoice Additional Items linked to the prepayment with From Prepayment? checked (negative value).

When the balance reaches zero, the prepayment is fully used. If the amounts look wrong, for example after you delete an invoice that a prepayment was applied to, use the Update Balance quick action on the prepayment record to recalculate them.

For example, if a $10,000 prepayment has $4,000 applied to invoices: Debit Amount = $10,000, Credit Amount = -$4,000, Balance Amount = $6,000.
