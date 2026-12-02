---
title: "Generate Invoice - Quick Start Guide"
type: "Quick Start Guide"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KdpKAE"
keywords: "create my first invoice, review the invoice workspace, generate an invoice pdf, track invoice status, project based vs account based invoice, preview pdf, include or exclude lines, write off a line, set the billing period, batch one invoice per project, send the invoice"
---

# Generate Invoice - Quick Start Guide

> Get started with Generate Invoice in Klient PSA. Learn to create invoices, review line items in the Workspace, generate PDFs, and track invoice status.

*Quick Start Guide · [Generate Invoice](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KdpKAE)*

---

Quick Start Guide

# Generate Invoice

Generate Invoice lets you create invoices from billable time, expenses, and fixed fees on your projects. In this guide, you'll learn how to generate your first invoice, review line items, create a PDF, and track invoice status.

### In This Guide

- [1. Generate Your First Invoice](#generate-first-invoice)
- [2. Review Invoice in the Workspace](#review-workspace)
- [3. Generate and Send the Invoice PDF](#generate-send-pdf)
- [4. Track Invoice Status](#track-status)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Generate Your First Invoice

### Create an Invoice

1. Click the **App Launcher** (grid icon) and search for **Generate Invoice**.
2. Click the **Generate Invoice** tab to open the invoice generation page.
3. Choose your invoice scope:

  - **Project-Based** — Select a specific project to invoice billable entries from that project only.
  - **Account-Based** — Select an account to invoice billable entries across all projects under that account.

4. Set the **Start Date** and **End Date** to define the billing period.
5. Select a **Search For** filter to narrow results (e.g., Time and Materials, Fixed Fee).
6. In the results, select the **Organization** for each row — this is the entity that will own the generated invoice.
7. Click **Generate** to create the invoice.

**Tip:** When you select a single project, one invoice is created. When you select an account, Klient can generate invoices in batch — one per project under that account.

#### Narrow the list before you search

If your company works across several regions, practices, or legal entities, use the **Region**, **Practice**, and **Organization (optional)** filters on the search bar to return only the projects you are responsible for. Projects with no value set for a filter you are using are left out.

Note that there are two Organization controls on this page, and they do different things:

- **Organization on the search bar** — decides *which projects appear* in the results.
- **Organization in each result row** — decides *which entity owns the invoice* that gets created. This is the one step 6 above refers to.

Pick a single organization in the search bar filter and the row-level Organization column is filled in for you automatically. The search bar filter is hidden if your company has only one organization.

![Generate Invoice page with project lookup, start date, end date, Search For filter, and organization fields](https://klient.com/wp-content/uploads/2026/07/generate-invoice-r1-invoice-tab-filters-scaled.png)

## 2. Review Invoice in the Workspace

### Review Line Items

1. After generating, click the invoice record to open the **Invoice Workspace**.
2. Review the accordion sections to see what is included on the invoice:

  - **Invoice Line Items** — Time entries pulled from approved timesheets.
  - **Expense Items** — Billable expenses linked to the project.
  - **Fixed Fee Items** — Milestone or fixed-fee billing entries.
  - **Additional Line Items** — Any manually added charges or adjustments.

3. Use the **Include** / **Un-Include** action on individual lines to control what appears on the invoice. Un-included lines are removed from the invoice total but remain available for future invoices.
4. Use the **Write-Off** action to permanently mark a line as non-billable. Written-off amounts update the source records and cannot be invoiced later.
5. Review the amounts summary at the top of the Workspace, which shows the **Subtotal**, **Hours Amount**, **Expense Amount**, and **Fixed Fee Amount**.

## 3. Generate and Send the Invoice PDF

### Create and Deliver the PDF

1. From the invoice record, click **Preview PDF**.
2. The PDF opens in a new browser window, rendered using the language and formatting saved on the Invoice (via the Language field and Organization/Project settings).
3. Click the Download icon to download the PDF.
4. To send the invoice, click **Send Email icon** and compose the email to your client. The PDF is automatically attached.

## 4. Track Invoice Status

### Update and Monitor Invoice Progress

1. Update the invoice **Status** field as it moves through your billing workflow:

  - **Draft** — The invoice is being prepared and can still be edited.
  - **Approved** — The invoice has been reviewed and approved for sending.
  - **Sent** — The invoice has been delivered to the client.
  - **Paid** — Payment has been received and the invoice is closed.

2. Once timesheets have been invoiced, they are protected from changes. This ensures that billed amounts remain accurate and consistent.

## 5. Troubleshooting

### Common Issues

#### Issue: No billable entries appear when generating

**Cause:** The date range may not cover the period when time or expenses were logged, or the entries may not be in an approved status.

**Solution:**

1. Verify the **Start Date** and **End Date** cover the correct billing period.
2. Confirm that timesheets are submitted and approved before generating.
3. Check that the **Search For** filter matches the entries you expect.

#### Issue: Invoice total seems incorrect

**Cause:** Some line items may have been un-included or written off.

**Solution:**

1. Open the **Invoice Workspace** and review each accordion section.
2. Check for any lines marked as un-included or written off.
3. Re-include lines if they should be part of the invoice total.
