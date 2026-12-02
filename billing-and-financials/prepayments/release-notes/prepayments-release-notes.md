---
title: "Prepayments - Release Notes"
type: "Release Notes"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L0PKAU"
keywords: "prepayment feature overview, upfront payment project, create prepayment from project record, apply prepayment credit invoice, prepayment balance tracking, prepayment permission set, createprepaymentapi flow, apply prepayment button setup"
---

# Prepayments - Release Notes

> Release notes for the Prepayments feature in Klient PSA. Create project prepayments, apply credits to invoices, track balances, and automate via Flows.

*Release Notes · [Prepayments](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L0PKAU)*

---

Billing & Financials Baseline Release

# Prepayments

Create and manage project prepayments, apply credits to invoices, and track balances in real time.

#### What's New

The Prepayments feature lets project managers and billing teams collect upfront payments against expected project revenue. Prepayments are created directly from Project records, tracked with real-time balance calculations, and applied as credits to invoices through a guided wizard. The feature also includes an invocable action for Salesforce Flow automation.

28

Sub-features

6

Feature Areas

1

Flow Action

## Prepayments: Upfront Payments Against Project Revenue

### Prepayments: Create, Track, and Apply Project Prepayments

**Description:** Prepayments enables billing teams to collect upfront payments based on a percentage or dollar amount of expected project revenue. Once created, prepayment records track Credit, Debit, and Balance amounts through formula-driven fields. Credits can be applied to invoices via a two-step wizard that automatically generates negative line items and updates balances. For teams requiring automation, the `createPrepaymentAPI` invocable action supports prepayment creation from Salesforce Flows.

![Screenshot of Create Prepayment dialog in Klient PSA showing Expected Revenue, Prepayment %, Prepayment $, and % Applied to Each Invoice fields](https://klient.com/wp-content/uploads/2026/07/prepayments-r1-create-prepayment-fields-scaled.png)

#### Key Capabilities

#### Project-Based Prepayment Creation

Create prepayments directly from Project records using a percentage or dollar amount of expected revenue. Auto-generates Project Billing records for seamless billing integration.

#### Invoice Credit Application

Apply prepayment credits to invoices through a guided two-step wizard. Automatically creates negative credit line items and updates remaining balances.

#### Real-Time Balance Tracking

Monitor prepayment Credit, Debit, and Balance amounts with formula-driven calculations. Related lists show full debit and credit history across invoices.

#### Flow-Ready Automation

Create prepayments programmatically via the `createPrepaymentAPI` invocable action for Salesforce Flows, enabling scheduled or event-driven prepayment workflows.

#### Access

Project record → Create Prepayment button (creation) | Invoice record → Apply Prepayment button (application)

#### 🚨 Upgrade Considerations 🚨

- Upgrading users may need to add the **Apply Prepayment** button to the Invoice (`Krow__Invoice__c`) page layout.
- Upgrading users may need to add the prepayment-related component or related list to the Project (`Krow__Project__c`) page layout.
- Review and assign the Prepayments permission set to users who need access to create and apply prepayments.

## Features by Category

### Creating a Prepayment

| Feature | Description |
| --- | --- |
| **Create Prepayment Action** | Launch the Create Prepayment wizard from the Project record to generate a new `Krow__Prepayment__c` record. |
| **Expected Revenue** | Automatically pulls the project's expected revenue to serve as the basis for prepayment calculations. |
| **Prepayment Percentage** | Specify a percentage of expected revenue to calculate the prepayment amount. |
| **Prepayment Dollar Amount** | Enter a fixed dollar amount for the prepayment instead of using a percentage. |
| **Invoice Percentage** | Define what percentage of the prepayment should be applied to each invoice. |
| **Multi-Currency Support** | Prepayments respect the project's currency when multi-currency is enabled in the org. |
| **Auto-Naming** | Prepayment records are automatically named based on configurable naming conventions. |
| **Billing Line Auto-Creation** | Creating a prepayment automatically generates the corresponding Project Billing (`Krow__Project_Billing__c`) record. |

### Prepayment Record & Tracking

| Feature | Description |
| --- | --- |
| **Record Layout** | Dedicated `Krow__Prepayment__c` record page displaying all prepayment details, amounts, and status. |
| **Credit, Debit & Balance** | Formula-driven fields track the total credited amount, debits applied to invoices, and remaining balance. |
| **Date Tracking** | Captures creation and modification dates for audit and reporting purposes. |
| **Related Lists** | View full debit and credit transaction history across all invoices linked to the prepayment. |
| **Update Balance** | Recalculate and refresh prepayment balance amounts to reflect the latest invoice applications. |

### Applying to Invoice

| Feature | Description |
| --- | --- |
| **Apply Prepayment Action** | Launch the Apply Prepayment wizard from the Invoice record to apply available prepayment credits. |
| **Select Prepayment** | Step one of the wizard presents available prepayments for the project with their current balances. |
| **Amount Entry** | Enter the specific amount to apply from the selected prepayment to the current invoice. |
| **Remaining Amount Calculation** | The wizard displays the remaining prepayment balance after the proposed application in real time. |
| **Credit Line Item Creation** | Automatically creates a negative line item on the invoice representing the prepayment credit. |
| **Balance Auto-Update** | The prepayment's Debit and Balance fields are automatically updated after applying credits to an invoice. |

### Delete Protection

| Feature | Description |
| --- | --- |
| **Delete Prevention** | Prepayment records with applied debits cannot be deleted to preserve billing integrity. |
| **Error Messages** | Clear error messages inform users why a prepayment cannot be deleted when credits have been applied. |
| **Permission Validation** | Delete operations are validated against user permissions before execution. |

### Automation

| Feature | Description |
| --- | --- |
| **createPrepaymentAPI** | Invocable action for Salesforce Flows that creates prepayments programmatically, enabling scheduled or event-driven automation. |
| **Input Parameters** | Accepts Project ID, prepayment amount or percentage, and invoice percentage as Flow input variables. |
| **Output Parameters** | Returns the created `Krow__Prepayment__c` record ID and status for downstream Flow logic. |

### Configuration

| Feature | Description |
| --- | --- |
| **Permission Sets** | Dedicated permission set controls access to prepayment creation, application, and management. |
| **Invoice Page Layout** | Add the Apply Prepayment button to the Invoice (`Krow__Invoice__c`) page layout. Required for upgrade installations. |
| **Project Page Layout** | Add the prepayment component or related list to the Project (`Krow__Project__c`) page layout. Required for upgrade installations. |

## Documentation

The following documentation is available for Prepayments:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation
- **Admin Guide** — Setup, permissions, and troubleshooting
