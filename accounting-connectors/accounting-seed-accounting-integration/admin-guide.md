---
title: "Accounting Seed Accounting Integration Admin Guide"
type: "Admin Guide"
feature: "Accounting Seed Accounting Integration"
category: "Accounting Connectors"
published: "2026-06-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGY9KAO"
keywords: "Accounting Seed setup, admin guide, enable accounting seed integration, accounting company id, account code, revenue gl account, ledger, troubleshooting, deployment checklist"
---

# Accounting Seed Accounting Integration Admin Guide

> Setup, configuration, permissions, and troubleshooting for the Klient PSA Accounting Seed Integration, including the deployment checklist.

*Admin Guide · [Accounting Seed Accounting Integration](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGY9KAO)*

---

Admin Guide

# Accounting Seed Accounting Integration

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

This guide walks administrators through enabling and configuring the Accounting Seed integration in Klient PSA. Because Accounting Seed is a Salesforce-native application, both Klient PSA and Accounting Seed must be installed in the same Salesforce org. The integration writes directly to Accounting Seed records, so there is no external connection, credential, or named credential to create.

## 1. Setup Steps

### Step 1: Enable the Accounting Seed Integration

▼

**Why:** Activates the automatic push of Klient projects, tasks, and invoices into Accounting Seed.

1. Go to **Setup** and open **Custom Settings**
2. Locate the **AccountingSeed Integration** (`Krow__AccountingSeed_Integration__c`) setting and open its records
3. Check the **Enable Accounting Seed Integration** (`Krow__Enable_AccountingSeed_Integration__c`) field
4. Click **Save**

You can also reach this setting from the Integrations page in Klient by selecting the Accounting Seed tile.

A1

Pending capture

**Title:** Enable Accounting Seed Integration custom setting screen

**Alt:** Enable Accounting Seed Integration checkbox in Klient custom settings

**Filename:** A1.png

**Location:** Setup → Custom Settings → AccountingSeed Integration

### Step 2: Add Accounting Seed Fields to Your Page Layouts

▼

**Why:** Lets users trigger the sync from a project and see whether each invoice synced successfully.

Add the following fields to the relevant layouts:

- On the **Project** layout: **Send to Accounting Seed** (`Krow__Send_to_AccountingSeed__c`) and **Accounting Seed Id** (`Krow__Accounting_seed_Id__c`)
- On the **Task** layout: **Accounting Seed Id** (`Krow__Accounting_seed_Id__c`)
- On the **Invoice** layout: **Accounting Seed Billing Id** (`Krow__AcctSeed_Billing_Id__c`) and **Accounting Seed Message** (`Krow__AcctSeed_Message__c`)

The **Accounting Seed Message** field is the only place sync results and error messages appear. Without it on the Invoice layout, users cannot see why an invoice failed to sync, so do not skip it.

### Step 3: Set the Accounting Company ID on Your Organization

▼

**Why:** Tells the integration which Accounting Seed ledger to post billing records to.

1. Open your **Organization** record in Klient
2. In the **Accounting Company ID** (`Krow__Accounting_Company_ID__c`) field, enter the record ID of the Accounting Seed ledger you want to post to
3. Click **Save**

Use the record ID of the ledger, not its name. Entering a ledger name here will prevent invoices from syncing.

### Step 4: Set Account Codes on Your Billing Types

▼

**Why:** Maps each type of Klient billing to the correct revenue account in Accounting Seed.

1. Open each **Billing Type** (`Krow__Billing_Type__c`) used by the projects you plan to sync
2. In the **Account Code** (`Krow__Account_Code__c`) field, enter the record ID of the corresponding Accounting Seed Revenue GL Account
3. Click **Save**

Use the record ID of the Revenue GL Account, not the GL account number or name. An incorrect Account Code is the most common cause of invoice sync failures (see Troubleshooting).

### Step 5: Confirm the Customer Account Is Active

▼

**Why:** Accounting Seed requires an active customer account to receive the synced billing records.

Confirm that the Account linked to each project you plan to sync is set up as an active customer account before syncing.

## 2. Permission Configuration

### Assign Klient Permission Sets

▼

**Why:** Users need access to the Accounting Seed fields to trigger syncs and review results.

Access to the Accounting Seed fields is included in the standard Klient permission sets. There is no separate Accounting Seed permission set to assign.

- Assign the **Krow Admin** (`Krow_Admin`) permission set to administrators who configure the integration and post invoices.
- Assign the **Krow User** (`Krow_User`) permission set to team members who work with projects and tasks.

## 3. Troubleshooting

### Common Issues

#### Issue: An invoice does not sync and the Accounting Seed Message shows a Revenue GL Account error

**Cause:** The Account Code on the Billing Type is set to a GL account number or name instead of the record ID of the Accounting Seed Revenue GL Account.

**Solution:**

1. Open the relevant **Billing Type**
2. Set the **Account Code** to the record ID of the Accounting Seed Revenue GL Account
3. Re-post the invoice

When validating setup, consider using a dedicated test Billing Type on a test project so production billing types are not affected during testing.

#### Issue: An invoice sync fails with a message that a Project Task is required when a Project is selected

**Cause:** The project's tasks were not synced to Accounting Seed before the invoice was posted, so a billing line references a project that has no matching Accounting Seed project task.

**Solution:**

1. Confirm each task on the project has a populated **Accounting Seed Id**, which indicates a matching Accounting Seed project task exists
2. Re-post the invoice

#### Issue: Tasks do not appear in Accounting Seed

**Cause:** Tasks sync at the moment they are created while the project's **Send to Accounting Seed** flag is set. Tasks that existed before the flag was enabled do not sync automatically.

**Solution:**

1. Enable **Send to Accounting Seed** on the project before creating tasks
2. For tasks created before the flag was set, recreate them or sync them individually before invoicing

## 4. Deployment Checklist

### Pre-Deployment

- **Same org confirmed** — Klient PSA and Accounting Seed are installed in the same Salesforce org
- **Ledger identified** — The Accounting Seed ledger to use is identified and its record ID noted
- **Revenue GL Accounts identified** — The Accounting Seed Revenue GL Accounts to use are identified and their record IDs noted

### Testing

- **Integration enabled** — The Enable Accounting Seed Integration setting is on
- **Fields on layouts** — Accounting Seed fields are added to the Project, Task, and Invoice layouts
- **Configuration set** — The Accounting Company ID and Billing Type Account Codes are set
- **Project and tasks sync** — On a test project with an active customer account, checking Send to Accounting Seed creates the project and its tasks in Accounting Seed
- **Invoice syncs** — A posted test invoice shows an Accounting Seed Billing Id and a success message in the Accounting Seed Message field

### Go-Live

- **Production projects flagged** — The projects you want to keep aligned with Accounting Seed have Send to Accounting Seed checked
- **Invoicing users informed** — Users know to check the Accounting Seed Message field after posting
