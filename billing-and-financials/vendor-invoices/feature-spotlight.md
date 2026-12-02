---
title: "Vendor Invoices - Feature Spotlight"
type: "Feature Spotlight"
feature: "Vendor Invoices"
category: "Billing & Financials"
published: "2026-07-17"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AjLdKAK"
keywords: "vendor invoice, vendor bill, subcontractor billing, accounts payable PSA, vendor payment tracking, Salesforce vendor management, project cost tracking"
---

# Vendor Invoices - Feature Spotlight

> Learn how Vendor Invoices tracks and manages subcontractor costs in Klient PSA. Covers generating bills from approved timesheets and expenses, invoice lifecycle management from Draft to Paid, and sync with Sage Intacct, 

*Feature Spotlight · [Vendor Invoices](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AjLdKAK)*

---

Klient Feature Spotlight

# Vendor Invoices: Track and manage subcontractor costs directly in Salesforce

Generate, track, and manage invoices for subcontractors and vendors from approved timesheets and expenses — all within Salesforce.

Published on July 17, 2026

Vendor Invoices is a subcontractor cost management feature in Klient PSA designed for professional services firms and consulting organizations that need to track and pay external vendors for project work — directly within Salesforce.

When your projects rely on subcontractors and external consultants, managing what you owe them is just as important as billing your own clients. Klient PSA closes that gap by letting you generate vendor bills directly from the same approved timesheets and expenses your team already submits — no separate accounts payable system required.

Finance teams, project managers, and operations leads at professional services organizations use Vendor Invoices to consolidate subcontractor billing inside the same Salesforce environment they use for project delivery and client invoicing.

## How Vendor Invoices Works in Klient PSA

Vendor Invoices follows a structured workflow that connects your vendor setup, your project resources, and your timesheet data into a single billing process. Every step happens inside Salesforce, so your project costs stay linked to the work that generated them.

### Org Setup

Start by marking an Organization record as a Vendor. Only organizations with that flag appear in the Generate Vendor Bill interface, which keeps the vendor selection list clean and prevents accidental billing to non-vendor organizations.

### Resource Linking

For each subcontractor who logs time on your projects, open their Project Resource record and set the Vendor field to the appropriate vendor Organization. Also check the External Resource checkbox — this is required for time entries to appear when you generate a vendor bill. Expense lines from that resource appear automatically regardless of the External Resource setting.

### Generate a Vendor Bill

When you are ready to bill a vendor, open the Generate Vendor Bill screen from the App Launcher. Use the filters to narrow down which charges to include, then create the invoice in one step:

1. **Select a type** — choose Time, Expense, or Time and Expense to control which cost categories appear.
2. **Set an approval status filter** — restrict the run to Approved timesheets and expenses only, or include unapproved entries.
3. **Choose vendors** — use the multi-select dropdown to include one or more vendor organizations in the same run.
4. **Set a date range** — filter by period start and end dates to capture the right billing window.
5. **Generate** — Klient PSA creates Vendor Invoice records for each vendor, populated with the matching line items.

### Manage the Invoice

Each generated Vendor Invoice opens as a record in Salesforce. Review the related Vendor Line Items (labour), Vendor Expense Items (reimbursable expenses), and Vendor Additional Items (custom charges) in the related lists. Use the Include checkbox on individual line items to include or exclude specific entries from the invoice total. Add Service Notes or Expense Notes as needed, and configure formatting options for the PDF output.

### Advance Through the Lifecycle

Move the invoice through its status workflow as payment is processed: Draft while you are reviewing, Posted once the invoice is confirmed and sent to your accounting system, and Paid when the vendor has been paid. Klient PSA marks the underlying Timesheet Split and Expense Line records as vendor-paid automatically, so the same entries do not appear in your next invoice run.

## What Costs Can You Track with Vendor Invoices?

Vendor Invoices in Klient PSA support three distinct cost categories, each managed in its own related list on the invoice record.

### Labour Time

Vendor Line Items represent individual timesheet entries logged by resources linked to a vendor Organization. Each line item carries the resource name, date, hours worked, cost rate, and the calculated cost amount. You can review timesheet notes directly on each line and control which entries are included in the invoice total using the Include checkbox.

### Reimbursable Expenses

Vendor Expense Items pull in expense lines submitted by vendor resources on your projects. Each item records the expense date, amount, and whether it is billable or reimbursable. Expense receipt images can optionally be included in the generated PDF, giving your vendors clear documentation of what is covered.

### Custom Additional Items

Vendor Additional Items let you add charges to an invoice that are not tied to a timesheet or expense record — for example, a flat fee, a material cost, or a pass-through charge. Each item supports a description, quantity, amount, markup percentage, discount percentage, and tax type, so you can represent any vendor cost structure without workarounds.

## Automate Vendor Invoice Sync with Your Accounting System

Klient PSA connects Vendor Invoices to your accounting platform so that approved vendor bills flow through to your accounts payable ledger without manual re-entry. Three integrations are supported.

### Sage Intacct

When the Intacct integration is configured, Klient PSA can sync Vendor Invoices to Sage Intacct as bills. The integration requires the vendor Organization to have an Intacct Vendor ID on file, and Sync Vendors must be enabled in Custom Settings. The sync result is written back to the invoice record, and each synced invoice carries its Intacct Bill ID for reference.

### Xero

The Xero integration posts Vendor Invoices to Xero and stores the Xero Reference ID on the invoice record. Account Code Mapping records on individual line items let you control which Xero account each labour or expense line posts to.

### QuickBooks

The QuickBooks integration supports automatic import of vendor bills from QuickBooks into Klient PSA. Each Project Resource linked to a vendor can carry a QuickBooks Vendor ID to ensure the mapping resolves correctly.

## How Finance Teams Manage Vendor Costs Today vs. with Klient PSA

#### The Traditional Workflow

1. Subcontractors submit timesheets or invoices by email or spreadsheet.
2. Finance manually cross-references hours against project records.
3. A bill is created in a separate accounts payable system with no project linkage.
4. Expenses are tracked in a different tool or reconciled from receipts.
5. Payment status is managed in the AP system with no visibility in the project record.

#### With Vendor Invoices in Klient PSA

1. Approved timesheets and expenses from vendor resources are available immediately in Generate Vendor Bill.
2. Select vendors and a date range, and Klient PSA assembles the invoice with all matching charges.
3. The invoice moves through Draft, Posted, and Paid status in Salesforce, with automatic sync to your accounting system.

## Key Benefits of Vendor Invoices in Klient PSA

#### Generate bills from approved timesheets and expenses in one step

The Generate Vendor Bill interface pulls all approved charges for selected vendors and a chosen date range into a ready-to-review invoice. There is no manual data assembly and no risk of missing entries that were already submitted and approved.

#### Track labour, expenses, and custom charges in a single invoice

Vendor Line Items, Vendor Expense Items, and Vendor Additional Items give you three structured line item types on every invoice. Labour hours, reimbursable costs, and ad hoc fees all appear in one record with individual tax handling and Include controls.

#### Manage invoice lifecycle from Draft to Posted to Paid

The three-stage status workflow keeps finance teams and project managers aligned on where each vendor bill stands. Paid invoices automatically flag the underlying timesheet and expense records so they cannot be double-billed on the next run.

#### Sync automatically to Sage Intacct, Xero, or QuickBooks

Native integrations with three major accounting platforms mean your vendor bills reach your AP ledger without re-keying. Reference IDs stored on each invoice create a traceable link between your Salesforce project data and your accounting records.

![Vendor Invoice record in Klient PSA displaying vendor name, invoice date, status workflow, and totals including labour, expense, and invoice subtotal](https://klient.com/wp-content/uploads/2026/07/vendor-invoices-invoice-record.png) ![Klient PSA Generate Vendor Invoicing screen with Start Date and End Date, a Search For type filter, Approval Status, and a vendor multi-select, listing matching vendors with time and expense totals](https://klient.com/wp-content/uploads/2026/07/vendor-invoices-generate-vendor-invoicing-scaled.png)

### Prerequisites at a Glance

- Organization marked as Vendor
- Project Resource linked to vendor Organization
- External Resource checkbox checked on Project Resource
- Timesheets in Approved status

### Supported Integrations

- Sage Intacct
- Xero
- QuickBooks (import only)

Vendor Invoices Feature Spotlight — Klient PSA
