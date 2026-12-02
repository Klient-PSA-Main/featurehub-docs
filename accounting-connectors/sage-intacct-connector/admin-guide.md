---
title: "Sage Intacct Connector - Admin Guide"
type: "Admin Guide"
feature: "Sage Intacct Connector"
category: "Accounting Connectors"
published: "2026-08-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BBPxKAO"
keywords: "sage intacct, admin guide, setup, configuration, remote site settings, API credentials, account code mapping, field mapping validation, permissions, troubleshooting, deployment checklist, integration hub"
---

# Sage Intacct Connector - Admin Guide

> Setup, configuration, and troubleshooting guide for Salesforce administrators.

*Admin Guide · [Sage Intacct Connector](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BBPxKAO)*

---

Admin Guide

# Sage Intacct Connector

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Prerequisites](#prerequisites)
- [2. Setup Steps](#setup)
- [3. Permission Configuration](#permissions)
- [4. Troubleshooting](#troubleshooting)
- [5. Deployment Checklist](#checklist)

---

## 1. Prerequisites (Sage Intacct Configuration)

### Decision Required: Enable Required Sage Intacct Modules

▼

Before configuring the Klient integration, verify your Sage Intacct account has required modules enabled.

#### Required Modules:

- **Web Services** - For API access (required for all sync)
- **API User Account** - Create dedicated API user with appropriate permissions

#### Optional Modules (based on sync needs):

- **Entity Slide** - Required ONLY if syncing invoices as Order Entries
- **Multi-Currency** - Required ONLY if syncing multi-currency invoices

#### How to Check Module Status:

1. Log in to your Sage Intacct account
2. Navigate to **Applications → Company → Setup**
3. Review enabled modules list
4. Contact your Sage Intacct account manager if required modules are missing

#### Credentials to Obtain:

Contact your Sage Intacct account manager or partner to obtain:

- **Sender Id** - API gateway identifier (cannot create yourself)
- **Sender Password** - API gateway password (cannot create yourself)

**Create API user in Sage Intacct:**

1. Navigate to **Admin → Users**
2. Create new user with **Web Services** authorization enabled
3. Note the **User Id** and **User Password** for use in Step 2

---

## 2. Setup Steps

### Step 1: Configure Remote Site Settings

▼

**Why:** Enables HTTPS communication with Sage Intacct API endpoint for secure data transfer

1. Navigate to **Setup** (gear icon → Setup)
2. In Quick Find box, type **Remote Site Settings**
3. Click **Remote Site Settings**
4. Click **New Remote Site** button
5. Enter **Remote Site Name**: Intacct_Integartion (note: use exact spelling including typo)
6. Enter **Remote Site URL**: https://api.intacct.com/ia/xml/xmlgw.phtml
7. Check the **Active** checkbox
8. Leave **Disable Protocol Security** unchecked (keep secure)
9. Click **Save**

#### Verification:

- Remote site appears in list with Active status
- URL uses HTTPS protocol
- No error messages about invalid URL format

### Step 2: Enter API Authentication Credentials in Integration Hub

▼

**Why:** Establishes secure connection between Klient and Sage Intacct for API communication

#### Before You Begin:

Have these credentials ready (obtained in Prerequisites section):

- Company Id (from Sage Intacct company setup)
- Sender Id (from Sage Intacct account manager)
- Sender Password (from Sage Intacct account manager)
- User Id (from Sage Intacct API user account)
- User Password (from Sage Intacct API user account)

#### Procedure:

1. Click **App Launcher** (grid icon)
2. Type **Integrations** in search box
3. Click **Integrations** to open Integration Hub
4. Click the **Sage Intacct** card (displays Sage Intacct logo)
5. If first-time setup: Click **New** button
6. If updating credentials: Click **Manage** button, then **Edit**
7. Enter **Company Id** exactly as shown in Sage Intacct (case-sensitive)
8. Enter **Sender Id** exactly as provided by account manager (case-sensitive)
9. Enter **Sender Password** exactly as provided
10. Enter **User Id** for Sage Intacct API user (case-sensitive)
11. Enter **User Password** for Sage Intacct API user
12. Click **Save**

#### Verification:

- Return to view the record - passwords should display as *** (masked)
- No error messages about required fields
- Record saves successfully without validation errors

#### Common Mistakes:

- Extra spaces before/after credentials (trim whitespace)
- Incorrect case (credentials are case-sensitive)
- Using wrong User Id (must be API user, not your personal login)
- Expired Sender Password (contact account manager for renewal)

### Step 3: Configure Default Values & Company Settings

▼

**Why:** Provides fallback values for records missing required Intacct fields, preventing sync failures

1. On the Intacct_Integration__c record (from Step 2), click **Edit**
2. Enter **Default Intacct Company Id** (your primary Sage Intacct entity/location)
3. Enter **Default Invoice Account Code** (GL account number for invoice revenue)
4. Enter **Default Item Id** (Sage Intacct Item Master ID for billable services)
5. Enter **Default Expense Type** (GL account number for expenses)
6. Enter **Default Department** (department code for GL dimensions - optional)
7. Enter **Default Bill Action**: Submit or Draft (for vendor bills)
8. If using Order Entry mode: Enter **Default Order Entry State**: Draft, Pending, or Closed
9. Click **Save**

#### When to Use Specific Default Bill Actions:

- **Submit**: Vendor bills post immediately to AP aging (for pre-approved bills)
- **Draft**: Vendor bills require manual review in Sage Intacct before posting (for approval workflows)

#### When to Use Specific Order Entry States:

- **Draft**: Sales orders require approval in Sage Intacct before posting to AR
- **Pending**: Sales orders await fulfillment/delivery confirmation
- **Closed**: Sales orders post immediately to AR (for pre-approved invoices)

#### Tips:

- Default Company Id must match entity ID in Sage Intacct exactly
- Default Invoice Account Code should be a valid revenue GL account (e.g., 4000-series)
- Default Expense Type should be a valid expense GL account (e.g., 6000-series)
- Test defaults by syncing records without specific category assignments

### Step 4: Enable Sync Toggles for Data Types

▼

**Why:** Controls which Klient objects synchronize to Sage Intacct, enabling phased rollout

1. On the Intacct_Integration__c record, click **Edit**
2. Scroll to **Sync Toggles** section
3. Check **Sync Projects** to enable project synchronization
4. Check **Sync Project Assignments** to sync resource allocations (requires Sync Projects)
5. Check **Sync Tasks** to enable task synchronization (requires Sync Projects)
6. Check **Sync Task Assignments** to sync task resource allocations (requires Sync Tasks)
7. Check **Sync Resources** to sync Project Resources as Sage Intacct Employees
8. Check **Sync Invoices** to enable invoice synchronization
9. If syncing to Order Entry: Check **Sync Klient Invoice with Order Entry**
10. Check **Sync Expense** to enable expense synchronization
11. Check **Sync Vendors** to enable vendor/organization synchronization (optional)
12. Check **Enable Entity Level Sync** if using multi-entity Sage Intacct (optional)
13. Click **Save**

#### Recommended Phased Rollout:

- **Phase 1 (Week 1):** Enable Sync Projects only - validate project hierarchy sync
- **Phase 2 (Week 2):** Add Sync Invoices - test financial data flow
- **Phase 3 (Week 3):** Add Sync Resources and Sync Expenses - complete operational sync
- **Phase 4 (Week 4):** Add Sync Tasks, Sync Vendors - enable full detail tracking

#### Tips:

- Don't enable all toggles at once - start with projects only for initial testing
- Sync Project Assignments requires Sync Projects enabled (dependent)
- Sync Task Assignments requires Sync Tasks enabled (dependent)
- Order Entry mode requires "Entity Slide" enabled in Sage Intacct first

### Step 5: Set Up Account Code Mappings

▼

**Why:** Routes financial data to correct GL accounts in Sage Intacct for accurate financial reporting

1. Navigate to **App Launcher → Account Code Mappings**
2. Click **New** button
3. Select **Klient Object**: Krow__Expense__c (for expense mappings)
4. Enter **Klient Field API Name**: Krow__Expense_Type__c (or your expense category field)
5. Enter **Accounting System Field API Name**: ACCOUNTNO (Sage Intacct GL account field)
6. Select **Intacct Unit of Measurement**: count (each) or time (hour)
7. Click **Save**
8. **Repeat steps 2-7** for each expense type, creating one mapping record per expense category
9. **Repeat steps 2-7** for invoice categories (Klient Object = Krow__Invoice_Line_Item__c)
10. **Repeat steps 2-7** for any custom fields requiring sync

#### Example Mappings:

**Expense Type "Travel" → GL Account 6100:**

- Klient Object: Krow__Expense__c
- Klient Field API Name: Krow__Expense_Type__c
- Value in field: "Travel"
- Accounting System Field API Name: ACCOUNTNO
- Intacct GL Account: 6100

#### Tips:

- Create mappings BEFORE enabling financial sync (Sync Invoices or Sync Expense)
- Use Default Invoice Account Code and Default Expense Type as catch-all for unmapped categories
- Validate mappings after creation (see Step 6)
- Account codes must match Sage Intacct GL chart of accounts exactly

### Step 6: Validate Field Mappings

▼

**Why:** Ensures custom field mappings are correct before first sync, preventing data errors

1. Ensure API credentials are configured (Step 2 complete)
2. Ensure Account Code Mappings are created (Step 5 complete)
3. Navigate to **App Launcher → Validate Sage Intacct Field Mapping**
4. Page loads with "Validating......." message and animated spinner
5. Wait for validation to complete (typically 10-30 seconds)
6. When spinner stops, validation is complete
7. Navigate to **Account Code Mappings** list view
8. Review **Integration Status** column for each mapping:

  - **Success**: Mapping validated successfully
  - **Error**: Mapping validation failed

9. For records with **Error** status:

  - Open the record
  - Read **Integration Status Error** field for specific error message
  - Correct the mapping error
  - Re-run validation (repeat steps 3-8)

#### Common Validation Errors:

- "Field does not exist in Sage Intacct" - Verify Accounting System Field API Name is correct
- "Login information is incorrect" - Check API credentials in Step 2
- "Special characters not allowed" - Remove *, &, <, > from Klient field values
- "Invalid Unit of Measurement" - Select count or time from picklist

#### Tips:

- Run validation after creating ALL Account Code Mappings (batch validation)
- Success status confirms field exists in Intacct but doesn't validate GL account numbers
- Keep validation current - re-run after any Sage Intacct configuration changes
- Validation requires active internet connection and Sage Intacct API availability

### Step 7: Configure Record Numbering Sequences

▼

**Why:** Prevents ID conflicts and maintains unique record numbers in Sage Intacct

1. On the Intacct_Integration__c record, click **Edit**
2. Enter **Record Prefix** for projects (e.g., "PRJ-" or leave blank) - optional
3. Enter **Record Starting Number** for projects (e.g., 1000 - must be above existing Intacct project IDs)
4. Enter **Resource Starting Number** (e.g., 100 - must be above existing Intacct employee IDs)
5. Enter **Vendor Record Prefix** (e.g., "V-" or leave blank) - optional
6. Enter **Vendor Record Starting Number** (e.g., 1000 - must be above existing Intacct vendor IDs) - optional
7. Enter **Vendor Invoice Prefix** (e.g., "VINV-") - optional
8. Click **Save**

#### How to Determine Starting Numbers:

1. Log in to Sage Intacct
2. Navigate to **Projects → All Projects**
3. Sort by Project ID descending
4. Note highest project number (e.g., P-0500)
5. Set Record Starting Number above this (e.g., 1000)
6. Repeat for Resources (navigate to Admin → Users/Employees)
7. Repeat for Vendors (navigate to Accounts Payable → Vendors)

#### Tips:

- Leave gap between existing and new number ranges for future manual entries
- Prefixes are optional but help distinguish Klient-synced records
- Cannot change record numbers after initial sync - plan carefully
- Starting numbers increment automatically - you don't manage each ID individually

---

## 3. Permission Configuration

### Assign Klient Admin Permission Set Group

▼

**Why:** Grants administrative access to Integration Hub and integration configuration pages

1. Navigate to **Setup → Permission Set Groups**
2. Search for **Klient Admin** permission set group
3. Click **Klient Admin**
4. Click **Manage Assignments** button
5. Click **Add Assignments**
6. Search for and select administrators who will configure integrations
7. Click **Assign**
8. Click **Done**

#### Who Needs This Permission:

- System Administrators configuring integration settings
- Finance Managers viewing/updating Integration Hub configuration
- Users who need access to Account Code Mappings

#### Verification:

- Assigned users can access Integration Hub (App Launcher → Integrations)
- Assigned users can view/edit Intacct_Integration__c custom setting
- Assigned users can create/edit Account_Code_Mapping__c records

### Verify Sage Intacct API User Permissions

▼

**Why:** API user must have proper entity-level permissions for sync operations to succeed

#### Procedure (in Sage Intacct):

1. Log in to Sage Intacct as Administrator
2. Navigate to **Admin → Users**
3. Find the API user created in Prerequisites
4. Click to open user record
5. Verify **Web Services** authorization is enabled
6. Check **Permissions** tab - ensure user has:

  - Full access to Customers, Vendors, Projects, Tasks (based on sync needs)
  - Entity-level permissions if using multi-entity sync
  - Create/Read/Update permissions (Delete not required)

7. Save if any permissions were added

#### Tips:

- API user doesn't need Delete permissions - integration never deletes records
- Restrictive permissions cause "unauthorized" errors during sync
- Test with full permissions first, then restrict if needed for security
- Document which API user is configured for future credential rotation

---

## 4. Troubleshooting

### Issue: "Login information is incorrect" error in Sync Result field

#### Possible Causes:

- Sender Id or User Id is incorrect or misspelled (case-sensitive)
- Sender Password or User Password expired or incorrect
- API user disabled or deleted in Sage Intacct
- Company Id doesn't match Sage Intacct entity

#### Solution:

1. Navigate to Integration Hub → Sage Intacct configuration
2. Click **Manage**, then **Edit**
3. Verify all five credentials match Sage Intacct exactly:

  - **Company Id**: Check Sage Intacct → Company → Setup
  - **Sender Id/Password**: Confirm with Sage Intacct account manager
  - **User Id/Password**: Verify API user still exists in Admin → Users

4. Re-enter any suspect credentials (don't copy-paste - type manually to avoid hidden characters)
5. Click **Save**
6. Test sync with a single project

**If issue persists:**

- Contact Sage Intacct account manager to verify Sender credentials are active
- Verify API user has Web Services authorization enabled
- Check Sage Intacct system status (api.intacct.com) for service interruptions

### Issue: "Entity Slide is disabled for this company" error when syncing invoices

#### Possible Causes:

- Order Entry sync mode enabled but Entity Slide module not enabled in Sage Intacct
- Sage Intacct account doesn't have Order Entry license

#### Solution:

1. Log in to Sage Intacct
2. Navigate to **Applications → Company → Setup**
3. Locate **Entity Slide** in modules list
4. If not enabled:

  - Contact Sage Intacct account manager to enable Entity Slide module (may require licensing)
  - OR disable Order Entry mode in Klient (uncheck "Sync Klient Invoice with Order Entry")

5. If Entity Slide cannot be enabled, switch to AR Invoice mode:

  - Navigate to Integration Hub → Sage Intacct configuration
  - Uncheck **Sync Klient Invoice with Order Entry**
  - Click **Save**
  - Re-test invoice sync

### Issue: XML parse errors with "Fatal Error 68: xmlParseEntityRef: no name"

#### Possible Causes:

- Custom field values contain special characters (*, &, <, >) that break XML formatting
- Field data includes reserved XML characters without proper escaping

#### Solution:

1. Identify the failing record (check Integration Log for Record Id)
2. Open the record in Klient
3. Review all custom fields mapped in Account Code Mappings
4. Look for these characters in field values: *, &, <, >, ", '
5. Remove or replace special characters:

  - "This & That" → "This and That"
  - "Item *Premium*" → "Item Premium"

6. Save the record
7. Re-sync the record

#### Prevention:

- Add validation rules on custom fields to prevent special character entry
- Use formula fields to strip special characters before sync
- Document character restrictions for users entering data

### Issue: Currency field mapping errors (blank currency in Sage Intacct)

#### Possible Causes:

- Account Code Mapping targets Krow__Currency__c (custom field, often blank)
- Should target CurrencyIsoCode (standard Salesforce field, always populated)

#### Solution:

1. Navigate to **Account Code Mappings**
2. Find mapping for currency field
3. Click **Edit**
4. Change **Klient Field API Name** from Krow__Currency__c to **CurrencyIsoCode**
5. Click **Save**
6. Run **Validate Field Mapping** tool to confirm correction
7. Re-sync affected invoices

#### Verification:

- Check synced invoices in Sage Intacct - currency code should display correctly
- Multi-currency reports in Intacct should show proper currency segregation

### Issue: Projects sync but tasks do not sync

#### Possible Causes:

- Sync Tasks toggle not enabled in Integration Hub
- Parent project doesn't have "Send to Intacct" checkbox enabled
- Task missing required fields (name, dates)

#### Solution:

1. Navigate to Integration Hub → Sage Intacct configuration
2. Verify **Sync Tasks** checkbox is enabled
3. Click **Save** if you just enabled it
4. Open the parent Project record
5. Verify **Send to Intacct** checkbox is enabled on the project
6. Open the Task record
7. Verify task has:

  - Task Name populated
  - Valid start/end dates
  - No blank required fields

8. Wait for next scheduled sync or trigger manual sync
9. Check Integration Log for task-specific errors

#### Tips:

- Task sync depends on project sync completing first
- Parent project must have Intacct Project Id before child tasks can sync
- Review Integration Log filtered by Operation Name = "Task Sync" for errors

---

## 5. Deployment Checklist

Use this checklist to verify complete integration setup:

### Sage Intacct Prerequisites:

- ☐ Web Services module enabled in Sage Intacct
- ☐ API user created with Web Services authorization
- ☐ Entity Slide module enabled (if using Order Entry mode)
- ☐ Multi-Currency module enabled (if syncing international invoices)
- ☐ Sender Id and Sender Password obtained from account manager

### Salesforce Configuration:

- ☐ Remote Site Settings created (Intacct_Integartion - active)
- ☐ API credentials entered in Integration Hub (all 5 fields)
- ☐ Credentials verified (passwords display as *** when viewing)
- ☐ Default values configured (Company Id, Account Codes, Expense Type)
- ☐ Sync toggles enabled for required data types
- ☐ Record numbering configured (Project, Resource, Vendor starting numbers)

### Field Mapping:

- ☐ Account Code Mappings created for all expense types
- ☐ Account Code Mappings created for all invoice categories
- ☐ Field mappings validated using Validate Field Mapping tool
- ☐ All mappings show Integration Status = Success

### Permissions:

- ☐ Klient Admin permission set group assigned to administrators
- ☐ Sage Intacct API user has entity-level permissions
- ☐ End users have appropriate Klient object permissions

### Testing:

- ☐ Test project synced successfully
- ☐ Intacct Project Id populated on test project
- ☐ Sync Result shows success message
- ☐ Test project appears in Sage Intacct with correct data
- ☐ Integration Log shows successful sync operation

### Automation:

- ☐ IntacctIntegrationScheduler scheduled in Apex Jobs
- ☐ Scheduled job frequency configured (hourly, daily, custom)
- ☐ First scheduled run completed without errors
- ☐ Ongoing scheduled runs monitored weekly

### Production Go-Live:

- ☐ All testing complete with no errors
- ☐ Users trained on "Send to Intacct" checkbox usage
- ☐ Finance team trained on reviewing Sync Result fields
- ☐ Monitoring plan established for Integration Logs
- ☐ Support escalation process documented

---

## Next Steps

After completing setup:

1. Train project managers on "Send to Intacct" checkbox usage
2. Train finance team on reviewing Sync Result fields and Integration Logs
3. Monitor Integration Logs daily for first two weeks
4. Schedule weekly review of failed sync records
5. Expand to additional data types (tasks, vendors) after projects/invoices stabilize

For additional assistance, consult the Feature Reference for detailed capability documentation or contact Klient Support.
