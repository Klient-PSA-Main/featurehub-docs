---
title: "Generate Invoice - Region and Practice Filters - Release Notes"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-08-04"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009iRdKAI"
keywords: "generate invoice, region filter, practice filter, billing, invoicing, Klient PSA, Salesforce"
---

# Generate Invoice - Region and Practice Filters - Release Notes

> Region and Practice multi-select filters added to Generate Invoice, enabling finance teams to scope billing by organizational region and business practice.

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009iRdKAI)*

---

Release 51.5

# Generate Invoice - Region and Practice Filters

Filter invoiceable projects by Region and Practice to streamline billing workflows for multi-region organizations.

#### What's New

The Generate Invoice interface now includes Region and Practice multi-select filter dropdowns, enabling finance teams to scope invoice generation to specific organizational regions and business practices. These optional filters work across all billing methods — including Time & Materials, Fixed Fee, Retainer, Expenses, Milestones, and Percent Complete — and require no new setup or permissions.

2

New Filters

8+

Billing Methods Filtered

0

Upgrade Steps

## Region and Practice Filters: Targeted Invoice Generation

### Region and Practice Filters: Scope billing by region and practice directly from the Generate Invoice page

**Description:** Two new optional multi-select dropdowns have been added to the Generate Invoice page. The Region filter lets you narrow invoiceable projects to one or more organizational regions, while the Practice filter lets you narrow by business practice or service line. Both filters use Select2 v4.0.3 with a checkbox-style selection interface and display a summary count (e.g., "3 region(s) selected"). A one-click reset button clears all filter selections instantly. The filter bar layout has been redesigned from a 5-column to a 9-column flex grid with modern rounded corners for improved usability.

![The Generate Invoice interface with Region and Practice multi-select filter dropdowns displayed in the redesigned filter bar alongside the reset button](https://klient.com/wp-content/uploads/2026/08/generate-invoice-region-practice-filters.png)

#### Key Capabilities

#### Region Filtering

Filter invoiceable projects by organizational region. Select one or more regions from the Krow__Region__c lookup on Krow__Project__c to narrow the billing scope to specific geographic or organizational units.

#### Practice Filtering

Filter invoiceable projects by business practice or service line. Select one or more practices from the Krow__Practice__c lookup on Krow__Project__c to target billing for specific departments or service areas.

#### Multi-Select with Checkboxes

Select multiple regions or practices simultaneously using a visual checkbox-style interface. Selected items display a summary count (e.g., "3 region(s) selected") for clear at-a-glance feedback.

#### One-Click Reset

Clear all filter selections instantly with the circular blue reset button. Restores the full unfiltered project list without needing to deselect items individually.

![The Region filter dropdown expanded on the Generate Invoice page, displaying checkboxes next to region names with several regions checked and a selection count summary](https://klient.com/wp-content/uploads/2026/08/generate-invoice-region-filter-dropdown-multiselect-scaled.png)

#### Access

App Launcher → Generate Invoice

## Features by Category

### Invoice Creation

| Feature | Description |
| --- | --- |
| **Region Filter** | Optional multi-select dropdown that filters invoiceable projects by Krow__Region__c. Supports checkbox-style selection of multiple regions with a summary count display. Applied across all billing method queries including T&M, Fixed Fee, Retainer, Expenses, Milestones, and Percent Complete. |
| **Practice Filter** | Optional multi-select dropdown that filters invoiceable projects by Krow__Practice__c. Supports checkbox-style selection of multiple practices with a summary count display. Applied across all billing method queries alongside the Region filter. |
| **Reset Button** | Circular blue icon button that clears all Region and Practice filter selections in one click, restoring the full unfiltered list of invoiceable projects. |

## Documentation

The following documentation is available for Generate Invoice:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation
- **Admin Guide** — Setup, permissions, and troubleshooting
