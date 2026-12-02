---
title: "Sage Intacct Connector - Release Notes"
type: "Release Notes"
feature: "Sage Intacct Connector"
category: "Accounting Connectors"
published: "2026-03-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094xFKAQ"
keywords: "Sage Intacct, integration, connector, accounting, sync, PSA, financial data, GL mapping, batch processing, API"
---

# Sage Intacct Connector - Release Notes

> The Sage Intacct Connector enables native, bidirectional synchronization between Klient PSA and Sage Intacct's cloud accounting platform. Sync projects, tasks, resources, invoices, expenses, and vendors automatically whi

*Release Notes · [Sage Intacct Connector](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094xFKAQ)*

---

Baseline Release

# Sage Intacct Connector

The Sage Intacct Connector enables native, one-way synchronization from Klient PSA to Sage Intacct's cloud accounting platform. Sync projects, tasks, resources, invoices, expenses, vendors, and vendor bills automatically while capturing Intacct record IDs back on Klient records for cross-reference and to prevent duplicate syncing.

#### What's New

The Sage Intacct Connector enables native, one-way synchronization between Klient PSA and Sage Intacct's cloud accounting platform. Sync projects, tasks, resources, invoices, expenses, vendors, and vendor bills automatically while capturing Intacct record IDs back on Klient records for cross-reference and to prevent duplicate syncing. Configure exactly which data types synchronize using flexible toggle controls in the Integration Hub.

32

Configurable Sub-Features

10+

Synchronized Object Types

2

Invoice Sync Modes

## Sage Intacct Connector: Unified Accounting Integration for Klient PSA

### Enterprise-Grade Financial Data Synchronization

**Description:** The Sage Intacct Connector provides enterprise-grade integration infrastructure that connects Klient PSA's project management and resource tracking capabilities with Sage Intacct's cloud-based accounting system. This native Salesforce integration enables automatic data synchronization for projects, financial transactions, resources, and operational data without manual data entry or CSV imports.

#### Key Capabilities

#### Flexible Data Synchronization

Control exactly which data types sync between systems using configurable toggle switches. Enable sync for projects, tasks, resources, invoices, expenses, vendors, or any combination. Each sync type operates independently, allowing phased rollouts and selective integration.

#### Dual Invoice Sync Modes

Choose between syncing Klient invoices as Sage Intacct AR Invoices or Order Entries based on your accounting workflow preferences. Order Entry mode supports full sales invoice processing with draft/pending/closed states, while AR Invoice mode integrates directly with accounts receivable.

#### Account Code Mapping & GL Integration

Map Klient expense types and invoice categories to Sage Intacct GL accounts using the Account Code Mapping object. Define default account codes for invoice line items, expenses, and bill items, ensuring financial data routes to the correct general ledger accounts automatically.

#### Automated Batch Processing

Schedule automatic synchronization using the IntacctIntegrationScheduler. The batch processor handles sequential sync operations for resources, projects, tasks, assignments, invoices, expenses, and vendors with built-in error handling and retry logic.

#### Access

App Launcher → Integration Hub → Select "Sage Intacct" card

#### 🚨 Upgrade Considerations 🚨

- Existing records (projects, invoices, expenses) created before integration setup are NOT automatically synced
- Order Entry sync requires "Entity Slide" module enabled in Sage Intacct company setup
- Multi-currency sync requires Sage Intacct multi-currency module activated
- API credentials (Sender Id, Sender Password) must be obtained from Sage Intacct account manager

## Features by Category

### Integration Configuration & Setup

| Feature | Description |
| --- | --- |
| **Integration Hub Dashboard** | Central dashboard with visual picker cards for selecting and accessing accounting integrations. The Sage Intacct card navigates directly to configuration settings. |
| **Remote Site Settings Configuration** | HTTPS endpoint configuration for secure API communication with Sage Intacct XML gateway |
| **Encryption & Security Management** | Encrypted storage for API credentials using Salesforce Protected Custom Settings. Passwords display as masked (***) in UI. |

### Authentication & Credentials Management

| Feature | Description |
| --- | --- |
| **API Authentication Credentials** | Company Id, Sender Id, Sender Password, User Id, and User Password fields establish secure connection between Klient and Sage Intacct. |
| **Credential Encryption & Password Masking** | Automatic encryption of password fields using Salesforce platform encryption. Integration Hub displays passwords as masked characters. |

### Data Synchronization Controls

| Feature | Description |
| --- | --- |
| **Project & Task Sync** | One-way sync from Klient of Klient projects, tasks, project assignments, and task assignments to Sage Intacct |
| **Resource & Employee Sync** | Sync Klient Project Resources as Sage Intacct Employees. Auto-generates Employee ID based on Resource Starting Number configuration. |
| **Financial Data Sync** | Sync invoices, expenses, and vendor bills to Sage Intacct. Invoice sync supports two modes: AR Invoices or Order Entries. |
| **Invoice Mode Selection** | Configurable toggle determines whether Klient invoices sync as Sage Intacct AR Invoices or Order Entries. |
| **Entity Level Sync Configuration** | Enable sync at entity level for multi-entity Sage Intacct implementations. Records route to correct entity based on project location. |

### Field Mapping & Account Code Configuration

| Feature | Description |
| --- | --- |
| **Account Code Mapping Object & Configuration** | Custom object mapping Klient expense types, invoice categories, and custom fields to Sage Intacct GL account codes. |
| **Klient-to-Intacct Field Mapping** | Map Klient custom fields to Sage Intacct API fields through Account Code Mapping records. |
| **Mapping Validation & Status Tracking** | Integration Status field on Account Code Mapping tracks validation results (Success/Error). |
| **Validate Field Mapping Tool** | Visualforce page that validates all Account Code Mapping records against live Sage Intacct API. |

### Batch Processing & Scheduling

| Feature | Description |
| --- | --- |
| **Scheduled Integration Jobs** | IntacctIntegrationScheduler enables scheduled automation via Salesforce Scheduled Jobs. Configure frequency in Setup → Scheduled Jobs. |
| **Batch Processing Engine** | IntacctSyncBatch processes records in batches of 1 (sequential processing for data integrity). |

### Logging & Error Handling

| Feature | Description |
| --- | --- |
| **Integration Log & Audit Trail** | Log__c object captures operation type, status, timestamps, and affected records for every sync attempt. |
| **Request/Response Logging** | Full XML request and response bodies logged for failed sync operations. Includes error stack traces and detailed error messages. |

## Documentation

The following documentation is available for Sage Intacct Connector:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation of all 32 capabilities
- **Admin Guide** — Setup, permissions, and troubleshooting
