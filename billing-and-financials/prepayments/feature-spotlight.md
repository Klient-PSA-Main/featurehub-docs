---
title: "Prepayments - Feature Spotlight"
type: "Feature Spotlight"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-08-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L3dKAE"
keywords: "Salesforce prepayment management, PSA project prepayment, Salesforce invoice prepayment credit, project billing prepayment, retainer deposit management Salesforce, prepayment balance tracking PSA"
---

# Prepayments - Feature Spotlight

> Klient PSA Prepayments lets you create project prepayments, apply credits to invoices, and track balances in real time within Salesforce.

*Feature Spotlight · [Prepayments](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L3dKAE)*

---

Klient Feature Spotlight

# Prepayments: Collect and Apply Project Prepayments with Confidence

Manage project prepayments in Salesforce with Klient PSA. Create prepayments from projects, apply credits to invoices, track balances, and automate via Flows.

Published on March 11, 2026

Professional services organizations often collect deposits or retainers before project work begins. Without a structured way to record these payments and apply them against future invoices, finance teams rely on spreadsheets and manual adjustments that are difficult to audit and prone to error.

Klient PSA Prepayments provides a native Salesforce object for capturing customer deposits at any point in the project lifecycle, tracking the running balance (Debit – Credit) automatically, and applying that balance to future invoices either manually or via a configurable per-invoice percentage. Applied prepayments are protected from accidental deletion to preserve the audit trail.

Project managers, billing specialists, and finance leaders gain a single source of truth for prepayment balances without leaving Salesforce.

## Collect Prepayments Before Work Begins

Prepayments integrate directly into the project and invoice workflow in Klient PSA. You create a prepayment on the project record, and when it is time to bill, you apply that prepayment as a credit on the invoice. Balance tracking is handled automatically through formula fields.

### Create Prepayments from Projects

From any `Krow__Project__c` record, you can create a new `Krow__Prepayment__c` record using the dedicated action. Specify the prepayment amount as a fixed dollar value or as a percentage of expected revenue. The prepayment is linked to the project and immediately visible on the related list.

### Apply Prepayment Credits to Invoices

When generating or reviewing an invoice, the Apply Prepayment wizard lets you select an available prepayment and specify the credit amount to apply. The wizard validates that the credit does not exceed the remaining prepayment balance and creates the appropriate line entries on the invoice.

### Track Balances in Real Time

Each prepayment record maintains formula-driven fields that calculate the running balance:

1. **Krow__Credit__c** - Records the total amount credited against invoices to date.
2. **Krow__Debit__c** - Records the original prepayment amount received.
3. **Krow__Balance__c** - Displays the remaining prepayment balance available for future invoices.

### Automate with the createPrepaymentAPI Invocable Action

For organizations that need to create prepayments programmatically, Klient PSA exposes the `createPrepaymentAPI` invocable action. This action can be called from Salesforce Flows, enabling automated prepayment creation based on opportunity stage changes, contract signatures, or other business events.

### Delete Protection for Invoiced Prepayments

Once a prepayment has been used on one or more invoices, Klient PSA won't let you delete it. If you try, the system checks whether any invoice line items are drawing from that prepayment, and if they are, it blocks the deletion and shows a warning. This keeps the link between prepayments and the invoices they've funded intact, so your financial history stays accurate and auditable.

## Key Benefits for Finance Teams

#### Cash Flow Visibility

See all prepayment balances across projects in a single Salesforce list view. Finance teams can quickly see how much credit remains to be applied against future invoices.

#### Automated Credit Application

The Apply Prepayment screen lets you select eligible prepayments, calculates the credit to apply, and validates that you can't exceed the remaining balance or invoice subtotal. This eliminates manual arithmetic and prevents over-applying a deposit.

#### Financial Audit Trail

Every prepayment and every credit application is stored as a linked Salesforce record. Applied prepayments are protected from deletion, so auditors and controllers can trace each dollar from initial deposit through final invoice application without gaps in the record.

## How Finance Teams Manage Prepayments

Consider a consulting firm that collects a 20% deposit on every new project before work starts. Here is how the workflow compares.

#### The Traditional Workflow

Without a native prepayment tool:

1. Record the deposit in a spreadsheet or external accounting system.
2. Manually track remaining balance as invoices are sent.
3. Calculate the credit amount for each invoice by hand.
4. Adjust invoice totals manually and hope the math is correct.
5. Reconcile discrepancies at month-end when numbers do not match.

Manual tracking leads to errors, delayed reconciliation, and no centralized audit trail.

#### With Klient PSA Prepayments

Using the built-in prepayment workflow:

1. Create a prepayment directly on the project record with one click.
2. Apply credits to invoices through the guided wizard, which validates balances automatically.
3. Review real-time balance fields on the prepayment record at any time.

Balances stay accurate, credits are validated before application, and every transaction is recorded in Salesforce.

### What Changes

Instead of maintaining a separate spreadsheet for deposit tracking, your team works entirely within Salesforce. Prepayments become first-class records linked to projects and invoices, with formula fields that keep balances current without manual recalculation.

Teams can adopt prepayments gradually. Start by creating prepayments manually on project records, then extend the workflow with Flow automations as your process matures.

With Klient PSA Prepayments, finance teams spend less time reconciling deposits and more time on strategic analysis. The built-in validations and delete protections ensure that your billing data remains consistent and auditable.

### Screenshots

![Salesforce dialog showing the Create Prepayment form with amount and percentage fields on a Project record](https://klient.com/wp-content/uploads/2026/07/prepayments-r1-create-prepayment-fields-scaled.png) ![Salesforce wizard showing the Apply Prepayment screen with credit amount and available balance on an Invoice](https://klient.com/wp-content/uploads/2026/07/prepayments-s2-apply-prepayment-wizard-scaled.png)

Prepayments Feature Spotlight — Klient PSA
