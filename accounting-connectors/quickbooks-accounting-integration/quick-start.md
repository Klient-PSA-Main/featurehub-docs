---
title: "Quickbooks Accounting Integration - Quick Start Guide"
type: "Quick Start Guide"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-03-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JQ1KAM"
keywords: "QuickBooks quick start, QBO invoice posting, expense sync tutorial, payment import guide, Klient PSA QuickBooks setup"
---

# Quickbooks Accounting Integration - Quick Start Guide

> Get started with Klient PSA's QuickBooks integration in 5 minutes. Post invoices, import payments, and sync expenses with QuickBooks Online.

*Quick Start Guide · [Quickbooks Accounting Integration](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JQ1KAM)*

---

Quick Start Guide

# Quickbooks Accounting Integration

Connect your daily Klient PSA workflows to QuickBooks Online. In this guide, you'll learn how to post invoices, import payments, sync expenses, pull bills, and pull purchases from QuickBooks to create as expenses — all without leaving Salesforce.

### In This Guide

- [1. Before You Begin](#before-you-begin)
- [2. Post Your First Invoice to QuickBooks](#post-invoice)
- [3. Import Payments from QuickBooks](#import-payments)
- [4. Sync an Expense to QuickBooks](#sync-expense)
- [5. Pull Expenses from QuickBooks](#pull-expenses)
- [6. Quick Reference](#quick-reference)
- [7. Troubleshooting](#troubleshooting)

---

## 1. Before You Begin

### Prerequisites

Before you start posting invoices or syncing expenses, confirm the following:

- Your **system administrator** has completed the QuickBooks Online integration setup for your org.
- You have the necessary **permissions** to access Klient Invoices and Expenses.
- If you are unable to post invoices or sync expenses, contact your administrator to verify your permissions and that the required feature toggles are enabled.

**Note:** The QuickBooks integration must be configured by an administrator before end users can perform the tasks in this guide. If buttons or actions described below are not visible, reach out to your admin.

## 2. Post Your First Invoice to QuickBooks

### Send a Klient Invoice to QuickBooks Online

1. Click the **App Launcher** (grid icon) and search for **Invoices**.
2. Open an existing **Klient Invoice** record.
3. Change the invoice **Status** to **Posted**. This automatically triggers the QuickBooks sync.
4. Klient automatically searches for the customer in QuickBooks by name. If the customer does not exist in QuickBooks, Klient creates the customer automatically.
5. Once the invoice is posted, the **Krow__QB_Invoice_Id__c** field on the invoice record populates with the QuickBooks Invoice ID.
6. Log in to **QuickBooks Online** to verify the invoice appears in your QuickBooks account.

![Screenshot of Klient Invoice record page showing the Post to QB action button and invoice details ready for QuickBooks posting](https://klient.com/wp-content/uploads/2026/07/invoice-record-post-to-quickbooks-action-button-1-scaled.png)

## 3. Import Payments from QuickBooks

### Pull Payment Records into Klient

1. After a customer pays an invoice in QuickBooks, open the corresponding **Invoice** record in Klient.
2. Click the **Get QB Payments** action button on the invoice record page.
3. Klient retrieves the payment from QuickBooks and creates a **Payment** record in Klient. The **Krow__QB_Payment_Id__c** field populates with the QuickBooks Payment ID.
4. Verify the payment appears on the invoice's related list.

![Screenshot of Invoice record showing Get QB Payments button and payment import confirmation with QB Payment ID](https://klient.com/wp-content/uploads/2026/07/get-qb-payments-button-invoice-import-payment-scaled.png)

## 4. Sync an Expense to QuickBooks

### Push an Approved Expense as a Bill

1. Click the **App Launcher** (grid icon) and search for **Expenses**.
2. Create a new expense or open an existing **Expense** record.
3. Ensure at least one expense line is marked as **Reimbursable**.
4. Submit the expense for approval.
5. Once the expense is **approved**, Klient automatically pushes it to QuickBooks as a **Bill**.
6. Once the expense is synced, the **QB_Expense_Id__c** field on the expense record populates with the QuickBooks expense identifier.

![Screenshot of approved Klient Expense showing Sync Result field with success message and populated QB Expense ID](https://klient.com/wp-content/uploads/2026/07/bidirectional-expense-sync-klient-psa-quickbooks-online-1-scaled.png)

## 5. Pull Expenses from QuickBooks

### Import QuickBooks Bills and Purchases as Klient Expenses

1. Click the **App Launcher** (grid icon) and search for **Expenses**.
2. From the Expense **list view**, click the **Get QB Bill Record** button to import QuickBooks Bills as Klient Expenses.
3. Alternatively, click the **Get QB Purchase Record** button to import QuickBooks Purchases as Klient Expenses.
4. Verify the imported expenses have the **Krow__QB_Expense_Id__c** field populated with the corresponding QuickBooks ID.

## 6. Quick Reference

| Action | How |
| --- | --- |
| Post an invoice to QuickBooks | Open Invoice record > Change **Status** to **Posted** |
| Import a payment from QuickBooks | Open Invoice record > Click **Get QB Payments** |
| Sync an expense to QuickBooks | Submit & approve expense with reimbursable lines > auto-syncs as Bill |
| Pull bills from QuickBooks | Expense list view > Click **Get QB Bill Record** |
| Verify sync status | Check **Krow__Sync_Result__c** field on the record |
| Pull Purchase from QuickBooks | Expense list view > Click **Get QB Purchase Record** |

## 7. Troubleshooting

### Common Issues

#### Issue: Invoice status changed to Posted but no sync occurs

**Cause:** The QuickBooks integration may not be enabled, or your profile may lack the required permissions.

**Solution:**

1. Contact your system administrator to confirm the QuickBooks integration is active and your user profile has the necessary access.
2. Verify that the invoice record has all required fields populated before changing the status to Posted.

#### Issue: Invoice posts but customer is duplicated in QuickBooks

**Cause:** The customer name in Klient does not exactly match an existing QuickBooks customer, so a new one is created.

**Solution:**

1. Ensure the **Account Name** in Salesforce matches the customer name in QuickBooks exactly before posting.
2. Merge duplicate customers directly in QuickBooks Online if needed.

#### Issue: Expense sync result shows an error

**Cause:** The expense may be missing required fields or the QuickBooks connection may have expired.

**Solution:**

1. Check the **Krow__Sync_Result__c** field for the specific error message.
2. Verify all required expense fields are populated.
3. If the error references authentication, contact your administrator to re-authorize the QuickBooks connection.

#### Issue: Get QB Payments returns no results

**Cause:** The payment may not yet be recorded in QuickBooks, or the invoice was not originally posted from Klient.

**Solution:**

1. Confirm the payment exists in QuickBooks Online.
2. Verify the invoice has a valid **Krow__QB_Invoice_Id__c** value, indicating it was posted to QuickBooks from Klient.
