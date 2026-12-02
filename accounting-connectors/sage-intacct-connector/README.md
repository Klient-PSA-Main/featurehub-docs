# Sage Intacct Connector

**Category:** Accounting Connectors · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Sage%20Intacct%20Connector)

> Connect Klient PSA with Sage Intacct for automatic bidirectional sync of projects, invoices, expenses, and resources. Native Salesforce integration with flexible configuration.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 3 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [Sage Intacct Connector - Native PSA Accounting Integration for Salesforce](feature-spotlight.md) — Connect Klient PSA with Sage Intacct for automatic bidirectional sync of projects, invoices, expenses, and resources. Native Salesforce integration with flexibl

## Quick Start Guide

- [Sage Intacct Connector - Quick Start Guide](quick-start.md) — Get your Sage Intacct integration running in 5 minutes. This guide walks you through accessing the Integration Hub, entering credentials, enabling sync, and ver

## Feature Reference

- [Sage Intacct Connector - Feature Reference](feature-reference.md) — Comprehensive documentation for all Sage Intacct Connector capabilities. Section 6.2 contains complete object-to-object field mapping reference showing all 12 s

## Admin Guide

- [Sage Intacct Connector - Admin Guide](admin-guide.md) — Setup, configuration, and troubleshooting guide for Salesforce administrators.

## Release Notes

- [Sage Intacct Connector - Posted Expense Reports Fix - Release Notes - 51.9.6](release-notes/sage-intacct-connector-posted-expense-reports-fix-release-notes-51-9-6.md) — Inbound expense sync now imports Sage Intacct expense reports in Posted status, not just Approved - no more empty results from Get Expense From Intacct.
- [Sage Intacct Connector - Inbound Expense Sync - Release Notes - 51.9](release-notes/sage-intacct-connector-inbound-expense-sync-release-notes-51-9.md) — Release 51.9 adds inbound expense sync to the Sage Intacct Connector: pull approved Sage Intacct Expense Reports into Klient as Expense records, on a schedule o
- [Sage Intacct Connector - Release Notes](release-notes/sage-intacct-connector-release-notes.md) — The Sage Intacct Connector enables native, bidirectional synchronization between Klient PSA and Sage Intacct's cloud accounting platform. Sync projects, tasks, 

## FAQ

- [Can I sync custom fields from Klient to Sage Intacct?](faq/can-i-sync-custom-fields-from-klient-to-sage-intacct.md) — Yes, through the Account Code Mapping object.
- [Can I sync invoices as Order Entries instead of AR Invoices in Sage Intacct?](faq/can-i-sync-invoices-as-order-entries-instead-of-ar-invoices-in-sage-in.md) — The connector offers a configurable toggle to sync Klient invoices either as Sage Intacct AR Invoices or as Order Entries.
- [How do I handle multi-currency invoices with the Sage Intacct Connector?](faq/how-do-i-handle-multi-currency-invoices-with-the-sage-intacct-connecto.md) — The connector supports multi-currency invoicing as of October 2025.
- [What can be synced between Klient PSA and Sage Intacct?](faq/what-can-be-synced-between-klient-psa-and-sage-intacct.md) — The connector syncs projects, tasks, resources (employees), project/task assignments, invoices, expenses, vendors, and customers bidirectionally.
- [What happens to existing projects and invoices when I enable the Sage Intacct integration?](faq/what-happens-to-existing-projects-and-invoices-when-i-enable-the-sage.md) — Existing records are NOT automatically synced.
- [What permissions do I need to configure and use the Sage Intacct integration?](faq/what-permissions-do-i-need-to-configure-and-use-the-sage-intacct-integ.md) — Configuration requires System Administrator permissions in both Salesforce and Sage Intacct, plus assignment to the 'Klient Admin' permission set group in Klien
- [Why am I getting 'Entity Slide is disabled for this company' errors when syncing invoices?](faq/why-am-i-getting-entity-slide-is-disabled-for-this-company-errors-when.md) — This error occurs when trying to sync to Order Entry mode without enabling the 'Slide' entity in your Sage Intacct company setup.
