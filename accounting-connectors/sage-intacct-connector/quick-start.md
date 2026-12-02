---
title: "Sage Intacct Connector - Quick Start Guide"
type: "Quick Start Guide"
feature: "Sage Intacct Connector"
category: "Accounting Connectors"
published: "2026-03-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000950TKAQ"
keywords: "sage intacct, integration, quick start, setup, credentials, sync, project sync, invoice sync, integration hub, authentication, batch processing"
---

# Sage Intacct Connector - Quick Start Guide

> Get your Sage Intacct integration running in 5 minutes. This guide walks you through accessing the Integration Hub, entering credentials, enabling sync, and verifying your first successful sync.

*Quick Start Guide · [Sage Intacct Connector](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000950TKAQ)*

---

Quick Start Guide

# Sage Intacct Connector

Get your Sage Intacct integration running in 5 minutes. This guide walks you through accessing the Integration Hub, entering credentials, enabling sync, and verifying your first successful sync.

### In This Guide

- [1. Access the Integration Hub](#access-hub)
- [2. Enter Authentication Credentials](#enter-credentials)
- [3. Enable Data Synchronization](#enable-sync)
- [4. Sync Your First Record](#sync-first)
- [5. Verify Sync Results](#verify-results)

---

## 1. Access the Integration Hub

Navigate to the Integration Hub and select Sage Intacct integration from the visual picker to open configuration settings.

### Steps

1. Click the **App Launcher** (grid icon in the top-left of Salesforce)
2. Type **Integration Hub** in the search box
3. Click **Integration Hub** to open the Integration Hub page
4. Locate the **Sage Intacct** card (displays Sage Intacct logo)
5. Click the **Sage Intacct** card to open the integration configuration page

You'll now see the Intacct_Integration__c custom setting page where all configuration happens.

---

## 2. Enter Authentication Credentials

Input your Sage Intacct API credentials (Company Id, Sender Id, Sender Password, User Id, User Password) to establish the connection.

### Before You Begin

You need five credentials from your Sage Intacct account:

- Company Id (your Intacct company/entity identifier)
- Sender Id and Sender Password (provided by your Sage Intacct account manager)
- User Id and User Password (Intacct API user credentials)

### Steps

1. Navigate to Integration Hub, Click the Sage Intacct card.
2. Enter your **Company Id** in the **Company Id** field
3. Enter your **Sender Id** in the **Sender Id** field
4. Enter your **Sender Password** in the **Sender Password** field (will display as masked)
5. Enter your **User Id** in the **User Id** field
6. Enter your **User Password** in the **User Password** field (will display as masked)
7. Click **Save**

Your credentials are now encrypted and stored securely. The Integration Hub will display passwords as asterisks (***) to prevent credential exposure.

---

## 3. Enable Data Synchronization

Turn on sync toggles for the data types you want to synchronize (Projects, Invoices, Expenses, Resources) and configure default values.

### Choose What to Sync

Start with one or two data types to validate the integration, then expand to additional types later. Common starting points:

- **Projects only** - Validate basic integration without financial data
- **Invoices only** - Test financial sync with AR workflow
- **Projects + Invoices** - Common first deployment (operational + financial)

### Steps

1. Navigate to the Sync Toggle options— either through the Integration Hub or directly via Custom Settings (Intacct_Integration__c)
2. Check **Sync Projects** to enable project synchronization
3. Check **Sync Invoices** to enable invoice synchronization (recommended)
4. Leave other toggles unchecked for now (you can enable them later)

### Configure Default Values (Optional But Recommended)

1. Enter **Default Intacct Company Id** (your primary Intacct entity/location)
2. Enter **Default Invoice Account Code** (GL account for invoice revenue)
3. Enter **Default Expense Type** (GL account for expenses)
4. Set **Project Record Starting Number** (e.g., 1000) for auto-generated project IDs
5. Set **Resource Starting Number** (e.g., 100) for auto-generated employee IDs
6. Click **Save**

Your integration is now configured. Next, test with a sample record.

---

## 4. Sync Your First Record

Mark a test project with "Send to Intacct" checkbox and trigger synchronization to verify the integration is working correctly.

### Choose a Test Project

Select a non-critical project with simple data (no complex custom fields, no special characters in descriptions) for your first sync test.

### Steps

1. Navigate to a **Project** record in Klient PSA
2. Click **Edit** on the project
3. Check the **Send to Intacct** checkbox
4. Click **Save**

### Trigger the Sync

The integration syncs on a schedule (configured in Setup → Scheduled Jobs). For immediate testing:

1. Navigate to **Setup** (gear icon → Setup)
2. In Quick Find, type **Apex Classes**
3. Click **Apex Classes**
4. Click the **Schedule Apex** button
5. Search for **IntacctIntegrationScheduler**, set the desired schedule, and save.

### Alternatively (if using manual sync button)

The option to sync data with Intacct is available on the Utilities page, where it can be initiated by clicking the **Run Now** button.

### Wait for Sync Completion

Batch jobs typically complete within 1-5 minutes depending on record count and API response time.

---

## 5. Verify Sync Results

Check the Sync Result field on your synced record and review the Log (Krow__Log__c) to confirm successful data transfer to Sage Intacct.

### Check the Project Record

1. Refresh the Project record page (click browser refresh or F5)
2. Look for the **Sync Result** field on the project layout
3. Read the sync message:

  - **Success message:** Displays "Success" or confirmation with Intacct Project Id
  - **Error message:** Displays specific error (e.g., "Login information is incorrect", "Entity Slide is disabled")

If successful, you'll also see:

- **Intacct Project Id** field populated (e.g., "P-0001234")
- **Intacct Record Number** field populated

### Check the Logs

1. Navigate to **App Launcher** → **Logs**
2. Logs related to Intacct can be identified using the Type field, which displays values such as 'Intacct Issue', 'Intacct Update', or 'Intacct Utility' for Intacct-specific issues.
3. Review the detail field on Log Record page.
4. Check Last Synced Date, Object, Record Id and Error related information in detail field for reviewing issues.

### Verify in Sage Intacct

1. Log in to your Sage Intacct account
2. Navigate to **Projects** module
3. Search for the project by name or Intacct Record Number
4. Confirm the project appears with correct data (name, status, dates)

If the project appears in Sage Intacct with matching data, your integration is working correctly.

---

## Key Features at a Glance

#### Flexible Sync Toggles

Enable or disable sync for specific data types (projects, invoices, expenses, resources, tasks, vendors) without code changes. Each toggle operates independently.

#### Dual Invoice Modes

Choose between AR Invoice mode (direct accounts receivable) or Order Entry mode (sales invoice workflow with Draft/Pending/Closed states).

#### Account Code Mapping

Map Klient expense types and invoice categories to Sage Intacct GL accounts using the Account Code Mapping object for precise financial routing.

#### Automated Batch Processing

Schedule automatic synchronization hourly, daily, or on custom schedules. The batch processor handles sequential sync operations with built-in error handling.

#### Comprehensive Logging

Every sync operation logs to Log__c (Krow__Log__c) with full XML request/response, timestamps, and error traces for troubleshooting and compliance audits.

#### Multi-Currency Support

Sync invoices and expenses across multiple currencies with automatic currency code mapping (requires Sage Intacct multi-currency module).

#### Entity-Level Sync

For multi-entity organizations, sync records to the appropriate Sage Intacct entity based on project location or organization settings.

#### Field Mapping Validation

Use the Validate Field Mapping tool to test custom field mappings against live Sage Intacct API before production sync.

---

## Quick Reference

| Action | How |
| --- | --- |
| Access Integration Hub | **App Launcher** → **Integration Hub** → Click **Sage Intacct** card |
| Configure Credentials | 1. **Manage Intacct Integration Custom Setting** → Enter Company Id, Sender Id, Sender Password, User Id, User Password<br>2. **App Launcher** → **Integration Hub** → Click **Sage Intacct** card → Enter Company Id, Sender Id, Sender Password, User Id, User Password |
| Enable Project Sync | Check **Sync Projects** checkbox on Intacct_Integration__c record |
| Enable Invoice Sync | Check **Sync Invoices** checkbox on Intacct_Integration__c record |
| Mark Record for Sync | On Project record, check **Send to Intacct** checkbox and **Save** |
| View Sync Status | Check **Sync Result** field on synced record |
| Review Logs | **App Launcher** → **Logs** → Review the detail field on Log Record page. |
| Change Invoice Sync Mode | Toggle **Sync Klient Invoice with Order Entry** checkbox (checked = Order Entry mode, unchecked = AR Invoice mode) |
| Add Account Code Mapping | **App Launcher** → **Account Code Mappings** → **New** → Enter Klient Object, Field API Names, and Intacct target field |
| Validate Field Mappings | **App Launcher** → **Account Code Mapping** → Click on **Validate Mapping** Button |

---

## Troubleshooting

### Common Issues

#### Issue: "Login information is incorrect" error

**Solution:** Verify your API credentials in Intacct Integration custom settings/Integration Hub(Sage Intacct Card). Common issues:

- Sender Id or User Id is case-sensitive
- Sender Password expired (contact Intacct account manager)
- User Password changed in Intacct but not updated in Klient

#### Issue: "Entity Slide is disabled for this company" error

**Solution:** Enable the Slide entity module in Sage Intacct:

1. Log in to Sage Intacct
2. Navigate to **Applications** → **Company** → **Setup**
3. Enable the **Slide** entity module
4. Save and retry sync

#### Issue: Sync Result field shows blank (no message)

**Solution:** The Sync Result field on records is only populated when a record is updated manually, not through Scheduled Jobs. When Scheduled Jobs are executed, the results are updated in the Logs instead.

- For Project, check that "Send to Intacct" checkbox is enabled on the record.
- For Invoice, check status are updated correctly.
- For Expense, check approval status are updated correctly.

#### Issue: Project synced but task did not sync

**Solution:** Task sync requires:

- **Sync Tasks** checkbox enabled on Intacct Integration custom setting
- **Send to Intacct** checkbox enabled on the parent Project
- Task must have required fields populated (name, dates, etc.)

#### Issue: Currency field mapping errors

**Solution:** Ensure you're mapping to **CurrencyIsoCode** (standard Salesforce field), not **Krow__Currency__c**. Update Account Code Mapping if incorrect.

---

## Next Steps

### Expand Your Integration

1. Enable additional sync types (tasks, expenses, resources)
2. Configure Account Code Mappings for GL routing
3. Set up scheduled batch jobs for automatic sync
4. Train users on "Send to Intacct" checkbox usage for syncing project.

### Review Complete Documentation

- Admin Guide - Detailed setup and configuration
- Feature Reference - Complete capability documentation
- Troubleshooting Guide - Common issues and solutions

Need help? Contact your Salesforce Administrator or Klient Support.
