---
title: "Quickbooks Accounting Integration - Admin Guide"
type: "Admin Guide"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-11-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JLBKA2"
keywords: "QuickBooks admin setup, QBO integration configuration, Named Credential QuickBooks, permission sets QB, account code mapping, expense sync setup, payment sync schedule, Klient PSA admin"
---

# Quickbooks Accounting Integration - Admin Guide

> Admin guide for configuring Klient PSA's QuickBooks integration. Covers Named Credentials, permissions, account code mapping, feature toggles, and troubleshooting.

*Admin Guide · [Quickbooks Accounting Integration](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JLBKA2)*

---

Admin Guide

# Quickbooks Accounting Integration

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps (Required)](#setup)
- [2. Optional Configuration](#optional)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps (Required)

### Step 0: Create the QuickBooks App (Prerequisite)

▼

**Why:** Klient connects to QuickBooks Online through an app that you create in your own Intuit Developer account. The app provides the Client ID and Client Secret you enter in Step 1. If you already have an app for Klient, skip to item 5.

**Before you start:**

- This setup applies to **Klient v43 and later**.
- You need a System Administrator profile in Salesforce and an admin login to the QuickBooks Online company you want to connect.

1. Go to `https://developer.intuit.com` and sign in with your QuickBooks login. If this is your first visit, create the developer account when prompted.
2. Select **My Hub > App dashboard** from the upper-right corner.
3. Select the app card with a **+** to create a new app and follow the on-screen steps.
4. When asked for scopes, select the **accounting** scope (`com.intuit.quickbooks.accounting`). The payments scope is not needed.
5. Open the app and select **Keys and credentials** from the left pane.
6. Choose **Development** to connect a QuickBooks sandbox company, or **Production** to connect your live company, then turn on **Show credentials**.
7. Copy the **Client ID** and **Client secret**. You enter them in Step 1.

**Note:** Production keys appear only after Intuit approves the Production Key questionnaire, which opens the first time you select **Production**. Development keys work only with sandbox companies.

### Step 1: Create Auth. Provider for QuickBooks Online

▼

**Why:** Creates the OpenID Connect authentication provider that Salesforce uses to authenticate with QuickBooks Online. This must be configured before creating the Named Credential, because the Named Credential in Step 2 gets its QuickBooks login from this Auth. Provider.

1. Navigate to **Setup > Auth. Providers**
2. Click **New** to create an Auth. Provider
3. Select **Open ID Connect** as the Provider Type
4. Give a meaningful **Name** to your Auth. Provider
5. Under **Consumer Key**, enter the Client ID from your QuickBooks app
6. Under **Consumer Secret**, enter the Client Secret from your QuickBooks app
7. For the **Authorize Endpoint URL**, enter `https://appcenter.intuit.com/connect/oauth2`
8. For the **Token Endpoint URL**, enter `https://oauth.platform.intuit.com/oauth2/v1/tokens/bearer`
9. Set **Default Scopes** to `com.intuit.quickbooks.accounting`
10. Click **Save**
11. On the saved Auth. Provider, copy the **Callback URL** from the **Salesforce Configuration** section
12. In your QuickBooks app, select **Settings > Redirect URIs**, choose **Development** or **Production** to match the keys you used, select **Add URI** and paste the Callback URL
13. Add a second URI: your org URL followed by `/apex/QBIntegration` (for example `https://YourOrg.lightning.force.com/apex/QBIntegration`)
14. Select **Settings > App URLs** and choose **Development** or **Production** to match the keys you used. Enter your org domain without `https://` as the **Host domain** (for example `YourOrg.my.salesforce.com`), enter the same `/apex/QBIntegration` URL as the **Launch URL** and the **Disconnect URL**, leave **Connect/Reconnect URL** empty, then click **SaveCritical:** The Callback URL must be registered as a Redirect URI in the QuickBooks app before you continue. Without it, the authentication in Step 2 fails.

**Upgrading from an earlier Klient setup:** You can delete the old Redirect URIs, except the first one, which looks like `https://developer.intuit.com/v2/OAuth2Playground/RedirectUrl`.

### Step 2: Create Named Credential for QuickBooks Online

▼

**Why:** Establishes the OAuth 2.0 connection between Salesforce and QuickBooks Online. This credential stores the authentication details Klient uses to communicate with the QBO API.

1. In Salesforce, navigate to **Setup > Named Credentials**
2. Click **New Legacy**
3. Under **Label**, enter a significant name for your Named Credential (e.g. `Klient_QB_Connector`)
4. Enter the URL that corresponds to the environment you are setting up:

  - **Production:** `https://quickbooks.api.intuit.com/v3/company/`
  - **Sandbox:** `https://sandbox-quickbooks.api.intuit.com/v3/company/`

5. In the **Identity Type** picklist, select **Named Principal**
6. Set the **Authentication Protocol** to **OAuth 2.0**
7. For **Authentication Provider**, click the magnifying glass icon and select the Auth. Provider you set up in the previous section
8. Click **Save**

This will authenticate Klient with QuickBooks. Select your QuickBooks company and click **Next**. You will be taken back to the Named Credentials screen. The **Authentication Status** should read **Authenticated**, indicating that the connection was successful.

![Screenshot of Salesforce Setup Named Credentials page showing Klient QB Connector configuration with OAuth 2.0 settings](https://klient.com/wp-content/uploads/2026/07/named-credential-setup-quickbooks-oauth-connection-1.png)

### Step 3: Connect QuickBooks Company in Integration Hub

▼

**Why:** Links your QuickBooks Online company to Klient PSA via the Named Credential you created in Step 2. This activates the integration for your specific QBO company.

1. Navigate to the **Integration Hub** (App Launcher > Integration Hub > QuickBooks)
2. Click **Connect With New Company**
3. Select the Named Credential (`Klient_QB_Connector`) from the dropdown
4. Enter your **QB Company ID** with no spaces. To find it in QuickBooks Online, click the cog icon, select **Account and Settings**, open the **Billing & Subscription** tab and copy the 16-digit Company ID
5. Click **Save & Authenticate**
6. Complete the OAuth flow in the QuickBooks popup window
7. Verify the company appears in the **Integration Details** table

**Critical:** The QB Company ID is entered here, in the Integration Hub, not in the Named Credential. It must NOT contain spaces. Spaces in the Company ID cause an "Illegal character in opaque part" error when Klient attempts to connect.

### Step 4: Assign Permission Sets

▼

**Why:** The **Klient Admin** permission set group is required for invoice posting to QuickBooks. The standard Klient User permission set is NOT sufficient for posting operations.

1. Navigate to **Setup > Permission Set Groups**
2. Find the **Klient Admin** permission set group
3. Click **Manage Assignments**
4. Click **Add Assignments** and select users who need to post invoices to QuickBooks
5. Click **AssignNote:** The **Klient User** permission set allows viewing QuickBooks data but does NOT grant the ability to post invoices or other records to QuickBooks.

![Screenshot of Salesforce Setup showing Klient Admin permission set group assignment required for QuickBooks invoice posting](https://klient.com/wp-content/uploads/2026/07/permission-set-assignment-quickbooks-integration-access-scaled.png)

---

## 2. Optional Configuration

Configure the following steps based on your organization's needs. Each step is independent unless otherwise noted.

### Step 5: Configure Invoice Account Code Mappings

▼

**Why:** Maps Klient invoice line items to the correct GL accounts in QuickBooks. Without this mapping, invoices cannot be posted with the proper account classification.

1. Navigate to the **Account Code Mapping** tab in Klient (`Account_Code_Mapping__c`)
2. Click **New** to create a new Account Code Mapping record
3. Click **SaveNote:** On save, the `AccountCodeMappingTrigger` fires and validates that the Klient field you specified actually exists on the chosen object. The `Integration_Status__c` defaults to **Draft**.

4. Assign the mapping to invoice items: on invoice line item records (`Invoice_Line_Item__c`, `Invoice_Expense_Item__c`, `Invoice_Fixed_Fee_Item__c`, `Invoice_Additional_Item__c`), populate the **Account Code Mapping** lookup field. Some items also support an **Entity Account Code Mapping** lookup for entity-level overrides. Vendor invoice items and Tasks can also reference an Account Code Mapping.

### Step 6: Map Expense Types to QB Account Codes

▼

**Why:** Links Klient expense categories to QuickBooks expense accounts for bidirectional expense sync. Each Expense Type must map to a valid QBO Account ID.

**How to get QBO Account IDs:** Log into the QuickBooks Developer Console, connect to your QBO company, query Accounts, and copy the Account ID for each expense type you need to map.

1. Navigate to the **Expense Type** records in Klient
2. Open each Expense Type record
3. Populate the **`Krow__Accounting_System_Expense_Type_Id__c`** field with the corresponding QBO Account ID
4. Click **Save**
5. Repeat for each Expense Type that needs to sync with QuickBooks

### Step 7: Map Vendor IDs on Project Resources

▼

**Why:** Associates Klient team members and vendors with QuickBooks Vendor records. This mapping is required for pushing expenses to QuickBooks as Bills.

**How to get QBO Vendor IDs:** In QuickBooks Online, navigate to **Expenses > Vendors**, select the vendor, and copy the ID from the URL.

1. Navigate to the **Project Resource** records that represent vendors
2. Open each Project Resource record
3. Populate the **`Krow__QB_Vendor_Id__c`** field with the corresponding QBO Vendor ID
4. Click **SaveNote:** If a vendor does not yet exist in QuickBooks, Klient can auto-create the vendor record during expense sync.

### Step 8: Populate QB Customer IDs on Accounts (Recommended)

▼

**Why:** Pre-links Salesforce Accounts to QuickBooks Customers. Without this, Klient searches QuickBooks by account name during each invoice post, which can cause slight delays. Pre-populating IDs ensures direct matching, avoids potential name mismatches, and improves sync performance.

**How to get QBO Customer IDs:** In QuickBooks Online, navigate to **Sales > Customers**, select the customer, and copy the ID from the URL.

1. Open each **Account** record in Salesforce
2. Populate the **`QB_Customer_Id__c`** field with the corresponding QBO Customer ID
3. Click **SaveNote:** This is a standard Account field (no `Krow__` prefix). Pre-populating this field is recommended as a best practice to ensure direct customer matching, avoid potential name mismatches, and improve sync performance.

### Step 9: Populate QB Project IDs on Projects

▼

**Why:** Adds a ProjectRef to posted invoices in QuickBooks, associating them with the correct QBO Project. This is a manual ID mapping only; there is no automatic project sync between Klient and QuickBooks.

**How to get QBO Project IDs:** In QuickBooks Online, navigate to **Projects**, select the project, and copy the ID from the URL.

1. Open each **Project** record in Klient
2. Populate the **`Krow__QB_Project_Id__c`** field with the corresponding QBO Project ID
3. Click **SaveNote:** QBO Project IDs are unique and case-sensitive. Ensure exact accuracy when entering IDs.

### Step 10: Enable Feature Toggles

▼

**Why:** Each toggle activates a specific sync capability between Klient and QuickBooks. Configure only the toggles relevant to your business processes.

1. Navigate to the **Integration Hub**
2. Click on **QuickBooks**
3. Locate the feature toggle section for your connected company
4. Enable the toggles you need:

  - **Sync Expense:** Push approved expenses to QuickBooks as Bills
  - **Get Expense from Purchase:** Pull QuickBooks Purchase records as Klient Expenses
  - **Get Expense from Bill:** Pull QuickBooks Bill records as Klient Expenses
  - **Enable Get Payment from QB:** Import payments from QuickBooks
  - **Sync Receipt Files to QB:** Upload receipt attachments with expenses to QuickBooks
  - **Sync Receipt Files From QB:** Download receipts from QuickBooks expenses
  - **Default Expense Account:** Set the default GL account for expenses (double-click the field to edit)

5. Click **Save** after configuring toggles

![Screenshot of Integration Hub with admin configuring feature toggles for expense sync, payment import, and receipt management](https://klient.com/wp-content/uploads/2026/07/integration-hub-quickbooks-company-connections-feature-toggles-1-scaled.png)

### Step 11: Schedule QBPaymentSyncBatch

▼

**Why:** Automates recurring payment import from QuickBooks. Without scheduling, users must manually click "Get QB Payments" on each invoice.

1. Navigate to **Setup > Apex Classes**
2. Click the **Schedule Apex** button
3. Select **QBPaymentSyncBatch** as the Apex class
4. Set the desired frequency (e.g., daily, weekly)
5. Click **SaveFirst run:** The first run imports only the payments created in QuickBooks in the last 20 days. After that, each run imports only the payments created since the previous run.

**Critical:** The user who schedules this batch job must remain active in Salesforce. If the scheduling user becomes inactive, the batch fails with `INACTIVE_OWNER_OR_USER`. If this occurs, reschedule the job under an active user.

**Alternative:** Users can manually click **Get QB Payments** on individual invoices instead of scheduling the batch.

### Step 12: Add "Get QB Bill Record" Button to Expense List View

▼

**Why:** Enables users to manually pull QuickBooks Bills as Klient Expenses directly from the Expense list view.

1. Navigate to **Setup > Object Manager > `Krow__Expense_Krow__c` > List View Button Layout**
2. Add the **Get QB Bill Record** button to the layout

Click **Save

**

### Step 13: Setting the Accounting Line Items Grouping for QuickBooks Online

### ▼

The **Accounting Line Items Grouping** field on the Invoice controls how invoice line items are summarized before they are posted. The field ships with six values, **all supported by the QuickBooks Online integration**:

- **Do not group** — posts each invoice line item individually (default).
- **Project** — summarizes the invoice’s line items by Project.
- **Resource** — one line per resource, showing hours and bill rate.
- **Task and Bill Rate** — summarizes line items by Task and Bill Rate.
- **Resource > Role** — one line per resource and role. The role is the Project Role on the timesheet split the line was billed from.
- **Task > Resource > Role** — the same as Resource > Role, grouped under each task.

A group billed at more than one rate shows a blended rate.

**Recommended setup for QuickBooks Online orgs:**

1. **Set a default.** To make new invoices post consistently, set a default value on the field (for example, **Resource**). Users can still change the grouping per invoice before posting.
2. **Review one invoice after upgrading.** Line descriptions now read "Resource, Role" (or "Task: Resource, Role").

**If you deactivated Resource > Role or Task > Resource > Role** on earlier guidance, reactivate them in *Setup → Object Manager → Invoice → Fields & Relationships → Accounting Line Items Grouping → Values*.

### Step 14: Setting the Accounting Expense Items Grouping for QuickBooks Online

▼

**Why:** The **Accounting Expense Items Grouping** field on the Invoice controls how Invoice Expense Items are summarized before they are posted. Without it, expense items are sent one line per item, so a project with many small expenses produces a long customer-facing invoice.

The field ships with four values, but **only three are supported by the QuickBooks Online integration**:

- **Do not group** — posts each Invoice Expense Item individually (default).
- **Project** — posts a single summary expense line named for the project.
- **Type** — posts one line per Expense Type, ordered A–Z. Expense items with no Expense Type are collapsed onto a single line named "Expense", sent last.
- **Task > Type** — the grouping used by the **Sage Intacct** integration. It is **not supported by QuickBooks Online**; if selected, QBO ignores the grouping and posts the expense items individually.

Grouping changes only how many lines the invoice carries. A grouped line posts a quantity of 1 with the group total as the unit price, so the invoice total is unchanged.

**Recommended setup for QuickBooks Online orgs:**

1. **Deactivate the Sage Intacct-only value.** If you use QuickBooks Online (not Sage Intacct), deactivate **Task > Type** so users cannot select a grouping QBO will ignore (*Setup → Object Manager → Invoice → Fields & Relationships → Accounting Expense Items Grouping → Values*).
2. **Set a default.** To make new invoices post consistently, set a default value on the field. Users can still change the grouping per invoice before posting.
3. **Leave it on Do not group where account codes must stay separate.** A grouped line takes its Account Code Mapping and Class from the first expense item in the group, so use **Do not group** when each mapping must post to its own QuickBooks account.

---

## 3. Troubleshooting

### Common Issues

#### Issue: "3200 AuthenticationFailed" error

**Cause:** The QuickBooks Online OAuth token has expired, typically after a QBO password change or extended inactivity.

**Solution:**

1. Navigate to the **Integration Hub**
2. Find the affected company row in the Integration Details table
3. Click **Re-authenticate**
4. Complete the OAuth flow in the QuickBooks popup

#### Issue: "Illegal character in opaque part" error

**Cause:** The QB Company ID saved for the company in the Integration Hub contains spaces.

**Solution:**

1. Navigate to the **Integration Hub** and click **QuickBooks**
2. In the **Integration Details** table, check the **QB Company Id** of the affected company
3. Open that company's **QB Integration Detail** record and remove any spaces from the **QB Company Id** field
4. Click **Save** and retry the operation

#### Issue: "Request has invalid or unsupported property" error

**Cause:** The "Task and Bill Rate" Accounting Line Items Grouping is incompatible with the current configuration.

**Solution:**

1. Navigate to the invoice
2. Change the **Accounting Line Items Grouping** from "Task and Bill Rate" to **Resource**
3. Retry the posting operation

#### Issue: QBPaymentSyncBatch fails with INACTIVE_OWNER_OR_USER

**Cause:** The user who originally scheduled the batch job has been deactivated in Salesforce.

**Solution:**

1. Navigate to **Setup > Apex Classes**
2. Delete the existing scheduled job
3. Reschedule **QBPaymentSyncBatch** under an active user

#### Issue: $0 expenses with no descriptions created

**Cause:** Missing Expense Type field mappings or incorrect sync source (Bills vs. Purchases).

**Solution:**

1. Verify that all Expense Type records have the **`Krow__Accounting_System_Expense_Type_Id__c`** field populated correctly
2. Confirm you are using the correct sync toggle (**Get Expense from Purchase** vs. **Get Expense from Bill**) for your QuickBooks record type

#### Issue: "Operation Create/Update with Deposit turned off" error

**Cause:** The Sales Deposit preference is disabled in QuickBooks Online.

**Solution:**

1. Log into **QuickBooks Online**
2. Navigate to **Settings > Sales**
3. Enable the **Sales Deposit** preference
4. Retry the operation in Klient

---

## 4. Deployment Checklist

### Pre-Deployment

- **Named Credential created** — Verify the Named Credential shows an **Authentication Status** of **Authenticated**
- **QuickBooks company connected** — Verify the company appears in the Integration Hub with the correct QB Company ID (no spaces)
- **Permission sets assigned** — Verify users who need to post invoices have the Klient Admin permission set group
- **Account Code mappings configured** — If posting invoices, verify GL account mappings are in place
- **Expense Type mappings set** — If syncing expenses, verify `Krow__Accounting_System_Expense_Type_Id__c` is populated
- **Feature toggles enabled** — Only enable the sync capabilities you need

### Testing

- **Test in sandbox** — Connect to a QBO sandbox company and test end-to-end invoice posting
- **Verify permissions** — Confirm Klient Admin users can post invoices and Klient User users can only view
- **Test expense sync** — If enabled, verify expenses flow correctly between Klient and QuickBooks
- **Test payment import** — If scheduled, verify QBPaymentSyncBatch runs successfully

### Go-Live

- **Production Named Credential** — Create and authenticate against your production QBO company
- **QB Customer IDs populated** — Pre-populate `QB_Customer_Id__c` on Accounts
- **Batch job scheduled** — If using automated payment import, schedule QBPaymentSyncBatch under a permanent active user
- **User training completed** — Users understand invoice posting and expense sync workflows
