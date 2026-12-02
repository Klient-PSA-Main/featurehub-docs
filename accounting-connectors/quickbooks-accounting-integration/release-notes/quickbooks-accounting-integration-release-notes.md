---
title: "Quickbooks Accounting Integration - Release Notes"
type: "Release Notes"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-03-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JMnKAM"
keywords: "QuickBooks Salesforce integration, QBO PSA integration, QuickBooks invoice sync, expense sync, payment sync, accounting connector, Klient PSA"
---

# Quickbooks Accounting Integration - Release Notes

> Release notes for Klient PSA QuickBooks Accounting Integration — bidirectional invoice, expense, and payment sync with QuickBooks Online.

*Release Notes · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JMnKAM)*

---

Baseline Release Accounting Connectors

# Quickbooks Accounting Integration

Bidirectional sync between Klient PSA and QuickBooks Online for invoices, expenses, and payments.

#### What's New

The Quickbooks Accounting Integration connects Klient PSA with QuickBooks Online, enabling your finance team to post invoices, sync expenses in both directions, and automatically import payments. With multi-company support and independent feature toggles, organizations can tailor the integration to their exact workflow.

7

Feature Toggles

9

Apex Classes

2-Way

Bidirectional Sync

## Quickbooks Accounting Integration: Unified Accounting Sync

### Quickbooks Accounting Integration: Connect Klient PSA with QuickBooks Online

**Description:** The Quickbooks Accounting Integration provides a secure, OAuth 2.0-authenticated bridge between Klient PSA and QuickBooks Online. Organizations can post invoices with automatic customer matching, sync expenses bidirectionally, and schedule automated payment imports — all managed through a centralized Integration Hub with per-company feature toggles stored in `Krow__QB_Integration_Detail__c` records.

![Screenshot of the Klient PSA Integration Hub page displaying connected QuickBooks companies with sync toggles for expenses, payments, and receipts](https://klient.com/wp-content/uploads/2026/07/integration-hub-quickbooks-company-connections-feature-toggles-1-scaled.png)

#### Key Capabilities

#### Invoice Sync

Bidirectional Invoice Sync means that after invoice gets synced QB_Invoice_Id__c field gets populated on Invoice record, and if any changes are made in QuickBooks then it gets synced back in Klient PSA.

#### Bidirectional Expense Sync

Push approved Klient expenses to QuickBooks as Bills. Pull QuickBooks Purchases and Bills back into Klient PSA as expense records, keeping both systems in sync.

#### Automated Payment Import

Schedule the QBPaymentSyncBatch job or manually trigger payment imports from QuickBooks. Includes bounced payment handling to keep your receivables accurate.

#### Multi-Company Support

Connect multiple QuickBooks companies to a single Klient PSA org. Each company has independent feature toggles, allowing granular control over which sync operations run for each entity.

![Screenshot of Klient Invoice record showing QB Invoice ID populated after successful posting to QuickBooks Online](https://klient.com/wp-content/uploads/2026/07/invoice-posting-workflow-automatic-qb-customer-matching-scaled.png) ![Screenshot of Klient Expense list view showing expenses imported from QuickBooks Bills with QB Expense ID and sync status fields](https://klient.com/wp-content/uploads/2026/07/expense-sync-quickbooks-bills-imported-klient-expenses-1-scaled.png)

#### Access

App Launcher → Klient PSA → Integration Hub → QuickBooks

#### 🚨 Upgrade Considerations 🚨

- The Accounting Seed integration is deprecated since v44+. Organizations still using the Accounting Seed connector should plan their migration to the QuickBooks integration.
- New permission requirement: the Klient Admin permission set group is required for invoice posting to QuickBooks.

## Features by Category

### Invoice Management

| Feature | Description |
| --- | --- |
| **Invoice Posting** | Post Klient invoices to QuickBooks Online. Automatically matches or creates the corresponding QuickBooks customer. |
| **Account Code Mapping** | Map Klient line item account codes to QuickBooks chart of accounts entries for accurate financial categorization. |

### Expense Sync

| Feature | Description |
| --- | --- |
| **Push Expenses as Bills** | Push approved Klient expenses to QuickBooks as Bills, maintaining a single source of truth for vendor payables. |
| **Pull Purchases & Bills** | Import QuickBooks Purchases and Bills into Klient PSA as expense records for project cost tracking. |

### Payment & Authentication

| Feature | Description |
| --- | --- |
| **Automated Payment Import** | Schedule QBPaymentSyncBatch or manually import payments from QuickBooks. Handles bounced payments automatically. |
| **OAuth 2.0 Authentication** | Secure connection to QuickBooks Online using OAuth 2.0 via Salesforce Named Credentials — no credentials stored in custom settings. |
| **Multi-Company Toggles** | Connect multiple QuickBooks companies with 7 independent feature toggles per company via `Krow__QB_Integration_Detail__c`. |

## Documentation

The following documentation is available for Quickbooks Accounting Integration:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation
- **Admin Guide** — Setup, permissions, and troubleshooting
