# Accounting Seed Accounting Integration

**Category:** Accounting Connectors · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Accounting%20Seed%20Accounting%20Integration)

> Sync projects, tasks, and invoices from Klient PSA to Accounting Seed, the Salesforce-native accounting integration that needs no external connection.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 1 |
| [FAQ](#faq) | 5 |

## Feature Spotlight

- [Klient PSA Accounting Seed Integration for Salesforce](feature-spotlight.md) — Sync projects, tasks, and invoices from Klient PSA to Accounting Seed, the Salesforce-native accounting integration that needs no external connection.

## Quick Start Guide

- [Accounting Seed Accounting Integration Quick Start Guide](quick-start.md) — Sync your first project, tasks, and invoice from Klient PSA to Accounting Seed in three steps.

## Feature Reference

- [Accounting Seed Accounting Integration Feature Reference](feature-reference.md) — Comprehensive reference for the Klient PSA Accounting Seed Integration: configuration, project and task sync, invoice sync, supported scope, and troubleshooting

## Admin Guide

- [Accounting Seed Accounting Integration Admin Guide](admin-guide.md) — Setup, configuration, permissions, and troubleshooting for the Klient PSA Accounting Seed Integration, including the deployment checklist.

## Release Notes

- [Accounting Seed Accounting Integration - Release Notes - Baseline](release-notes/accounting-seed-accounting-integration-release-notes-baseline.md) — Klient PSA syncs projects, tasks, and posted invoices directly into Accounting Seed, the Salesforce-native accounting application, with no external connection.

## FAQ

- [Does the Accounting Seed integration sync vendor invoices or payments back into Klient?](faq/does-the-accounting-seed-integration-sync-vendor-invoices-or-payments.md) — No. The integration is a one-way export of Projects, Tasks, and Invoices to Accounting Seed; it does not sync vendor invoices to Payables or import/export payme
- [How is Accounting Seed sync different from the QuickBooks or Sage integrations in Klient PSA?](faq/how-is-accounting-seed-sync-different-from-the-quickbooks-or-sage-inte.md) — Accounting Seed is Salesforce-native, so the integration writes directly to records in the same org with no external connection, unlike the QuickBooks and Sage 
- [What data does Klient PSA sync to Accounting Seed?](faq/what-data-does-klient-psa-sync-to-accounting-seed.md) — Klient PSA pushes Projects, Project Tasks, and posted Invoices into Accounting Seed as native accounting records, along with the related customer Account.
- [Why aren't my project tasks showing up in Accounting Seed?](faq/why-aren-t-my-project-tasks-showing-up-in-accounting-seed.md) — Tasks sync at creation while the project's Send to Accounting Seed flag is set; tasks created before enabling the flag do not sync automatically.
- [Why does my invoice fail to sync with a Revenue GL Account error?](faq/why-does-my-invoice-fail-to-sync-with-a-revenue-gl-account-error.md) — The Account Code on your Billing Type must be the record ID of the Accounting Seed Revenue GL Account, not the GL account number or name.
