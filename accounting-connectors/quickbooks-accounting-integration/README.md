# Quickbooks Accounting Integration

**Category:** Accounting Connectors · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Quickbooks%20Accounting%20Integration)

> Klient PSA connects natively to QuickBooks Online for bidirectional invoice, expense, and payment sync with multi-company support and 7 configurable feature toggles.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 11 |
| [FAQ](#faq) | 8 |

## Feature Spotlight

- [Quickbooks Accounting Integration - Feature Spotlight](feature-spotlight.md) — Klient PSA connects natively to QuickBooks Online for bidirectional invoice, expense, and payment sync with multi-company support and 7 configurable feature tog

## Quick Start Guide

- [Quickbooks Accounting Integration - Quick Start Guide](quick-start.md) — Get started with Klient PSA's QuickBooks integration in 5 minutes. Post invoices, import payments, and sync expenses with QuickBooks Online.

## Feature Reference

- [Quickbooks Accounting Integration - Feature Reference](feature-reference.md) — Complete reference for Klient PSA's QuickBooks Online integration covering invoice posting, expense sync, payment import, receipt management, and multi-company 

## Admin Guide

- [Quickbooks Accounting Integration - Admin Guide](admin-guide.md) — Admin guide for configuring Klient PSA's QuickBooks integration. Covers Named Credentials, permissions, account code mapping, feature toggles, and troubleshooti

## Release Notes

- [Quickbooks Accounting Integration - Resource and Role Line Grouping Fix - Release Notes - 51.12](release-notes/quickbooks-accounting-integration-resource-and-role-line-grouping-fix.md) — QuickBooks invoice lines grouped by resource or role now show who worked, for how many hours, and at what rate.
- [Quickbooks Accounting Integration - Per-Invoice Sync Error Attribution Fix - Release Notes - 51.12](release-notes/quickbooks-accounting-integration-per-invoice-sync-error-attribution-f.md) — Before, every error from a QuickBooks batch post landed on the first invoice, and the other failed invoices looked synced. Now each error appears in the Sync Me
- [Quickbooks Accounting Integration - Payment Sync Record Limit Fix - Release Notes - 51.12](release-notes/quickbooks-accounting-integration-payment-sync-record-limit-fix-releas.md) — Before, the scheduled QuickBooks payment sync stopped after 100 payments per run, so later payments never reached Klient. Now it imports every payment changed s
- [Quickbooks Accounting Integration - Large Invoice Posting Fix - Release Notes - 51.12](release-notes/quickbooks-accounting-integration-large-invoice-posting-fix-release-no.md) — Before, an invoice with many items failed to post to QuickBooks and nothing on the invoice said why. Now large invoices post, and an invoice that cannot be post
- [Quickbooks Accounting Integration - Expense Line Grouping - Release Notes - 51.12](release-notes/quickbooks-accounting-integration-expense-line-grouping-release-notes.md) — Before, QuickBooks Online received one line per expense item, however the invoice was set up. Now it follows the Accounting Expense Items Grouping field on the 
- [Quickbooks Accounting Integration - Bulk Invoice Posting Batch Limit Fix - Release Notes - 51.12](release-notes/quickbooks-accounting-integration-bulk-invoice-posting-batch-limit-fix.md) — Before, posting more than 30 invoices to QuickBooks at once was rejected, leaving them marked Posted in Klient but missing from QuickBooks. Now they post in bat
- [Quickbooks Accounting Integration - Multi-Project Bill Split on Sync Fix - Release Notes - 51.11](release-notes/quickbooks-accounting-integration-multi-project-bill-split-on-sync-fix.md) — A QuickBooks bill spanning several projects now creates one expense report per project, instead of a single report with no project.
- [Quickbooks Accounting Integration - Item-Based Expense Line Import Fix - Release Notes - 51.11](release-notes/quickbooks-accounting-integration-item-based-expense-line-import-fix-r.md) — Expenses imported from QuickBooks companies that categorize purchase lines by Item or Product now include their expense lines and amounts.
- [Quickbooks Accounting Integration - Expense Report Project Link on Bill Sync Fix - Release Notes - 51.11](release-notes/quickbooks-accounting-integration-expense-report-project-link-on-bill.md) — Expense reports created by the QuickBooks bill sync are now linked to their project, so they appear on the project and can route to the Project Owner.
- [Quickbooks Accounting Integration - Online Credit Card Payment Setting - Release Notes - 51.9](release-notes/quickbooks-accounting-integration-online-credit-card-payment-setting-r.md)
- [Quickbooks Accounting Integration - Release Notes](release-notes/quickbooks-accounting-integration-release-notes.md) — Release notes for Klient PSA QuickBooks Accounting Integration — bidirectional invoice, expense, and payment sync with QuickBooks Online.

## FAQ

- [Associate QuickBooks Projects with invoices from Klient PSA](faq/associate-quickbooks-projects-with-invoices-from-klient-psa.md) — Yes, populate the QB Project ID on the Klient Project record to associate posted invoices with QuickBooks Projects.
- [Can I connect multiple QuickBooks companies to Klient PSA?](faq/can-i-connect-multiple-quickbooks-companies-to-klient-psa.md) — Yes, Klient PSA supports connecting multiple QuickBooks companies with independent settings.
- [Does Klient put the billing contact’s email on the invoices it sends to QuickBooks?](faq/does-klient-put-the-billing-contact-s-email-on-the-invoices-it-sends-t.md) — No. When Klient PSA posts an invoice to QuickBooks Online it sends no email address, so the project’s Billing Contact never reaches the invoice in QuickBooks.
- [Get Expense from Purchase vs Get Expense from Bill in QuickBooks](faq/get-expense-from-purchase-vs-get-expense-from-bill-in-quickbooks.md) — Purchases are direct spending; Bills are vendor invoices. Enable the toggle matching your QuickBooks expense recording method.
- [How does Klient PSA handle missing QuickBooks customers?](faq/how-does-klient-psa-handle-missing-quickbooks-customers.md) — Klient PSA automatically searches for or creates QuickBooks customers when posting invoices.
- [How to fix QuickBooks 3200 AuthenticationFailed error](faq/how-to-fix-quickbooks-3200-authenticationfailed-error.md) — Click Re-authenticate in the Integration Hub and verify the QB Company ID has no spaces in the Named Credential.
- [What QuickBooks plans are compatible with Klient PSA?](faq/what-quickbooks-plans-are-compatible-with-klient-psa.md) — QuickBooks Online Essentials and above are compatible with Klient PSA.
- [Why do only reimbursable expense lines sync to QuickBooks?](faq/why-do-only-reimbursable-expense-lines-sync-to-quickbooks.md) — Only reimbursable expense lines sync to QuickBooks to ensure only client-billable expenses flow to accounting.
