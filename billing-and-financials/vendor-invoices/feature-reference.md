---
title: "Vendor Invoices - Feature Reference"
type: "Feature Reference"
feature: "Vendor Invoices"
category: "Billing & Financials"
published: "2026-07-17"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AjGnKAK"
keywords: "vendor invoice, vendor bill, subcontractor billing, accounts payable PSA, vendor payment tracking, Salesforce vendor management, project cost tracking"
---

# Vendor Invoices - Feature Reference

*Feature Reference · [Vendor Invoices](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AjGnKAK)*

---

Feature Reference

# Vendor Invoices

Comprehensive reference for all Vendor Invoice capabilities in Klient PSA — covering vendor and resource setup, invoice generation, record fields, line item types, PDF output, and accounting integrations. This document is the primary source for Agentforce AI retrieval on the Vendor Invoices feature.

Setup

[1.1 Mark Organization as Vendor](#feature-1-1) [1.2 Link Resource to Vendor](#feature-1-2) [1.3 External Resource Flag](#feature-1-3)

Invoice Creation

[2.1 Generate Vendor Bill](#feature-2-1) [2.2 Type Filter](#feature-2-2) [2.3 Approval Status Filter](#feature-2-3) [2.4 Vendor Selection](#feature-2-4) [2.5 Period Date Range](#feature-2-5) [2.6 Batch Invoice Creation](#feature-2-6)

Invoice Record

[3.1 Invoice Record Page](#feature-3-1) [3.2 Status Workflow](#feature-3-2) [3.3 Financial Summary](#feature-3-3) [3.4 Formatting Options](#feature-3-4) [3.5 Display Settings](#feature-3-5) [3.6 Approval Filters](#feature-3-6) [3.7 Payment Schedule](#feature-3-7) [3.8 Service & Expense Notes](#feature-3-8)

Line Items

[4.1 Vendor Line Items](#feature-4-1) [4.2 Vendor Expense Items](#feature-4-2) [4.3 Vendor Additional Items](#feature-4-3)

PDF Generation

[5.1 Preview PDF / Print](#feature-5-1) [5.2 PDF Formatting Options](#feature-5-2) [5.3 Expense Receipts on PDF](#feature-5-3)

Accounting Integrations

[6.1 Sage Intacct](#feature-6-1) [6.2 Xero](#feature-6-2) [6.3 QuickBooks](#feature-6-3) [6.4 Account Code Mapping](#feature-6-4)

---

## 1. Vendor & Resource Setup

### 1.1 Marking an Organization as a Vendor

Designates a Klient PSA Organization record as a billable vendor, making it available in the Generate Vendor Bill interface and associable with Project Resources for subcontractor cost tracking.

#### What it does

Enables a checkbox on the Organization record that flags it as a vendor. A companion picklist sets the vendor type. Only organizations with this flag appear in the vendor selection list when generating vendor bills.

#### Who it's for

Administrators and Finance Managers who configure subcontractor or consultant organizations in Klient PSA.

#### Why use it

Separates vendor organizations from client organizations, ensures the Generate Vendor Bill interface only surfaces relevant vendors, and enables vendor-specific reporting and accounting integration.

#### Key Fields (on Organization — Krow__Organization__c)

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Vendor** | `Krow__Vendor__c` | Checkbox | Marks this organization as a vendor. Must be checked for the org to appear in Generate Vendor Bill. |
| **Vendor Type** | `Krow__Vendor_Type__c` | Picklist | Classifies the vendor. Values: **Consultant**, **Employee**. |
| **Intacct Vendor Id** | `Krow__Intacct_Vendor_Id__c` | Text(30) | Required for Sage Intacct synchronization. Must match the vendor ID in Intacct. |

#### How to Use It

1. Navigate to the **Organizations** tab and open the organization record for the vendor.
2. Check the **Vendor** (`Krow__Vendor__c`) checkbox.
3. Set **Vendor Type** (`Krow__Vendor_Type__c`) to **Consultant** or **Employee** as appropriate.
4. If using Sage Intacct, enter the corresponding vendor identifier in **Intacct Vendor Id** (`Krow__Intacct_Vendor_Id__c`).
5. Save the record.

#### Tips

- An organization must have **Vendor** checked before it can be selected in the Vendor lookup on Project Resources.
- The **Vendor Type** picklist is informational and does not affect system behavior — use it to distinguish subcontractors from individual contractors managed as employees.
- Removing the **Vendor** flag from an organization does not delete existing Vendor Invoices linked to it, but the organization will no longer appear in future Generate Vendor Bill runs.

### 1.2 Linking a Project Resource to a Vendor Organization

Connects an individual Project Resource record to a vendor organization so that the resource's approved time entries are associated with the correct vendor for billing purposes.

#### What it does

Adds a **Vendor** lookup field on the Project Resource record. The lookup is filtered to show only Organization records where **Vendor** is checked, preventing accidental links to client organizations.

#### Who it's for

Project Managers and Administrators who assign external or subcontractor resources to projects and need those resources' time billed through the vendor invoicing process.

#### Why use it

The Generate Vendor Bill interface uses this link to group time entries by vendor. Without a vendor linked to the Project Resource, none of that resource's timesheets appear in the vendor bill generation screen.

#### Key Fields (on Project Resource — Krow__Project_Resources__c)

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Vendor** | `Krow__Vendor__c` | Lookup (filtered to Vendor orgs) | Links this resource to a vendor organization. Required for time entries to appear in Generate Vendor Bill. |
| **QB Vendor Id** | `Krow__QB_Vendor_Id__c` | Text(25) | QuickBooks vendor identifier. Required for QuickBooks vendor sync on this resource. |

#### How to Use It

1. Open the **Project Resource** record for the subcontractor or external resource.
2. Locate the **Vendor** (`Krow__Vendor__c`) lookup field.
3. Search for and select the appropriate vendor organization (only organizations with **Vendor** checked are returned).
4. If using QuickBooks, enter the vendor identifier in **QB Vendor Id** (`Krow__QB_Vendor_Id__c`).
5. Save the record.

#### Tips

- This link must be set before any timesheet entries exist, or existing timesheets will not retroactively appear in Generate Vendor Bill without re-saving them.
- The **Vendor** lookup is filtered — if the desired organization does not appear in the search, verify the organization has the **Vendor** checkbox enabled.
- A single vendor organization can be linked to multiple Project Resources across multiple projects.

### 1.3 External Resource Flag on Project Resource

A checkbox on the Project Resource record that controls whether that resource's time entries are eligible to appear in the Generate Vendor Bill interface.

#### What it does

When checked, the **External Resource** flag tells Klient PSA to include this resource's time entries in the Generate Vendor Bill query. Expense lines from this resource appear regardless of this flag.

#### Who it's for

Administrators configuring project resources for subcontractor billing. This flag distinguishes external (billed) resources from internal (salaried) resources who may share the same project.

#### Why use it

Prevents internal employees' time from appearing in vendor bill generation while allowing external contractors' time to flow through the vendor invoicing process. Expense entries are always eligible, making this flag specific to time-based billing control.

#### Key Field (on Project Resource — Krow__Project_Resources__c)

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **External Resource** | `Krow__External_Resource__c` | Checkbox | Must be checked for this resource's time entries to appear in Generate Vendor Bill. Expense entries appear regardless of this setting. |

#### How to Use It

1. Open the **Project Resource** record.
2. Verify the **Vendor** lookup is already populated (see 1.2).
3. Check the **External Resource** (`Krow__External_Resource__c`) checkbox.
4. Save the record.

#### Tips

- Both **Vendor** (1.2) and **External Resource** (1.3) must be configured for time entries to appear in Generate Vendor Bill. Missing either one is the most common reason timesheets do not appear.
- Expense entries associated with this resource appear in vendor bill generation regardless of the **External Resource** flag.
- This flag can be toggled at any time; it affects future Generate Vendor Bill runs, not already-created Vendor Invoices.

---

## 2. Vendor Invoice Creation

### 2.1 Generate Vendor Bill Interface

A dedicated screen in Klient PSA that aggregates approved time and expense data for external resources and creates one or more Vendor Invoice records in a single batch operation.

#### What it does

Presents a filterable view of billable time and expense data linked to vendor-flagged Project Resources. Users apply filters, review the results, and click a button to generate Vendor Invoice records for the selected vendors and period.

#### Who it's for

Finance Managers, Accounts Payable teams, and Project Administrators who process subcontractor invoices on a regular billing cycle.

#### Why use it

Eliminates manual invoice creation by automatically pulling approved timesheets and expenses from the system, grouping them by vendor, and creating structured Vendor Invoice records ready for review and payment processing.

![Klient PSA Generate Vendor Invoicing screen with Start Date and End Date, a Search For type filter, Approval Status, and a vendor multi-select, listing matching vendors with time and expense totals](https://klient.com/wp-content/uploads/2026/07/vendor-invoices-generate-vendor-invoicing-scaled.png)

#### How to Access

1. Open the **App Launcher** (nine-dot grid icon in the top-left navigation bar).
2. Search for and select **Generate Vendor Bill**.
3. The interface loads with all filter controls available at the top of the screen.

#### Tips

- All three setup prerequisites must be met before any data appears: Organization marked as Vendor, Project Resource Vendor lookup populated, and External Resource flag checked.
- The interface respects the current user's record-level access — resources and projects the user cannot see are excluded from results.

### 2.2 Type Filter

Controls which categories of billable data — time, expenses, or both — are included in the Generate Vendor Bill query results.

#### What it does

A picklist filter with three values: **Time** (timesheet entries only), **Expense** (expense lines only), and **Time And Expense** (both). The selection determines which related list tabs appear on the generated Vendor Invoice.

#### Who it's for

Finance teams who run separate billing cycles for time and expenses, or who need to generate a single invoice type for a specific vendor relationship.

#### Why use it

Provides flexibility to process time-only and expense-only vendor bills independently, supporting organizations that have different approval or payment workflows for time vs. expenses.

#### Filter Values

| Value | What is included |
| --- | --- |
| **Time** | Approved timesheet splits for external resources linked to a vendor |
| **Expense** | Expense lines associated with vendor-linked resources |
| **Time And Expense** | Both timesheet splits and expense lines in a single invoice |

#### How to Use It

1. In the **Generate Vendor Bill** interface, locate the **Type** picklist.
2. Select **Time**, **Expense**, or **Time And Expense**.
3. The results list updates to reflect only entries matching the selected type.

### 2.3 Approval Status Filter

Restricts the Generate Vendor Bill results to timesheet or expense entries in a specific approval state.

#### What it does

A picklist with two values: **Approved** and **Unapproved**. Selecting **Approved** shows only timesheets and expenses that have completed the approval workflow. Selecting **Unapproved** shows pending entries for preview or planning purposes.

#### Who it's for

Finance teams enforcing the policy that vendor bills are generated only from fully approved time and expense data.

#### Why use it

Prevents unapproved or contested entries from being included in vendor invoices, reducing the risk of overpayment or billing disputes with subcontractors.

#### How to Use It

1. In **Generate Vendor Bill**, locate the **Approval Status** picklist.
2. Select **Approved** to process only approved entries (recommended for live invoice generation).
3. Select **Unapproved** to preview what is pending approval before the billing cycle runs.

#### Tips

- Generating invoices from **Unapproved** entries is possible but not recommended for payment processing — the Vendor Invoice will include entries that may still be rejected.
- Timesheets must be in **Approved** status at the timesheet level; approval at the timesheet split level alone is not sufficient.

### 2.4 Vendor Selection

A multi-select dropdown that limits the Generate Vendor Bill results to one or more specific vendor organizations.

#### What it does

Displays all Organization records where **Vendor** is checked and allows selecting multiple vendors simultaneously. Results are filtered to show only data linked to the selected vendors.

#### Who it's for

Finance teams running billing cycles for specific subcontractors or processing invoices vendor by vendor.

#### Why use it

Allows targeted invoice generation — for example, generating a bill for a single consulting firm at the end of the month without pulling in all other vendors.

#### How to Use It

1. In **Generate Vendor Bill**, locate the **Vendor** multi-select dropdown.
2. Click the field to expand the list of available vendor organizations.
3. Select one or more vendors. The results list updates immediately.
4. To clear the selection, deselect all vendors or reset the filter.

#### Tips

- Only organizations with the **Vendor** checkbox enabled appear in this dropdown. If an expected vendor is missing, check the organization record.
- Leaving the vendor filter empty returns data for all vendors, which is useful for a full month-end billing run.

### 2.5 Period Date Range Filter

Limits the Generate Vendor Bill results to time and expense entries falling within a specified start and end date.

#### What it does

Two date fields — **Start Date** and **End Date** — define the billing period. Only timesheet splits and expense lines with a date within this range are returned.

#### Who it's for

Finance teams running periodic (weekly, bi-weekly, monthly) vendor billing cycles.

#### Why use it

Ensures that only the work performed within the current billing period is included in the generated invoices, preventing prior-period or future-dated entries from appearing.

#### How to Use It

1. In **Generate Vendor Bill**, set the **Start Date** to the first day of the billing period.
2. Set the **End Date** to the last day of the billing period.
3. The results list updates to show only entries within the specified range.

#### Tips

- Dates are inclusive — entries on the start date and end date are both included.
- Leaving both dates blank returns all eligible entries regardless of date.

### 2.6 Batch Invoice Creation

Creates one Vendor Invoice record per vendor in a single operation, grouping all eligible time and expense entries for each vendor into their respective invoice.

#### What it does

After filters are applied and results reviewed, clicking the generate button triggers a batch process (**BatchVendorInvoiceController**) that creates one **Vendor Invoice** (`Krow__Vendor_Payment__c`) per vendor, populates the related **Vendor Line Items** and **Vendor Expense Items**, and sets the **Vendor Paid** flag on each included Timesheet Split and Expense Line to prevent duplicate invoicing.

#### Who it's for

Finance and Accounts Payable teams processing end-of-period vendor billing runs.

#### Why use it

Eliminates manual invoice creation across multiple vendors. A single action generates all vendor bills for the period, ready for review, status update, and payment processing.

#### How to Use It

1. Apply all filters (Type, Approval Status, Vendor, Period Date Range) in **Generate Vendor Bill**.
2. Review the results to confirm the correct entries are shown.
3. Click the **Generate** button (or equivalent action button) to start the batch process.
4. The system creates one **Vendor Invoice** per vendor found in the results.
5. Navigate to the **Vendor Invoices** tab or list view to find the newly created records.

#### Tips

- Once created, each included Timesheet Split has **Vendor Paid** (`Krow__Vendor_Paid__c`) set to true, removing it from future Generate Vendor Bill runs.
- If a run produces unexpected results (wrong entries included), check for custom validation rules on Timesheet Split that may have silently blocked some records.
- The batch runs asynchronously for large data volumes — check **Setup → Apex Jobs** if invoices do not appear immediately.

---

## 3. Vendor Invoice Record

### 3.1 Vendor Invoice Record Page

The main record page for the Vendor Invoice object (`Krow__Vendor_Payment__c`), displaying invoice identity fields, financial highlights, and related line item tabs.

#### What it does

Presents a highlights panel with key fields (vendor, date, status, totals), a **Detail** tab for invoice configuration fields, and a **Related Lists** tab showing Vendor Line Items, Vendor Expense Items, and Vendor Additional Items.

#### Who it's for

Finance Managers, Accounts Payable teams, and Project Managers reviewing or approving subcontractor invoices.

#### Why use it

Provides a single location to review all details of a vendor invoice — financial totals, individual line items, formatting settings, and integration fields — before advancing the invoice through the status workflow.

![Vendor Invoice record in Klient PSA displaying vendor, date, status, and financial totals](https://klient.com/wp-content/uploads/2026/07/vendor-invoices-invoice-record.png)

#### Key Identity Fields (on Krow__Vendor_Payment__c)

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Vendor Invoice Name** | *Auto-Number* | Auto-Number (VP{000000}) | System-generated unique identifier for each Vendor Invoice record. |
| **Vendor** | `Krow__Vendor__c` | Lookup (Organization, Vendor=true) | The vendor organization being invoiced. |
| **Organization** | `Krow__Organization__c` | Lookup (Organization, Vendor=false) | The client organization associated with the work being billed. |
| **Vendor Invoice Date** | `Krow__Vendor_Payment_Date__c` | Date | The date of the vendor invoice. |
| **Account Number** | `Krow__Account_Number__c` | Text(30) | Reference account number for this vendor invoice. |

#### How to Access

1. From the App Launcher, search for and open **Vendor Invoices**.
2. Select any record from the list view to open its record page.
3. Switch between the **Detail** tab and the **Related Lists** tab to view configuration fields and line items respectively.

### 3.2 Invoice Status Workflow

A three-stage status picklist that tracks a Vendor Invoice through its lifecycle from creation to payment.

#### What it does

The **Status** field (`Krow__Status__c`) moves through three values: **Draft** (created, under review), **Posted** (approved for payment), and **Paid** (payment processed). Users manually advance the status.

#### Who it's for

Accounts Payable teams tracking which vendor bills are pending review, approved for payment, and fully settled.

#### Why use it

Provides a clear audit trail for vendor invoice lifecycle, supports filtering in list views and reports, and drives accounting integration triggers (for example, Xero auto-posts when the invoice is updated).

#### Status Values

| Status | API Value | Meaning |
| --- | --- | --- |
| **Draft** | Draft | Invoice created; line items visible for review. Default status when generated. |
| **Posted** | Posted | Invoice reviewed and approved for payment processing. Triggers accounting integration in some configurations. |
| **Paid** | Paid | Payment has been made to the vendor. Final state. |

#### How to Use It

1. Open the **Vendor Invoice** record.
2. Review all line items in the **Related Lists** tab.
3. When satisfied, edit the **Status** field and select **Posted**.
4. After payment is processed, update **Status** to **Paid**.

#### Tips

- Status transitions are manual — Klient PSA does not automatically advance an invoice from **Draft** to **Posted** based on approval workflows unless custom automation has been configured.
- Xero integration may auto-post the invoice to Xero when the record is updated; monitor the **Xero Reference Id** field to confirm a successful post.

### 3.3 Invoice Financial Summary

A set of formula and roll-up summary fields on the Vendor Invoice record that calculate totals across all line items, providing an at-a-glance financial overview.

#### What it does

Automatically calculates and displays subtotals, tax amounts, and grand totals by rolling up values from Vendor Line Items, Vendor Expense Items, and Vendor Additional Items. All fields are read-only and update when line items change.

#### Who it's for

Finance Managers and Accounts Payable teams verifying invoice totals before advancing the status or sending for payment.

#### Why use it

Eliminates manual addition of line item amounts and provides a single source of truth for invoice value, including tax calculations based on the **Tax %** set on the invoice.

#### Financial Summary Fields

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Invoice Subtotal** | `Krow__Invoice_Subtotal__c` | Currency (Formula) | Sum of Labour Amount + Expense Amount + Additional Amount before tax. |
| **Tax %** | `Krow__Tax__c` | Percent | Tax rate applied to the invoice subtotal. Editable. |
| **Total Tax Amount** | `Krow__Total_Tax_Amount__c` | Currency (Formula) | Calculated as Invoice Subtotal × Tax %. |
| **Invoice Total** | `Krow__Invoice_Total__c` | Currency (Formula) | Invoice Subtotal + Total Tax Amount. The final payable amount. |
| **Labour Hours** | `Krow__Labour_Hours__c` | Roll-Up Summary | Sum of hours from all Vendor Line Items. |
| **Labor Amount** | `Krow__Labor_Amount__c` | Roll-Up Summary | Sum of Cost Amount from all Vendor Line Items. |
| **Expense Amount** | `Krow__Expense_Amount__c` | Roll-Up Summary | Sum of Amount from all Vendor Expense Items. |
| **Additional Amount** | `Krow__Additional_Amount__c` | Roll-Up Summary | Sum of Total Amount from all Vendor Additional Items. |

#### Tips

- All financial summary fields are read-only and recalculate automatically when line items are added, removed, or updated.
- The **Tax %** field is the only editable financial field on the invoice header — set it before reviewing the **Invoice Total**.
- Individual line items also support **Tax Type** for more granular tax handling in accounting integrations.

### 3.4 Invoice Formatting Options

Picklist fields on the Vendor Invoice record that control how dates, currency, and line item grouping appear on the generated PDF.

#### What it does

Four fields — **Date Format**, **Currency**, **Summarize**, and **Formatting** — define the presentation of the Vendor Invoice PDF. These are set on the record and applied at PDF generation time.

#### Who it's for

Finance teams and Accounts Payable staff who need to match vendor invoice formatting to contractual or organizational requirements.

#### Why use it

Allows each vendor invoice to be formatted independently, accommodating vendors who require different date formats, currencies, or levels of line item detail in their remittance documentation.

#### Formatting Fields

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Date Format** | `Krow__Date_Format__c` | Picklist | Controls how dates appear on the PDF (e.g., MM/DD/YYYY, DD/MM/YYYY). |
| **Currency** | `Krow__Currency__c` | Picklist | Currency display on the PDF. Values include USD, CAD, EUR, GBP. |
| **Summarize** | `Krow__Summarize__c` | Picklist | Controls how line items are grouped on the PDF (e.g., by project, by resource, no grouping). |
| **Formatting** | `Krow__Formatting__c` | Picklist | Controls the display order of line items on the PDF. |

#### How to Use It

1. Open the **Vendor Invoice** record and click **Edit**.
2. Set **Date Format** to the preferred date display pattern.
3. Set **Currency** to the appropriate currency for the invoice.
4. Set **Summarize** to control how line items are grouped in the PDF.
5. Set **Formatting** to control the line item display order.
6. Save the record, then click **Preview PDF** to see the result.

### 3.5 Display Settings

Checkbox and picklist fields that control whether timesheet notes and expense receipt images are included in the Vendor Invoice PDF.

#### What it does

Three fields — **Display Timesheet Notes**, **Include Expense Receipts**, and **Expense Receipts Image View** — toggle supplementary content on the PDF. When enabled, timesheet notes from each line item and expense receipt images are appended to the PDF output.

#### Who it's for

Finance teams and vendors who need supporting documentation (notes or receipts) attached to the vendor invoice for audit or reimbursement purposes.

#### Why use it

Provides a complete, self-contained vendor invoice document that includes all supporting evidence without requiring separate attachments.

#### Display Settings Fields

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Display Timesheet Notes** | `Krow__Display_Timesheet_Notes__c` | Checkbox | When checked, timesheet notes from Vendor Line Items appear on the PDF. |
| **Include Expense Receipts** | `Krow__Include_Expense_Receipts__c` | Checkbox | When checked, expense receipt images are included in the PDF output. |
| **Expense Receipts Image View** | `Krow__Expense_Receipts_Image_View__c` | Picklist | Controls how receipt images are displayed (e.g., inline thumbnail vs. full-page view). Only active when Include Expense Receipts is checked. |

#### Tips

- **Expense Receipts Image View** has no effect unless **Include Expense Receipts** is also checked.
- Enabling **Display Timesheet Notes** increases PDF length significantly for invoices with many line items — consider this for readability.

### 3.6 Approval Filters

Two checkboxes on the Vendor Invoice record that restrict which time and expense entries are displayed in the invoice's line item related lists.

#### What it does

**Approved Time Only** and **Approved Expenses Only** filter the line items visible on the Vendor Invoice to entries that have passed the approval workflow. When unchecked, all associated entries (approved and unapproved) appear in the related lists.

#### Who it's for

Finance teams who generate vendor invoices with a mix of approved and pending entries and want to ensure only approved items are visible for payment processing.

#### Why use it

Provides a second layer of approval filtering at the invoice level, complementing the approval status filter used during invoice generation.

#### Approval Filter Fields

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Approved Time Only** | `Krow__Approved_Time_Only__c` | Checkbox | When checked, only approved time entries appear in the Vendor Line Items related list. |
| **Approved Expenses Only** | `Krow__Approved_Expenses_Only__c` | Checkbox | When checked, only approved expense entries appear in the Vendor Expense Items related list. |

### 3.7 Payment Schedule Field

A picklist field on the Vendor Invoice record used to categorize or schedule the payment terms for this invoice.

#### What it does

The **Payment Schedule** (`Krow__Payment_Schedule__c`) picklist allows Finance teams to tag a Vendor Invoice with a payment schedule or terms (e.g., Net 30, Net 60). This is a reference field used for tracking and reporting; it does not trigger automated payment processing.

#### Who it's for

Accounts Payable teams managing payment terms for multiple vendors with different contractual arrangements.

#### Why use it

Enables reporting and list views filtered by payment schedule, supporting cash flow planning and vendor payment prioritization.

#### How to Use It

1. Open the **Vendor Invoice** record and click **Edit**.
2. Set the **Payment Schedule** (`Krow__Payment_Schedule__c`) to the appropriate payment terms for this vendor.
3. Save the record.

### 3.8 Service Notes and Expense Notes

Two text fields on the Vendor Invoice record for adding free-text notes related to services rendered or expenses incurred, which appear on the generated PDF.

#### What it does

**Service Notes** (`Krow__Service_Notes__c`) and **Expense Notes** (`Krow__Expense_Notes__c`) accept up to 255 characters of free-form text. The content of these fields is included in the Vendor Invoice PDF below the respective line item sections.

#### Who it's for

Finance teams and Project Managers who need to include context, terms, or descriptions alongside the line items on a vendor invoice.

#### Why use it

Supports custom messaging on the invoice PDF without modifying the system-generated line items — useful for scope summaries, payment instructions, or notes to the vendor.

#### Fields

| Field Label | API Name | Type | Appears On PDF |
| --- | --- | --- | --- |
| **Service Notes** | `Krow__Service_Notes__c` | Text(255) | Yes — below the time/labour line items section |
| **Expense Notes** | `Krow__Expense_Notes__c` | Text(255) | Yes — below the expense items section |

---

## 4. Line Items

### 4.1 Vendor Line Items Related List

The primary related list on a Vendor Invoice that contains one record per approved timesheet split, representing individual time entries billed to the vendor.

#### What it does

Each **Vendor Line Item** (`Krow__Vendor_Line_Item__c`) record corresponds to a single timesheet split. The related list displays key billing fields and an **Include** checkbox that controls whether the line is counted in the invoice total and flagged as paid.

#### Who it's for

Finance teams reviewing individual time entries before finalizing and paying a vendor invoice.

#### Why use it

Provides granular control over which time entries are included in the payable amount, allowing disputed or incorrect entries to be excluded without regenerating the entire invoice.

#### Key Fields (on Krow__Vendor_Line_Item__c)

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Name** | *Auto-Number* | Auto-Number (VLI-{0000}) | Unique identifier for the Vendor Line Item. |
| **Include** | `Krow__Include__c` | Checkbox | When checked, this line item is included in the invoice financial totals. Must be checked to set Vendor Paid on the Timesheet Split. |
| **Date** | `Krow__Date__c` | Date | The date of the timesheet entry. |
| **Resource** | `Krow__Resource__c` | Lookup (User) | The user whose time is being billed. |
| **Hours** | `Krow__Hours__c` | Number | Number of hours for this time entry. |
| **Cost Rate** | `Krow__Cost_Rate__c` | Currency | The cost rate applied to this resource for billing purposes. |
| **Cost Amount** | `Krow__Cost_Amount__c` | Currency (Read-only) | Calculated as Hours × Cost Rate. Read-only. |
| **Timesheet Split** | `Krow__Timesheet_Split__c` | Lookup | Reference to the originating Timesheet Split record. |
| **Timesheet Notes** | `Krow__Timesheet_Notes__c` | Text | Notes from the timesheet entry, shown on the PDF when Display Timesheet Notes is enabled. |
| **Account Code Mapping** | `Krow__Account_Code_Mapping__c` | Lookup | Maps this line item to a chart-of-accounts code for accounting integrations. |

#### Tips

- The **Include** checkbox must be checked for a line item to contribute to **Labor Amount** and **Labour Hours** roll-ups on the invoice header.
- If the same timesheet entries reappear in the next Generate Vendor Bill run, verify that **Vendor Paid** was set on the related Timesheet Split — this requires the **Include** checkbox to be checked on the Vendor Line Item.

### 4.2 Vendor Expense Items Related List

A related list on the Vendor Invoice containing one record per expense line linked to the vendor, representing out-of-pocket expenses billed to or through the vendor.

#### What it does

Each **Vendor Expense Item** (`Krow__Vendor_Expense_Item__c`) links to a source Expense Line record. The related list shows the expense amount, inclusion status, and billability flags. Expense items appear in vendor bills regardless of the External Resource flag on the Project Resource.

#### Who it's for

Finance teams reviewing and approving vendor-incurred expenses before payment.

#### Why use it

Captures all reimbursable and billable expenses associated with external resources in a structured, auditable format alongside the time-based billing on the same invoice.

#### Key Fields (on Krow__Vendor_Expense_Item__c)

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Expense Item** | `Krow__Expense_Item__c` | Lookup (Expense_Line__c) | Reference to the originating Expense Line record. |
| **Amount** | `Krow__Amount__c` | Currency | The expense amount being billed. |
| **Include** | `Krow__Include__c` | Checkbox | When checked, this expense is included in the invoice Expense Amount total. |
| **Billable** | `Krow__Billable__c` | Checkbox | Indicates whether this expense is billable to the end client. |
| **Reimbursable** | `Krow__Reimbursable__c` | Checkbox | Indicates whether this expense is reimbursable to the vendor. |
| **Account Code Mapping** | `Krow__Account_Code_Mapping__c` | Lookup | Maps this expense to a chart-of-accounts code for accounting integrations. |

#### Tips

- Expense lines appear in vendor bill generation regardless of the **External Resource** flag — only the **Vendor** lookup on the Project Resource is required.
- The **Billable** and **Reimbursable** flags are informational on the Vendor Invoice and do not affect the invoice total calculation.

### 4.3 Vendor Additional Items

Custom line items that can be manually added to a Vendor Invoice to cover amounts that are not derived from timesheets or expense lines — such as fixed fees, materials, or adjustments.

#### What it does

Each **Vendor Additional Item** (`Krow__Vendor_Additional_Item__c`) is a freeform line with a description, quantity, unit amount, markup, discount, and tax. The **Total Amount** field is automatically calculated from these inputs. Additional Items roll up into the **Additional Amount** on the invoice header.

#### Who it's for

Finance teams and Project Managers who need to include fixed-price deliverables, material costs, or billing adjustments on a Vendor Invoice alongside time and expense data.

#### Why use it

Enables complete vendor billing in a single invoice record without requiring workarounds for non-timesheet or non-expense charges. All amounts appear in the invoice financial summary and the generated PDF.

#### Key Fields (on Krow__Vendor_Additional_Item__c)

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Description** | `Krow__Description__c` | Text | Free-text description of the additional charge. |
| **Amount** | `Krow__Amount__c` | Currency | Unit price for this additional item. |
| **Quantity** | `Krow__Quantity__c` | Number | Quantity of units. Multiplied by Amount in the Total Amount calculation. |
| **Markup** | `Krow__Markup__c` | Percent | Markup percentage applied to the amount before tax. |
| **Discount** | `Krow__Discount__c` | Percent | Discount percentage applied to the amount. |
| **Total Amount** | `Krow__Total_Amount__c` | Currency (Auto-calculated) | Calculated automatically as: Amount × Quantity × (1 + Markup%) × (1 − Discount%) + Tax. Read-only. |
| **Product** | `Krow__Product__c` | Lookup | Optional reference to a Salesforce Product record. |
| **Notes** | `Krow__Notes__c` | Text Area | Free-text notes for this additional line item. |
| **Tax Type** | `Krow__Tax_Type__c` | Picklist | Tax classification for accounting integration purposes. |

#### How to Use It

1. Open the **Vendor Invoice** record and navigate to the **Related Lists** tab.
2. In the **Vendor Additional Items** related list, click **New**.
3. Enter the **Description**, **Amount**, and **Quantity**.
4. Optionally set **Markup**, **Discount**, **Tax Type**, **Product**, and **Notes**.
5. Save the record. The **Total Amount** calculates automatically and rolls up to the invoice's **Additional Amount** and **Invoice Subtotal**.

---

## 5. PDF Generation

### 5.1 Preview PDF / Print Vendor Invoice

A button on the Vendor Invoice record page that generates a formatted PDF of the invoice, suitable for sending to the vendor or retaining as a payment record.

#### What it does

Triggers the **VendorPaymentExtensionController** to render a Visualforce-based PDF incorporating all line items, financial totals, display settings, and formatting options configured on the invoice record.

#### Who it's for

Finance teams, Accounts Payable staff, and Project Managers who need a printable or shareable vendor invoice document.

#### Why use it

Produces a professional, consistently formatted invoice document directly from the Klient PSA record — no external tools or manual formatting required.

#### How to Use It

1. Open the **Vendor Invoice** record.
2. Configure formatting options (**Date Format**, **Currency**, **Summarize**, **Formatting**) and display settings (**Display Timesheet Notes**, **Include Expense Receipts**) before generating.
3. Click the **Preview PDF** or **Print Vendor Invoice** button.
4. The PDF opens in a new browser tab or triggers a download, depending on browser settings.
5. Print or save the file as needed.

#### Tips

- Set all formatting options before clicking **Preview PDF** — the PDF reflects the current state of all fields at generation time.
- The PDF is generated on demand and is not stored as a Salesforce file attachment automatically — save it externally if a permanent copy is needed.

### 5.2 PDF Formatting Options

The **Summarize** and **Formatting** picklists on the Vendor Invoice record control how line items are grouped and ordered in the generated PDF.

#### What it does

**Summarize** controls line item grouping in the PDF — for example, grouping by project or by resource rather than showing individual timesheet rows. **Formatting** controls the display order of line items within each group.

#### Who it's for

Finance teams who need to present vendor invoices in a format that matches the vendor's expectations or the organization's internal reporting conventions.

#### Why use it

Allows the same underlying data to be presented differently for different vendors — some may want a detailed day-by-day breakdown, others a summarized project-level view.

#### Fields

| Field | API Name | Controls |
| --- | --- | --- |
| **Summarize** | `Krow__Summarize__c` | Grouping of line items on the PDF (e.g., by project, by resource, ungrouped) |
| **Formatting** | `Krow__Formatting__c` | Sort order of line items within each group (e.g., by date, by resource) |

### 5.3 Expense Receipts on PDF

Controls whether expense receipt images attached to expense entries are embedded in the Vendor Invoice PDF, and how those images are displayed.

#### What it does

When **Include Expense Receipts** is checked, the PDF generation process retrieves attached receipt images from the linked Expense Line records and embeds them in the PDF. The **Expense Receipts Image View** picklist controls the display format (e.g., thumbnail strip or full-page images).

#### Who it's for

Finance and Accounts Payable teams who need receipt documentation embedded in the vendor invoice PDF for audit trails or expense reimbursement approval.

#### Why use it

Produces a self-contained invoice document that includes all supporting expense evidence — eliminates the need to attach separate receipt files or manage external documentation.

#### How to Use It

1. On the **Vendor Invoice** record, check **Include Expense Receipts** (`Krow__Include_Expense_Receipts__c`).
2. Set **Expense Receipts Image View** (`Krow__Expense_Receipts_Image_View__c`) to the desired display format.
3. Click **Preview PDF** to see the result.

#### Tips

- Receipt images must be attached to the source Expense Line records — receipts attached only to the Vendor Invoice record itself are not included.
- Large or numerous receipt images significantly increase PDF file size and generation time.

---

## 6. Accounting Integrations

### 6.1 Sage Intacct Integration

Enables Vendor Invoices created in Klient PSA to be posted to Sage Intacct as vendor bills, using either a manual trigger or a scheduled batch process.

#### What it does

A **Send to Intacct** button on the Vendor Invoice record manually triggers the sync. A scheduled batch (**IntacctSyncBatch**) runs automatically on a configured schedule. On successful sync, **Intacct Bill Id** is populated. The **Sync Result** field captures the response or any error messages.

#### Who it's for

Organizations using Sage Intacct as their accounting system who need Klient PSA vendor invoices to flow into Intacct for payment processing and general ledger posting.

#### Why use it

Eliminates manual re-entry of vendor invoices in Intacct, reduces risk of discrepancies between PSA and accounting records, and provides a clear sync status on every invoice.

#### Key Fields (on Krow__Vendor_Payment__c)

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Intacct Bill Id** | `Krow__Intacct_Bill_Id__c` | Text(30) | Populated after a successful sync. Contains the Intacct vendor bill identifier. |
| **Sync Result** | `Krow__Sync_Result__c` | Long Text Area | Contains the raw response from Intacct, including error messages on failure. |

#### Prerequisites

- The vendor Organization must have **Intacct Vendor Id** (`Krow__Intacct_Vendor_Id__c`) populated.
- **Sync Vendors** must be enabled in **Setup → Custom Settings → Intacct Integration**.
- For expense line sync, the related project must have **Sync to Intacct** enabled at the project level.

#### How to Use It

1. Ensure all prerequisites are met (Intacct Vendor Id, Sync Vendors setting).
2. Open the **Vendor Invoice** record.
3. Click **Send to Intacct** to manually trigger the sync, or wait for the scheduled batch.
4. After the sync, check **Intacct Bill Id** for confirmation and **Sync Result** for any error details.

#### Tips

- If **Sync Result** shows an error, verify the **Intacct Vendor Id** on the Organization matches the Intacct vendor exactly (case-sensitive).
- Check **Setup → Apex Jobs** to monitor the **IntacctSyncBatch** scheduled job status.
- Field-level security on **Send to Intacct** may restrict access — verify user permissions if the button is not visible.

### 6.2 Xero Integration

Automatically posts Vendor Invoices from Klient PSA to Xero when the invoice record is saved or updated, using the Xero Private App connector.

#### What it does

When a Vendor Invoice is created or updated, the **XeroPrivateAppConnector** sends the invoice data to Xero. On success, the **Xero Reference Id** field is populated with the Xero bill identifier. Account code mapping on line items ensures correct GL code assignment in Xero.

#### Who it's for

Organizations using Xero as their accounting platform who need vendor bills automatically reflected in their accounting records without manual import.

#### Why use it

Provides real-time, automatic synchronization between Klient PSA and Xero — no scheduled batch or manual trigger required. GL codes are mapped via Account Code Mapping for accurate financial categorization.

#### Key Field (on Krow__Vendor_Payment__c)

| Field Label | API Name | Type | Description |
| --- | --- | --- | --- |
| **Xero Reference Id** | `Krow__Xero_Reference_Id__c` | Long Text Area | Populated after a successful post to Xero. Contains the Xero bill identifier. |

#### Tips

- The Xero sync is triggered automatically on save — monitor the **Xero Reference Id** field after saving an invoice to confirm a successful post.
- Account Code Mapping on individual line items (see 6.4) is used to map line items to the correct Xero chart of accounts codes.
- If **Xero Reference Id** is not populated after saving, check Xero connector configuration and org-level authentication settings.

### 6.3 QuickBooks Integration

An inbound-only integration that automatically imports vendor bills from QuickBooks Online into Klient PSA as Vendor Invoice records.

#### What it does

The **QuickBooksVendorBillAPI** pulls vendor bill records from QuickBooks Online and creates or updates corresponding Vendor Invoice records in Klient PSA. The integration is inbound only — Klient PSA does not push Vendor Invoices to QuickBooks.

#### Who it's for

Organizations that manage vendor bill creation in QuickBooks and want those records reflected in Klient PSA for project cost tracking and resource visibility.

#### Why use it

Keeps Klient PSA project cost data current with vendor bills entered in QuickBooks, without requiring duplicate data entry in both systems.

#### Integration Direction

| Direction | Supported | Notes |
| --- | --- | --- |
| QuickBooks → Klient PSA | Yes | Vendor bills from QB are auto-imported as Vendor Invoice records. |
| Klient PSA → QuickBooks | No | Klient PSA does not push Vendor Invoices to QuickBooks. |

#### Prerequisites

- The Project Resource must have **QB Vendor Id** (`Krow__QB_Vendor_Id__c`) populated to match the vendor in QuickBooks.
- QuickBooks integration must be enabled and authenticated in the Klient PSA org settings.

#### Tips

- This integration is inbound only — any Vendor Invoices created directly in Klient PSA are not sent to QuickBooks.
- The **QB Vendor Id** on the Project Resource is the key matching field — ensure it matches the QuickBooks vendor identifier exactly.

### 6.4 Account Code Mapping on Line Items

A lookup field on Vendor Line Items, Vendor Expense Items, and Vendor Additional Items that maps each line to a chart-of-accounts code for accurate posting in accounting integrations.

#### What it does

The **Account Code Mapping** (`Krow__Account_Code_Mapping__c`) lookup on each line item type associates that line with a specific general ledger account code. When the Vendor Invoice is synced to Intacct or Xero, each line is posted to the correct GL account.

#### Who it's for

Finance teams and system administrators configuring the accounting integration to ensure vendor costs are categorized correctly in the general ledger.

#### Why use it

Eliminates manual GL coding in the accounting system by pre-populating the correct account code at the line item level in Klient PSA, reducing errors and improving the speed of accounting integration.

#### Where Account Code Mapping Appears

| Object | API Name | Used By |
| --- | --- | --- |
| Vendor Line Item | `Krow__Vendor_Line_Item__c.Krow__Account_Code_Mapping__c` | Intacct, Xero |
| Vendor Expense Item | `Krow__Vendor_Expense_Item__c.Krow__Account_Code_Mapping__c` | Intacct, Xero |
| Vendor Additional Item | `Krow__Vendor_Additional_Item__c.Krow__Tax_Type__c` | Intacct, Xero |

#### Tips

- Account Code Mapping values are maintained by the administrator in a separate configuration object — work with your Klient PSA admin to ensure the correct codes are available.
- Line items without Account Code Mapping may post to a default GL account in the accounting integration — verify this with your accounting team.

---

## Quick Reference Index

| # | Sub-feature | Category | One-line Description |
| --- | --- | --- | --- |
| 1.1 | Marking an Organization as a Vendor | Setup | Enables the Vendor checkbox and Vendor Type picklist on an Organization record so it appears in Generate Vendor Bill. |
| 1.2 | Linking a Project Resource to a Vendor Organization | Setup | Populates the Vendor lookup on a Project Resource to associate its timesheets with a specific vendor organization. |
| 1.3 | External Resource Flag | Setup | Checkbox on Project Resource that must be checked for time entries to appear in Generate Vendor Bill. |
| 2.1 | Generate Vendor Bill Interface | Invoice Creation | Dedicated screen that aggregates approved vendor time and expense data for batch invoice generation. |
| 2.2 | Type Filter | Invoice Creation | Picklist filter (Time / Expense / Time And Expense) that controls which data categories are included in the bill run. |
| 2.3 | Approval Status Filter | Invoice Creation | Restricts Generate Vendor Bill results to Approved or Unapproved entries. |
| 2.4 | Vendor Selection | Invoice Creation | Multi-select dropdown that limits results to one or more specific vendor organizations. |
| 2.5 | Period Date Range Filter | Invoice Creation | Start and end date filters that restrict Generate Vendor Bill to a specific billing period. |
| 2.6 | Batch Invoice Creation | Invoice Creation | Creates one Vendor Invoice per vendor in a single batch operation from the filtered results. |
| 3.1 | Vendor Invoice Record Page | Invoice Record | Main record page for Krow__Vendor_Payment__c with highlights panel, Detail tab, and Related Lists tab. |
| 3.2 | Invoice Status Workflow | Invoice Record | Three-stage manual status workflow: Draft → Posted → Paid. |
| 3.3 | Invoice Financial Summary | Invoice Record | Auto-calculated formula and roll-up fields showing subtotal, tax, total, hours, labour, expense, and additional amounts. |
| 3.4 | Invoice Formatting Options | Invoice Record | Date Format, Currency, Summarize, and Formatting picklists that control PDF presentation. |
| 3.5 | Display Settings | Invoice Record | Toggles for timesheet notes and expense receipt images on the PDF. |
| 3.6 | Approval Filters | Invoice Record | Approved Time Only and Approved Expenses Only checkboxes filter line items visible on the invoice. |
| 3.7 | Payment Schedule Field | Invoice Record | Picklist for tagging an invoice with payment terms (e.g., Net 30) for reporting and tracking. |
| 3.8 | Service Notes / Expense Notes | Invoice Record | Free-text fields (255 chars each) that print on the PDF below their respective line item sections. |
| 4.1 | Vendor Line Items | Line Items | Related list of time/labour entries (Krow__Vendor_Line_Item__c) linked to Timesheet Splits. |
| 4.2 | Vendor Expense Items | Line Items | Related list of expense entries (Krow__Vendor_Expense_Item__c) linked to Expense Lines. |
| 4.3 | Vendor Additional Items | Line Items | Manually created custom line items (Krow__Vendor_Additional_Item__c) for fixed fees, materials, or adjustments. |
| 5.1 | Preview PDF / Print Vendor Invoice | PDF Generation | Button that renders a formatted Vendor Invoice PDF from the current record data. |
| 5.2 | PDF Formatting Options | PDF Generation | Summarize and Formatting picklists controlling line item grouping and sort order in the PDF. |
| 5.3 | Expense Receipts on PDF | PDF Generation | Include Expense Receipts and Expense Receipts Image View options embed receipt images in the PDF. |
| 6.1 | Sage Intacct Integration | Accounting Integrations | Manual (Send to Intacct button) and scheduled batch sync of Vendor Invoices to Sage Intacct. |
| 6.2 | Xero Integration | Accounting Integrations | Automatic post of Vendor Invoices to Xero on record save, confirmed by Xero Reference Id field. |
| 6.3 | QuickBooks Integration | Accounting Integrations | Inbound-only auto-import of vendor bills from QuickBooks Online into Klient PSA (no outbound push). |
| 6.4 | Account Code Mapping on Line Items | Accounting Integrations | Lookup field on each line item type that maps entries to GL account codes for Intacct and Xero integration. |

**Total Features: 27**
