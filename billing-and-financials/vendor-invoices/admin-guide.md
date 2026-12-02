---
title: "Vendor Invoices - Admin Guide"
type: "Admin Guide"
feature: "Vendor Invoices"
category: "Billing & Financials"
published: "2026-07-17"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AjNFKA0"
keywords: "vendor invoice, vendor bill, subcontractor billing, accounts payable PSA, vendor payment tracking, Salesforce vendor management, project cost tracking"
---

# Vendor Invoices - Admin Guide

*Admin Guide · [Vendor Invoices](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AjNFKA0)*

---

Admin Guide

# Vendor Invoices

Setup, configuration, and troubleshooting guide for Salesforce administrators. Covers vendor organization setup, project resource linking, permission assignment, and optional accounting integrations.

## 1. Setup Steps

### Step 1: Mark an Organization as a Vendor

▼

**Why:** Only organizations marked as a vendor appear in the Generate Vendor Bill interface. Without this flag, the organization cannot be selected when generating vendor invoices.

1. Navigate to the **Organization** record for the subcontractor or consulting firm.
2. Check the **Vendor** (Krow__Vendor__c) checkbox.
3. Set the **Vendor Type** (Krow__Vendor_Type__c) to **Consultant** or **Employee**.
4. Click **Save**.

![Klient PSA Organization record for a subcontractor with the Vendor checkbox selected](https://klient.com/wp-content/uploads/2026/07/vendor-invoices-organization-vendor-flag-scaled.png)

### Step 2: Link Project Resources to the Vendor Organization

▼

**Why:** This connects a resource's approved timesheets to the vendor for billing. Resources without the Vendor field populated will not appear in Generate Vendor Bill, even if their timesheets are approved.

1. Navigate to the **Project Resource** record for the subcontractor.
2. In the **Vendor** (Krow__Vendor__c) lookup field, select the vendor Organization. Only organizations with the Vendor checkbox checked appear in this lookup.
3. Click **Save**.

#### Important: Page Layout Verification

The **Vendor** (Krow__Vendor__c) field must be visible on the Project Resource page layout. If missing from the layout, it will be left blank during setup and timesheets will silently fail to appear in Generate Vendor Bill.

![Project Resource record in Klient PSA with Vendor lookup field populated and External Resource checkbox checked](https://klient.com/wp-content/uploads/2026/07/vendor-invoices-project-resource-vendor.png)

### Step 3: Mark External Resources

▼

**Why:** The External Resource flag is required for a resource's time entries to appear in Generate Vendor Bill. Expense lines appear regardless of this setting, but time entries are excluded if this checkbox is not checked.

1. On the **Project Resource** record, check the **External Resource** (Krow__External_Resource__c) checkbox.
2. Click **Save**.

### Step 4: Assign Permissions to Users

▼

**Why:** Controls which users can generate and manage Vendor Invoices. Users without the appropriate permission set will not have access to the Generate Vendor Bill interface or Vendor Invoice records.

1. Navigate to **Setup → Permission Sets**.
2. Open the **Klient Execution And Delivery Admin** permission set (or the equivalent full-access Klient permission set for your org).
3. Click **Manage Assignments → Add Assignments**, select the users, then click **Assign**.

### Step 5: Configure Sage Intacct Integration (Optional)

▼

**Why:** Required to post Vendor Invoices to Sage Intacct, either manually via the Send to Intacct button or automatically via a scheduled batch job.

1. Navigate to **Setup → Custom Settings → Intacct Integration** (Krow__Intacct_Integration__c).
2. Enable the **Sync Vendors** (Krow__Sync_Vendors__c) checkbox and save.
3. On each vendor Organization record, populate the **Intacct Vendor Id** (Krow__Intacct_Vendor_Id__c) with the vendor's ID from Sage Intacct.
4. For expense line sync: ensure the related project has **Sync to Intacct** enabled.
5. To sync manually: open a Vendor Invoice and click **Send to Intacct**.
6. To sync automatically: schedule the Intacct sync batch via **Setup → Apex Jobs**.

### Step 6: Configure Xero Integration (Optional)

▼

**Why:** Enables Vendor Invoices to be automatically posted to Xero when the invoice is updated. The Xero Reference Id (Krow__Xero_Reference_Id__c) field on the Vendor Invoice stores the reference returned by Xero after each sync.

1. Configure the Xero connection via Klient's Xero integration settings.
2. On each Vendor Line Item and Vendor Expense Item, configure **Account Code Mapping** (Krow__Account_Code_Mapping__c) to map line item types to the appropriate Xero chart of accounts.

### Step 7: Configure QuickBooks Integration (Optional)

▼

**Why:** Enables vendor bills created in QuickBooks to be automatically imported into Klient PSA as Vendor Invoices. Note: this is a one-way sync — QuickBooks imports into Klient PSA only. Vendor Invoices created in Klient PSA are not pushed back to QuickBooks.

1. On each Project Resource record for a QuickBooks vendor, populate the **QB Vendor Id** (Krow__QB_Vendor_Id__c) field with the vendor's ID from QuickBooks.
2. The QuickBooks sync batch creates Vendor Invoice records in Klient PSA automatically when new vendor bills are detected in QuickBooks.

## 2. Troubleshooting

#### Timesheets not appearing in Generate Vendor Bill

1. Confirm the Project Resource has the **Vendor** (Krow__Vendor__c) field populated with the correct vendor Organization.
2. Verify the **External Resource** (Krow__External_Resource__c) checkbox is checked on the Project Resource.
3. Confirm timesheets are in **Approved** status.
4. Check for custom validation rules on the Timesheet Split object that may fire silently during generation.

#### Sage Intacct sync produces no result or error

1. Navigate to **Setup → Apex Jobs** and check the **IntacctSyncBatch** status for errors.
2. Verify **Sync Vendors** is enabled in Custom Settings → Intacct Integration.
3. Confirm the **Intacct Vendor Id** (Krow__Intacct_Vendor_Id__c) is populated on the vendor Organization record.
4. For expense line sync: verify the related project has **Sync to Intacct** enabled.

#### Same line items reappear on the next invoice run

1. Ensure the **Include** (Krow__Include__c) checkbox is checked for every line item before the invoice is approved.
2. Verify the **Vendor Paid** (Krow__Vendor_Paid__c) checkbox is set to true on the related Timesheet Split records after invoice creation.
