---
title: "Vendor Invoices - Quick Start Guide"
type: "Quick Start Guide"
feature: "Vendor Invoices"
category: "Billing & Financials"
published: "2026-07-17"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AjK1KAK"
keywords: "vendor invoice, vendor bill, subcontractor billing, accounts payable PSA, vendor payment tracking, Salesforce vendor management, project cost tracking"
---

# Vendor Invoices - Quick Start Guide

*Quick Start Guide · [Vendor Invoices](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AjK1KAK)*

---

Quick Start Guide

# Vendor Invoices

Vendor Invoices in Klient PSA let you capture what you owe subcontractors and external resources — pulling directly from their approved timesheets and expenses. This guide walks you through generating a vendor bill, reviewing line items, updating the invoice status, and exporting a PDF.

### In This Guide

- [1. Generate a Vendor Bill](#generate-vendor-bill)
- [2. Review Your Vendor Invoice](#review-invoice)
- [3. Update Invoice Status](#update-status)
- [4. Export as PDF](#export-pdf)
- [Quick Reference](#quick-reference)
- [Troubleshooting](#troubleshooting)

## 1. Generate a Vendor Bill

The **Generate Vendor Bill** screen pulls approved timesheets and expenses for your external resources and groups them into one or more vendor invoices. Each vendor gets their own invoice.

1. Click the **App Launcher** and search for **Generate Vendor Bill**, then click to open it.
2. Set the **Type** field: **Time**, **Expense**, or **Time And Expense**.
3. Set the **Approval Status**: **Approved** (recommended) or **Unapproved**.
4. Use the **Vendors** dropdown to select one or more vendors.
5. Enter the **Period Start Date** and **Period End Date**.
6. Review the matching entries that appear, then click to generate the invoices.

![Klient PSA Generate Vendor Invoicing screen with Start Date and End Date, a Search For type filter, Approval Status, and a vendor multi-select, listing matching vendors with time and expense totals](https://klient.com/wp-content/uploads/2026/07/vendor-invoices-generate-vendor-invoicing-scaled.png)

## 2. Review Your Vendor Invoice

Open the generated Vendor Invoice to review line items. Use the **Include** checkbox to control which entries count toward the invoice total.

1. Open the **Vendor Invoice** record that was created.
2. Check the **Vendor Line Items** related list for time entries (Resource, Hours, Cost Rate, Cost Amount, Include).
3. Check the **Vendor Expense Items** related list for expenses (Amount, Billable, Reimbursable, Include).
4. Check **Include** for every line you want counted in the total.
5. Uncheck **Include** on lines to exclude — excluded lines reappear on the next Generate Vendor Bill run.

![Vendor Invoice record in Klient PSA showing Vendor Line Items related list with resource, hours, cost rate, and Include checkbox](https://klient.com/wp-content/uploads/2026/07/vendor-invoices-vendor-line-items-scaled.png)

## 3. Update Invoice Status

The **Status** field tracks where the invoice is in the payment process.

1. Open the **Vendor Invoice** record.
2. Update the **Status** field: **Draft** (being prepared) → **Posted** (finalized, ready for payment) → **Paid** (payment complete).
3. Save the record.

## 4. Export as PDF

Generate a PDF of any Vendor Invoice at any time using the current formatting settings.

1. Open the **Vendor Invoice** record.
2. Click **Preview PDF** in the record header actions.
3. Download or print the generated PDF from your browser.

To adjust formatting before generating, update the **Summarize**, **Date Format**, **Display Timesheet Notes**, or **Include Expense Receipts** fields on the record first.

## Quick Reference

| Action | How |
| --- | --- |
| Open Generate Vendor Bill | **App Launcher → Generate Vendor Bill** |
| Filter by time only | Set **Type** to **Time** |
| Filter by expenses only | Set **Type** to **Expense** |
| Exclude a line from the total | Uncheck **Include** on the line item |
| Mark invoice ready for payment | Set **Status** to **Posted** |
| Mark invoice as paid | Set **Status** to **Paid** |
| Generate a PDF | Open Vendor Invoice → click **Preview PDF** |

## Troubleshooting

### Timesheets not appearing in Generate Vendor Bill

1. Confirm timesheets are in **Approved** status.
2. Ask your administrator to verify the Project Resource has the **Vendor** field populated.
3. Ask your administrator to confirm the **External Resource** checkbox is checked on the Project Resource.

### Same entries reappear on the next invoice run

1. Open the Vendor Invoice and check **Include** on every line that has been billed.
2. Only lines with **Include** checked are marked as invoiced and excluded from future runs.
