---
title: "Accounting Seed Accounting Integration - Release Notes - Baseline"
type: "Release Notes"
feature: "Accounting Seed Accounting Integration"
category: "Accounting Connectors"
published: "2026-06-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGmfKAG"
keywords: "Accounting Seed integration, Klient PSA Accounting Seed, Salesforce accounting integration, Salesforce-native PSA accounting, project and invoice sync to Accounting Seed"
---

# Accounting Seed Accounting Integration - Release Notes - Baseline

> Klient PSA syncs projects, tasks, and posted invoices directly into Accounting Seed, the Salesforce-native accounting application, with no external connection.

*Release Notes · [Accounting Seed Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGmfKAG)*

---

Release Baseline — New

# Accounting Seed Accounting Integration

Sync projects, tasks, and posted invoices from Klient PSA directly into Accounting Seed, without leaving Salesforce.

#### What's New

Klient PSA connects directly to Accounting Seed, the Salesforce-native accounting application. When you enable the integration and flag a project for syncing, Klient pushes that project, its tasks, and its posted invoices into Accounting Seed as native accounting records. Because both products run in the same Salesforce org, there is no external connection to configure.

### Key Capabilities

- **Automatic project sync** — Flag a project with **Send to Accounting Seed** and Klient creates a matching Accounting Seed project automatically.
- **Task sync alongside projects** — Project tasks are pushed to Accounting Seed as project tasks, keeping your delivery structure mirrored in accounting.
- **Posted invoice sync** — Posting an invoice creates a billing record in Accounting Seed, carrying across billing line items including fixed-fee, additional, and expense items.
- **Native Salesforce, no external connection** — The integration writes directly to Accounting Seed records in the same org, with no separate login or credential to manage.

R1

Pending capture

**Title:** Accounting Seed Message field showing successful sync confirmation

**Alt:** Invoice Accounting Seed Message field confirming successful sync to Accounting Seed

**Filename:** R1.png

**Location:** Invoice record

#### Access

An administrator enables the integration in custom settings, or from the Integrations page by selecting the Accounting Seed tile.

#### 🚨 Upgrade Considerations 🚨

- **Setting: Enable Accounting Seed Integration** — Location: Setup → Custom Settings → AccountingSeed Integration. Default: off. When enabled, projects flagged with Send to Accounting Seed are pushed automatically. Action: enable it only when your org is configured to sync to Accounting Seed.
- **Add Accounting Seed fields to your Project, Task, and Invoice page layouts** — In particular the Accounting Seed Message field on invoices, which is the only place sync results and errors appear.
- **Same-org requirement** — Klient PSA and Accounting Seed must be installed in the same Salesforce org.

*Release Baseline*
