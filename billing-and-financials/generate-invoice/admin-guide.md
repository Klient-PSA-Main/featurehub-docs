---
title: "Generate Invoice - Admin Guide"
type: "Admin Guide"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Kh3KAE"
keywords: "set up invoicing permissions, invoice numbering prefix and starting number, configure payment terms net 30, invoice field sets, invoice pdf template setup, async invoice generation, accounting integration setup, quickbooks xero intacct config, finance user access to invoices, troubleshoot invoice generation, invoice custom settings, org defaults for invoicing"
---

# Generate Invoice - Admin Guide

> Admin setup guide for Generate Invoice in Klient PSA. Covers permissions, invoice numbering, payment terms, field sets, organization defaults, async mode, PDF configuration, and troubleshooting.

*Admin Guide · [Generate Invoice](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Kh3KAE)*

---

Admin Guide

# Generate Invoice

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Invoice PDF Configuration](#pdf-config)
- [3. Accounting Integration Setup](#accounting)
- [4. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

### Step 1: Assign Permission Sets

▼

**Why:** Grant invoice access to finance users so they can create, edit, and manage invoices.

1. Navigate to **Setup → Permission Sets**
2. Depending on your Klient PSA edition, assign the appropriate Klient Admin permission sets (PS1, PS2, PS3, PS4) to each finance user
3. Click **Manage Assignments** on the relevant permission set
4. Click **Add Assignments**, select the users who need invoice access, and click **Assign**
5. Verify that the assigned permission set includes object-level access to `Krow__Invoice__c` and `Krow__Invoice_Line__c`

### Step 2: Configure Invoice Numbering

▼

**Why:** Set a prefix and starting sequence number so invoices are automatically numbered in a consistent format.

1. Navigate to **Setup → Custom Settings → Krow__Invoice_Integration__c**
2. Click **Manage**, then click **Edit** on the organization-level default
3. Set `Krow__Invoice_Prefix__c` to your desired prefix (e.g., **INV**)
4. Set `Krow__Invoice_Number__c` to the starting number for your invoice sequence (e.g., **1000**)
5. Click **Save**

![Klient Invoice custom setting detail page in Salesforce Setup showing the Invoice Prefix and Invoice Number fields](https://klient.com/wp-content/uploads/2026/07/generate-invoice-a1-invoice-numbering-setting-scaled.png)

### Step 3: Configure Payment Terms via Color Mapping Tab

▼

**Why:** Define default payment schedules and due date calculation rules so invoice due dates are set automatically.

1. Navigate to the **Color Mapping** tab [XXX - verify exact navigation path to Color Mapping tab]
2. Configure the available payment schedule options (e.g., Net 15, Net 30, Net 60)
3. Set the default term days for each payment schedule
4. Click **Save**

### Step 4: Configure Invoice Field Sets

▼

**Why:** Control which fields display on the Invoice record page and the Invoice Workspace header so users see relevant information.

1. Navigate to **Setup → Object Manager → Krow__Invoice__c → Field Sets**
2. Open `Krow__Invoice_Fieldset` to configure the fields displayed on the Invoice record layout
3. Drag desired fields into the field set and arrange them in order
4. Click **Save**
5. Open `Krow__Invoice_Workspace_Fieldset` to configure the fields displayed in the Invoice Workspace header
6. Drag desired fields into the field set and arrange them in order
7. Click **Save**

### Step 5: Configure Organization Defaults

▼

**Why:** Set organization-level default values for tax, language, and invoice generation behavior so new invoices inherit consistent settings.

1. Navigate to the **Krow__Organization__c** record for your organization
2. Set `Krow__Invoice_Approved_Time_Only__c` to **True** if invoices should only include approved timesheets
3. Set `Krow__Invoice_Approved_Expenses_Only__c` to **True** if invoices should only include approved expenses
4. Set `Krow__Sales_Invoice_Transaction_Type__c` to define the default transaction type for sales invoices
5. Click **Save**

### Step 6: Enable Async Invoice Generation

▼

**Why:** Required for large invoice batches to avoid Salesforce governor limits. Without async mode, generating invoices for projects with many timesheet entries may fail.

1. Navigate to **Setup → Custom Settings → Krow__Krow_Configuration__c**
2. Click **Manage**, then click **Edit** on the organization-level default
3. Check the `Krow__Enable_Generate_Invoice_In_Async_Mode__c` checkbox to enable it
4. Click **Save**

### Step 7: Configure Prevent Invoice Deletion

▼

**Why:** Protect finalized invoices from accidental deletion, ensuring audit compliance and data integrity.

1. Navigate to **Setup → Custom Settings → Krow__Krow_Configuration__c**
2. Click **Manage**, then click **Edit** on the organization-level default
3. Check the `Krow__Prevent_Invoice_Deletion__c` checkbox to enable it
4. Click **Save**

### Step 8: Suppress Information-Only Time Entry Invoice Lines

▼

**Why:** On billing methods other than Time & Expense (Fixed Fee, % Complete, Immediate, Installment), invoice generation adds the project's billable time as invoice line items flagged as not included, so they appear for information only and do not affect the invoice total. Turn them off for Billing Types whose customers should not see the underlying time at all.

1. Open the `Krow__Billing_Type__c` record used by the projects concerned
2. Check **Do Not Create Time Entry Invoice Lines** (`Krow__Skip_Time_Entry_Invoice_Lines__c`)
3. Click **Save**

- The checkbox is unchecked by default, so the information-only time entry lines are created unless you explicitly opt out.
- The setting applies to every project using that Billing Type. If only some of your Fixed Fee projects should drop the lines, create a second Billing Type for them instead of changing the shared one.
- It takes effect on invoices generated after the change — invoices that already exist are not modified.
- Fixed fee items, expense items, and billable Time & Expense lines are never affected by this setting.

## 2. Invoice PDF Configuration

### Step 9: Set Up Invoice PDF Templates

▼

**Why:** Customize the PDF layout, branding, and display options so generated invoice PDFs match your company requirements.

1. Navigate to an `Krow__Invoice__c` record
2. Configure the following display fields to control what appears on the PDF:

  - `Krow__Display_Amount__c` — Show or hide line item amounts
  - `Krow__Display_Tax__c` — Show or hide tax information
  - `Krow__Include_Rate__c` — Show or hide hourly rates
  - `Krow__Include_Notes__c` — Show or hide line item notes
  - `Krow__Include_Expense_Receipts__c` — Attach expense receipts to the PDF. Image receipts and PDF receipts are both included; PDF receipts are rendered page by page
  - `Krow__Expense_Receipts_Image_View__c` — Receipt display size: **Default** (full size) or **Thumbnail** (smaller 720×480 rendition). Set it on the Organization; each generated invoice inherits it

3. Set the `Krow__Formatting__c` picklist to select a PDF template
4. Click **Save**

### Step 10: Configure Multi-Lingual PDF

▼

**Why:** Enable invoicing in multiple languages so clients receive invoices in their preferred language.

1. On the `Krow__Invoice__c` record, set the `Krow__Language__c` field to the desired language for that invoice
2. To set a default language per client, navigate to the Account record and set `Krow__Invoice_Default_Language__c`
3. New invoices generated for that account will automatically inherit the default language

### Step 11: Configure Org-Wide Email Address for Invoice Sending

▼

**Why:** Ensure invoices are sent from a branded company email address rather than individual user addresses.

1. Navigate to **Setup → Organization-Wide Addresses**
2. Click **Add** to create a new org-wide email address (e.g., **billing@yourcompany.com**)
3. Set the **Display Name** (e.g., **Billing Department**) and Email Address
4. Complete the email verification process
5. Configure the invoice email sender to use this org-wide address [XXX - verify exact configuration steps for invoice email sender]

### Step 12: Convert PDF Receipts Attached Before 51.12

▼

**Why:** PDF receipts uploaded before this release have no page-images, so they will not appear on invoice PDFs until converted. New uploads are converted automatically — this is a one-time catch-up.

1. Create a Lightning App Page, Home Page or Tab and add the **Backfill PDF Expense Receipts** component (`expenseReceiptBackfill`). Restrict it to administrators
2. Open the page and click **Start Backfill**. By default it converts receipts on **un-invoiced** expense lines only
3. To also cover recently invoiced lines, tick **Also include already-invoiced expense lines (last 12 months)** before starting

## 3. Accounting Integration Setup

Klient PSA supports integration with several accounting platforms. Each integration has its own dedicated setup guide. Refer to the appropriate guide for your accounting system:

- **QuickBooks Online** — See the QuickBooks Integration Admin Guide for connection setup, account mapping, and sync configuration
- **Xero** — See the Xero Integration Admin Guide for OAuth setup, chart of accounts mapping, and invoice sync
- **Sage Intacct** — See the Sage Intacct Integration Admin Guide for Web Services credentials, dimension mapping, and posting configuration
- **Accounting Seed** — See the Accounting Seed Integration Admin Guide for native Salesforce integration setup and GL account mapping

## 4. Troubleshooting

### Common Issues

#### Issue: "You do not have the required permissions" when printing PDF

**Cause:** The user is missing the required permission set assignment, or object-level and field-level permissions on `Krow__Invoice__c` are insufficient.

**Solution:**

1. Navigate to **Setup → Permission Sets**
2. Verify the user is assigned the correct Klient Admin permission set (see Step 1)
3. Check that the permission set grants Read access to `Krow__Invoice__c` and all fields used in the PDF template
4. If using a custom profile, verify object-level and field-level security on `Krow__Invoice__c`

#### Issue: Invoiced Amount showing $0 or incorrect totals

**Cause:** Invoice line amounts may be out of sync, or multi-currency conversion rates may have changed after invoice creation.

**Solution:**

1. Run the Invoiced Amount recalculation utility [XXX - verify exact location of recalculation utility]
2. If using multi-currency, check that the conversion rates in **Setup → Manage Currencies** are correct for the invoice date
3. Review individual `Krow__Invoice_Line__c` records to verify amounts

#### Issue: Fixed Fee invoices still list time entries the customer should not see

**Cause:** The Billing Type used by the project still creates the information-only time entry invoice lines.

**Solution:**

1. Open the `Krow__Billing_Type__c` record assigned to the project
2. Check **Do Not Create Time Entry Invoice Lines** and save (see Step 8)
3. Delete and regenerate the affected invoices — the setting applies only to invoices generated after the change
4. If other projects share the same Billing Type and still need those lines, create a separate Billing Type for the projects that do not

#### Issue: Invoice generation fails with SOQL limits on large projects

**Cause:** Projects with a high volume of timesheet splits (1,400+) can exceed Salesforce governor limits during synchronous invoice generation.

**Solution:**

1. Enable async invoice generation mode (see Step 6)
2. Navigate to **Setup → Custom Settings → Krow__Krow_Configuration__c**
3. Verify that `Krow__Enable_Generate_Invoice_In_Async_Mode__c` is checked
4. Retry the invoice generation — the process will now run asynchronously and handle larger data volumes

#### Issue: A PDF expense receipt is missing from the invoice PDF

**Cause:** The receipt was attached before release 51.12, so it has no page-images to render. PDF receipts attached from 51.12 onwards are converted automatically as they are uploaded.

**Solution:**

1. Confirm **Include Expense Receipts** is checked on the invoice
2. Run the **Backfill PDF Expense Receipts** component (see Step 12)
3. Generate the invoice PDF again — the invoice itself does not need to be regenerated

#### Issue: A PDF receipt is still missing after running the backfill

**Cause:** The PDF is larger than approximately 1.9 MB, password-protected, or corrupt, and cannot be converted to page-images.

**Solution:**

1. Re-save the receipt as a smaller or unprotected PDF, or attach it as an image (PNG or JPG) instead
2. Re-attach it to the expense line and generate the invoice PDF again
3. The original PDF always stays attached to the expense line, whether or not it can be converted

#### Issue: A long PDF receipt is cut off on the invoice

**Cause:** Only the first 30 pages of a PDF receipt are converted for the invoice PDF.

**Solution:**

1. Split the receipt into separate PDFs of 30 pages or fewer and attach each to the expense line
2. The complete original PDF remains available on the expense line for anyone who needs it
