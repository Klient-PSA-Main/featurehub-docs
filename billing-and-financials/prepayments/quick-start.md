---
title: "Prepayments - Quick Start Guide"
type: "Quick Start Guide"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L21KAE"
keywords: "how to create a prepayment, apply prepayment step by step, track prepayment balance, prepayment getting started, prepayment percent vs dollar, create prepayment from project, prepayment tutorial"
---

# Prepayments - Quick Start Guide

> Get started with Prepayments in Klient PSA. Learn to create prepayments from projects, apply credits to invoices, and track prepayment balances.

*Quick Start Guide · [Prepayments](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L21KAE)*

---

Quick Start Guide

# Prepayments

Prepayments let you collect upfront deposits on projects and apply credits against future invoices. This guide walks you through creating a prepayment, applying it to an invoice, and tracking the remaining balance.

### In This Guide

- [1. Create a Prepayment](#create-prepayment)
- [2. Apply a Prepayment to an Invoice](#apply-prepayment)
- [3. Track Prepayment Balance](#track-balance)
- [4. Quick Reference](#quick-reference)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Create a Prepayment

### Set Up a Prepayment from a Project

1. Navigate to the **Project** record where you want to create a prepayment.
2. Click the **Create Prepayment** action button.
3. Review the **Expected Revenue** field (read-only, pulled from the Project).
4. Enter the prepayment amount using one of these approaches:

  - **Prepayment %** — Enter a percentage and the dollar amount auto-calculates.
  - **Prepayment $** — Enter a dollar amount and the percentage auto-calculates.

5. Enter the **% Applied to each invoice** value. This sets the default percentage used when applying the prepayment to future invoices.
6. Click **Create**.

The system creates a Prepayment record with an auto-generated name. A Project Billing record and associated Billing Line records are also created automatically.

![Create Prepayment dialog with Expected Revenue, Prepayment percentage, dollar amount, and percent applied to each invoice fields](https://klient.com/wp-content/uploads/2026/07/prepayments-r1-create-prepayment-fields-scaled.png)

## 2. Apply a Prepayment to an Invoice

### Apply a Credit to an Invoice

1. Navigate to the **Invoice** record you want to apply a prepayment credit to.
2. Click the **Apply Prepayment** action button.
3. **Step 1:** Select a prepayment from the dropdown. Only prepayments with an available balance are shown.
4. **Step 2:** Review the details:

  - **Prepayment Name** — Read-only, confirms the selected prepayment.
  - **Invoice Subtotal** — Read-only, shows the current invoice amount.

5. Review or edit the **Prepayment Amount to Apply**. This value is auto-calculated from the default percentage but can be adjusted.
6. Check the **Remaining Invoice Amount**, which updates automatically as you change the amount to apply.
7. Click **Next** to confirm.

An Invoice Additional Item is created as a negative credit on the invoice. The prepayment balance updates automatically to reflect the applied amount.

## 3. Track Prepayment Balance

### Monitor Your Prepayment Status

1. Open the **Prepayment** record.
2. Review the key balance fields:

  - **Credit Amount** — Total amount invoiced for the prepayment.
  - **Debit Amount** — Total amount applied to invoices.
  - **Balance Amount** — Remaining prepayment balance available.

3. Scroll to the related lists for detailed transaction history:

  - **Invoice Fixed-Fee Items** — Shows debit transactions.
  - **Project Billing Lines** — Shows billing line details.
  - **Invoice Additional Items** — Shows credit transactions applied to invoices.

4. If the balance appears out of sync, click the **Update Balance** action to recalculate.

## 4. Quick Reference

| Action | How |
| --- | --- |
| Create a prepayment | **Project record > Create Prepayment** |
| Apply prepayment to invoice | **Invoice record > Apply Prepayment** |
| Check remaining balance | **Prepayment record > Balance Amount field** |
| Recalculate balance | **Prepayment record > Update Balance** |
| View applied credits | **Prepayment record > Invoice Additional Items related list** |

## 5. Troubleshooting

### Common Issues

#### Issue: No prepayments appear in the Apply Prepayment dropdown

**Cause:** All prepayments for the project have a zero balance, or no prepayments have been created yet.

**Solution:**

1. Navigate to the related Project record and verify a prepayment exists.
2. Open the Prepayment record and confirm the **Balance Amount** is greater than zero.
3. If the balance seems incorrect, click **Update Balance** to recalculate.

#### Issue: Prepayment percentage and dollar amount do not match

**Cause:** The Expected Revenue on the Project may have changed after the prepayment was created.

**Solution:**

1. Open the Prepayment record and review the original Expected Revenue value.
2. Compare it with the current Expected Revenue on the Project record.
