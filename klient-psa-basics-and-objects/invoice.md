---
title: "Invoice"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWufKAG"
keywords: "bill a customer, billing document, generate an invoice, invoice pdf, invoice total and balance, invoice status draft sent posted paid, send an invoice, tax on invoice, create an invoice, consolidate billable time and expenses, quickbooks xero sync"
---

# Invoice

> Field reference for the Invoice object (Krow__Invoice__c) in Klient PSA: billing fields, totals, tax, PDF formatting, accounting integrations, and child items.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWufKAG)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Field Sets](#field-sets)
  - [Buttons & Components](#buttons-components)

    - [Generate PDFs](#btn-generate-pdfs)
    - [Preview PDF](#btn-preview-pdf)
    - [Get QB Payments](#btn-get-qb-payments)
    - [Get Xero Payments](#btn-get-xero-payments)
    - [Invoice Workspace](#btn-invoice-workspace)
    - [Apply Prepayment](#btn-apply-prepayment)
    - [Generate Missing Line Items](#btn-generate-missing-line-items)
    - [Invoice Record Page](#btn-invoice-record-page)

  - [Validation Rules](#validation-rules)

- [Related Articles](#related-articles)

---

# Invoice

The Invoice object represents a billing document issued to a customer for the labor, expenses, fixed fees, and additional charges generated from a Klient Project.

---

# Description

The **Invoice** object (`Krow__Invoice__c`) is the billing document generated within Klient PSA to bill a customer for work delivered on a project. It consolidates billable time, expenses, fixed fees, and additional charges into a single document, applies discounts and taxes, and produces a customer-facing PDF.

An Invoice rolls up amounts from its child line items (Invoice Line Items, Invoice Expense Items, Invoice Fixed-Fee Items, and Invoice Additional Items) into its subtotal and total. It supports configurable formatting, multi-currency and multi-language presentation, two-level tax handling, and synchronization with external accounting systems such as QuickBooks, Xero, Sage, Intacct, and Accounting Seed.

​

## Good to know

- An Invoice is typically created against a **Project** (`Krow__Project__c`). When a Project is set, the **Invoice Account** (`Krow__Invoice_Account__c`) is filled in automatically from the project’s account, and the **Account** (`Krow__Account__c`) field shows that project account’s name. Invoices can also be created for an Account without a Project; the Invoice Account is then the account the invoice was generated for.
- The **Invoice Subtotal** (`Krow__Invoice_Subtotal__c`) is the sum of the Labor Amount, Fixed Fee Amount, Expense Amount, and Additional Amount rolled up from the included child items.
- The **Invoice Total** (`Krow__Invoice_Total__c`) is the subtotal less the Discount Amount, plus the Total Tax Amount and the Total Tax 2 Amount (the second tax is not added when the Tax type is VAT). The **Balance** (`Krow__Balance__c`) is the Invoice Total minus the amount Paid.
- Only child items with their **Include** checkbox selected contribute to the rolled-up amounts, allowing specific lines to be excluded from a given invoice.
- The **Status** (`Krow__Status__c`) field tracks the invoice lifecycle through Draft, Sent, Posted, and Paid, and is shown as a path at the top of the Invoice record. New invoices start as Draft. An invoice is set to **Error** when its line items could not all be generated; use **Generate Missing Line Items** to complete it.
- Two tax rates are supported through **Tax %** (`Krow__Tax__c`) and **Tax 2 %** (`Krow__Tax_2__c`); the **Tax** (`Krow__Tax_Type__c`) field selects the tax treatment (Sales Tax by default, VAT, or GST/QST). When VAT is selected, the second tax is not calculated or added to the Invoice Total.
- Invoice presentation can be tuned with **Formatting**, **Summarize**, **Currency**, **Language**, **Date Format**, and the various display toggles before generating the PDF.
- Integration ID fields hold the matching record identifiers in external accounting systems (QuickBooks, Xero, Sage, Intacct, and Accounting Seed) once the invoice has been synchronized.

​

## Data Model

An Invoice belongs to a **Klient Project** (`Krow__Project__c`) and is billed to an **Account** through Invoice Account (`Krow__Invoice_Account__c`); it also links to the issuing **Organization** (`Krow__Organization__c`). It is the parent of the billing line-item model. Below are its key child objects:

| **Child Object** | **API Name** | **Description** |
| --- | --- | --- |
| Invoice Line Item | `Krow__Invoice_Line_Item__c` | Labor/time lines billed on the invoice. Their amounts roll up to the Labor Amount and Labor Hours. |
| Invoice Expense Item | `Krow__Invoice_Expense_Item__c` | Expense lines billed on the invoice. Their amounts roll up to the Expense Amount. |
| Invoice Fixed-Fee Item | `Krow__Invoice_Fixed_Fee_Item__c` | Fixed-fee and milestone lines billed on the invoice. Their amounts roll up to the Fixed Fee Amount. |
| Invoice Additional Item | `Krow__Invoice_Additional_Item__c` | Additional/miscellaneous charge lines billed on the invoice, including the negative lines created when a prepayment is applied. Their amounts roll up to the Additional Amount. |
| Payment | `Krow__Payment__c` | Records payments received against the invoice (a lookup rather than master-detail, so payments are kept if the invoice is deleted). Adding, changing or deleting a Payment recalculates the invoice’s Paid amount, and therefore its Balance. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Invoice__c | ***Invoice*** | ***a0X*** | ***78*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Invoice Name | Auto Number (IN{000000}) | The record name Salesforce assigns when the Invoice is saved (for example IN000123). It is not the number printed on the customer invoice: that is the Invoice Number, built from the Invoice Prefix and a running counter. |
| `Krow__Project__c` | Project | Lookup(Klient Project) | The Klient Project this Invoice bills for; blank for an account-level invoice. On create it fills Invoice Account, Project Owner, Customer Address, Payment Schedule and Language, and after save it adds the invoice items from the project’s unbilled time, expenses and fixed-fee items according to its Billing Type. Changing the Project deletes the time, expense and fixed-fee items and rebuilds them from the new project; clearing it deletes them.<br>⚙ **Setting: controls defaults and which invoice items are generated** — [How it works](#calc-items) |
| `Krow__Account__c` | Account | Formula (Text) | Name of the Project’s Account. Blank without a Project; it follows the project even if Invoice Account is changed, so use Invoice Account to see who is billed.<br>⚙ **Formula: the Project’s Account name** |
| `Krow__Invoice_Account__c` | Invoice Account | Lookup(Account) | The Account this Invoice is billed to: filled from the project’s Account when the invoice is created or its Project changes, or chosen by you for account-level invoices. It supplies the defaults for Customer Address, Payment Schedule, Formatting, Summarize, Include Rate, Display Timesheet Notes and Language (the Organization is the fallback), and is the customer used when the invoice is posted to QuickBooks, Accounting Seed or Sage Intacct.<br>⚙ **Setting: controls invoice defaults and the customer sent to accounting** — [How it works](#calc-defaults) |
| `Krow__Organization__c` | Organization | Lookup(Organization) | The Organization (your billing entity, not a Vendor) issuing the Invoice. When set or changed it fills blank Account Number, Date Format, Footer, Payment Information, Tax %, Tax 2 %, Expense Receipts Image View and Currency, sets Tax to its own Tax, and ticks Include Notes, Show All Hours, Invoice Approved Time Only and Invoice Approved Expenses Only when they are ticked on it. It is the fallback for the Invoice Account’s defaults.<br>⚙ **Setting: controls invoice defaults (tax, currency, formatting, approval filters)** — [How it works](#calc-defaults) |
| `Krow__Project_Owner__c` | Project Owner | Lookup(User) | The owner of the invoice’s Project, copied automatically when the invoice is created or its Project is changed. It is not updated if the project’s owner changes later, and it stays blank when the project is owned by a queue. |
| `Krow__PO_Number__c` | PO Number | Formula (Text) | Customer PO number from the Project; edit it there (the change shows on every invoice, even sent ones). Blank without a Project. Sent as the Xero Reference.<br>⚙ **Formula: the Project’s PO Number** |
| **Status & Dates** |  |  |  |
| `Krow__Status__c` | Status | Picklist | The stage of the Invoice: Draft (default), Sent, Posted, Paid or Error. Klient PSA sets Error when invoice generation could not create every line (reason in Sync Result) and returns a Draft or Error invoice to Draft once generation completes; it never changes Sent, Posted or Paid, which your team sets. Changing it to Posted sends the invoice to your enabled accounting integration. Draft and Sent invoices count as open when the project is closed.<br>⚙ **Setting: Posted triggers the accounting integration; Error set by invoice generation** — [How it works](#calc-items) |
| `Krow__Invoice_Date__c` | Invoice Date | Date | The date of the Invoice; set to today on save when left blank. The Due Date is recalculated whenever it changes, and billing-schedule and milestone items are only added if dated on or before it. |
| `Krow__Due_Date__c` | Due Date | Date | When payment is due: the Invoice Date plus the days of the Payment Schedule. Recalculated whenever either changes, which replaces a date typed in by hand.<br>⚙ **Calculated: Invoice Date + Payment Schedule days** — [How it works](#calc-due) |
| `Krow__Start_Date__c` | Start Date | Date | Start of the billing period. For Time & Expense projects only time dated on or after it is added when the invoice is created (blank = no limit). Invoice generation fills it in; changing it later does not rebuild the items. |
| `Krow__End_Date__c` | End Date | Date | End of the billing period. For Time & Expense projects only time dated on or before it is added when the invoice is created (blank = no limit). Invoice generation fills it in; changing it later does not rebuild the items. |
| `Krow__Payment_Schedule__c` | Payment Schedule | Picklist | The payment terms for the Invoice. Values: Net 15, Net 30, Net 45, Net 60, Upon Receipt. If left blank it is filled from the Invoice Account’s Payment Schedule, or else the Organization’s. It sets the Due Date: Invoice Date plus the days configured for the chosen term, recalculated each time the Payment Schedule changes.<br>⚙ **Setting: Drives the Due Date** — [How it works](#calc-due) |
| **Amounts & Totals** |  |  |  |
| `Krow__Invoice_Amount__c` | Labor Amount | Roll-Up Summary (SUM Invoice Line Item) | Total billed for time, before tax: the Amount of the Invoice Line Items with Include ticked. Reference-only time lines on fixed-fee style projects stay unticked and do not count.<br>⚙ **Roll-up: SUM of Invoice Line Item Amount where Include is ticked** — [How it works](#calc-totals) |
| `Krow__Labour_Hours__c` | Labor Hours | Roll-Up Summary (SUM Invoice Line Item) | The total hours billed on this Invoice: the sum of Hours on the Invoice Line Items that have Include ticked.<br>⚙ **Roll-up: SUM of Invoice Line Item Hours where Include is ticked** — [How it works](#calc-totals) |
| `Krow__Expense_Amount__c` | Expense Amount | Roll-Up Summary (SUM Invoice Expense Item) | The total billed for expenses on this Invoice: the sum of Amount on the Invoice Expense Items that have Include ticked.<br>⚙ **Roll-up: SUM of Invoice Expense Item Amount where Include is ticked** — [How it works](#calc-totals) |
| `Krow__Fixed_Fee_Amount__c` | Fixed Fee Amount | Roll-Up Summary (SUM Invoice Fixed-Fee Item) | The total billed for fixed fees, installments and milestones on this Invoice: the sum of Amount (before tax) on the Invoice Fixed-Fee Items that have Include ticked.<br>⚙ **Roll-up: SUM of Invoice Fixed-Fee Item Amount where Include is ticked** — [How it works](#calc-totals) |
| `Krow__Additional_Amount_Total__c` | Additional Amount | Roll-Up Summary (SUM Invoice Additional Item) | The total of any additional charges on this Invoice: the sum of Amount on the Invoice Additional Items that have Include ticked.<br>⚙ **Roll-up: SUM of Invoice Additional Item Amount where Include is ticked** — [How it works](#calc-totals) |
| `Krow__Invoice_Line_Item_Total_Amount__c` | Invoice Line Item Total Amount | Currency(16, 2) | Total of the included Invoice Line Items including tax (Amount plus Tax Amount); Labor Amount leaves tax out. Kept up to date by Klient PSA and can be shown on the PDF.<br>⚙ **Calculated: SUM of included Invoice Line Item Total Amount (incl. tax)** — [How it works](#calc-totals) |
| `Krow__Invoice_Fixed_Item_Total_Amount__c` | Invoice Fixed Item Total Amount | Currency(16, 2) | Total of the included Invoice Fixed-Fee Items including tax (Amount plus Tax Amount); Fixed Fee Amount leaves tax out. Kept up to date by Klient PSA and can be shown on the PDF.<br>⚙ **Calculated: SUM of included Invoice Fixed-Fee Item Total Amount (incl. tax)** — [How it works](#calc-totals) |
| `Krow__Invoice_Subtotal__c` | Invoice Subtotal | Formula (Currency) | Total before discount and tax (blanks count as zero). Discount Amount, both taxes and Invoice Total build on it; it also feeds the project’s Invoiced Amount.<br>⚙ **Formula: Labor Amount + Fixed Fee Amount + Expense Amount + Additional Amount** |
| `Krow__Invoice_Total__c` | Invoice Total | Formula (Currency) | The final amount of the Invoice. Each tax amount is rounded to 2 decimals, and Total Tax 2 Amount is left out when Tax is VAT. Only included items count.<br>⚙ **Formula: Invoice Subtotal - Discount Amount + Total Tax Amount + Total Tax 2 Amount (Tax 2 left out for VAT)** |
| `Krow__Paid__c` | Paid | Currency(16, 2) | Total of the Payments linked to this Invoice, recalculated whenever a Payment (including one synced from QuickBooks or Xero) is added, edited or deleted. Do not edit it by hand.<br>⚙ **Calculated: sum of the Payments linked to this Invoice** — [How it works](#calc-paid) |
| `Krow__Balance__c` | Balance | Formula (Currency) | What is still owed. It goes negative when payments exceed the Invoice Total. A new Payment created from the Invoice is pre-filled with it.<br>⚙ **Formula: Invoice Total - Paid** |
| **Tax & Discount** |  |  |  |
| `Krow__Tax_Type__c` | Tax | Picklist | The kind of tax; it sets the totals and the PDF.<br>- Sales Tax (default): Tax % and Tax 2 % both apply; the PDF shows a second tax line when Tax 2 % is above 0.<br>- VAT: only Tax % applies, Total Tax 2 Amount is 0 and the PDF labels the tax VAT.<br>- GST/QST: Tax % is GST and Tax 2 % is QST, shown as two lines; saving ticks Display Amount Column and unticks Display Tax Column.<br>Set from the Organization’s Tax on create or when the Organization changes.<br>⚙ **Setting: controls which tax rates apply and how tax shows on the PDF** — [How it works](#calc-tax) |
| `Krow__Tax__c` | Tax % | Percent(15, 3) | The main tax rate (the GST rate when Tax is GST/QST). Filled from the Organization’s Tax % when blank, on create or when the Organization changes. It drives Total Tax Amount; changing it recalculates each Additional Item’s Total Amount. |
| `Krow__Tax_2__c` | Tax 2 % | Percent(15, 3) | A second tax rate: QST with GST/QST, or an extra tax with Sales Tax; ignored for VAT. Filled from the Organization’s Tax 2 % when blank, on create or when the Organization changes. It drives Total Tax 2 Amount. |
| `Krow__Total_Tax_Amount__c` | Total Tax Amount | Formula (Currency) | The main tax on the Invoice, worked out after the discount. Shown as Tax, VAT or GST on the PDF, depending on Tax.<br>⚙ **Formula: (Invoice Subtotal - Discount Amount) × Tax %** |
| `Krow__Total_Tax_2_Amount__c` | Total Tax 2 Amount | Formula (Currency) | The second tax on the Invoice, worked out after the discount; 0 when Tax is VAT. Shown as QST on the PDF when Tax is GST/QST.<br>⚙ **Formula: (Invoice Subtotal - Discount Amount) × Tax 2 %; 0 for VAT** |
| `Krow__Discount__c` | Discount | Percent(3, 2) | A discount percentage for the whole Invoice, applied to the Invoice Subtotal before tax, so it also lowers both tax amounts. Never filled in automatically. Line-level discounts on fixed fee items are separate. |
| `Krow__Discount_Amount__c` | Discount Amount | Formula (Currency) | The discount in money, taken off the Invoice Subtotal before tax is added in the Invoice Total.<br>⚙ **Formula: Invoice Subtotal × Discount** |
| **PDF Presentation & Formatting** |  |  |  |
| `Krow__Formatting__c` | Formatting | Picklist | How the labor lines are grouped on the Invoice PDF: Group by Person, then Task; Group by Task; Group by Task with Subtotal; or Group by Role, then Task. If it is blank when the Invoice is created, or when its Invoice Account or Organization changes, it is filled from the Account’s Formatting, or failing that from the Organization’s. If it is still blank, the PDF uses Group by Task with Subtotal.<br>⚙ **Setting: controls line grouping on the PDF; defaults from Account, then Organization** — [How it works](#calc-pdf) |
| `Krow__Summarize__c` | Summarize | Picklist | Adds a labor summary table to the Invoice PDF: Summarize by Person, Summarize by Role and Summarize by Project show hours, rate and amount per resource, role or project; Totals Only adds no table. If blank on create, or when the Invoice Account or Organization changes, it is filled from the Account’s Summarize, else the Organization’s. With Show All Hours ticked, the amount column is hidden in the summary.<br>⚙ **Setting: controls the summary table on the PDF; defaults from Account, then Organization** — [How it works](#calc-pdf) |
| `Krow__Currency__c` | Currency | Picklist | Currency of the Invoice PDF (symbol and number format): CAD, USD, EUR, GBP, AUD or INR. Filled when blank from the Organization’s Currency, or the Project’s with Use Project Currency for Billing. Follows the record currency in multi-currency orgs. |
| `Krow__Language__c` | Language | Picklist | Language of the Invoice PDF labels: English, French, German, Hindi, Spanish or Dutch. If blank on create it takes the Project’s Invoice Language, then the Account’s Invoice Default Language, then the Organization’s Default Language; else English. |
| `Krow__Date_Format__c` | Date Format | Picklist | How dates print on the Invoice PDF: MM-DD-YYYY, DD-MM-YYYY or DD-MMM-YYYY. Filled from the Organization’s Date Format when blank, on create or when the Organization changes; the PDF falls back to MM-DD-YYYY. |
| `Krow__Address__c` | Customer Address | Long Text Area(32768) | The billing address printed under the account name on the PDF. Filled from the Account’s billing address when blank on create, and replaced with it when the Invoice Account or Organization changes (unless edited in the same save). Also sent to Xero. |
| `Krow__Notes__c` | Notes | Long Text Area(32768) | Free-text notes printed under the customer address at the top of the Invoice PDF. They are also sent as the invoice description to Sage Intacct and QuickBooks when those integrations are in use. |
| `Krow__Footer__c` | Footer | Long Text Area(32768) | Text printed in the footer of every page of the Invoice PDF, next to the page number. If it is blank when the Invoice is created, or when its Organization changes, it is filled from the Organization’s Footer. |
| `Krow__Service_Notes__c` | Service Notes | Text(255) | A short note about the services billed. It prints next to the Services line in the Invoice PDF’s summary table, only when Include Notes is ticked. |
| `Krow__Expense_Notes__c` | Expense Notes | Text(255) | A short note about the expenses billed. It prints next to the Expenses line in the Invoice PDF’s summary table, only when Include Notes is ticked. |
| `Krow__Payment_Information__c` | Payment Information | Long Text Area (HTML) | Rich-text payment instructions (for example bank details) printed below the totals on the PDF. Copied from the Organization’s Payment Information when blank, on create or when the Organization changes. Nothing prints when it is blank. |
| `Krow__Display_Amount__c` | Display Amount Column | Checkbox | Shows or hides the Amount (pre-tax) column on the Invoice PDF. Ticked by default. When unticked, the Amount column is removed from the summary table (services, fixed fee items, additional items and expenses) and from the time detail sections; the Total column is still shown. It has no effect when Tax is GST/QST: saving such an invoice always ticks this box.<br>⚙ **Setting: controls the Amount column on the Invoice PDF; forced on when Tax is GST/QST** — [How it works](#calc-pdf) |
| `Krow__Display_Tax__c` | Display Tax Column | Checkbox | Shows or hides the Tax column (labelled VAT when Tax is VAT) in the summary table of the Invoice PDF. Ticked by default. Unticking it only hides the column; the tax is still included in the totals. It has no effect when Tax is GST/QST: saving such an invoice always unticks this box.<br>⚙ **Setting: controls the Tax column on the Invoice PDF; forced off when Tax is GST/QST** — [How it works](#calc-pdf) |
| `Krow__Display_Timesheet_Notes__c` | Display Timesheet Notes | Checkbox | Adds a Notes column with each timesheet entry’s comment to the time detail on the PDF. Ticked on create, or when the Invoice Account or Organization changes, if ticked on the Invoice Account or Organization; never unticked for you. |
| `Krow__Include_Notes__c` | Include Notes | Checkbox | Adds a Notes column to the PDF summary table: Service Notes, Expense Notes and each fixed fee and additional item’s notes. The invoice Notes field prints either way. Ticked on create, or when the Organization changes, if ticked on the Organization. |
| `Krow__Include_Rate__c` | Include Rate | Checkbox | Adds a Rate column to the PDF summary table when Summarize is Summarize by Person or Summarize by Role. Ticked on create, or when the Invoice Account or Organization changes, if ticked on the Invoice Account or Organization. |
| `Krow__Include_Expense_Receipts__c` | Include Expense Receipts | Checkbox | Adds the expenses’ receipt images on separate pages at the end of the PDF, as set by Expense Receipts Image View (up to 200 images; PDF receipts once converted to images). PDF receipts are also offered as email attachments. Unticked by default. |
| `Krow__Expense_Receipts_Image_View__c` | Expense Receipts Image View | Picklist | How receipts appear when Include Expense Receipts is ticked: Default shows each at its original size; Thumbnail shows a smaller preview and keeps the PDF shorter. Filled from the Organization when blank, else Default. |
| `Krow__Show_All_Hours__c` | Show All Hours | Checkbox | When ticked, the time detail on the Invoice PDF lists every time line on the invoice, including lines whose Include box is unticked. If a Summarize option is also chosen, the Amount columns are hidden so only hours are shown. Ticked automatically on create, or when the Organization changes, if Show All Hours is ticked on the Organization.<br>⚙ **Setting: controls which time lines and amount columns appear on the Invoice PDF** — [How it works](#calc-pdf) |
| `Krow__Invoice_Approved_Time_Only__c` | Invoice Approved Time Only | Checkbox | When ticked, only timesheet entries with an Approval Status of Approved are added to the invoice as time lines; when unticked, all billable, not-yet-invoiced time in the invoice’s date range is added. Invoices generated in bulk are ticked when you generate for approved time and unticked otherwise; invoices created by hand take the value from the Organization. Changing this box on a saved invoice deletes and rebuilds its time lines.<br>⚙ **Setting: Only approved time is billed; changing it rebuilds the time lines** — [How it works](#calc-items) |
| `Krow__Invoice_Approved_Expenses_Only__c` | Invoice Approved Expenses Only | Checkbox | When ticked, only expenses whose expense report has an Approval Status of Approved are added to the invoice; when unticked, all billable, not-yet-invoiced expenses on the project are added. Invoices generated in bulk are ticked when you generate for approved items and unticked otherwise; invoices created by hand take the value from the Organization. Changing this box on a saved invoice deletes and rebuilds its expense lines.<br>⚙ **Setting: Only approved expenses are billed; changing it rebuilds the expense lines** — [How it works](#calc-items) |
| **References & Identifiers** |  |  |  |
| `Krow__Invoice_Serial_Number__c` | Invoice Number | Text(100) | The number your customer sees: Invoice Prefix plus the next number in sequence, assigned on create (a typed value is replaced; editable afterwards). Printed on the PDF and sent to accounting systems.<br>⚙ **Assigned on create: Invoice Prefix + next sequence number** — [How it works](#calc-number) |
| `Krow__Invoice_Number__c` | Invoice Number External ID | Auto Number ({00000}) | A five-digit sequence number Salesforce assigns, marked as an external ID. Not the customer-facing Invoice Number; used in the PDF file name and email when Invoice Number is blank, and sent to Accounting Seed as the billing number. |
| `Krow__Journal_Type__c` | Journal Type | Picklist | Legacy field from the retired Sage journal posting. No longer used. |
| **Accounting Integrations** |  |  |  |
| `Krow__Account_Number__c` | Account Number | Text(30) | The Sage Intacct general ledger account number used for every line when the invoice posts to Intacct as an AR invoice (blank = the Default Invoice Account Code in the Intacct settings). Copied from the Organization. Not the customer’s account number. |
| `Krow__QB_Invoice_Id__c` | QB Invoice Id | Text(25) | The QuickBooks Online Id of this invoice, filled in after a successful post and cleared if it fails. Only invoices with a blank Id are sent; it is also used to sync payments. Do not edit it by hand.<br>⚙ **Set by the QuickBooks sync** — [How it works](#calc-accounting) |
| `Krow__Apply_Sales_tax_in_QB__c` | Apply Sales tax in QB | Checkbox | Decides who calculates tax when this invoice is posted to QuickBooks Online. Unticked (default): Klient PSA sends its own Total Tax Amount as a separate ’Total Tax’ line. Ticked: Klient PSA sends no tax amount and instead tags each line with the QuickBooks tax code whose name matches the invoice’s Tax value (for example Sales Tax or VAT), so QuickBooks calculates the tax.<br>⚙ **Setting: controls whether Klient PSA or QuickBooks calculates tax on the synced invoice** — [How it works](#calc-accounting) |
| `Krow__Xero_Invoice_Id__c` | Xero Invoice Id | Text(255) | The Xero Id of this invoice, filled in after it is sent to Xero (matched on Invoice Number). Used by the Xero payment sync and Get Xero Payments. Do not edit it by hand.<br>⚙ **Set by the Xero sync** — [How it works](#calc-accounting) |
| `Krow__Intacct_Invoice_Id__c` | Intacct Invoice Id | Text(30) | The Sage Intacct record number (AR invoice, or Order Entry document number), filled in after a successful post. A filled value stops the invoice being sent again. Do not edit it by hand.<br>⚙ **Set by the Sage Intacct sync** — [How it works](#calc-accounting) |
| `Krow__Accounting_Line_Items_Grouping__c` | Accounting Line Items Grouping | Picklist | How time lines are sent to QuickBooks Online or Sage Intacct. Do not group (default) sends one line per time line; other values add lines together per group. QuickBooks Online supports Project, Resource, Task and Bill Rate, Resource > Role, and Task > Resource > Role. Sage Intacct groups only when invoices sync to Order Entry, with Resource > Role or Task > Resource > Role. The PDF and totals are not changed.<br>⚙ **Setting: controls how time lines are grouped when sent to QuickBooks Online or Sage Intacct** — [How it works](#calc-accounting) |
| `Krow__Accounting_Expense_Items_Grouping__c` | Accounting Expense Items Grouping | Picklist | Controls whether this Invoice’s expense items are sent to your accounting system one by one or summarised into fewer lines when the Invoice is posted. Defaults to Do not group. Task > Type works with Sage Intacct only; Project and Type work with QuickBooks Online only. If you pick an option your accounting system does not support, the expense items are simply sent individually.<br>⚙ **Setting: controls how expense items are summarised when sent to Sage Intacct or QuickBooks Online** — [How it works](#calc-accounting) |
| `Krow__Sage_Sales_Invoice_Id__c` | Sage Sales Invoice Id | Text(18) | Sage Live only (not Sage Intacct): the Id of the sales invoice created in Sage Live, filled in when the Invoice posts successfully and cleared if posting fails.<br>⚙ **Set by the Sage Live integration when the Invoice is posted** — [How it works](#calc-accounting) |
| `Krow__Post_Invoice_In_Sage__c` | Post Invoice In Sage | Checkbox | Sage Live batch posting only: ticked by Klient PSA when the Invoice becomes Posted, to queue it for the next scheduled run, which clears it again. Normally left alone.<br>⚙ **Ticked automatically when the Invoice is Posted (Sage Live batch posting only)** — [How it works](#calc-accounting) |
| `Krow__Sage_Message__c` | Sync Message | Text(255) | Result of the latest send to QuickBooks Online (the error; blank after success) or Sage Live (success or error). Sage Intacct and Xero use Sync Result; Accounting Seed uses AccountingSeed Message.<br>⚙ **Written by the QuickBooks Online and Sage Live integrations** — [How it works](#calc-accounting) |
| `Krow__AcctSeed_Billing_Id__c` | AccountingSeed Billing Id | Text(18) | The Id of the Accounting Seed Billing created when the Invoice is set to Posted with Enable AccountingSeed Integration ticked; cleared if the Billing could not be created.<br>⚙ **Set by the Accounting Seed integration when the Invoice is Posted** — [How it works](#calc-accounting) |
| `Krow__AcctSeed_Message__c` | AccountingSeed Message | Text(255) | Result of the latest Accounting Seed attempt: a success message, "Either project or account or billing type information is missing.", or the error.<br>⚙ **Set by the Accounting Seed integration when the Invoice is Posted** — [How it works](#calc-accounting) |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area(32768) | A log written by the Sage Intacct and Xero integrations and by invoice line generation, which records why an Invoice is in Error or incomplete. Check it first when an Invoice shows Error.<br>⚙ **Written by the Sage Intacct and Xero integrations and by invoice line generation** — [How it works](#calc-items) |
| `Krow__All_Lines_Generated__c` | All Lines Generated | Checkbox | Ticked once every line item has been created (large invoices generate in the background). While unticked the Invoice may be incomplete: see Sync Result and use Generate Missing Line Items.<br>⚙ **Set by invoice line generation; ticked only when every line item was created** — [How it works](#calc-items) |
| **Prepayment** |  |  |  |
| `Krow__Include_Prepayment__c` | Include Prepayment ? | Formula (Checkbox) | Ticked when this Invoice contains at least one prepayment, meaning Is Prepayment Count is greater than 0.<br>⚙ **Formula: ticked when Is Prepayment Count > 0** |
| `Krow__Is_Prepayment_Count__c` | Is Prepayment Count | Roll-Up Summary (COUNT Invoice Fixed-Fee Item) | The number of this Invoice’s fixed-fee items marked as prepayments (Is Prepayment? ticked). Salesforce updates it automatically whenever a fixed-fee item is added, changed or removed.<br>⚙ **Roll-up: count of Invoice Fixed-Fee Items where Is Prepayment? is ticked** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique Salesforce Id of this Invoice record, set by Salesforce when the record is created. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns this Invoice. With standard Salesforce sharing, ownership decides who can see and edit the record. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The Salesforce record currency of the Invoice. It only exists in orgs with multiple currencies turned on. Salesforce uses it to convert amounts, and the Accounting Seed integration passes it to the Billing it creates. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this Invoice. For invoices generated in the background this is the user who started the generation. |
| `CreatedDate` | Created Date | Date/Time | When this Invoice record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed this Invoice, including changes made by Klient PSA automation running as that user (for example total recalculations, line generation or accounting sync results). |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this Invoice was last changed, either by a user or by Klient PSA automation such as total recalculations, line generation or accounting sync results. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in, calculated or acted on by Klient PSA. Two rules apply throughout:

- **Only included items count.** Every amount on the Invoice is built from its time, expense, fixed-fee and additional items, and only items with **Include** ticked are added up. Untick Include to leave an item off without deleting it.
- **Typed values are replaced.** If you type into a calculated field (for example Paid or Due Date), the next recalculation overwrites it.

### 1. From line items to Invoice Total

The four item totals are Salesforce roll-ups, so they change as soon as an item is added, edited or deleted. The rest are formulas built on them.

| **Field** | **How it is worked out** |
| --- | --- |
| Labor Amount, Labor Hours | Amount (Hours × Bill Rate, before tax) and Hours of the included Invoice Line Items |
| Fixed Fee Amount | Amount (before tax) of the included Invoice Fixed-Fee Items |
| Expense Amount | Amount of the included Invoice Expense Items |
| Additional Amount | Amount of the included Invoice Additional Items, including the negative line added by Apply Prepayment |
| Invoice Subtotal | Labor Amount + Fixed Fee Amount + Expense Amount + Additional Amount |
| Discount Amount | Invoice Subtotal × Discount |
| Total Tax Amount | (Invoice Subtotal − Discount Amount) × Tax % |
| Total Tax 2 Amount | (Invoice Subtotal − Discount Amount) × Tax 2 %, or 0 when Tax is VAT |
| Invoice Total | Invoice Subtotal − Discount Amount + Total Tax Amount + Total Tax 2 Amount, each tax rounded to 2 decimals |
| Invoice Line Item Total Amount, Invoice Fixed Item Total Amount | Total Amount (Amount + Tax Amount) of the included time lines / fixed-fee items, so unlike Labor Amount and Fixed Fee Amount they include tax. Klient PSA recalculates them when an item changes, and in the background when the invoice’s Project, Tax %, Invoice Approved Time Only or Invoice Approved Expenses Only changes. |

**Example (Include).** Time lines of 10 h × 150 = 1,500 (Include ticked) and 4 h × 150 = 600 (Include unticked). Labor Amount = **1,500**, Labor Hours = **10**. Tick Include on the second line and Labor Amount becomes 2,100.

**Example (totals).** Labor Amount 1,000 + Fixed Fee Amount 500 + Expense Amount 200 + Additional Amount 300 = Invoice Subtotal **2,000**. Discount 10% → Discount Amount 200, leaving 1,800. Tax % 5 → Total Tax Amount 90. Tax 2 % 9.975 → Total Tax 2 Amount 179.55. Invoice Total = 1,800 + 90 + 179.55 = **2,069.55**.

**Example (totals including tax).** Included time lines of 1,500 and 600 with no line-level tax, invoice Tax % 10. Labor Amount = 2,100; Invoice Line Item Total Amount = 1,650 + 660 = **2,310**.

### 2. Tax types

The **Tax** field decides which of the two rates apply and how tax appears on the PDF.

| **Tax** | **Tax %** | **Tax 2 %** | **On the PDF** |
| --- | --- | --- | --- |
| Sales Tax (default) | Applies | Applies | A Tax line, plus a second tax line when Tax 2 % is above 0 |
| VAT | Applies | Ignored: Total Tax 2 Amount is 0 and left out of the Invoice Total | Tax labelled VAT; no second line |
| GST/QST | Used as GST | Used as QST | Separate GST and QST lines; the tax column is hidden. Saving the Invoice ticks Display Amount Column and unticks Display Tax Column. |

- **Where the values come from:** when the Invoice is created or its Organization changes, Tax % and Tax 2 % are copied from the Organization if they are blank, and Tax is set from the Organization’s Tax when the Organization has one.
- **QuickBooks Online** can calculate the tax itself instead — see Apply Sales tax in QB in topic 9.

**Example.** Invoice Subtotal less discount 1,800, Tax % 5, Tax 2 % 9.975. With Sales Tax or GST/QST: 1,800 + 90 + 179.55 = **2,069.55** (on a GST/QST invoice the PDF shows GST 90 and QST 179.55). With VAT: 1,800 + 90 = **1,890**.

### 3. Paid and Balance

- **Paid** is the total of the Payment records linked to the Invoice. It is recalculated whenever a Payment is added, edited or deleted; deleting the last Payment sets it to 0.
- Payments brought in with **Get QB Payments** or **Get Xero Payments**, or by the payment sync, are Payment records too, so they update Paid the same way.
- In a multi-currency org, each Payment in another currency is converted to the Invoice’s currency at the rate for the date the Payment was created.
- **Balance** = Invoice Total − Paid. It goes negative when more has been paid than invoiced. A new Payment created from the Invoice is pre-filled with the Balance.

**Example.** Invoice Total 2,069.55. Payments of 1,000 and 500 → Paid = **1,500**, Balance = **569.55**. Delete the 500 payment → Paid = 1,000, Balance = 1,069.55. Had 2,100 been paid, Balance would be −30.45.

### 4. Due Date and Payment Schedule

Due Date = Invoice Date + the number of days for the Payment Schedule. The days are set in the **Invoice Due Dates** section of the Color Mapping tab.

| **Payment Schedule** | **Days added (installed default)** |
| --- | --- |
| Net 15 / Net 30 / Net 45 / Net 60 | 15 / 30 / 45 / 60 |
| Upon Receipt, blank, or a value with no days set | 0 |

- **On create** the Due Date is always calculated, replacing a date typed on the new invoice. A blank Invoice Date is set to today first, and a blank Payment Schedule is taken from the project’s Account, then the Invoice Account, then the Organization.
- **Afterwards** it is recalculated only when the Payment Schedule or the Invoice Date changes, so a Due Date you edit by hand is kept until then. Clearing the Due Date resets it to the Invoice Date.

**Example.** Invoice Date 10 March, Payment Schedule Net 30 → Due Date **9 April**. Change the Payment Schedule to Net 15 → Due Date **25 March**.

**Example.** The Account has Payment Schedule Net 45 and a new invoice dated 1 June is saved with Payment Schedule blank → Payment Schedule Net 45, Due Date **16 July**.

### 5. What the Project, Invoice Account and Organization fill in

Most invoice settings are copied from the Project, the Invoice Account and the Organization when the Invoice is created, and again when the Project, Invoice Account or Organization changes. Unless stated, only blank fields are filled, so a value you enter is kept.

| **Invoice field** | **Taken from** |
| --- | --- |
| Invoice Account | The Project’s Account (set whenever the project has one) |
| Project Owner | The Project’s owner, unless the project is owned by a queue |
| Customer Address | The Account’s billing address. When the Invoice Account or Organization changes, it is replaced unless you edit the address in the same save. |
| Payment Schedule | The project’s Account, then the Invoice Account, then the Organization |
| Formatting, Summarize | The Invoice Account, then the Organization |
| Include Rate, Display Timesheet Notes | Ticked when ticked on the Invoice Account or the Organization |
| Language (on create) | The Project’s Invoice Language, then the Account’s Invoice Default Language, then the Organization’s Default Language |
| Date Format, Footer, Payment Information, Tax %, Tax 2 %, Account Number, Expense Receipts Image View | The Organization (Expense Receipts Image View falls back to Default) |
| Currency | The Organization’s Currency, or the Project’s currency when the Organization has Use Project Currency for Billing ticked |
| Tax | The Organization’s Tax, when the Organization has one |
| Include Notes, Show All Hours, Invoice Approved Time Only, Invoice Approved Expenses Only | Ticked when ticked on the Organization. For invoices made by invoice generation, the approved-only choice made there is kept. |

**Example.** Account *Acme Ltd* has Payment Schedule Net 45 and Summarize by Person, and no Formatting. The Organization has Payment Schedule Net 30 and Formatting Group by Task. A new invoice for an Acme project, saved with those fields blank, gets Invoice Account **Acme Ltd**, Payment Schedule **Net 45**, Summarize **Summarize by Person** and Formatting **Group by Task**.

### 6. Which items are added, and when the invoice is complete

When an Invoice with a Project is saved, Klient PSA adds the invoice items from the project’s unbilled records according to its Billing Type:

| **Billing Type** | **Items added** |
| --- | --- |
| Time & Expense, or none | Billable, not-yet-invoiced time with hours between the Start Date and End Date (Include ticked); billable, not-yet-invoiced expenses; fixed-fee and milestone items |
| Fixed Fee, Installment, Recurring, Immediate, % Complete | Billing-schedule fixed-fee items dated on or before the Invoice Date; expenses; milestone items; and the time lines with Include unticked, for reference only |

- **Approved only.** With Invoice Approved Time Only ticked, only time entries with Approval Status Approved are added; with Invoice Approved Expenses Only ticked, only expenses whose expense report is Approved. Changing either box on a saved invoice deletes those lines and creates them again under the new rule.
- **Changing the Project** deletes the time, expense and fixed-fee items and rebuilds them from the new project; clearing it deletes them. Editing the Start Date or End Date later does not rebuild anything.
- **When generation fails** (for example time entries cannot be marked as invoiced because of a validation rule or a record lock), the items created in that run are deleted, All Lines Generated is unticked, the reason is added at the top of Sync Result, and a Draft or Error invoice is set to **Error**. Sent, Posted and Paid invoices keep their Status.
- **Generate Missing Line Items** re-runs generation for the same project or account, dates and approved-only setting, adding only time not yet invoiced, so nothing is duplicated. On success it ticks All Lines Generated, clears Sync Result and returns an Error invoice to Draft.

**Example (approved time).** The project has 8 billable, uninvoiced hours in the invoice period: 5 Approved and 3 Submitted. With Invoice Approved Time Only ticked the invoice gets **5** hours; unticked, **8**.

**Example (approved expenses).** Two billable, uninvoiced expenses of 100 (Approved) and 40 (Submitted). With Invoice Approved Expenses Only ticked, **100** is invoiced; unticked, **140**.

**Example (error).** A large invoice is generated in the background and some time entries are locked. The invoice shows Status **Error**, All Lines Generated unticked and the reason in Sync Result. Once the entries are unlocked, Generate Missing Line Items adds the missing lines and the Status returns to **Draft**.

### 7. What the Invoice PDF shows

| **Field** | **Effect on the PDF** |
| --- | --- |
| Formatting | How labor lines are grouped: by person then task, by task, by task with subtotal, or by role then task. Blank uses Group by Task with Subtotal. |
| Summarize | Adds a summary table per person, role or project; Totals Only adds none. The Rate column shows only when Include Rate is ticked (Summarize by Person or by Role). |
| Show All Hours | Lists every time line, including lines with Include unticked. With a Summarize value, the amount columns are hidden. Fixed fee, expense and additional items still show included lines only. |
| Display Amount Column | Shows or hides the pre-tax Amount column in the summary table and the time detail |
| Display Tax Column | Shows or hides the Tax (or VAT) column in the summary table |
| Tax = GST/QST | Uses its own summary layout; saving ticks Display Amount Column and unticks Display Tax Column |

None of these change the invoice amounts: they only change what is printed.

**Example.** An invoice has 10 hours included and 2 hours not included. With Show All Hours unticked the PDF lists **10** hours; ticked, it lists all **12**, and the Invoice Total still reflects only the 10 included hours.

**Example.** Summarize by Person with Include Rate ticked: the summary shows hours, rate and amount for each resource. Tick Show All Hours as well and the amount column disappears, leaving hours only.

### 8. Invoice Number

When an Invoice is created, Klient PSA gives it the **Invoice Prefix** from the Klient Invoice settings followed by the last used number + 1, and stores that number back in the settings. A value typed on the new invoice is replaced; you can edit the number afterwards. When the invoice is posted to QuickBooks and the number is already used there, Klient PSA raises it until it is unique, saves the new number and moves the counter up.

**Example.** Invoice Prefix *INV-*, last number 1041 → the next invoice is **INV-1042** and the setting becomes 1042. If INV-1042 already exists in QuickBooks, the invoice is saved as INV-1043 when posted.

### 9. Posting to accounting systems

Changing an Invoice’s Status to **Posted** sends it to each accounting integration that is enabled. The result is written back to the invoice.

| **System** | **Sent when** | **Id stored in** | **Result or error in** |
| --- | --- | --- | --- |
| QuickBooks Online | Posted, with the QuickBooks integration enabled and QB Invoice Id blank | QB Invoice Id | Sync Message (blank after success) |
| Xero | Posted, with Enable Xero Integration ticked | Xero Invoice Id | Sync Result |
| Sage Intacct | Posted with Sync Invoices on and Intacct Invoice Id blank (the scheduled sync also picks these up). The save is blocked if the Invoice Account has no Intacct Customer Id. | Intacct Invoice Id | Sync Result |
| Accounting Seed | Posted, with Enable AccountingSeed Integration ticked | AccountingSeed Billing Id | AccountingSeed Message |
| Sage Live | Posted, with Enable Sage Live Integration ticked. With Enable Invoice Posting By Batch Process, Post Invoice In Sage is ticked and the invoice goes in the next scheduled run. | Sage Sales Invoice Id | Sync Message |

- **Grouping.** Accounting Line Items Grouping and Accounting Expense Items Grouping decide whether time lines and expense items are sent one by one or added together per group. Fixed fee and additional items are never grouped, and the PDF and totals are not changed.
- **Apply Sales tax in QB.** Unticked, Klient PSA sends its own Total Tax Amount as a separate Total Tax line. Ticked, it sends no tax amount and tags each line with the QuickBooks tax code named like the invoice’s Tax value, so QuickBooks works out the tax.
- **Account Number** is the Sage Intacct general ledger account used for the lines of an AR invoice.

**Example (time grouping).** Alice (Consultant) has 3 h at 150 on Task A and 2 h at 150 on Task B. Resource > Role sends one line: **5 h, 750**. Task > Resource > Role sends two: **3 h / 450** and **2 h / 300**.

**Example (expense grouping, QuickBooks Online, Type).** Expenses Airfare 400, Airfare 250, Hotel 300 and one with no Expense Type of 50. QuickBooks receives three lines: **Airfare 650, Hotel 300, Expense 50**. With Do not group it receives four.

**Example (tax in QuickBooks).** Subtotal 1,000, Tax % 8, Total Tax Amount 80. Apply Sales tax in QB unticked: QuickBooks receives the lines plus a Total Tax line of **80**. Ticked with Tax = Sales Tax: the lines carry the QuickBooks *Sales Tax* code and QuickBooks calculates the tax at its own rate.

​

## Field Sets

**Invoice Fieldset** (`Krow__Invoice_Fieldset`): use this field set to add extra Invoice fields to the invoice PDF. It ships empty; any fields an administrator adds are shown on the generated invoice.

**Invoice Workspace Fieldset** (`Krow__Invoice_Workspace_Fieldset`): controls the header fields shown in the Invoice Workspace. Default fields: Invoice Name, Project, Invoice Date, Invoice Number, Due Date.

​

## Buttons & Components

### Generate PDFs

A list-view button that generates the Invoice PDF for every Invoice you select. The PDFs are created in the background; you receive an email when the process finishes, listing the PDFs generated and any errors. Each PDF is saved in the Files section of its Invoice record. At least one Invoice must be selected.

​

### Preview PDF

Opens a preview of the Invoice PDF in a new window so the document can be reviewed before it is sent.

​

### Get QB Payments

Retrieves the payments recorded in QuickBooks for this Invoice, creates or updates the matching Payment records, and so updates the Paid amount and Balance. The Invoice must already be synchronized with QuickBooks, and payment sync must be enabled on the QuickBooks integration details page in the Integration Hub.

​

### Get Xero Payments

Retrieves the payments recorded in Xero for this Invoice, creates or updates the matching Payment records, and so updates the Paid amount and Balance. The Invoice must already be synchronized with Xero, and payment sync must be enabled on the Xero integration details page in the Integration Hub.

​

### Invoice Workspace

Opens the Invoice Workspace for this Invoice, where you can review all of its time, expense, fixed-fee and additional lines in one place and select lines to Include, Un-Include, Write-Off or Un-Write-Off. The header fields shown are controlled by the Invoice Workspace Fieldset.

​

### Apply Prepayment

Applies a prepayment held on the Invoice Account to this Invoice. Select one of the account’s prepayments; the action shows the Invoice Subtotal, the Prepayment Amount to Apply (the prepayment’s percentage applied to each invoice, or the full subtotal when none is set, never more than the prepayment’s remaining balance) and the Remaining Invoice Amount. On confirmation it adds a negative Invoice Additional Item for that amount and reduces the prepayment’s balance. The Invoice must have an Invoice Account.

​

### Generate Missing Line Items

Completes an Invoice whose line items were not all generated (for example one left in Error status). It runs in the background and adds only the missing lines for the same period and scope; existing lines are not deleted or recreated. If the invoice is already fully generated, a message says there is nothing to generate. Refresh the invoice after a moment to see the updated status.

​

### Invoice Record Page

The Invoice record page shows a Status path in the header, Details, Chatter and Activity tabs, a Related tab with the invoice’s line items, payments and files, and a Prepayments list showing the prepayments held on the Invoice Account.

​

## Validation Rules

There are no active validation rules defined on the Invoice object.

---

# Related Articles

[Organization](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=organization-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Invoice Additional Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-additional-item-object-reference&tab=helparticle)
[Invoice Expense Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-expense-item-object-reference&tab=helparticle)
[Invoice Fixed-Fee Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-fixed-fee-item-object-reference&tab=helparticle)
[Invoice Line Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-line-item-object-reference&tab=helparticle)
[Payment](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=payment-object-reference&tab=helparticle)
