---
title: "Generate Invoice - Feature Reference"
type: "Feature Reference"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU"
keywords: "create an invoice from time and expenses, batch invoicing, invoice workspace accordions, write off an invoice line, include or exclude lines, time and materials billing, fixed fee and retainer invoice, invoice pdf multi language, tax discount prepayment, po number tracking, accounting connectors, invoice status workflow, bill a client"
---

# Generate Invoice - Feature Reference

> Comprehensive reference for Generate Invoice in Klient PSA. Covers invoice creation, workspace, billing methods, financial details, PDF generation, and accounting integrations.

*Feature Reference · [Generate Invoice](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU)*

---

Feature Reference

# Generate Invoice

Comprehensive documentation for all Generate Invoice capabilities organized by category. This reference covers invoice creation, the Invoice Workspace, billing methods, financial details, PDF generation, and accounting integrations.

#### What it does

Generate Invoice converts billable time, expenses, fixed fees, and additional charges into professional invoices. It supports single and batch generation, multiple billing methods, and integrates with accounting systems.

#### Who it's for

Finance teams, project managers, billing administrators, and anyone responsible for client invoicing in a professional services organization.

#### Why use it

Automate invoice creation from tracked project data, ensure billing accuracy across billing methods, and streamline the entire invoice-to-payment workflow within Salesforce.

Invoice Creation

[1.1 Generate Invoice Tab](#feature-1-1) [1.2 Project-Based vs Account-Based](#feature-1-2) [1.3 Project & Account Selection](#feature-1-3) [1.4 Billing Type Selection Filter](#feature-1-4) [1.5 Date Range Filtering](#feature-1-5) [1.6 Organization Selection](#feature-1-6) [1.7 Approved Only Toggles](#feature-1-7) [1.8 Batch Invoice Generation](#feature-1-8) [1.9 GenerateInvoiceAPI](#feature-1-9) [1.10 Email Notification Options](#feature-1-10) [1.11 Default Values Inheritance](#feature-1-11) [1.12 Async Generation Mode](#feature-1-12) [1.13 Search Bar Scope Filters](#feature-1-13) [1.14 Generation Integrity & Recovery](#feature-1-14) [1.15 Invoice Date](#feature-1-15)

Invoice Workspace

[2.1 Workspace Component](#feature-2-1) [2.2 Header Field Set](#feature-2-2) [2.3 Labor / Time Accordion](#feature-2-3) [2.4 Expense Accordion](#feature-2-4) [2.5 Fixed Fee Accordion](#feature-2-5) [2.6 Additional Items Accordion](#feature-2-6) [2.7 Include / Un-Include Lines](#feature-2-7) [2.8 Write-Off / Un-Write-Off](#feature-2-8) [2.9 Amount & Hours Summary](#feature-2-9)

What Gets Invoiced

[3.1 Time & Expense](#feature-3-1) [3.2 Fixed Fee](#feature-3-2) [3.3 Retainer](#feature-3-3) [3.4 Expenses](#feature-3-4) [3.5 Invoice Status Workflow](#feature-3-5) [3.6 Invoice Numbering](#feature-3-6) [3.7 Information-Only Time Lines](#feature-3-7)

Financial Details

[4.1 Tax Calculation](#feature-4-1) [4.2 Discount](#feature-4-2) [4.3 Prepayments](#feature-4-3) [4.4 Payment Schedule](#feature-4-4) [4.5 PO Number Tracking](#feature-4-5) [4.6 Multi-Currency Support](#feature-4-6)

PDF & Distribution

[5.1 Generate PDF](#feature-5-1) [5.2 Batch PDF Generation](#feature-5-2) [5.3 Generate PDF API](#feature-5-3) [5.4 Save PDF to Record](#feature-5-4) [5.5 PDF Customization](#feature-5-5) [5.6 Email Invoice](#feature-5-6) [5.7 Print Invoice](#feature-5-7) [5.8 Multi-Lingual PDF](#feature-5-8) [5.9 Expense Receipts on the PDF](#feature-5-9)

Accounting Integrations

[6.1 QuickBooks Online](#feature-6-1) [6.2 Xero](#feature-6-2) [6.3 Sage Intacct](#feature-6-3) [6.4 Accounting Seed](#feature-6-4)

---

## 1. Invoice Creation

### 1.1 Generate Invoice Tab

The central interface for creating new invoices from billable project data.

#### What it does

Provides a dedicated tab in the Klient PSA navigation where users configure and launch invoice generation. The tab presents all filtering and selection options needed to create one or more invoices.

#### Who it's for

Finance teams and billing administrators who create invoices on a regular billing cycle.

#### Why use it

Centralizes the invoice creation workflow in a single location, reducing the number of clicks and screens needed to generate accurate invoices.

![Klient PSA Generate Invoices tab showing Search By, date range, Search For, Approval Status, Region and Practice filters with the matching project list and Create Invoices button](https://klient.com/wp-content/uploads/2026/07/generate-invoice-r1-invoice-tab-filters-scaled.png)

#### How to Use It

1. Navigate to the **Generate Invoice** tab in the Klient PSA app.
2. Select **Project** or **Account** as the invoice basis.
3. Choose the desired projects or accounts from the selection list.
4. Configure date range, billing type, and other filters as needed.
5. Click **Generate** to create the invoice(s).

#### Tips

- The Generate Invoice tab remembers your most recent filter selections within the same session.
- Use the Account-based option when you need to consolidate multiple projects onto a single invoice.

### 1.2 Project-Based vs Account-Based Invoices

Two fundamental approaches to invoice generation that determine how billable items are grouped.

#### What it does

Project-Based invoicing creates one invoice per project, pulling all billable items from that project. Account-Based invoicing creates one invoice per account, consolidating billable items from all projects under that account.

#### Who it's for

Finance teams who need to align invoice structure with client billing agreements.

#### Why use it

Matches invoice output to contractual requirements. Some clients want per-project detail; others prefer a single consolidated invoice.

#### Key Differences

| Aspect | Project-Based | Account-Based |
| --- | --- | --- |
| Invoice grouping | One invoice per project | One invoice per account |
| Selection field | Select one or more projects | Select one or more accounts |
| Best for | Per-project billing agreements | Consolidated account billing |
| Line item source | Single project only | All projects under the account |

#### Tips

- Account-based invoices pull from all active projects under the selected account that have uninvoiced billable items within the date range.
- The invoice's `Krow__Project__c` lookup is populated for project-based invoices; for account-based invoices, the `Krow__Account__c` field is the primary reference.

### 1.3 Project & Account Selection

Select which projects or accounts to include when generating invoices.

#### What it does

Provides a searchable, multi-select list of projects or accounts (depending on your chosen basis) that have uninvoiced billable items. You can select one or many records to generate invoices for.

#### Who it's for

Finance teams and project managers running periodic billing cycles.

#### Why use it

Allows targeted invoice generation for specific projects or accounts rather than generating for everything at once.

#### How to Use It

1. On the Generate Invoice tab, choose **Project** or **Account** as the basis.
2. Use the search field to find specific records, or scroll through the list.
3. Select one or more records by clicking the checkbox next to each.
4. Selected records appear in the selection summary area.

#### Tips

- Only projects/accounts with uninvoiced billable data matching your filter criteria will appear in the list.
- Selecting multiple records enables batch invoice generation (see 1.8).

### 1.4 Billing Type Selection Filter

Filter which billing types to include in the generated invoice.

#### What it does

Limits the search to projects whose Billing Type has the selected Billing Method (for example Time & Expense, Fixed Fee or Retainer), or to time entries (Time), expense lines (Expense) or prepayments (Prepayment). Completed milestone tasks are returned with every value except Prepayment.

#### Who it's for

Finance teams managing projects with mixed billing arrangements.

#### Why use it

Enables selective invoicing when a project uses multiple billing methods and you need to invoice them on different schedules or separately.

#### How to Use It

1. On the Generate Invoice tab, locate the **Search For** filter.
2. Pick one value: **All** (default), **Time And Expense**, **Installment**, **Recurring**, **Immediate**, **Fixed Fee**, **Expense**, **Time**, **Prepayment** and, when searching by Project, **% Complete** and **Retainer**.
3. Only billable items matching the selected types will be included in the generated invoice.

#### Tips

- The filter defaults to **All**, which includes every billing type.
- With a billing method selected, expenses and completed milestone tasks are also limited to projects with that Billing Type.

### 1.5 Date Range Filtering (Start Date / End Date)

Restrict invoice generation to billable items within a specific date range.

#### What it does

Filters time entries, expense lines and Project Billing Lines by date so that only items falling within the specified Start Date and End Date are included on the invoice. Completed milestone tasks are not filtered by date. This is essential for period-based billing.

#### Who it's for

Finance teams running monthly, bi-weekly, or custom billing cycles.

#### Why use it

Ensures invoices accurately reflect work performed in a specific billing period, preventing overlap or missed entries.

#### How to Use It

1. On the Generate Invoice tab, enter a **Start Date** and **End Date**.
2. Timesheet entries with dates within this range will be included.
3. Expense lines with dates within this range will be included.
4. Project Billing Lines whose Date falls within this range will be included. Completed milestone tasks are included whatever their date.

#### Tips

- Start Date and End Date are both required, and the Start Date cannot be after the End Date.
- Items dated outside the range stay uninvoiced until a later run covers their dates.
- The date filter uses Date (`Krow__Date__c`) on time entries and Project Billing Lines, and Expense Date (`Krow__Expense_Date__c`) on expense lines.

### 1.6 Organization Selection

Select the billing organization for the generated invoice.

#### What it does

Specifies which Klient PSA organization record (`Krow__Organization__c`) the invoice is generated under. The organization determines default values such as currency, tax rates, invoice numbering prefix, and payment terms.

#### Who it's for

Companies operating multiple business units or legal entities that invoice under different organizations.

#### Why use it

Ensures invoices carry the correct branding, tax configuration, and numbering sequence for the issuing entity.

#### How to Use It

1. On the Generate Invoices tab, run a search to populate the results table.
2. Then, in each row of the results, select an Organization from the dropdown to choose which Organization will own the generated invoice for that Account or Project.
3. The selected organization's defaults (currency, tax, terms) will be applied to the new invoice.
4. If no organization is selected, the system will show an error message: "All selected project must have organization selected."

#### Tips

- Organization defaults can be overridden at the project level. See section 1.11 for the inheritance hierarchy.
- The organization's `Krow__Invoice_Number_Prefix__c` field controls the prefix used in auto-generated invoice numbers.

### 1.7 Approved Time Only / Approved Expenses Only Toggles

Control whether only approved time entries and expenses are included on invoices.

#### What it does

When set to Approved, the Approval Status filter restricts invoice generation to entries that have completed the Klient PSA approval workflow. This applies to both timesheet entries and expense lines simultaneously — only entries with an Approved status are pulled into the generated invoice.

Set it to Not Approved to surface entries still pending approval (typically used for review or reconciliation, not for routine invoicing).

#### Who it's for

Organizations that require manager sign-off on time and expenses before billing clients.

#### Why use it

Prevents unapproved or disputed time and expenses from being billed, ensuring invoice accuracy and compliance with internal controls.

#### How to Use It

1. On the Generate Invoices tab, set Approval Status to Approved to include only approved time and expense entries in the invoice.
2. Set it to Not Approved if you want to invoice unapproved entries (uncommon — typically used for review or reconciliation only).

#### Tips

- The Approval Status filter is a single dropdown that applies to time and expenses together. They cannot be filtered independently — selecting Approved restricts both time entries and expense lines to approved-only in the same operation.
- The Approval Status dropdown has no "off" state — only Approved or Not Approved. If your organization does not use approval workflows, select Not Approved to include entries that haven't been routed through approval, since unapproved is their default state.
- The approval status is checked on the `Krow__Timesheet__c` record's `Krow__Approval_Status__c` field.

### 1.8 Batch Invoice Generation

Generate multiple invoices at once by selecting multiple projects or accounts.

#### What it does

When you select multiple projects or accounts on the Generate Invoice tab and click Generate, the system creates one invoice per selected record in a single batch operation. This runs via the `InvoiceGenerationBatch` Apex class.

#### Who it's for

Finance teams running end-of-period billing cycles across many projects or accounts.

#### Why use it

Dramatically reduces the time required to generate invoices for large portfolios. Instead of creating invoices one by one, generate them all in a single action.

#### How to Use It

1. On the Generate Invoice tab, select multiple projects or accounts.
2. Configure your date range, billing type, and other filters.
3. Click **Generate**. The system creates one invoice per selected record.
4. The Created Invoices table shows all generated invoices.

#### Tips

- Batch generation uses the `InvoiceGenerationBatch` Apex batch class, which processes records asynchronously for large volumes.
- Each invoice inherits default values from its respective project or account (see 1.11).
- If any individual invoice fails to generate (e.g., no billable items), the remaining invoices still complete successfully.

### 1.9 GenerateInvoiceAPI Invocable Action

Programmatically generate invoices from Salesforce Flows and automation.

#### What it does

The `GenerateInvoiceAPI` is an Invocable Apex action that can be called from Salesforce Flows, Process Builder, or other automation tools. It accepts the same parameters as the Generate Invoice tab (project/account IDs, date range, billing type, and an optional Invoice Date) and returns the created invoice record IDs.

#### Who it's for

Salesforce administrators and developers building automated billing workflows.

#### Why use it

Enables fully automated invoice generation triggered by events such as project milestones, scheduled dates, or custom business logic without manual intervention.

#### How to Use It

1. In a Salesforce Flow, add an **Action** element.
2. Search for the **GenerateInvoiceAPI** invocable action.
3. Configure the input parameters: project or account IDs, start date, end date, billing type, and other options. Set **Invoice Date** to date the invoices; leave it blank to date them today (see 1.15).
4. The action returns the IDs of the generated `Krow__Invoice__c` records.

#### Tips

- The API supports the same filters available on the Generate Invoice tab, including Approval Status and organization selection.
- Use this in combination with Scheduled Flows to automate monthly billing cycles.
- Error handling in the Flow should account for cases where no billable items exist for the given parameters.

### 1.10 Email Notification Options

Configure when email notifications are sent during invoice generation.

#### What it does

Controls whether and when email notifications are sent to project stakeholders after invoice generation. Options include: **Always**, **At Least One** (send only if at least one invoice is generated), **At Least Two** (send only if two or more invoices are generated), and **Never**.

#### Who it's for

Finance administrators who want to control notification volume during batch invoice runs.

#### Why use it

Prevents notification overload during large batch runs while still alerting stakeholders when invoices are created.

#### Options

| Option | Behavior |
| --- | --- |
| Always | Send email notification for every invoice generated |
| At Least One | Send notification only if at least one invoice was created |
| At Least Two | Send notification only if two or more invoices were created |
| Never | Suppress all email notifications |

#### Tips

- The default setting is configurable at the organization level.
- Email notifications use the organization's configured email template and sender address.

### 1.11 Default Values Inheritance

Understand how invoice field defaults cascade from Account to Organization to Project.

#### What it does

When generating an invoice, certain field values (such as payment terms, tax rates, currency, and invoice numbering) are inherited from a hierarchy: Project settings override Organization settings, which override Account settings. This ensures invoices carry the most specific configuration available.

#### Who it's for

Administrators configuring billing defaults and finance teams troubleshooting invoice field values.

#### Why use it

Reduces manual data entry by automatically applying the correct billing configuration. Set defaults once at the organization level and override only where needed at the project level.

#### Inheritance Hierarchy

Values are applied in this order of precedence (highest to lowest):

1. **Project** (`Krow__Project__c`) — Most specific. If a value is set here, it takes priority.
2. **Organization** (`Krow__Organization__c`) — Applied if the project field is blank.
3. **Account** (standard Account object) — Applied as the fallback if both project and organization fields are blank.

#### Fields That Inherit

- Payment terms and due date calculation
- Tax rates (`Krow__Tax__c`, `Krow__Tax_2__c`)
- Currency (`Krow__Currency__c`)
- Invoice number prefix
- PO Number

#### Tips

- Review the project record first when troubleshooting unexpected invoice values, as project-level settings always win.
- Organization-level defaults are the most efficient way to manage billing configuration across many projects.

### 1.12 Async Invoice Generation Mode

Generate invoices asynchronously for better performance with large data volumes.

#### What it does

When enabled, invoice generation runs as an asynchronous batch process rather than synchronously. This prevents timeouts when generating invoices for projects with large numbers of timesheet entries or expense lines.

#### Who it's for

Organizations with high-volume billing data or those experiencing timeout issues during invoice generation.

#### Why use it

Ensures reliable invoice generation regardless of data volume. The async mode processes records in batches, avoiding Salesforce governor limits.

#### How to Use It

1. Async Mode is enabled by an admin via the Enable Generate Invoice In Async Mode checkbox on the Klient Configuration custom setting. When enabled, all invoice generation runs through async batches.
2. Async mode runs silently in the background. Once all line items have been created, the All Lines Generated (Krow__All_Lines_Generated__c) checkbox on the invoice record is set to true — use this as the completion indicator.
3. The invoice records appear in the invoice list immediately, since the parent Invoice records are created synchronously. However, the invoice line items, expense items, and fixed-fee items are inserted asynchronously, so invoices may show header information without line-item detail until the All Lines Generated checkbox is set to true on the invoice record (typically a few minutes for large runs).

#### Tips

- Async generation uses the `InvoiceGenerationBatch` Apex batch class.
- You can monitor the batch job progress in Salesforce Setup under **Apex Jobs**.
- For very large batch runs, consider splitting into smaller groups to improve processing time.

### 1.13 Search Bar Scope Filters (Region, Practice, Organization)

Narrow the search results to the projects that fall within your own region, practice, or legal entity before you invoice them.

#### What it does

Adds three optional multi-select filters to the Generate Invoice search bar, in the order **Region** → **Practice** → **Organization**. Each one restricts the search results to projects carrying the values you pick, so the batch you act on contains only the work you are accountable for.

#### Who it's for

Companies that split billing responsibility across regions, delivery practices, or several legal entities, where a different person owns the billing run for each.

#### Why use it

Without these filters every billing owner sees one mixed batch and has to hand-pick the right rows each cycle, which is where mis-billing starts. Filtering first means a filtered-out project can never reach the generated invoice.

#### How to Use It

1. On the **Generate Invoice** tab, set your search criteria as usual (basis, dates, Search For, Approval Status).
2. Optionally pick one or more values in **Region**, **Practice**, and **Organization (optional)**. Within a single filter the values are combined with OR — projects belonging to *any* selected value are returned. Across the three filters the conditions are combined with AND, so results match all of your choices.
3. Click **Search**. Your selection stays applied through **Search** and **Create Invoices**; **Reset** clears all three together.

#### Tips

- While a filter is in use, projects with **no value set** for that field are left out of the results. This applies equally to Region, Practice, and Organization.
- When you search by **Account**, the account line is still shown, but only its projects from the selected scope are billed.
- The filters are respected whether invoices are created immediately or in the background (*Enable Generate Invoice In Async Mode*) — the finished invoice never contains lines from a project you filtered out.
- Select **exactly one** organization and each result row's **Organization** column is filled in with it automatically, so you no longer set it row by row. Select several and the column is left blank for you to choose (see [1.6 Organization Selection](#feature-1-6)).
- Organizations are listed in **alphabetical order**, both in this filter and in the Organization column on the result rows.
- The **Organization** filter lists your existing organizations with vendors excluded, and appears only for users with access to Organization information. It is **hidden entirely** when your company has only one organization.

#### Not the same as the Organization column

The **Organization** filter on the search bar decides *which projects are returned*. The **Organization** dropdown in each result row ([1.6](#feature-1-6)) decides *which entity owns the invoice that gets created*. Picking a single organization in the filter pre-fills that column for you.

### 1.14 Generation Integrity and Recovery

Invoice generation completes fully or not at all, and an invoice that could not be completed tells you why.

#### What it does

An invoice's lines are created only if every time entry behind them is safely confirmed. If any entry cannot be confirmed, none of that invoice's lines are created, and any entries already marked as invoiced for it are handed back — so the same hours can never reach a second invoice. This applies to every generation path: bulk, standard generation, and regeneration triggered by changing an invoice's project or its approved-only options.

#### Who it's for

Finance teams who need certainty that an invoice reflects exactly the work it claims, and administrators diagnosing why an invoice did not complete.

#### Why use it

Prevents billing a customer twice for the same hours, and makes an incomplete invoice visible instead of silently wrong.

#### When an Invoice Cannot Be Completed

- **Status** (`Krow__Status__c`) is set to **Error**, so incomplete invoices stand out in list views and reports.
- **Sync Result** (`Krow__Sync_Result__c`) carries a readable reason naming what blocked it, including the specific validation rule.
- **All Lines Generated** (`Krow__All_Lines_Generated__c`) stays unticked, so the invoice is not mistaken for complete.
- An invoice already **Sent**, **Posted** or **Paid** keeps its status — only the reason is recorded in Sync Result, so a finalised invoice is never moved backwards.

#### How to Use It

1. Open the invoice and read **Sync Result** to see what blocked it.
2. Clear the blocker — usually a validation rule an administrator can change.
3. From the action menu at the top right of the invoice, under the arrow, choose **Generate Missing Line Items**.
4. Only the entries still missing are pulled in. Lines already on the invoice are never duplicated, so the action is safe to run more than once.

#### Tips

- Read Sync Result before retrying — it names the blocker rather than making you search for it.
- Generated invoices record the Approval Status you generated against rather than inheriting the organization's **Invoice Approved Time Only** and **Invoice Approved Expenses Only** defaults, because **Generate Missing Line Items** reads that value to rebuild the correct scope. Manually created invoices still inherit the organization defaults (see 1.11).
- Invoices created before release 51.12 still carry the previous flag value, so running **Generate Missing Line Items** on one of those can rebuild the wrong scope.

### 1.15 Invoice Date

Choose the date stamped on the invoices you generate, from the Generate Invoice page or from a Flow.

#### What it does

Sets the Invoice Date (`Krow__Invoice_Date__c`) on every invoice created in the run. The Due Date is calculated from it using the Payment Terms (see 4.4), and the fixed-fee lines generated for milestones, % Complete and retainer overage are dated with it too. When the Invoice Date is left blank, invoices are dated today.

#### Who it's for

Finance teams that close a billing period after it ends, bill in advance, or run invoicing on a schedule that does not fall on the invoice date.

#### Why use it

Invoices carry the accounting date they belong to, and their Due Date follows from that date instead of from the day the run happened.

#### How to Use It

1. On the Generate Invoice tab, find **Invoice Date** in the search criteria, next to **End Date**. It starts at today's date.
2. Change it to the date the invoices should carry.
3. Click **Search**, select the projects or accounts, then click **Create Invoices**.
4. In a Flow, set the optional **Invoice Date** input of the **Generate Invoices API** action (see 1.9).

#### Tips

- Invoice Date does not filter what is billed: Start Date and End Date still decide which items are included (see 1.5).
- Any date is accepted, including one before the End Date (for example for prepaid or retainer billing) or in the future.
- Clearing the field, or not passing the input in a Flow, dates the invoices today.
- Project Billing Lines keep their own Date on the invoice; only milestone, % Complete and retainer overage lines take the Invoice Date.

## 2. Invoice Workspace

### 2.1 Invoice Workspace Component

The primary interface for viewing and managing invoice details after generation.

#### What it does

The Invoice Workspace is a Lightning Web Component (`invoiceWorkspaceComponent`) embedded on the `Krow__Invoice__c` record page. It provides a consolidated view of all invoice line items organized in collapsible accordion sections, along with header fields and a financial summary.

#### Who it's for

Finance teams, project managers, and anyone reviewing or editing invoice details.

#### Why use it

Provides a single-screen view of the complete invoice without navigating to related lists. Users can include, exclude, or write off line items directly from the workspace.

![Klient PSA Invoice Workspace component displaying labor, expense, fixed fee, and additional line item accordion sections with totals](https://klient.com/wp-content/uploads/2026/07/generate-invoice-f1-invoice-workspace-accordions.png)

#### How to Use It

1. Navigate to a `Krow__Invoice__c` record.
2. The Invoice Workspace component displays automatically on the record page.
3. Expand or collapse accordion sections to view line items by category.
4. Use the action buttons on individual lines to include, un-include, or write off items.

#### Tips

- The workspace updates dynamically when you include or exclude line items, recalculating totals in real time.
- The component is configured via the Lightning App Builder and can be positioned on any section of the record page.

### 2.2 Invoice Header Field Set Display

Configurable header section showing key invoice fields at the top of the workspace.

#### What it does

Displays a set of key invoice fields (such as invoice number, date, status, account, and total) at the top of the Invoice Workspace. The fields shown are controlled by a Salesforce field set on the `Krow__Invoice__c` object.

#### Who it's for

Administrators customizing the workspace layout and users needing quick access to invoice header information.

#### Why use it

Puts the most important invoice metadata front and center without requiring users to scroll or navigate to the record detail section.

#### How to Use It

1. The header fields display automatically at the top of the workspace component.
2. To customize which fields appear, modify the Invoice Header field set on the `Krow__Invoice__c` object in Salesforce Setup.

#### Tips

- Common fields to include: `Krow__Invoice_Number__c`, `Krow__Invoice_Date__c`, `Krow__Status__c`, `Krow__Invoice_Total__c`, and `Krow__Due_Date__c`.
- Keep the field set concise (5-8 fields) for optimal readability.

### 2.3 Invoice Line Items Accordion (Labor / Time)

Collapsible section displaying all time-based invoice line items.

#### What it does

Shows all `Krow__Invoice_Line_Item__c` records associated with the invoice. Each line represents a timesheet entry or aggregated time record, displaying the resource name, hours, bill rate, and amount. Lines can be individually included, excluded, or written off.

#### Who it's for

Finance teams reviewing labor charges and project managers verifying billed hours.

#### Why use it

Provides granular visibility into what time is being billed, enabling line-by-line review and adjustment before finalizing the invoice.

#### Key Fields Displayed

- **Resource** — The person who logged the time
- **Hours** — Number of billable hours
- **Bill Rate** — Hourly rate applied
- **Amount** — Total line amount (hours x rate)
- **Date** — Date of the time entry
- **Description** — Work description from the timesheet

#### Tips

- Click the accordion header to expand or collapse the labor section.
- The line count is displayed in the accordion header for quick reference.

### 2.4 Expense Items Accordion

Collapsible section displaying all expense-based invoice items.

#### What it does

Shows all `Krow__Invoice_Expense_Item__c` records on the invoice. Each line represents an expense entry, displaying the expense type, amount, date, and description. Supports the same include/exclude and write-off actions as labor lines.

#### Who it's for

Finance teams reviewing reimbursable expenses and project managers verifying expense claims.

#### Why use it

Enables detailed review of expense charges before sending the invoice to the client, ensuring only valid and approved expenses are billed.

#### Key Fields Displayed

- **Expense Type** — Category of the expense (travel, meals, etc.)
- **Amount** — Expense amount
- **Date** — Date the expense was incurred
- **Description** — Details about the expense
- **Receipt** — Indicates if a receipt is attached

#### Tips

- Expense items are sourced from `Krow__Expense_Line__c` records linked to the project.
- If the selected Approval Status is "Approved" during invoice generation, only approved expense lines appear here.

### 2.5 Fixed Fee Items Accordion

Collapsible section displaying fixed fee and milestone-based invoice items.

#### What it does

Shows all `Krow__Invoice_Fixed_Fee_Item__c` records on the invoice. They come from completed milestone tasks, from the project’s Project Billing Lines and from the other fixed-amount billing methods (such as % Complete or Retainer), or are added by hand; lines added by hand start with Include unticked. Each row shows Include, Written Off, Name, Date, Description, Quantity and Amount.

#### Who it's for

Finance teams and project managers managing fixed-price engagements.

#### Why use it

Lets you review every fixed amount on the invoice, for example from a completed milestone or a scheduled billing line, and include or exclude each one.

#### Key Fields Displayed

- **Include** — Whether the line counts on the invoice
- **Date** — For a billing line, its Date; for a milestone, the invoice's Invoice Date (see 1.15)
- **Description** — For a billing line, its Description; for a milestone, the task’s name
- **Amount** — The amount billed, for example the Milestone Payment or the billing line’s Amount

#### Tips

- On Fixed Fee projects, fixed fee items come from Project Billing Lines (`Krow__Project_Billing_Line__c`) that are not yet invoiced and whose Date falls within the invoice dates, and from completed milestone tasks with a Milestone Payment that are not yet invoiced, whatever their date.
- Billing lines have no completed status: their Date decides which invoice picks them up.

### 2.6 Additional Line Items Accordion

Collapsible section for manually added or system-generated additional charges.

#### What it does

Shows all `Krow__Invoice_Additional_Item__c` records on the invoice. These can include write-off adjustments, manual additions, discounts, or other charges not derived from time or expense entries. Additional items are also created automatically by the write-off process.

#### Who it's for

Finance teams making adjustments to invoices and reviewing write-off entries.

#### Why use it

Provides a dedicated section for non-standard charges and adjustments, keeping them separate from core billing data for audit clarity.

#### Key Fields Displayed

- **Description** — Explanation of the additional item
- **Amount** — Charge or credit amount
- **Type** — Category (e.g., write-off, adjustment, additional charge)

#### Tips

- Write-off actions on labor or expense lines automatically create corresponding additional items with negative amounts.
- Additional items can also be created manually for ad-hoc charges or credits.

### 2.7 Include / Un-Include Lines

Control which line items are included on the invoice and affect the invoice total.

#### What it does

The Include action adds a line item to the invoice calculation. The Un-Include action removes it. Un-included lines remain visible on the invoice record but do not count toward the invoice total. Un-including a line also releases the underlying source record (timesheet entry, expense line) so it becomes available for future invoices.

#### Who it's for

Finance teams adjusting invoice line items before finalization.

#### Why use it

Provides granular control over what appears on the final invoice without deleting data. Un-included items can be picked up by a future invoice generation.

#### How to Use It

1. In the Invoice Workspace, expand the relevant accordion section.
2. Locate the line item to include or un-include.
3. Click the **Include** or **Un-Include** action button on the line.
4. The invoice total recalculates automatically.

#### Implications

| Action | Effect on Invoice | Effect on Source Record |
| --- | --- | --- |
| Include | Line amount added to invoice total | Source record marked as invoiced |
| Un-Include | Line amount removed from invoice total | Source record released for future invoicing |

#### Tips

- Un-including a line is non-destructive. The line item record is preserved on the invoice for reference.
- Bulk include/un-include operations are available by selecting multiple lines.

### 2.8 Write-Off / Un-Write-Off Lines

Write off line items that should not be billed but need to be tracked for reporting.

#### What it does

The Write-Off action marks a line item as written off, removing its amount from the invoice total and creating a corresponding `Krow__Invoice_Additional_Item__c` record that documents the write-off. The source record (timesheet entry, expense line) is marked as written off and will not appear on future invoices. Un-Write-Off reverses this process.

#### Who it's for

Finance teams and project managers handling non-billable adjustments, goodwill credits, or scope disputes.

#### Why use it

Tracks write-offs for financial reporting and project profitability analysis while keeping the invoice total accurate. Written-off amounts are preserved for audit trails.

#### How to Use It

1. In the Invoice Workspace, expand the relevant accordion section.
2. Locate the line item to write off.
3. Click the **Write-Off** action button.
4. The line is marked as written off, and an additional item is created to document the adjustment.
5. To reverse, click **Un-Write-Off** on the written-off line.

#### Implications

| Action | Effect on Invoice | Effect on Source Record | Additional Items |
| --- | --- | --- | --- |
| Write-Off | Amount removed from total | Marked as written off; excluded from future invoices | Write-off additional item created |
| Un-Write-Off | Amount restored to total | Write-off flag cleared; available again | Write-off additional item removed |

#### Tips

- Write-offs differ from un-includes: written-off items are permanently excluded from future billing, while un-included items are released for future invoicing.
- Use write-off reports to track revenue leakage and project margin impacts.

### 2.9 Amount & Hours Summary Display

Real-time financial summary showing invoice totals and hours breakdown.

#### What it does

Displays a summary panel in the Invoice Workspace showing key financial metrics: total invoice amount (`Krow__Invoice_Amount__c`), total hours, tax amounts, discounts, and the final invoice total (`Krow__Invoice_Total__c`). The summary updates dynamically as lines are included, excluded, or written off.

#### Who it's for

Anyone reviewing invoice financials at a glance.

#### Why use it

Provides immediate visibility into the invoice's financial impact without needing to manually sum line items.

#### Summary Fields

- **Labor Amount** — Total from included time line items
- **Expense Amount** — Total from included expense items
- **Fixed Fee Amount** — Total from included fixed fee items
- **Additional Amount** — Total from additional items (including write-offs)
- **Subtotal** — Sum of all included line items before tax and discount
- **Tax** — Calculated tax amount
- **Discount** — Applied discount amount
- **Invoice Total** — Final amount due
- **Total Hours** — Sum of hours from included time line items

#### Tips

- The summary recalculates in real time as you make changes in the workspace.
- Compare the labor amount to total hours to quickly verify the effective blended rate.

## 3. What Gets Invoiced (by Billing Method)

### 3.1 Time & Expense

Invoice generation for projects billed by actual hours and rates.

#### What it does

For projects with a Time & Expense Billing Type, or with no Billing Type, invoice generation pulls all billable timesheet entries within the selected date range. Each entry creates an `Krow__Invoice_Line_Item__c` record with the resource's bill rate applied. Non-billable entries are excluded. The bill rate is determined by the rate hierarchy: task-level rate, project assignment rate, resource default rate, or project default rate.

#### Who it's for

Organizations billing clients for actual time spent on project work.

#### Why use it

Automatically converts tracked time into invoice line items with the correct rates, eliminating manual calculation and rate lookup.

#### What Gets Included

- Timesheet entries where `Krow__Billable__c` is true
- Entries within the specified date range
- Entries matching the approval filter (if the selected Approval Status is "Approved")
- Entries not already invoiced or written off

#### Bill Rate Hierarchy

1. Task-level bill rate (if configured)
2. Project assignment bill rate
3. Resource default bill rate
4. Project default bill rate

#### Tips

- Non-billable time entries are never included on invoices regardless of filters.
- Review bill rates on project assignments before generating invoices to ensure accuracy.

### 3.2 Fixed Fee

Invoice generation for fixed-price projects billed by milestone, on a schedule (for example monthly), or both.

#### What it does

For Fixed Fee projects, invoice generation creates an Invoice Fixed-Fee Item (`Krow__Invoice_Fixed_Fee_Item__c`) for each completed milestone task with a Milestone Payment that is not yet invoiced, whatever its date, and for each Project Billing Line (`Krow__Project_Billing_Line__c`) that is not yet invoiced and whose Date falls within the invoice Start Date and End Date. A new Fixed Fee project gets no Project Billing or billing lines unless Create Contract is ticked, which adds one Project Billing with one line for the full amount; otherwise add a Project Billing on the project and its billing lines yourself.

#### Who it's for

Organizations with fixed-price contracts billing on deliverable completion.

#### Why use it

Bills fixed-price work on delivery (milestones), on a schedule such as monthly amounts (billing lines), or a mix, so billing follows the contract terms.

#### What Gets Included

- Project Billing Lines whose Date falls within the invoice Start Date and End Date
- Milestone tasks with Status Completed and a Milestone Payment, whatever their date
- Only items not already invoiced (Invoiced unticked)

#### Tips

- Set milestone tasks to Completed before you generate the invoice.
- To bill a fixed fee in monthly amounts, add one Project Billing Line per month with its Date and Amount; each month’s invoice picks up the line dated in that month. If Create Contract already added a line for the full amount, change it to the first month’s amount instead of adding another.

### 3.3 Retainer

Invoice generation for projects with a Retainer Billing Type: a fixed amount each period, plus any overage.

#### What it does

For projects whose Billing Type has the Billing Method Retainer, invoice generation bills each not-yet-invoiced Project Billing Line (`Krow__Project_Billing_Line__c`) of the invoice period as an Invoice Fixed-Fee Item (`Krow__Invoice_Fixed_Fee_Item__c`) for the line’s full Amount, and ticks the line’s Invoiced. When Bill On Overage (`Krow__Bill_On_Overage__c`) is ticked on the Project Billing, billable time above the retainer is billed as a second Invoice Fixed-Fee Item. No retainer balance is kept: if billable time is below the retainer, the full Amount is still billed.

#### Who it's for

Organizations that bill clients an agreed retainer amount every month or year.

#### Why use it

Bills the agreed retainer every period without manual entry, and adds overage when the client uses more than the retainer covers.

#### How Retainer Billing Works

1. On the project, add a Project Billing (`Krow__Project_Billing__c`) with an Amount, a Start Date, an End Date and a Recurring Period (`Krow__Recurring_Period__c`) of Monthly or Annually (Weekly is rejected for Retainer). One Project Billing Line is created per month or year between those dates, each with a Date, an End Date and the Project Billing’s Amount.
2. On the Generate Invoices tab, search by Project with Search For set to **All** or **Retainer**. Monthly lines are picked up when their Date falls in the months of the invoice Start Date and End Date; Annually lines when their Date to End Date overlaps those dates.
3. Each line not yet invoiced becomes an Invoice Fixed-Fee Item for the line’s Amount, described “Retainer Payment” unless the line has a Description, and the line’s Invoiced is ticked.
4. With Bill On Overage ticked and Pre Paid Hours Limit (`Krow__Pre_Paid_Hours_Limit__c`) blank or 0: if the billable time amount in the line’s period is above the line’s Amount, the difference is billed as a second Invoice Fixed-Fee Item, “OVER the prepaid amount”.
5. With Bill On Overage ticked and a Pre Paid Hours Limit: hours above the limit are billed at the Excess Rate (`Krow__Excess_Rate__c`), or at the time entries’ bill rates when Excess Rate is blank or 0, as an Invoice Fixed-Fee Item “Excess of Retainer”.
6. The overage billed is saved in the line’s Overage Amount (`Krow__Overage_Amount__c`); a later run bills only overage above that amount.

#### Tips

- Billable time on a Retainer project is not added as Invoice Line Items; it only counts toward the overage. Billable expenses are still invoiced.
- Billing lines of Retainer projects are left out of the regular billing-line search, so each one is billed once, by the retainer logic.
- A Retainer billing line with no End Date is billed for its Amount when its Date is within the invoice dates, with no overage check.

### 3.4 Expenses

How expense lines are included on invoices across all billing methods.

#### What it does

Expense lines (Krow__Expense_Line__c) that are marked as billable are included on invoices as Invoice Expense Item (Krow__Invoice_Expense_Item__c) records. Expense inclusion is independent of the project's billing method — all billing methods add billable expenses to the invoice. If the selected Approval Status is "Approved", only approved expense lines are included.

#### Who it's for

Organizations that pass through project expenses to clients.

#### Why use it

Ensures reimbursable expenses are captured on invoices alongside labor and fixed fee charges without manual entry.

#### What Gets Included

- Expense lines where billable flag is true
- Lines within the specified date range
- Lines matching the approval filter (if the selected Approval Status is "Approved")
- Lines not already invoiced or written off
- Receipts are linked to expense items for reference, and can be printed with the invoice PDF — including PDF receipts (see 5.9)

#### Tips

- Expenses follow the Search For filter: with a billing method selected, only expenses on projects with that Billing Type are returned, and with Time or Prepayment no expenses are returned.
- Review expense markup settings on the project if your organization applies a markup percentage to reimbursable expenses.

### 3.5 Invoice Status Workflow

The lifecycle of an invoice from creation to payment.

#### What it does

Every `Krow__Invoice__c` record follows a status workflow tracked by the `Krow__Status__c` field. The standard statuses are: **Draft**, **Approved**, **Sent**, and **Paid**. Each status change can trigger automation such as sending the invoice PDF or updating accounting integrations.

#### Who it's for

Finance teams managing the complete invoice lifecycle.

#### Why use it

Provides clear visibility into where each invoice stands in the billing cycle, enabling efficient follow-up and cash flow management.

#### Status Definitions

| Status | Description | Typical Actions |
| --- | --- | --- |
| Draft | Invoice has been generated and is under review | Edit lines, include/exclude items, adjust amounts |
| Approved | Invoice has been reviewed and approved for sending | Generate PDF, prepare for distribution |
| Sent | Invoice has been sent to the client | Track payment, send reminders |
| Paid | Payment has been received | Record payment, close invoice |

#### Tips

- Status transitions can be automated using Salesforce Flows triggered by the `Krow__Status__c` field change.
- Line items can only be modified (include/exclude/write-off) while the invoice is in Draft status.

### 3.6 Invoice Numbering

Automatic invoice number generation with configurable prefix and sequence.

#### What it does

Each invoice receives an auto-generated invoice number stored in `Krow__Invoice_Number__c`. The number consists of a configurable prefix (set at the organization level) followed by an auto-incrementing sequence number. This ensures unique, sequential invoice numbering.

#### Who it's for

Finance teams and administrators managing invoice numbering compliance.

#### Why use it

Ensures compliant, sequential invoice numbering without manual assignment, meeting accounting and audit requirements.

#### How It Works

1. The organization record defines the invoice number prefix via `Krow__Invoice_Number_Prefix__c`.
2. When an invoice is generated, the system appends the next sequence number to the prefix.
3. The full invoice number (e.g., "INV-00042") is stored in `Krow__Invoice_Number__c`.

#### Tips

- Different organizations can have different prefixes, enabling separate numbering sequences per business unit.
- The sequence number auto-increments and cannot be manually reset from the UI. Contact your administrator for sequence adjustments.

### 3.7 Information-Only Time Entry Lines

Billable time listed on the invoice for reference on billing methods other than Time & Expense, and the Billing Type option that turns it off.

#### What it does

On projects whose Billing Type uses a billing method other than Time & Expense — Fixed Fee, % Complete, Immediate, Installment — invoice generation also creates `Krow__Invoice_Line_Item__c` records for the project's approved billable time with the Include flag set to **false**. They appear in the Labor / Time accordion (2.3) for reference and do not contribute to the invoice total. The **Do Not Create Time Entry Invoice Lines** checkbox on the Billing Type stops them from being created at all.

#### Who it's for

Finance teams on fixed-price contracts — either those who want the delivered hours visible behind the agreed amount, or those whose invoices should show nothing but the amount itself.

#### Why use it

Lets each Billing Type decide whether the underlying time is shown, so one org can support both invoice styles side by side.

#### How It Works

1. Time & Expense projects are excluded — their billable time is invoiced as included lines instead (see 3.1).
2. For every other billing method, approved billable timesheet splits within the invoice date range are written as invoice line items with Include = false.
3. When **Do Not Create Time Entry Invoice Lines** (`Krow__Skip_Time_Entry_Invoice_Lines__c`) is checked on the Billing Type, those lines are skipped for every project using that Billing Type.
4. The setting affects only the information-only time lines. Fixed fee items, expense items, and additional items are created as normal.

#### Tips

- The checkbox is unchecked by default, so the lines are created unless a Billing Type explicitly opts out.
- Because the setting lives on the Billing Type, keep two Fixed Fee Billing Types when some projects should show the time and others should not.
- The setting applies at generation time. Invoices created earlier keep their existing lines — regenerate the invoice to apply a change.
- Individual lines can also be excluded after the fact from the Invoice Workspace (see 2.7), but the Billing Type option avoids creating them in the first place.

## 4. Invoice Financial Details

### 4.1 Tax Calculation

Apply one or two tax rates to invoice amounts.

#### What it does

Klient PSA supports two tax fields on invoices: `Krow__Tax__c` (primary tax percentage) and `Krow__Tax_2__c` (secondary tax percentage). Tax is calculated on the invoice subtotal (after discounts, if applicable) and added to determine the final invoice total.

#### Who it's for

Organizations operating in jurisdictions with single or dual tax requirements (e.g., GST + PST, or VAT).

#### Why use it

Automates tax calculation based on configured rates, ensuring invoices comply with local tax regulations.

#### How It Works

1. Tax rates are inherited from the project, organization, or account (see 1.11).
2. `Krow__Tax__c` stores the primary tax percentage.
3. `Krow__Tax_2__c` stores the secondary tax percentage (optional).
4. Both taxes are calculated on the invoice subtotal and added to the total.

#### Tips

- Tax rates can be overridden on individual invoices after generation if needed.
- Set default tax rates at the organization level to avoid configuring them per project.

### 4.2 Discount

Apply percentage or fixed-amount discounts to invoices.

#### What it does

The `Krow__Discount__c` field on the invoice allows applying a discount to the invoice subtotal. Discounts reduce the taxable amount and are reflected in the final invoice total and PDF output.

#### Who it's for

Finance teams applying negotiated discounts, promotional pricing, or goodwill credits.

#### Why use it

Provides a transparent way to apply discounts that flows through to tax calculations and the final invoice PDF.

#### How to Use It

1. Open the invoice record or use the Invoice Workspace.
2. Enter the discount value in the `Krow__Discount__c` field.
3. The invoice total recalculates to reflect the discount.

#### Tips

- Discounts are applied before tax calculation, reducing the taxable subtotal.
- The discount amount appears as a separate line on the generated PDF for client transparency.

### 4.3 Prepayments

Invoice a prepayment up front, then apply its balance to later invoices.

#### What it does

A Prepayment (`Krow__Prepayment__c`) holds money billed in advance for an account. Its Balance Amount (`Krow__Balance_Amount__c`) goes up when the prepayment is invoiced and down when you apply it to an invoice with **Apply Prepayment**, which adds a negative line that reduces what the client owes.

#### Who it's for

Finance teams managing prepaid service agreements.

#### Why use it

Tracks how much of each prepayment is left and applies it across invoicing cycles.

#### How It Works

1. On the project, use **Create Prepayment** and enter a Prepayment % of Expected Revenue or a Prepayment $ amount, and the % Applied to each invoice. This creates the Prepayment (Account and Initial Project from the project) and a Project Billing with one Project Billing Line dated today, with Is Prepayment? (`Krow__Is_Prepayment__c`) ticked and Applying to Prepayment (`Krow__Applying_to_Prepayment__c`) set.
2. On the Generate Invoices tab, Search For **Prepayment** returns prepayment lines not yet invoiced whose Project Billing Start Date and End Date fall within the invoice dates. Each becomes an Invoice Fixed-Fee Item with Is Prepayment? ticked, which adds its Amount to the Prepayment’s Debit Amount (`Krow__Debit_Amount__c`).
3. On a later invoice, use **Apply Prepayment** and pick a Prepayment of the invoice’s Invoice Account with a Balance Amount above 0. It proposes the Invoice Subtotal × % Applied To Each Invoice (100% when blank or 0), capped at the Balance Amount; you can change the amount, but not above the subtotal or the balance.
4. It adds an Invoice Additional Item (`Krow__Invoice_Additional_Item__c`) for the negative amount, with From Prepayment? ticked and the description “Applying prepayment (Prepayment balance: …)”. This amount goes to the Credit Amount (`Krow__Credit_Amount__c`), and Balance Amount = Debit Amount + Credit Amount.

#### Tips

- Invoice generation does not apply prepayments by itself: use Apply Prepayment on each invoice.
- Apply Prepayment lists only Prepayments whose Account is the invoice’s Invoice Account.
- The balance is recalculated when these invoice items are added, deleted or change amount, and with **Update Balance** on the Prepayment.

### 4.4 Payment Schedule & Due Date Calculation

Automatic calculation of invoice due dates based on payment terms.

#### What it does

The invoice due date (`Krow__Due_Date__c`) is automatically calculated based on the invoice date (`Krow__Invoice_Date__c`) plus the configured payment terms (e.g., Net 30, Net 60). Payment terms are inherited from the default values hierarchy (see 1.11).

#### Who it's for

Finance teams managing accounts receivable and payment collection.

#### Why use it

Automates due date calculation to ensure consistent payment terms across all invoices, supporting cash flow forecasting.

#### How It Works

1. The invoice date is set during generation: the Invoice Date chosen on the Generate Invoice tab or passed to the API, or today when it is left blank (see 1.15).
2. Payment terms are inherited from the project, organization, or account.
3. The due date is calculated as invoice date plus the number of days in the payment terms.

#### Tips

- The due date can be manually overridden on individual invoices if needed.
- Use Salesforce reports to track overdue invoices by comparing the due date to the current date.

### 4.5 PO Number Tracking

Track client purchase order numbers on invoices.

#### What it does

The PO Number field on the invoice stores the client's purchase order reference. This value can be inherited from the project or account, or entered manually. The PO number appears on the generated invoice PDF.

#### Who it's for

Organizations whose clients require PO numbers on invoices for their accounts payable processing.

#### Why use it

Ensures invoices include the required PO reference, reducing payment delays caused by missing purchase order information.

#### How to Use It

1. Set the PO number on the project or account record for automatic inheritance.
2. Alternatively, enter or edit the PO number directly on the invoice record.
3. The PO number appears on the invoice PDF in the header section.

#### Tips

- Configure the PO number at the project level when different projects for the same client use different POs.
- Some clients will reject invoices without a valid PO number. Verify PO numbers before sending invoices.

### 4.6 Multi-Currency Support

Generate invoices in different currencies based on organizational configuration.

#### What it does

Klient PSA supports multi-currency invoicing when Salesforce multi-currency is enabled. The invoice currency (`Krow__Currency__c`) determines how amounts are displayed on the invoice record, in the workspace, and on the generated PDF. All line items, taxes, discounts, and totals are shown in the invoice currency.

#### Who it's for

Organizations billing clients in multiple currencies across different regions.

#### Why use it

Enables accurate billing in the client's preferred currency, improving client experience and reducing foreign exchange confusion.

#### How It Works

1. The invoice currency is inherited from the project or organization configuration.
2. All invoice amounts (line items, subtotal, tax, discount, total) are displayed in the invoice currency.
3. The generated PDF displays amounts and currency symbols appropriate to the invoice currency.

#### Tips

- Multi-currency requires Salesforce org-wide multi-currency to be enabled.
- Exchange rates are managed through Salesforce's standard currency management features.
- Ensure bill rates are set in the correct currency at the project assignment level.

## 5. Invoice PDF Generation & Distribution

### 5.1 Generate Invoice PDF

Create a professional PDF document from an invoice record.

#### What it does

Generates a formatted PDF document from a single `Krow__Invoice__c` record. The PDF includes the invoice header information, all included line items organized by type, financial summary (subtotal, tax, discount, total), and organization branding.

#### Who it's for

Finance teams preparing invoices for client distribution.

#### Why use it

Produces a professional, client-ready invoice document directly from Salesforce without exporting data to external tools.

#### How to Use It

1. Navigate to the `Krow__Invoice__c` record.
2. Click the **Generate PDF** button.
3. The PDF is generated and either downloaded or saved to the record (see 5.4).

#### Tips

- Review the invoice in the workspace before generating the PDF to ensure all line items are correct.
- PDF generation uses the formatting template configured for the organization (see 5.5).

### 5.2 Batch PDF Generation

Generate PDFs for multiple invoices at once.

#### What it does

The `GenerateInvoicePdfBatch` Apex batch class generates PDF documents for multiple invoices in a single operation. This is typically used after batch invoice generation to produce all PDFs at once.

#### Who it's for

Finance teams processing high volumes of invoices during billing cycles.

#### Why use it

Eliminates the need to generate PDFs one by one, saving significant time during end-of-period billing.

#### How to Use It

1. Select multiple invoices from the invoice list view.
2. Click the **Generate PDFs** batch action.
3. The system generates PDFs for all selected invoices asynchronously.
4. PDFs are saved to each respective invoice record.

#### Tips

- Batch PDF generation runs asynchronously. Monitor progress in Salesforce Setup under **Apex Jobs**.
- Each PDF is generated using the formatting template associated with the invoice's organization.

### 5.3 Generate Invoice PDF API (Invocable Action)

Programmatically generate invoice PDFs from Salesforce Flows.

#### What it does

The `GenerateInvoicePdfAPI` is an Invocable Apex action that generates a PDF for a specified invoice. It can be called from Salesforce Flows, enabling automated PDF generation as part of a larger billing workflow.

#### Who it's for

Salesforce administrators and developers building automated billing pipelines.

#### Why use it

Enables end-to-end billing automation: generate invoice, create PDF, and send to client — all without manual intervention.

#### How to Use It

1. In a Salesforce Flow, add an **Action** element.
2. Search for the **GenerateInvoicePdfAPI** invocable action.
3. Pass the `Krow__Invoice__c` record ID as input.
4. The action generates the PDF and saves it to the invoice record.

#### Tips

- Chain this action after the `GenerateInvoiceAPI` action in a Flow for fully automated invoice creation and PDF generation.
- The PDF respects the same formatting template and language settings as manual PDF generation.

### 5.4 Save PDF to Invoice Record

Automatically save generated PDFs as Salesforce Files on the invoice record.

#### What it does

When a PDF is generated, it is automatically saved as a Salesforce File (ContentDocument) linked to the `Krow__Invoice__c` record. This makes the PDF accessible from the invoice's Files related list and preserves a history of generated PDFs.

#### Who it's for

Finance teams and auditors who need a record of sent invoices.

#### Why use it

Provides a permanent, auditable record of every invoice PDF generated, accessible directly from the invoice record.

#### How It Works

1. Generate a PDF using any method (manual, batch, or API).
2. The PDF is automatically saved to the invoice record's Files related list.
3. Each regeneration creates a new version, preserving the history.

#### Tips

- Previous PDF versions are retained in the Files version history.
- The file name includes the invoice number for easy identification.

### 5.5 PDF Customization

Customize the appearance and content of generated invoice PDFs.

#### What it does

Invoice PDFs can be customized through several settings: language (for multi-lingual support), date format, and formatting template. The formatting template controls the PDF layout, branding, and which fields appear on the document.

#### Who it's for

Administrators configuring invoice branding and finance teams needing locale-specific formatting.

#### Why use it

Ensures invoice PDFs match corporate branding and meet client expectations for formatting and language.

#### Customization Options

- **Language** — Set the PDF language for labels and headers (see 5.8 for multi-lingual details)
- **Date Format** — Choose the date display format (e.g., MM/DD/YYYY, DD/MM/YYYY)
- **Formatting Template** — Select or customize the PDF layout template

#### Tips

- PDF templates are configured at the organization level and can vary by business unit.
- Test PDF output after making template changes to verify the layout is correct.

### 5.6 Email Invoice

Send invoice PDFs directly to clients via email from Salesforce.

#### What it does

Sends the generated invoice PDF as an email attachment to the client contact. The email is sent using the organization's configured org-wide email address, ensuring it comes from a professional sender identity.

#### Who it's for

Finance teams distributing invoices to clients.

#### Why use it

Streamlines invoice distribution by sending directly from Salesforce, eliminating the need to download and manually email PDFs.

#### How to Use It

1. Ensure a PDF has been generated for the invoice.
2. Click the **Email Invoice** button on the invoice record.
3. The email is composed with the PDF attached and the client's billing contact as the recipient.
4. Review and send the email.

#### Tips

- Configure the org-wide email address on the organization record to control the sender identity.
- Email templates can be customized to include specific messaging or payment instructions.
- Sending the invoice automatically updates the invoice status to "Sent" (if configured).

### 5.7 Print Invoice

Print a physical copy of the invoice PDF.

#### What it does

Opens the generated invoice PDF in a printable format, allowing users to print a physical copy using their browser's print functionality.

#### Who it's for

Organizations that require physical invoice copies for mailing or filing.

#### Why use it

Provides a quick way to produce hard copies when clients require mailed invoices or when physical records are needed.

#### How to Use It

1. Generate the invoice PDF (if not already generated).
2. Click the **Print Invoice** button on the invoice record.
3. The PDF opens in a new browser tab with the print dialog.

#### Tips

- Ensure your browser allows pop-ups from Salesforce for the print window to open correctly.
- The print output uses the same formatting template as the digital PDF.

### 5.8 Multi-Lingual PDF Invoice

Generate invoice PDFs in different languages.

#### What it does

Klient PSA supports generating invoice PDFs in multiple languages. When a language is configured on the invoice or organization, all PDF labels (such as "Invoice", "Due Date", "Amount", "Tax") are rendered in the specified language. Line item descriptions remain as entered.

#### Who it's for

Organizations with international clients who require invoices in their local language.

#### Why use it

Improves client experience and compliance by presenting invoices in the client's preferred language.

#### How to Use It

1. Set the language on the organization record or on the individual invoice.
2. Generate the PDF. All standard labels are rendered in the selected language.
3. Line item descriptions and custom text fields remain in their original language.

#### Tips

- Supported languages depend on the translations configured in your Salesforce org.
- Set the language at the organization level to apply it to all invoices for that entity by default.
- Override at the invoice level when a specific client requires a different language.

### 5.9 Expense Receipts on the Invoice PDF

Include expense receipts with the invoice you send your customer — image receipts and PDF receipts alike.

#### What it does

When **Include Expense Receipts** is ticked on an invoice, the receipts attached to its expense lines are appended to the invoice PDF. Image receipts (PNG, JPG) are embedded directly. A PDF receipt is converted to one image per page when it is uploaded, and those pages are embedded inline in page order, so a receipt saved as a PDF reaches your customer in full. The original PDF stays attached to the expense line either way.

#### Who it's for

Finance teams who bill pass-through expenses and must supply receipt evidence with the invoice.

#### Why use it

Previously a PDF receipt could not be rendered on the invoice PDF and was simply missing, so receipts had to be merged in by hand with a third-party document tool.

#### How to Use It

1. Attach the receipt to the expense line as usual. A PDF is converted to page-images in your browser as you upload it — no action needed.
2. On the invoice, tick **Include Expense Receipts** (`Krow__Include_Expense_Receipts__c`).
3. Generate the invoice PDF (see 5.1). Receipts appear under the **Expense Receipts** heading, one page-image per page, each on its own block so a page is never split across a page boundary.

#### Display Size

**Expense Receipts Image View** (`Krow__Expense_Receipts_Image_View__c`) controls how receipts are rendered. **Default** embeds the full-size image; **Thumbnail** embeds a smaller 720×480 rendition. The value is set on the Organization and copied onto each invoice as it is generated.

#### Limits and Edge Cases

- Receipt PDFs up to approximately **1.9 MB** are converted. A larger PDF stays attached to the expense line but does not appear inline, and the uploader is warned.
- The **first 30 pages** of a receipt PDF are converted. The full PDF stays attached.
- Password-protected or corrupt PDFs cannot be converted. The uploader is warned and the PDF stays attached.
- Pages are rendered at roughly 2× for legibility, scaled so the longest side never exceeds 1600 px — crisp enough to read, small enough to keep the invoice PDF a sensible size.
- Landscape, rotated, and mixed page sizes are handled; each page is constrained to the page width.

#### Tips

- PDF receipts attached **before release 51.12** have no page-images yet and will not appear. An administrator converts them once using the **Backfill PDF Expense Receipts** component (see the Admin Guide).
- Re-attaching a PDF that was already converted reuses its existing page-images — it is not converted twice.
- Removing or replacing a receipt removes its page-images, unless another expense line still uses the same receipt.
- The page-images are stored as additional Files on the expense line and its expense report. That is expected — they are the receipt, not duplicates of it.

## 6. Accounting Integrations (Overview)

Klient PSA integrates with several accounting platforms to sync invoice data. Each integration has its own dedicated feature documentation with full setup and configuration details. Below is a brief overview of each supported integration.

### 6.1 QuickBooks Online

Sync Klient PSA invoices with QuickBooks Online for accounting and payment processing.

#### What it does

The QuickBooks Online integration syncs `Krow__Invoice__c` records to QuickBooks Online as invoices. Invoice line items, amounts, tax, and customer information are mapped to the corresponding QuickBooks fields. Payment status updates can sync back to Klient PSA.

#### Who it's for

Organizations using QuickBooks Online as their accounting system.

#### Why use it

Eliminates double data entry between project billing and accounting, ensuring financial records are consistent across systems.

#### Tips

- See the dedicated QuickBooks Online integration feature documentation for setup and field mapping details.

### 6.2 Xero

Sync Klient PSA invoices with Xero for accounting and financial management.

#### What it does

The Xero integration syncs `Krow__Invoice__c` records to Xero as invoices. Invoice details including line items, tax rates, currency, and contact information are mapped to Xero's invoice structure.

#### Who it's for

Organizations using Xero as their accounting platform.

#### Why use it

Keeps Xero financial records in sync with Klient PSA invoicing without manual re-entry.

#### Tips

- See the dedicated Xero integration feature documentation for setup and configuration details.

### 6.3 Sage Intacct

Sync Klient PSA invoices with Sage Intacct for enterprise accounting.

#### What it does

The Sage Intacct integration syncs `Krow__Invoice__c` records to Sage Intacct. This integration supports advanced features like multi-entity, dimensions, and project-based accounting mappings.

#### Who it's for

Mid-market and enterprise organizations using Sage Intacct for financial management.

#### Why use it

Bridges professional services billing with enterprise-grade accounting, supporting complex financial structures.

#### Tips

- See the dedicated Sage Intacct integration feature documentation for setup, dimension mapping, and configuration details.

### 6.4 Accounting Seed

Sync Klient PSA invoices with Accounting Seed, a native Salesforce accounting application.

#### What it does

The Accounting Seed integration syncs `Krow__Invoice__c` records to Accounting Seed billing records within Salesforce. Because both applications run on the Salesforce platform, the integration is tighter and supports real-time data sharing.

#### Who it's for

Organizations using Accounting Seed as their native Salesforce accounting solution.

#### Why use it

Provides seamless accounting integration without leaving the Salesforce platform, leveraging native object relationships.

#### Tips

- See the dedicated Accounting Seed integration feature documentation for setup and mapping details.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Generate Invoice Tab | Invoice Creation | Central interface for creating invoices |
| 1.2 | Project-Based vs Account-Based | Invoice Creation | Choose invoice grouping method |
| 1.3 | Project & Account Selection | Invoice Creation | Select records to invoice |
| 1.4 | Billing Type Selection Filter | Invoice Creation | Filter by billing method |
| 1.5 | Date Range Filtering | Invoice Creation | Restrict to billing period |
| 1.6 | Organization Selection | Invoice Creation | Set billing entity |
| 1.7 | Approved Only Toggles | Invoice Creation | Require approval before billing |
| 1.8 | Batch Invoice Generation | Invoice Creation | Generate multiple invoices at once |
| 1.9 | GenerateInvoiceAPI | Invoice Creation | Automate invoice creation via Flows |
| 1.10 | Email Notification Options | Invoice Creation | Control notification volume |
| 1.11 | Default Values Inheritance | Invoice Creation | Understand field value cascade |
| 1.12 | Async Generation Mode | Invoice Creation | Handle large data volumes |
| 1.13 | Search Bar Scope Filters (Region, Practice, Organization) | Invoice Creation | Narrow the batch to your own scope |
| 1.14 | Generation Integrity and Recovery | Invoice Creation | All-or-nothing generation and recovery |
| 1.15 | Invoice Date | Invoice Creation | Date invoices and drive their Due Date |
| 2.1 | Workspace Component | Invoice Workspace | View and manage invoice details |
| 2.2 | Header Field Set | Invoice Workspace | Display key invoice fields |
| 2.3 | Labor / Time Accordion | Invoice Workspace | Review time-based line items |
| 2.4 | Expense Accordion | Invoice Workspace | Review expense line items |
| 2.5 | Fixed Fee Accordion | Invoice Workspace | Review fixed fee items |
| 2.6 | Additional Items Accordion | Invoice Workspace | Review adjustments and write-offs |
| 2.7 | Include / Un-Include Lines | Invoice Workspace | Control which lines affect the total |
| 2.8 | Write-Off / Un-Write-Off | Invoice Workspace | Write off non-billable items |
| 2.9 | Amount & Hours Summary | Invoice Workspace | View financial totals at a glance |
| 3.1 | Time & Expense | What Gets Invoiced | Bill actual hours at configured rates |
| 3.2 | Fixed Fee | What Gets Invoiced | Bill milestones and scheduled billing lines |
| 3.3 | Retainer | What Gets Invoiced | Bill a fixed amount per period, plus overage |
| 3.4 | Expenses | What Gets Invoiced | Bill reimbursable expenses |
| 3.5 | Invoice Status Workflow | What Gets Invoiced | Track invoice lifecycle |
| 3.6 | Invoice Numbering | What Gets Invoiced | Auto-generate sequential numbers |
| 3.7 | Information-Only Time Lines | What Gets Invoiced | Show or hide time behind a fixed amount |
| 4.1 | Tax Calculation | Financial Details | Apply single or dual tax rates |
| 4.2 | Discount | Financial Details | Apply percentage or fixed discounts |
| 4.3 | Prepayments | Financial Details | Invoice a prepayment and apply its balance |
| 4.4 | Payment Schedule & Due Date | Financial Details | Auto-calculate payment due dates |
| 4.5 | PO Number Tracking | Financial Details | Track client purchase orders |
| 4.6 | Multi-Currency Support | Financial Details | Invoice in different currencies |
| 5.1 | Generate PDF | PDF & Distribution | Create invoice PDF document |
| 5.2 | Batch PDF Generation | PDF & Distribution | Generate multiple PDFs at once |
| 5.3 | Generate PDF API | PDF & Distribution | Automate PDF creation via Flows |
| 5.4 | Save PDF to Record | PDF & Distribution | Store PDFs as Salesforce Files |
| 5.5 | PDF Customization | PDF & Distribution | Customize PDF appearance |
| 5.6 | Email Invoice | PDF & Distribution | Send invoice to client via email |
| 5.7 | Print Invoice | PDF & Distribution | Print physical invoice copy |
| 5.8 | Multi-Lingual PDF | PDF & Distribution | Generate PDFs in different languages |
| 5.9 | Expense Receipts on the PDF | PDF & Distribution | Send receipts with the invoice, PDF or image |
| 6.1 | QuickBooks Online | Accounting Integrations | Sync invoices to QBO |
| 6.2 | Xero | Accounting Integrations | Sync invoices to Xero |
| 6.3 | Sage Intacct | Accounting Integrations | Sync invoices to Sage Intacct |
| 6.4 | Accounting Seed | Accounting Integrations | Sync invoices to Accounting Seed |

**Total Features: 39**
