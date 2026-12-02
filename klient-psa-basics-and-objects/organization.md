---
title: "Organization"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWxtKAG"
keywords: "company, billing entity, seller company, legal entity, invoicing entity, default company, subcontractor, supplier, company settings, tax rates and logo, invoice footer defaults, work schedule defaults, accounting company id, multi-company setup"
---

# Organization

> Reference for the Organization object (Krow__Organization__c) in Klient PSA: billing Company and Vendor record with logo, tax, invoicing, work schedule, and accounting integration fields.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWxtKAG)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Upload Logo](#btn-upload-logo)
    - [Advisory Bar](#btn-advisory-bar)
    - [Related Lists](#btn-related-lists)

- [Related Articles](#related-articles)

---

# Organization

An Organization record represents a billing entity in Klient PSA. It is used both as a **Company** (a seller entity that issues invoices) and as a **Vendor** (a subcontractor or supplier you purchase services from).

---

# Description

The **Organization** object (`Krow__Organization__c`) stores the configuration for the billing entities used throughout Klient PSA. When the **Vendor (Krow__Vendor__c)** checkbox is unchecked, the record acts as a **Company** that owns invoices. A new Klient Project created under it with no Currency takes the Organization’s **Currency** and **Default Language**, and invoices created for it take the Organization’s invoice settings (such as **Formatting**, **Summarize**, **Footer**, tax rates and **Invoice Approved Time Only**). The default weekly work schedule (**Mon** to **Sun**) and **Default Holiday Schedule** are copied into a new Work Schedule when a Project Resource is created with this Organization selected. When **Vendor** is checked, the same record represents a third-party vendor that can be referenced by Purchase Orders, Vendor Invoices, Contract Lines, and Project Resources.

Organization records also carry the identifiers and settings used by the accounting integrations (Intacct, Xero, QuickBooks, Sage) so that invoices, projects, and payments sync to the correct company, dimension, and transaction type in the external system.

​

## Good to know

- A single Organization record can be flagged as a **Company** or a **Vendor** through the **Vendor (Krow__Vendor__c)** checkbox. Lookups across the application filter on this flag — for example, the Project and Invoice **Organization** lookups show only non-vendor records, while the Purchase Order and Contract Line **Vendor** lookups show only vendor records.
- The Organization marked as **Default Company (Krow__Default_Company__c)** is automatically populated on a Klient Project when no Organization is specified.
- Only one Organization can be marked as **Default Company**. If another Organization already has it checked, saving a second one shows the error "You already have default company,please uncheck default company checkbox to save this new organization". Uncheck **Default Company** on the current default first.
- The **Brand Color** of the Organization marked as **Default Company** sets the background color of the Advisory Bar.
- The weekday fields (**Mon** through **Sun**) define the default number of working hours per day. When a Project Resource is created with this Organization selected in its **Organization** field, a Work Schedule is created for that resource using these hours and the Organization’s **Default Holiday Schedule**. For example, Mon to Fri = 8 and Sat/Sun blank gives the new resource a 40-hour week. Later changes to the Organization do not update existing Work Schedules.
- The **Tax % (Krow__Tax__c)**, **Tax 2 % (Krow__Tax_2__c)**, and **Tax (Krow__Tax_Type__c)** fields drive how tax is calculated and labeled on invoices. Tax 2 % is a second rate (for example QST alongside GST) and is added to the invoice total for every Tax type except VAT.
- Invoice presentation is controlled by the **Formatting**, **Summarize**, **Include Notes**, **Include Rate**, and **Footer** fields, while **Invoice Approved Time Only** and **Invoice Approved Expenses Only** control whether only approved records are invoiced.
- The accounting identifier fields (such as **Accounting Company ID**, **Intacct Vendor Id**, **Xero Organisation**, and the dimension/transaction-type fields) are only relevant when an accounting integration is configured.
- The **Logo (Krow__Logo_Url__c)** and **Organization File Logo (Krow__Organization_Logo__c)** formula fields render the uploaded logo image. Use the **Upload Logo** button to attach a logo file.

​

## Data Model

The Organization object sits at the billing and vendor layer of Klient PSA. Below are the key child objects that reference an Organization:

| **Child Object** | **API Name** | **Description** |
| --- | --- | --- |
| Klient Project | `Krow__Project__c` | Projects reference the Organization (Company) under which they are billed, via the Organization lookup. |
| Invoice | `Krow__Invoice__c` | Invoices reference the issuing Organization (Company) via the Organization lookup. |
| Project Resource | `Krow__Project_Resources__c` | Project Resources reference an Organization in two ways: the Organization lookup (any Organization; used to create the resource’s Work Schedule from the Organization’s default hours and holiday schedule) and the Vendor lookup (Organizations flagged as Vendor only). |
| Purchase Order | `Krow__Purchase_Order__c` | Purchase Orders reference the Organization (Vendor) via the Vendor lookup. |
| Vendor Invoice | `Krow__Vendor_Payment__c` | Vendor Invoices reference an Organization in two ways: the Organization lookup (the Company, non-vendor Organizations only) and the Vendor lookup (the Organization flagged as Vendor that issued the invoice). |
| Contract Line | `Krow__Contract_Line__c` | Contract Lines reference an Organization (Vendor) via the Vendor lookup. |
| Sage Dimension Mapping | `Krow__Sage_Dimension_Mapping__c` | Maps the Organization (Company) to its Sage accounting dimension via the Company lookup. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Organization__c | ***Organization*** | ***a0x*** | ***59*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Organization Name | Text(80) | The name of your company or of the vendor. Prints as the sender name on invoices and vendor invoices, and is sent as the vendor name when vendors are synced to Sage Intacct. |
| `Krow__Account__c` | Account | Lookup(Account) | Optional link to the Salesforce Account that represents this Organization. For reference only: invoices take their customer and billing address from the Project’s Account, not from this field. |
| `Krow__Main_Contact__c` | Main Contact | Lookup(Contact) | The primary Contact for this Organization. For vendors synced to Sage Intacct it is sent as the vendor’s primary contact, and changing it marks the vendor for update there. Also shown in the Organization lookup search. |
| `Krow__Address__c` | Address | Long Text Area(32768) | Your company’s (or the vendor’s) postal address, as free text. Prints as the sender address on invoices and vendor invoices. The customer’s billing address on an invoice comes from the Account, not from here. |
| `Krow__Default_Company__c` | Default Company | Checkbox | Tick this on your own company. Only one Organization can be the Default Company: saving a second one shows an error until you untick the first. When ticked:<br>- A new Project saved with no Organization gets this one and, if the Project has no Currency, its Currency and Default Language.<br>- Its Brand Color colors the Advisory bar.<br>- It is preselected as the invoicing Organization when you generate vendor invoices.<br>Unticked by default.<br>⚙ **Setting: controls the default on new Projects, the Advisory bar color and vendor invoices** — [How it works](#calc-company) |
| `Krow__Vendor__c` | Vendor | Checkbox | Tick this for a subcontractor or supplier. When ticked:<br>- It can be chosen in the Vendor field of Project Resources, Purchase Orders, Contract Lines and Vendor Invoices.<br>- It can no longer be the Organization on Invoices or Vendor Invoices, and is hidden from the Project Organization lookup by default.<br>- With Sync Vendors on in Intacct Integration, it is created as a vendor in Sage Intacct when saved.<br>Unticked by default.<br>⚙ **Setting: controls which lookups offer this Organization and Sage Intacct vendor sync** — [How it works](#calc-company) |
| `Krow__Vendor_Type__c` | Vendor Type | Picklist | The kind of vendor: Consultant (default) or Employee. Sent as the vendor type to Sage Intacct, and changing it marks an already synced vendor for update there. No other effect in Klient PSA. |
| **Logo & Branding** |  |  |  |
| `Krow__Logo_Url__c` | Logo | Formula(Text) | Shows the Organization’s logo, whether stored as a file or as an older attachment. Upload it with the Upload Logo button rather than editing the Id fields.<br>⚙ **Formula: image from Logo File Id if filled, else from Logo Attachment Id, else blank** |
| `Krow__Organization_Logo__c` | Organization File Logo | Formula(Text) | Shows the logo only when it was uploaded as a file. Logos stored as attachments do not show here; use the Logo field to see either kind.<br>⚙ **Formula: image from Logo File Id if filled, else blank** |
| `Krow__Logo_File_Id__c` | Logo File Id | Text(25) | Id of the logo when it is stored as a Salesforce file (the default). Filled by the Upload Logo button and onboarding, which also clear Logo Attachment Id. Do not edit by hand.<br>⚙ **Set by the Upload Logo button and onboarding** — [How it works](#calc-logo) |
| `Krow__Logo_Id__c` | Logo Attachment Id | Text(18) | Id of the logo when it is stored as an attachment. The fallback logo on invoices and project status reports, and the logo used on vendor invoice PDFs. Do not edit by hand.<br>⚙ **Set by the Upload Logo button when logos are stored as attachments** — [How it works](#calc-logo) |
| `Krow__Brand_Color__c` | Brand Color | Text(7) | Hex color code of your brand color, starting with # (for example #177DE9, the default). It colors the Advisory bar. Only the Brand Color of the Organization marked Default Company is used; on others it has no effect. |
| **Invoicing & Billing** |  |  |  |
| `Krow__Payment_Schedule__c` | Payment Schedule | Picklist | Default payment terms (Net 15, Net 30, Net 45, Net 60 or Upon Receipt), copied to a new invoice that has none. The invoice Account’s Payment Schedule takes priority. On a vendor, it also fills its Vendor Invoices. |
| `Krow__Currency__c` | Currency | Picklist | Default currency (CAD, USD, EUR, GBP, AUD, INR), copied to new Projects, invoices and Vendor Invoices that have none, and sent to Sage Intacct as the vendor currency.<br>⚙ **Filled from, and kept in step with, the record currency in multi-currency orgs** — [How it works](#calc-currency) |
| `Krow__Use_Project_Currency_for_Billing__c` | Use Project Currency for Billing | Checkbox | Chooses where a new invoice’s currency comes from when the invoice has none. Ticked (the default): the invoice uses the Project’s currency. Unticked: it uses this Organization’s Currency. A currency already chosen on the invoice is kept.<br>⚙ **Setting: controls whether invoices take the Project’s or the Organization’s currency** — [How it works](#calc-currency) |
| `Krow__Tax__c` | Tax % | Percent(18, 3) | The main tax rate for invoices from this Organization. Copied to a new invoice’s Tax % when blank, and applied to the amount after discount. On a vendor, also copied to its Vendor Invoices when their Tax % is blank or 0. |
| `Krow__Tax_2__c` | Tax 2 % | Percent(18, 3) | A second tax rate, for example QST alongside GST in Quebec. Copied to a new invoice’s Tax 2 % when blank. The invoice adds it to the total for every Tax type except VAT. |
| `Krow__Tax_Type__c` | Tax | Picklist | The kind of tax on invoices from this Organization: Sales Tax (default), VAT or GST/QST. When an invoice is created, or its Organization is changed, the invoice’s Tax is set to this value. On the invoice:<br>- VAT: Tax 2 % is not added to the total.<br>- GST/QST: when the invoice is saved, Display Amount Column is ticked and Display Tax Column is unticked.<br>⚙ **Setting: Copied to the invoice Tax; VAT drops Tax 2 %, GST/QST changes the invoice columns** — [How it works](#calc-currency) |
| `Krow__Invoice_Approved_Time_Only__c` | Invoice Approved Time Only | Checkbox | Ticked by default. When ticked, invoices you create by hand for this Organization get Invoice Approved Time Only ticked, so only approved time is added to them. Invoices built with Generate Invoices ignore this setting and follow the approval status chosen in the search. On a vendor, it is copied to its Vendor Invoices as Approved Time Only.<br>⚙ **Setting: Ticks Invoice Approved Time Only on manually created invoices** — [How it works](#calc-invoice) |
| `Krow__Invoice_Approved_Expenses_Only__c` | Invoice Approved Expenses Only | Checkbox | Ticked by default. When ticked, invoices you create by hand for this Organization get Invoice Approved Expenses Only ticked, so only approved expenses are added to them. Invoices built with Generate Invoices ignore this setting and follow the approval status chosen in the search. On a vendor, it is copied to its Vendor Invoices as Approved Expenses Only.<br>⚙ **Setting: Ticks Invoice Approved Expenses Only on manually created invoices** — [How it works](#calc-invoice) |
| `Krow__Formatting__c` | Formatting | Picklist | Default layout of invoice line items, copied to the Formatting of new invoices that have none: Group by Person, then Task; Group by Task (preselected); Group by Task with Subtotal; Group by Role, then Task. The Invoice Account’s own Formatting takes priority. Also copied to new vendor payments when this Organization is the vendor. An invoice printed with no Formatting uses Group by Task with Subtotal.<br>⚙ **Setting: Default for new invoices and vendor payments; the Invoice Account’s value wins** — [How it works](#calc-invoice) |
| `Krow__Summarize__c` | Summarize | Picklist | Default summary style, copied to the Summarize of new invoices that have none. Totals Only (preselected) prints no summary table; Summarize by Person, Summarize by Project and Summarize by Role add a table of hours and amounts grouped that way. The Invoice Account’s own Summarize takes priority. Also copied to new vendor payments when this Organization is the vendor.<br>⚙ **Setting: Default for new invoices and vendor payments; the Invoice Account’s value wins** — [How it works](#calc-invoice) |
| `Krow__Include_Notes__c` | Include Notes | Checkbox | When ticked, new invoices under this Organization get Include Notes ticked, which adds a Notes column (service, fixed fee item and expense notes) to the invoice PDF’s charges table. Unticked by default. The copy only ever ticks the box. Timesheet notes are controlled by Display Timesheet Notes.<br>⚙ **Setting: Default copied to new invoices (when ticked)** — [How it works](#calc-invoice) |
| `Krow__Include_Rate__c` | Include Rate | Checkbox | When ticked, new invoices under this Organization get Include Rate ticked, which adds a Rate column to the Summarize by Person and Summarize by Role tables of the invoice PDF. Ticked by default. A ticked box wins: unticking it on the Invoice Account does not remove the rate while the Organization has it ticked. To hide rates, untick it here or on the invoice.<br>⚙ **Setting: Default for new invoices; ticked on the Invoice Account or here ticks the invoice** — [How it works](#calc-invoice) |
| `Krow__Footer__c` | Footer | Long Text Area(32768) | Footer text for invoices under this Organization. Copied to a new invoice’s Footer when blank, and printed at the bottom of each page of the invoice PDF. Editing it here does not change existing invoices. |
| `Krow__Payment_Information__c` | Payment Information | Rich Text Area(32768) | Rich-text payment instructions (for example, bank details) for invoices under this Organization. Copied to a new invoice’s Payment Information when blank and printed on the invoice PDF. Editing it here does not change existing invoices. |
| **Localization & Display** |  |  |  |
| `Krow__Date_Format__c` | Date Format | Picklist | Date format on invoice and vendor payment PDFs: MM-DD-YYYY (preselected), DD-MM-YYYY or DD-MMM-YYYY. Copied to a new invoice’s Date Format when blank. An invoice with no Date Format of its own prints with the Organization’s current value, or MM-DD-YYYY if both are blank. It does not change how dates appear elsewhere in Salesforce.<br>⚙ **Setting: Default copied to new invoices and vendor payments; PDF fallback** — [How it works](#calc-invoice) |
| `Krow__Default_Language__c` | Default Language | Picklist | Default language for this Organization’s invoices, chosen from the languages Salesforce supports. It fills a new Project’s Invoice Language when blank, and a new invoice’s Language when neither the Project nor the Invoice Account gives one. An invoice PDF with no language set anywhere else uses it, then English. It does not change users’ Salesforce language.<br>⚙ **Setting: Default for Project Invoice Language and invoice Language; PDF fallback** — [How it works](#calc-invoice) |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Standard Salesforce record currency, in multi-currency orgs only. Klient PSA keeps it in step with the Currency field, so edit Currency rather than this field.<br>⚙ **Kept in sync with Currency (multi-currency orgs)** — [How it works](#calc-currency) |
| `Krow__Display_Timesheet_Notes__c` | Display Timesheet Notes | Checkbox | When ticked, new invoices under this Organization get Display Timesheet Notes ticked, which adds each time entry’s timesheet notes to the time detail of the invoice PDF. Ticked by default. A ticked box wins: it is set on the invoice if either the Invoice Account or this Organization has it ticked. To hide notes, untick it here and on the Account, or on the invoice. Also copied to new vendor payments.<br>⚙ **Setting: Default for new invoices; ticked on the Invoice Account or here ticks the invoice** — [How it works](#calc-invoice) |
| `Krow__Show_All_Hours__c` | Show All Hours | Checkbox | When ticked, new invoices under this Organization get Show All Hours ticked. The invoice PDF then also lists time lines not marked Include on the invoice; when the invoice also has a Summarize value, the amount columns are hidden so those hours appear without charges. Unticked by default. The copy only ever ticks the box.<br>⚙ **Setting: Default copied to new invoices (when ticked)** — [How it works](#calc-invoice) |
| `Krow__Expense_Receipts_Image_View__c` | Expense Receipts Image View | Picklist | How expense receipt images print on invoice and vendor payment PDFs: Default (full size, the default value) or Thumbnail. Copied to a new invoice or vendor payment when its own value is blank. Only has an effect when Include Expense Receipts is ticked on the invoice or vendor payment.<br>⚙ **Setting: Default copied to new invoices and vendor payments** — [How it works](#calc-invoice) |
| **Default Work Schedule** |  |  |  |
| `Krow__Mon__c` | Mon | Number(4, 2) | Default working hours on Monday. When a Project Resource is created with this Organization, Klient PSA creates a Work Schedule for them and copies this value into its Mon field. Later changes do not update existing Work Schedules. |
| `Krow__Tue__c` | Tue | Number(4, 2) | Default working hours on Tuesday, copied into the Tue field of the Work Schedule created for a new Project Resource with this Organization. Later changes do not update existing Work Schedules. |
| `Krow__Wed__c` | Wed | Number(4, 2) | Default working hours on Wednesday, copied into the Wed field of the Work Schedule created for a new Project Resource with this Organization. Later changes do not update existing Work Schedules. |
| `Krow__Thu__c` | Thu | Number(4, 2) | Default working hours on Thursday, copied into the Thu field of the Work Schedule created for a new Project Resource with this Organization. Later changes do not update existing Work Schedules. |
| `Krow__Fri__c` | Fri | Number(4, 2) | Default working hours on Friday, copied into the Fri field of the Work Schedule created for a new Project Resource with this Organization. Later changes do not update existing Work Schedules. |
| `Krow__Sat__c` | Sat | Number(4, 2) | Default working hours on Saturday, copied into the Sat field of the Work Schedule created for a new Project Resource with this Organization. Later changes do not update existing Work Schedules. |
| `Krow__Sun__c` | Sun | Number(4, 2) | Default working hours on Sunday, copied into the Sun field of the Work Schedule created for a new Project Resource with this Organization. Later changes do not update existing Work Schedules. |
| `Krow__Default_Holiday_Schedule__c` | Default Holiday Schedule | Lookup(Holiday Schedule) | Default Holiday Schedule, copied into the Work Schedule created for a new Project Resource with this Organization. Later changes do not update existing Work Schedules. Cleared if the Holiday Schedule is deleted. |
| **Accounting Integration** |  |  |  |
| `Krow__Journal_Type__c` | Journal Type | Picklist | Sage Live only. Default journal type, copied to a new invoice’s Journal Type when blank; the invoice’s own value is the one posted. Values: Krow Invoice (default), Vendor Payments, Test. Sage Live cannot create a journal for an invoice without one. |
| `Krow__Accounting_Company_ID__c` | Accounting Company ID | Text(25) | Your company’s ID in the connected accounting system. QuickBooks: the company ID (blank = default company). Sage Intacct: the entity used for invoices and other synced records (blank = Default Intacct Company Id). Accounting Seed: the Ledger ID. |
| `Krow__Account_Number__c` | Account Number | Text(30) | GL account number for this company’s invoices, copied to a new invoice’s Account Number when blank. Sage Intacct sends it as the GL account on each invoice line; if blank, the default account in the Intacct settings is used. |
| `Krow__Intacct_Vendor_Id__c` | Intacct Vendor Id | Text(30) | This Organization’s vendor ID in Sage Intacct, filled in by the vendor sync. While blank, saving the vendor creates it in Intacct; once filled, changes are sent as updates.<br>⚙ **Set by the Sage Intacct vendor sync (Sync Vendors)** — [How it works](#calc-intacct) |
| `Krow__Xero_Organisation__c` | Xero Organisation | Lookup(Xero Integration Detail) | The connected Xero organisation that this company’s invoices, vendor payments (bills) and payments are posted to. If blank, Klient PSA posts to one of the authorized Xero organisations, so set it whenever more than one is connected.<br>⚙ **Setting: Chooses which Xero organisation receives this company’s transactions** |
| `Krow__Customer_Dimension_ID__c` | Customer Dimension ID | Text(255) | Sage Live only. For a vendor, the Sage Live customer dimension used to look up the vendor’s tax treatment and tax code when a Vendor Payment is posted as a purchase invoice. |
| `Krow__Project_Dimension_UID__c` | Project Dimension UID | Text(255) | Sage Live only. The Sage Live Project dimension under which a project tag is created when a project for this company is sent to Sage Live. |
| `Krow__Location_ID__c` | Location ID | Text(25) | Sage Intacct only. The entity used to sync customer accounts, projects and tasks for this company when Enable Entity Level Sync is ticked in the Intacct Integration settings; it overrides the Default Intacct Company Id. Blank = top level. |
| `Krow__Purchase_Invoice_Transaction_Type__c` | Purchase Invoice Transaction Type | Text(255) | Sage Live only. Name of the Sage Live document type used when this company’s Vendor Payments are posted as purchase invoices; must match exactly. If blank, the Purchase Invoice Transaction Type in the Sage Live settings is used. |
| `Krow__Sales_Invoice_Transaction_Type__c` | Sales Invoice Transaction Type | Text(255) | Sage Live only. Name of the Sage Live document type used when this company’s invoices are posted as sales invoices; must match exactly. If blank, the Sales Invoice Transaction Type in the Sage Live settings is used. |
| `Krow__Update_Accounting_System_Data__c` | Update Accounting System Data | Checkbox | Sage Intacct vendors only. Ticked when a synced vendor’s key details change; the scheduled Intacct sync sends the update and clears it. It stays ticked if the sync fails.<br>⚙ **Set when a synced vendor changes; cleared after a successful Intacct sync** — [How it works](#calc-intacct) |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area | Date and outcome (success, or the error message) of the last Sage Intacct vendor sync of this Organization. Other accounting integrations do not write it.<br>⚙ **Written by the Sage Intacct vendor sync** — [How it works](#calc-intacct) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique Salesforce ID of this Organization record. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue who owns this record. |
| `IsDeleted` | Deleted | Checkbox | Ticked when the record has been moved to the Recycle Bin. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. |
| `CreatedDate` | Created Date | Date/Time | The date and time this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last modified this record, including changes made by automation running as that user. |
| `LastModifiedDate` | Last Modified Date | Date/Time | The date and time this record was last modified, by a user or by automation. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are defaults, settings or values that Klient PSA fills in. Two rules apply throughout:

- **Defaults are copied, not linked.** An Organization value reaches an invoice, vendor payment, Project or Work Schedule when that record is created (for invoices, also when their Organization or Invoice Account is changed). Editing the Organization later does not change existing records.
- **Only empty values are filled.** A value already on the invoice is kept, and tick boxes are only ever ticked, never unticked. The one exception is **Tax**, which always replaces the invoice’s Tax.

### 1. Default Company and Vendor

| **Setting** | **What it does** |
| --- | --- |
| Default Company | Only one Organization can have it ticked; saving a second one is blocked with an error until you untick the first. A new Project saved with no Organization gets the Default Company and, when the Project has no Currency, its Currency and Default Language. Its Brand Color colors the Advisory bar, and it is the invoicing Organization on the vendor invoice generation screen. |
| Vendor ticked | Offered in the Vendor lookup of Project Resources, Purchase Orders, Contract Lines and Vendor Invoices, and listed as a vendor on the vendor invoice generation screen. |
| Vendor unticked | Offered as the Organization on Invoices and Vendor Invoices. The Project Organization lookup filters vendors out by default, but the filter is optional. |

**Example.** Acme Consulting has Default Company ticked, Currency = CAD and Default Language = French. A new Project is saved with Organization and Currency blank: it gets Organization = **Acme Consulting**, Currency = **CAD** and Invoice Language = **French**. A Project created with Currency = USD also gets Acme Consulting but keeps **USD**.

**Example.** Smith Contracting has Vendor ticked. It can be picked as the Vendor on a Purchase Order, but not as the Organization on an Invoice.

### 2. Invoice defaults

When an invoice is created, or its Organization or Invoice Account is changed, Klient PSA fills these invoice fields from the Organization:

| **Organization field** | **Filled on the invoice** | **Priority** |
| --- | --- | --- |
| Formatting, Summarize, Payment Schedule | When blank | The Invoice Account’s value first, then the Organization’s |
| Include Rate, Display Timesheet Notes | When unticked | Ticked if the Invoice Account **or** the Organization has it ticked |
| Include Notes, Show All Hours | When unticked | Organization only |
| Invoice Approved Time Only, Invoice Approved Expenses Only | When ticked here, on invoices created by hand | Generate Invoices uses the approval status chosen in its search instead |
| Date Format, Expense Receipts Image View, Footer, Payment Information, Tax %, Tax 2 %, Account Number, Journal Type | When blank | Organization only |
| Default Language | When blank | The Project’s Invoice Language, then the Invoice Account’s Invoice Default Language, then the Organization’s |

- **Vendor payments** take a blank Formatting, Summarize, Date Format, Expense Receipts Image View and an unticked Display Timesheet Notes from the vendor Organization when the Vendor is set or changed.
- **On the PDF**, an invoice with no Date Format uses the Organization’s current Date Format, then MM-DD-YYYY; with no Language, the Project’s Invoice Language, then Default Language, then English; with no Formatting, Group by Task with Subtotal.

**Example.** Organization Formatting = Group by Role, then Task. Invoice Account Formatting blank: the invoice gets **Group by Role, then Task**. Invoice Account Formatting = Group by Task: the invoice gets **Group by Task**.

**Example.** Account Payment Schedule = Net 45, Organization = Net 30: the invoice gets **Net 45**. With the Account blank it gets **Net 30**.

**Example.** Organization Include Rate ticked, Invoice Account unticked: the invoice is ticked, and a Summarize by Role invoice prints **Consultant - 8.00 h - 120.00 - 960.00**. To hide the rate, untick Include Rate on the invoice.

**Example.** Date Format = DD-MMM-YYYY prints 28 September 2026 as **28-Sep-2026**.

### 3. Currency and tax

| **Field** | **How it works** |
| --- | --- |
| Use Project Currency for Billing | For an invoice with no Currency: ticked (the default) takes the Project’s Currency; unticked takes the Organization’s Currency. |
| Currency, Currency ISO Code | Multi-currency orgs only. On save, a blank Currency is filled from Currency ISO Code (if it is an active Currency value); a new or changed Currency overwrites Currency ISO Code. Edit Currency, not Currency ISO Code. |
| Currency on new Projects | Copied only if the value also exists in the Project’s Currency picklist. |
| Tax | Always set on the invoice when it is created or its Organization changes. VAT: Tax 2 % is not added. Sales Tax and GST/QST: both Tax % and Tax 2 % apply. GST/QST also ticks Display Amount Column and unticks Display Tax Column when the invoice is saved. |

**Example.** Organization Currency = CAD, Project Currency = USD. Use Project Currency for Billing ticked: the invoice is in **USD**. Unticked: **CAD**.

**Example.** Currency changed from USD to EUR: Currency ISO Code becomes **EUR** on save.

**Example.** Invoice amount 1,000, Tax % = 5%, Tax 2 % = 9.975%. Tax = GST/QST: tax 50 + 99.75, total **1,149.75**. Tax = VAT: total **1,050**.

### 4. Logo storage

Where the **Upload Logo** button stores the logo depends on the **Organization Logo By File** setting in the Klient Invoice settings (ticked by default after install).

| **Organization Logo By File** | **Logo stored as** | **Logo File Id** | **Logo Attachment Id** | **Organization File Logo shows it** |
| --- | --- | --- | --- | --- |
| Ticked | Salesforce File (previous logo file deleted) | Filled | Cleared | Yes |
| Unticked | Attachment | Cleared | Filled | No |

The **Logo** field shows either kind. Logos uploaded in onboarding are always stored as files. Invoices use the file logo while Organization Logo By File is ticked, otherwise the attachment.

**Example.** With the setting ticked, you upload acme.png: Logo File Id is filled, Logo Attachment Id is cleared, and **both** Logo and Organization File Logo show the image. With the setting unticked, the same upload fills Logo Attachment Id instead: Logo shows the image, Organization File Logo stays **blank**.

### 5. Sage Intacct vendor sync

Applies only when **Sync Vendors** is ticked in the Intacct Integration settings, and only to Organizations with Vendor ticked.

| **When** | **What happens** |
| --- | --- |
| Vendor saved with Intacct Vendor Id blank | Created as a vendor in Sage Intacct. The ID Intacct returns is written to Intacct Vendor Id, and Sync Result shows the date and outcome. |
| Organization Name, Intacct Vendor Id, Vendor Type, Currency or Main Contact changed on a synced vendor | Update Accounting System Data is ticked. |
| Scheduled Intacct sync | Sends ticked vendors. On success the box is cleared and Sync Result shows the sync date; on error it stays ticked, Sync Result shows the error, and the next run retries. |
| Vendor Payments | Sent to Intacct as bills only when their vendor has an Intacct Vendor Id. |

**Example.** Smith Contracting is saved with Vendor ticked: after the sync, Intacct Vendor Id holds Intacct’s vendor ID and Sync Result reads **Last Synced Date : <date>** with a success message. Renaming it to Smith Contracting Ltd ticks Update Accounting System Data; the next scheduled sync sends the new name and clears the box.

​

## Buttons & Components

### Upload Logo

Opens the Logo Upload page, where you enter a File Name, choose the logo image file, and click Save (or Cancel). The current logo is shown, or "No Logo Selected Yet". Where the logo is stored depends on the **Organization Logo By File** setting in the Klient Invoice settings. When it is checked, the logo is saved as a Salesforce File on the Organization, any previous logo file is replaced, **Logo File Id (Krow__Logo_File_Id__c)** is filled in and **Logo Attachment Id** is cleared. When it is unchecked, the logo is saved as an attachment, **Logo Attachment Id (Krow__Logo_Id__c)** is filled in and **Logo File Id** is cleared. The **Logo (Krow__Logo_Url__c)** formula field shows either one; **Organization File Logo (Krow__Organization_Logo__c)** shows only a logo saved as a file. If no file is chosen, the page shows "File name is Blank OR Logo File is not selected."

### Advisory Bar

Shown on the right of the Organization record page. It gives quick access to Help Articles (opened by default) and Release Notes, plus Klient Advisory for users who have access to it. Its background uses the **Brand Color** of the Default Company Organization.

### Related Lists

The Organization page lists the related Project Resources (Organization), Invoices (sorted by Due Date), Klient Projects and Files.

​

---

# Related Articles

[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Holiday Schedule](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=holiday-schedule-object-reference&tab=helparticle)
[Invoice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
