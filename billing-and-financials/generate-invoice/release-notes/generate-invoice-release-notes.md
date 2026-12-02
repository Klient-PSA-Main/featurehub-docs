---
title: "Generate Invoice - Release Notes"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-10-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KcDKAU"
keywords: "invoice generation overview, create invoice from project or account, invoice workspace line items, branded invoice pdf, accounting integration sync, batch invoice async mode, invoice numbering prefix, multi currency tax invoice"
---

# Generate Invoice - Release Notes

> Release notes for the Generate Invoice feature in Klient PSA. Covers project and account-based invoicing, Invoice Workspace, PDF generation, multi-currency support, and accounting integrations.

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KcDKAU)*

---

Billing & Financials Baseline Release

# Generate Invoice

End-to-end invoice generation for professional services — from time and expense capture through branded PDF delivery and accounting sync.

#### What's New

Generate Invoice provides a complete invoicing workflow within Klient PSA. Create invoices from projects or accounts, review and adjust line items in the Invoice Workspace, generate branded multi-lingual PDFs, and push finalized invoices to your accounting system — all without leaving Salesforce.

51

Sub-Features

7

Workflow Sections

4

Accounting Integrations

## Generate Invoice: Complete Invoicing for Professional Services

### Generate Invoice: Project and Account-Based Invoice Creation

**Description:** Generate Invoice streamlines the full billing cycle in Klient PSA. Start from a project or account, define date ranges and billing type filters, review line items in a dedicated workspace, apply taxes, discounts, and prepayments, then produce branded PDFs for client delivery. Batch generation, multi-currency support, and direct accounting integrations round out the feature set.

![Screenshot of Generate Invoice tab in Klient PSA with project and account selection, date range, and billing type filter](https://klient.com/wp-content/uploads/2026/07/generate-invoice-r1-invoice-tab-filters-scaled.png)

#### Key Capabilities

#### Flexible Invoice Generation

Generate invoices from projects or accounts with configurable date ranges, billing types, and approval filters. Supports single and batch generation with async processing for large volumes.

#### Invoice Workspace

Review and manage invoice line items — time entries, expenses, fixed fees, and additional items — with include/un-include and write-off controls before finalizing.

#### PDF Generation & Distribution

Generate branded, multi-lingual invoice PDFs. Save to the record, email directly to clients, or batch-generate across multiple invoices in a single operation.

#### Multi-Currency & Tax Support

Full multi-currency invoicing with dual tax calculation, discounts, prepayment and retainer application, and configurable payment terms.

#### Access

App Launcher → Generate Invoice tab, or from any Krow__Project__c or Account record via the Generate Invoice action

#### 🚨 Upgrade Considerations 🚨

- **Async Mode:** A new asynchronous generation mode is available for batch invoicing. Review the Admin Guide to decide whether to enable it for your org — it is recommended for orgs generating more than 50 invoices at a time.
- **Invoice Numbering:** Invoice auto-numbering now supports configurable prefixes and sequences. Existing orgs retain their current numbering scheme, but administrators should review Krow__Invoice_Numbering__c settings to confirm alignment with any custom numbering logic already in place.
- **Prevent Deletion Setting:** A new Krow__Prevent_Invoice_Deletion__c option is available. When enabled, finalized invoices cannot be deleted. Review this setting before go-live to align with your audit requirements.

## Features by Category

### Invoice Creation

| Feature | Description |
| --- | --- |
| **Generate Invoice Tab** | Dedicated tab in the App Launcher for initiating invoice generation across projects or accounts. |
| **Project-Based Generation** | Generate invoices scoped to a single Krow__Project__c with date range and billing type filters. |
| **Account-Based Generation** | Generate invoices at the Account level, pulling billable items from all associated projects. |
| **Billing Type Filter** | Filter billable items by billing method (for example Time & Expense, Fixed Fee, Retainer) during generation. |
| **Batch Generation** | Generate multiple invoices across projects or accounts in a single operation. |
| **GenerateInvoiceAPI** | Apex API for programmatic invoice generation from custom code or integrations. |
| **Async Mode** | Process large invoice batches asynchronously to avoid governor limits and improve performance. |
| **Email Notifications** | Automatic email notifications when batch invoice generation completes. |
| **Default Value Inheritance** | Invoices take default values from the Project, Account and Organization (tax rates from the Organization only). |

### Invoice Workspace

| Feature | Description |
| --- | --- |
| **Workspace Component** | Dedicated Lightning component for reviewing and managing invoice content before finalization. |
| **Time Entry Line Items** | Accordion section displaying all billable time entries with hours, rates, and amounts. |
| **Expense Line Items** | Accordion section for reviewing billable expenses attached to the invoice. |
| **Fixed Fee Line Items** | Accordion section for fixed fee milestones and deliverables included in the invoice. |
| **Additional Items** | Accordion section for manually added line items not tied to time or expense records. |
| **Include / Un-include** | Toggle individual line items in or out of the invoice without deleting them. |
| **Write-Off** | Write off specific line items to remove them from the invoice total while preserving the record. |
| **Amounts Summary** | Real-time summary of subtotal, taxes, discounts, and invoice total as line items are adjusted. |

### What Gets Invoiced

| Feature | Description |
| --- | --- |
| **Time & Materials** | Approved time entries billed at the applicable rate for the resource and project. |
| **Fixed Fee** | Fixed-price billing from completed milestones and from scheduled Project Billing Lines, such as monthly amounts. |
| **Retainer** | Retainer drawdown billing that applies pre-paid balances to billable work. |
| **Expenses** | Approved expense entries marked as billable, pulled into the invoice automatically. |
| **Status Workflow** | Invoice status progression from Draft through Approved, Sent, and Paid. |
| **Invoice Numbering** | Configurable auto-numbering with support for custom prefixes and sequential numbering. |

### Invoice Financial Details

| Feature | Description |
| --- | --- |
| **Tax Calculation** | Dual tax support with configurable tax rates applied at the invoice or line-item level. |
| **Discount** | Apply percentage or fixed-amount discounts to invoices before finalization. |
| **Prepayment / Retainer Application** | Apply existing prepayments or retainer balances to reduce the invoice amount due. |
| **Payment Schedule** | Define payment terms and due dates for invoice payment tracking. |
| **PO Number** | Associate a purchase order number with the invoice for client reference. |
| **Multi-Currency** | Full multi-currency invoicing with automatic conversion based on project or account currency. |

### Invoice PDF

| Feature | Description |
| --- | --- |
| **Single PDF Generation** | Generate a branded PDF for an individual invoice from the invoice record. |
| **Batch PDF Generation** | Generate PDFs for multiple invoices at once from a list view or batch process. |
| **PDF API** | Apex API for programmatic PDF generation in custom workflows and integrations. |
| **Save to Record** | Automatically attach the generated PDF as a file on the Krow__Invoice__c record. |
| **PDF Customization** | Customize invoice PDF layout, branding, and content using configurable templates. |
| **Email Invoice** | Email the invoice PDF directly to the client contact from within Klient PSA. |
| **Print** | Print-ready PDF output formatted for standard paper sizes. |
| **Multi-Lingual Support** | Generate invoice PDFs in the client's preferred language for international billing. |

### Accounting Integrations

| Feature | Description |
| --- | --- |
| **QuickBooks** | Sync finalized invoices to QuickBooks Online for accounting and payment tracking. |
| **Xero** | Push invoices to Xero with mapped accounts and tax codes. |
| **Sage Intacct** | Export invoices to Sage Intacct for enterprise accounting workflows. |
| **Accounting Seed** | Integration with Accounting Seed for native Salesforce accounting. |

### Configuration

| Feature | Description |
| --- | --- |
| **Invoice Numbering Setup** | Configure auto-numbering prefixes, starting numbers, and sequence rules. |
| **Permissions** | Permission sets and profiles controlling who can generate, edit, and approve invoices. |
| **Color Mapping Tab** | Configure color coding for invoice statuses in list views and reports. |
| **Async Mode Configuration** | Enable or disable asynchronous invoice generation for batch operations. |
| **Prevent Deletion** | Setting to prevent deletion of finalized invoices for audit compliance. |
| **Field Sets** | Configurable field sets to control which fields appear on the invoice layout and PDF. |

## Documentation

The following documentation is available for Generate Invoice:

- **Quick Start Guide** — Get started with invoice generation in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation of all invoicing capabilities
- **Admin Guide** — Setup, permissions, numbering configuration, and troubleshooting
