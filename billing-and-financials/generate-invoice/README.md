# Generate Invoice

**Category:** Billing & Financials · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Generate%20Invoice)

> Klient PSA Generate Invoice streamlines project billing with flexible invoice generation, an interactive workspace, branded PDF output, and multi-currency support.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 16 |
| [FAQ](#faq) | 13 |

## Feature Spotlight

- [Generate Invoice - Feature Spotlight](feature-spotlight.md) — Klient PSA Generate Invoice streamlines project billing with flexible invoice generation, an interactive workspace, branded PDF output, and multi-currency suppo

## Quick Start Guide

- [Generate Invoice - Quick Start Guide](quick-start.md) — Get started with Generate Invoice in Klient PSA. Learn to create invoices, review line items in the Workspace, generate PDFs, and track invoice status.

## Feature Reference

- [Generate Invoice - Feature Reference](feature-reference.md) — Comprehensive reference for Generate Invoice in Klient PSA. Covers invoice creation, workspace, billing methods, financial details, PDF generation, and accounti

## Admin Guide

- [Generate Invoice - Admin Guide](admin-guide.md) — Admin setup guide for Generate Invoice in Klient PSA. Covers permissions, invoice numbering, payment terms, field sets, organization defaults, async mode, PDF c

## Release Notes

- [💡 Generate Invoice - Per-Line Invoice Tax - Release Notes - 51.15](release-notes/generate-invoice-per-line-invoice-tax-release-notes-51-15.md) — Invoice tax is now calculated and rounded on each line, so Klient totals match QuickBooks and Xero to the cent, and you can exempt a line, a customer or an expe
- [Generate Invoice - Retainer Project Prepayments Fix - Release Notes - 51.14](release-notes/generate-invoice-retainer-project-prepayments-fix-release-notes-51-14.md) — Before, a Retainer project's prepayment showed on Generate Invoice when you searched for Prepayment, but the invoice came out empty. Now it's added to the invoi
- [Generate Invoice - Invoice PDF Additional Item Column Alignment Fix - Release Notes - 51.14](release-notes/generate-invoice-invoice-pdf-additional-item-column-alignment-fix-rele.md) — Before, on the invoice PDF and preview, an Invoice Additional Item with a Quantity between 0 and 1 printed an extra cell, so its Amount, Tax and Total shifted o
- [Generate Invoice - Invoice Date on the Generate Invoice Page and API - Release Notes - 51.14](release-notes/generate-invoice-invoice-date-on-the-generate-invoice-page-and-api-rel.md) — You can now choose the Invoice Date when you generate invoices, so month-end and backdated invoices carry the right date and a Due Date that follows from it. Be
- [💡 Generate Invoice - PDF Expense Receipts on the Invoice PDF - Release Notes - 51.12](release-notes/generate-invoice-pdf-expense-receipts-on-the-invoice-pdf-release-notes.md) — Before, only image receipts appeared on the invoice PDF. Now receipts saved as PDF files appear too, page by page, so your customer sees the whole receipt witho
- [💡 Generate Invoice - Organization Filter on the Search Bar - Release Notes - 51.12](release-notes/generate-invoice-organization-filter-on-the-search-bar-release-notes-5.md) — Before, the Generate Invoice search bar filtered only by Region and Practice, so every legal entity worked from one mixed batch. Now you can also filter by Orga
- [Generate Invoice - Invoice Lock Rule Status Change Fix - Release Notes - 51.12](release-notes/generate-invoice-invoice-lock-rule-status-change-fix-release-notes-51.md) — Before, if your org locks invoices with its own validation rule once they leave Draft, changing an invoice's status was rejected by that rule. Now the status ch
- [Generate Invoice - Empty Large Invoices Fix - Release Notes - 51.12](release-notes/generate-invoice-empty-large-invoices-fix-release-notes-51-12.md) — Before, in orgs where the Klient Survey Scheduler job is active, an invoice with more than 200 line items could be created completely empty, with no error. Now 
- [Generate Invoice - Double-Billing Fix - Release Notes - 51.12](release-notes/generate-invoice-double-billing-fix-release-notes-51-12.md) — Invoice generation no longer bills the same hours twice: if any time entry can't be confirmed, that invoice gets no lines and is flagged Error.
- [Generate Invoice - Skip Time Entry Invoice Lines - Release Notes - 51.11](release-notes/generate-invoice-skip-time-entry-invoice-lines-release-notes-51-11.md) — A new Billing Type option lets you stop invoice generation from adding the information-only time entry lines to invoices on Fixed Fee and other non-Time & Expen
- [Generate Invoice - Project Currency on Multi-Currency Invoices Fix - Release Notes - 51.11](release-notes/generate-invoice-project-currency-on-multi-currency-invoices-fix-relea.md) — Invoices for projects in a different currency are now created in the project currency instead of the organization base currency in multi-currency orgs.
- [Generate Invoice - Auto-Selected Organization for Single-Organization Companies - Release Notes - 51.11](release-notes/generate-invoice-auto-selected-organization-for-single-organization-co.md) — When only one organization is available, the Generate Invoice page selects it automatically and disables the Organization picklist so it cannot be changed.
- [Generate Invoice - Invoiced Amount Now Includes Unlinked Invoice Lines - Release Notes - 51.7.1](release-notes/generate-invoice-invoiced-amount-now-includes-unlinked-invoice-lines-r.md) — Invoiced Amount now counts invoice line items not linked to a timesheet split, so project Actual vs Budgeted reflects manual and imported invoices.
- [Generate Invoice - Account/Invoice Formatting Picklist Match Fix - Release Notes - 51.7](release-notes/generate-invoice-account-invoice-formatting-picklist-match-fix-release.md) — Account Formatting and Summarize picklists now match the Invoice picklists, so defaults selected on the Account apply correctly when invoices are generated.
- [Generate Invoice - Release Notes](release-notes/generate-invoice-release-notes.md) — Release notes for the Generate Invoice feature in Klient PSA. Covers project and account-based invoicing, Invoice Workspace, PDF generation, multi-currency supp
- [Generate Invoice - Region and Practice Filters - Release Notes](release-notes/generate-invoice-region-and-practice-filters-release-notes.md) — Region and Practice multi-select filters added to Generate Invoice, enabling finance teams to scope billing by organizational region and business practice.

## FAQ

- [Can I customize the invoice PDF layout and add my company branding in Klient PSA?](faq/can-i-customize-the-invoice-pdf-layout-and-add-my-company-branding-in.md) — How to customize invoice PDF layout, branding, and display options in Klient PSA.
- [Can one project bill both Time & Materials and fixed-fee milestones?](faq/can-one-project-bill-both-time-and-materials-and-fixed-fee-milestones.md) — Yes. Use a Time & Expense project, bill each fixed-fee part as a milestone with a Milestone Payment, and untick Billable on the tasks the fixed fee covers.
- [How do I automate invoice generation using Salesforce Flows in Klient PSA?](faq/how-do-i-automate-invoice-generation-using-salesforce-flows-in-klient.md) — How to use the GenerateInvoiceAPI invocable action to automate invoicing with Salesforce Flows.
- [How do I bill a Fixed Fee project in monthly amounts?](faq/how-do-i-bill-a-fixed-fee-project-in-monthly-amounts.md) — Add a Project Billing on the project and one Project Billing Line (Krow__Project_Billing_Line__c) per month under it, each with a Date in that month and the Amo
- [How do I generate invoices for multiple projects or accounts at once in Klient PSA?](faq/how-do-i-generate-invoices-for-multiple-projects-or-accounts-at-once-i.md) — How to use batch invoice generation for multiple projects or accounts in Klient PSA.
- [How do I split one project's billing lines onto two invoices in the same month?](faq/how-do-i-split-one-project-s-billing-lines-onto-two-invoices-in-the-sa.md) — Generate Invoice creates one invoice per project per run. Separate the lines by date range, or Un-Include them and run Generate Invoice again for a second invoi
- [How does Klient PSA handle multi-currency invoicing?](faq/how-does-klient-psa-handle-multi-currency-invoicing.md) — How multi-currency invoicing works in Klient PSA.
- [If we don’t use Project Type and Billing Type on Klient Project, what issues will we run into?](faq/if-we-don-t-use-project-type-and-billing-type-on-klient-project-what-i.md) — Without a Billing Type (Krow__Billing_Type__c), Klient PSA bills the project as Time & Expense; without a Project Type (Krow__Project_Type__c), billing is unaff
- [What happens to the team's time when I invoice a Fixed Fee project or milestone?](faq/what-happens-to-the-team-s-time-when-i-invoice-a-fixed-fee-project-or.md) — The fixed amount is billed. Approved billable time is listed on the invoice for reference only and does not add to the total, unless the Billing Type turns thos
- [What happens to timesheet entries after they are included on an invoice?](faq/what-happens-to-timesheet-entries-after-they-are-included-on-an-invoic.md) — Explains what happens to timesheets after they are invoiced in Klient PSA.
- [What is the difference between project-based and account-based invoices in Klient PSA?](faq/what-is-the-difference-between-project-based-and-account-based-invoice.md) — Explains the difference between project-based and account-based invoices in Klient PSA.
- [Which field on the Project holds the planned dollar amount the overall project should bill out?](faq/which-field-on-the-project-holds-the-planned-dollar-amount-the-overall.md) — The Expected Revenue (Krow__Expected_Revenue__c) field on the Klient Project holds the planned revenue the project should bill.
- [Why is the Invoiced Amount on my Klient Project showing $0 or an incorrect total?](faq/why-is-the-invoiced-amount-on-my-klient-project-showing-0-or-an-incorr.md) — Troubleshooting guide for incorrect Invoiced Amount on Klient Projects.
