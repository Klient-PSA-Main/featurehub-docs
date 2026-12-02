---
title: "💡 Generate Invoice - PDF Expense Receipts on the Invoice PDF - Release Notes - 51.12"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BN1JKAW"
keywords: "expense receipts on invoice, PDF receipt, receipt attachment, multi-page receipt, include expense receipts, invoice pdf receipts, backfill pdf expense receipts, expense receipt images"
---

# 💡 Generate Invoice - PDF Expense Receipts on the Invoice PDF - Release Notes - 51.12

> Before, only image receipts appeared on the invoice PDF. Now receipts saved as PDF files appear too, page by page, so your customer sees the whole receipt without a separate document tool.

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BN1JKAW)*

---

Release 51.12 — Update

# Generate Invoice: PDF Expense Receipts on the Invoice PDF

Before, only image receipts appeared on the invoice PDF. Now receipts saved as PDF files appear too, page by page, so your customer sees the whole receipt without a separate document tool.

- Each page of a PDF receipt appears in order, with clean page breaks, so multi-page receipts appear in full.
- The original PDF stays attached to the expense line.

As before, receipts appear only on invoices with **Include Expense Receipts** turned on.

![Two consecutive pages of a Klient PSA invoice PDF, each carrying one page of a two-page hotel folio that was attached to an expense line as a PDF and rendered inline as a page image: page 1 shows the guest folio summary totalling USD 728.40 and is labelled 'Page 1 of 2 - itemised breakdown overleaf', page 2 shows the itemised breakdown with the same USD 728.40 total.](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000018RyPa&d=%2Fa%2FN300000PxioD%2Fu0MSWdb0ybRClYfYxOWNTGvg9ntGLpiq4Fs6tceHuRg&asPdf=false)

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** to show PDF receipts attached before this release, convert them with the **Expense Receipt Backfill** component, which covers un-invoiced expense lines, and tick **Also include already-invoiced expense lines (last 12 months)** to include recently invoiced ones.

*Learn more: [Generate Invoice Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU)*

*Release 51.12 — October 7, 2026*
