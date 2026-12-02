---
title: "Accounting Seed Accounting Integration Feature Reference"
type: "Feature Reference"
feature: "Accounting Seed Accounting Integration"
category: "Accounting Connectors"
published: "2026-06-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGWXKA4"
keywords: "Accounting Seed, accounting integration, send to accounting seed, accounting company id, account code, revenue gl account, billing, project sync, invoice sync, ledger, salesforce native"
---

# Accounting Seed Accounting Integration Feature Reference

> Comprehensive reference for the Klient PSA Accounting Seed Integration: configuration, project and task sync, invoice sync, supported scope, and troubleshooting.

*Feature Reference · [Accounting Seed Accounting Integration](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AGWXKA4)*

---

Feature Reference

# Accounting Seed Accounting Integration

Comprehensive documentation for all Accounting Seed Accounting Integration capabilities, organized by workflow.

Configuring the Integration

[1.1 Integration Tile](#feature-1-1) [1.2 Enable Integration](#feature-1-2) [1.3 Fields on Layouts](#feature-1-3) [1.4 Accounting Company ID](#feature-1-4) [1.5 Account Codes](#feature-1-5) [1.6 Active Customer Account](#feature-1-6)

Syncing Projects and Tasks

[2.1 Send to Accounting Seed](#feature-2-1) [2.2 Project Push](#feature-2-2) [2.3 Task Push](#feature-2-3) [2.4 Accounting Seed Id](#feature-2-4)

Syncing Invoices

[3.1 Sales Invoice Push](#feature-3-1) [3.2 Billing Line Items](#feature-3-2) [3.3 Multi-Currency](#feature-3-3) [3.4 Billing Id Field](#feature-3-4) [3.5 Message Field](#feature-3-5)

Scope and Troubleshooting

[4.1 Supported Scope](#feature-4-1) [4.2 Not Supported](#feature-4-2) [4.3 GL Account Error](#feature-4-3) [4.4 Project Task Required](#feature-4-4) [4.5 Tasks Not Appearing](#feature-4-5)

---

The Accounting Seed Accounting Integration connects Klient PSA to Accounting Seed, the Salesforce-native accounting application. Because both run in the same Salesforce org, the integration writes directly to Accounting Seed records, so there is no external connection, login, or credential to manage. The integration is a one-way export, pushing project, task, and invoice data from Klient into Accounting Seed.

## 1. Configuring the Integration

### 1.1 Accounting Seed Integration Tile

An entry point for enabling the integration from the Klient Integrations page.

#### What it does

The Integrations page lists the available accounting connections, including Accounting Seed. Selecting the Accounting Seed tile opens the integration's setting record where it is enabled.

#### Who it's for

Salesforce Administrators configuring the integration.

#### Why use it

Provides a guided path to the enable setting without navigating Setup directly.

### 1.2 Enable Accounting Seed Integration

The master switch that controls whether any data is pushed to Accounting Seed.

#### What it does

When the **Enable Accounting Seed Integration** setting on the AccountingSeed Integration custom setting (`Krow__AccountingSeed_Integration__c`) is off, no data is pushed regardless of project flags. When it is on, flagged projects are pushed automatically.

#### Who it's for

Salesforce Administrators.

#### Why use it

Gives administrators a single point of control to turn the integration on or off.

F1

Pending capture

**Title:** Enable Accounting Seed Integration custom setting

**Alt:** Enable Accounting Seed Integration checkbox in Klient custom settings

**Filename:** F1.png

**Location:** Setup → Custom Settings → AccountingSeed Integration

### 1.3 Accounting Seed Fields on Page Layouts

The fields users need on Project, Task, and Invoice layouts to trigger syncs and review results.

#### What it does

Exposes the **Send to Accounting Seed** (`Krow__Send_to_AccountingSeed__c`), **Accounting Seed Id** (`Krow__Accounting_seed_Id__c`), **Accounting Seed Billing Id** (`Krow__AcctSeed_Billing_Id__c`), and **Accounting Seed Message** (`Krow__AcctSeed_Message__c`) fields so users can act on them. The Accounting Seed Message field is the only place sync results and errors are shown.

#### Who it's for

Administrators (to configure) and all users working with synced records.

#### Why use it

Without these fields visible, users cannot trigger or verify syncs.

### 1.4 Accounting Company ID

Identifies which Accounting Seed ledger the integration posts to.

#### What it does

The **Accounting Company ID** (`Krow__Accounting_Company_ID__c`) field on the Organization holds the record ID of the Accounting Seed ledger billing records are posted to.

#### Who it's for

Salesforce Administrators.

#### Why use it

Directs synced billing to the correct ledger. This value must be the record ID of the ledger, not its name.

### 1.5 Account Code on Billing Types

Maps Klient billing to the correct Accounting Seed revenue account.

#### What it does

Each Billing Type carries an **Account Code** (`Krow__Account_Code__c`) that maps to a revenue account on synced billing lines.

#### Who it's for

Salesforce Administrators and finance configuration owners.

#### Why use it

Ensures invoice line items post to the right revenue account. This value must be the record ID of the Accounting Seed Revenue GL Account, not the GL account number or name. An incorrect value here is the most common cause of invoice sync failures.

### 1.6 Active Customer Account

A requirement for the account linked to a synced project.

#### What it does

The Account associated with a synced project must be set up as an active customer account so Accounting Seed can receive the related billing records.

#### Who it's for

Administrators and project owners.

#### Why use it

Prevents billing sync failures caused by an account that Accounting Seed will not accept.

## 2. Syncing Projects and Tasks

### 2.1 Send to Accounting Seed Checkbox

Controls whether a project is pushed to Accounting Seed.

#### What it does

The **Send to Accounting Seed** field on a project triggers the sync when checked and the project is saved.

#### Who it's for

Project managers and anyone responsible for a project record.

#### Why use it

Gives per-project control over what syncs, so only relevant projects are exported.

#### How to Use It

1. Open the project in Klient
2. Check the **Send to Accounting Seed** field
3. Click **Save**

### 2.2 Automatic Project Push

Creates or updates a matching Accounting Seed project.

#### What it does

When a flagged project is saved, Klient creates a matching project in Accounting Seed, carrying across the project name, related account, and status. A previously synced project is updated rather than duplicated.

#### Who it's for

Project managers and finance teams.

#### Why use it

Keeps the project record in Accounting Seed aligned with Klient without manual entry.

### 2.3 Automatic Task Push

Creates Accounting Seed project tasks for tasks on a flagged project.

#### What it does

Tasks on a flagged project are pushed to Accounting Seed as project tasks, carrying across details such as budget, hours, dates, and status, and linking each to its parent Accounting Seed project. Tasks sync at the time they are created while the project's flag is set.

#### Who it's for

Project managers and finance teams.

#### Why use it

Mirrors the delivery task structure in the accounting records, which invoices depend on.

#### Tips

- Enable the project's **Send to Accounting Seed** flag before creating tasks so each new task syncs.

### 2.4 Accounting Seed Id Field

Stores the link between a Klient record and its Accounting Seed counterpart.

#### What it does

Projects and tasks each store an **Accounting Seed Id** (`Krow__Accounting_seed_Id__c`) field holding a reference to the corresponding Accounting Seed record.

#### Who it's for

All users verifying sync status.

#### Why use it

Lets Klient know whether a record is already synced and which Accounting Seed record to update, and lets users confirm a sync at a glance.

## 3. Syncing Invoices

### 3.1 Automatic Sales Invoice Push

Creates an Accounting Seed billing record when an invoice is posted.

#### What it does

Posting an invoice in Klient creates a corresponding billing record in Accounting Seed as part of posting, with no manual action beyond posting.

#### Who it's for

Finance and invoicing users.

#### Why use it

Moves billing into the accounting system automatically at the moment it is finalized.

### 3.2 Billing Line Items

Creates Accounting Seed billing lines from the invoice's line items.

#### What it does

The invoice's line items are created as billing lines, including standard line items, fixed-fee items, additional items, and expense items. Each line is mapped to the revenue account defined by the Account Code on its Billing Type.

#### Who it's for

Finance teams reconciling revenue.

#### Why use it

Carries line-level detail into Accounting Seed so revenue is recorded against the right accounts.

### 3.3 Multi-Currency Conversion

Converts invoice amounts during the sync for multi-currency organizations.

#### What it does

For organizations using more than one currency, invoice amounts are converted as part of the sync so the Accounting Seed billing reflects the correct values.

#### Who it's for

Finance teams in multi-currency organizations.

#### Why use it

Keeps billing values accurate when the invoice and ledger currencies differ.

### 3.4 Accounting Seed Billing Id Field

Stores the link to the billing record created in Accounting Seed.

#### What it does

The **Accounting Seed Billing Id** (`Krow__AcctSeed_Billing_Id__c`) field on the invoice holds a reference to the created billing record.

#### Who it's for

Finance and invoicing users.

#### Why use it

Confirms the invoice was synced and provides a direct link to its Accounting Seed counterpart.

### 3.5 Accounting Seed Message Field

Shows the result of the most recent sync attempt.

#### What it does

The **Accounting Seed Message** (`Krow__AcctSeed_Message__c`) field shows a success message when the billing was created, or an error message describing what prevented the sync.

#### Who it's for

Finance and invoicing users, and administrators troubleshooting.

#### Why use it

It is the only place sync results and errors are visible, making it essential for verifying and fixing syncs.

## 4. Supported Scope, Limitations, and Troubleshooting

### 4.1 Supported Sync Scope

What the integration exports from Klient to Accounting Seed.

- Projects
- Project Tasks
- Posted Invoices, including their billing line items
- Customer Accounts

### 4.2 What Is Not Supported

The integration does not sync vendor invoices to Accounting Seed Payables, does not import or export payments, does not export expenses as standalone records, and does not export tax types. The integration is a one-way export from Klient to Accounting Seed.

### 4.3 Troubleshooting: Revenue GL Account Error

If a posted invoice does not sync and the **Accounting Seed Message** field shows an error referring to the Revenue GL Account (for example, a malformed ID error), the Account Code on the relevant Billing Type is set to a GL account number or name instead of the record ID of the Accounting Seed Revenue GL Account. Correct the Account Code to use the record ID.

### 4.4 Troubleshooting: Project Task Required

If an invoice sync fails with a message that a project task is required when a project is selected, the project's tasks were not synced to Accounting Seed before the invoice was posted. Confirm each task has a populated **Accounting Seed Id**, which indicates a matching Accounting Seed project task exists, before posting the invoice.

### 4.5 Troubleshooting: Tasks Not Appearing in Accounting Seed

If tasks do not appear in Accounting Seed, they were likely created before the project's **Send to Accounting Seed** flag was set. Tasks sync at creation when the flag is already on. Enable the flag on the project before creating tasks, or work with your administrator to sync tasks that predate the flag.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Accounting Seed Integration Tile | Configuring the Integration | Reach the enable setting |
| 1.2 | Enable Accounting Seed Integration | Configuring the Integration | Turn the integration on or off |
| 1.3 | Accounting Seed Fields on Layouts | Configuring the Integration | Expose sync controls and results |
| 1.4 | Accounting Company ID | Configuring the Integration | Target the correct ledger |
| 1.5 | Account Code on Billing Types | Configuring the Integration | Map to revenue accounts |
| 1.6 | Active Customer Account | Configuring the Integration | Allow billing to sync |
| 2.1 | Send to Accounting Seed Checkbox | Syncing Projects and Tasks | Flag a project to sync |
| 2.2 | Automatic Project Push | Syncing Projects and Tasks | Create the Accounting Seed project |
| 2.3 | Automatic Task Push | Syncing Projects and Tasks | Create Accounting Seed project tasks |
| 2.4 | Accounting Seed Id Field | Syncing Projects and Tasks | Confirm and link synced records |
| 3.1 | Automatic Sales Invoice Push | Syncing Invoices | Create the Accounting Seed billing |
| 3.2 | Billing Line Items | Syncing Invoices | Carry line detail to revenue accounts |
| 3.3 | Multi-Currency Conversion | Syncing Invoices | Convert amounts during sync |
| 3.4 | Accounting Seed Billing Id Field | Syncing Invoices | Link to the synced billing |
| 3.5 | Accounting Seed Message Field | Syncing Invoices | See sync result or error |
| 4.1 | Supported Sync Scope | Scope and Troubleshooting | Know what exports |
| 4.2 | What Is Not Supported | Scope and Troubleshooting | Set expectations |
| 4.3 | Revenue GL Account Error | Scope and Troubleshooting | Fix Account Code |
| 4.4 | Project Task Required | Scope and Troubleshooting | Sync tasks before invoicing |
| 4.5 | Tasks Not Appearing | Scope and Troubleshooting | Flag projects before creating tasks |

**Total Features: 20**
