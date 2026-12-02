---
title: "Sage Intacct Connector - Feature Reference"
type: "Feature Reference"
feature: "Sage Intacct Connector"
category: "Accounting Connectors"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009525KAA"
keywords: "sage intacct, integration hub, API authentication, remote site settings, data synchronization, project sync, task sync, resource sync, invoice sync, expense sync, account code mapping, field mapping, batch processing, scheduled jobs, integration log, multi-currency, order entry"
---

# Sage Intacct Connector - Feature Reference

> Comprehensive documentation for all Sage Intacct Connector capabilities. Section 6.2 contains complete object-to-object field mapping reference showing all 12 synchronized objects and 28+ field mappings.

*Feature Reference · [Sage Intacct Connector](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009525KAA)*

---

Feature Reference

# Sage Intacct Connector

Comprehensive documentation for all Sage Intacct Connector capabilities organized by category.

Integration Configuration & Setup

[1.1 Integration Hub Dashboard](#feature-1-1) [1.2 Remote Site Settings](#feature-1-2) [1.3 Encryption & Security](#feature-1-3)

Authentication & Credentials

[2.1 API Authentication](#feature-2-1) [2.2 Password Masking](#feature-2-2)

Data Synchronization Controls

[3.1 Project & Task Sync](#feature-3-1) [3.2 Resource & Employee Sync](#feature-3-2) [3.3 Financial Data Sync](#feature-3-3) [3.4 Invoice Mode Selection](#feature-3-4) [3.5 Entity Level Sync](#feature-3-5)

Default Values & Configuration

[4.1 Default Company & Department](#feature-4-1) [4.2 Default Account Codes](#feature-4-2) [4.3 Default Bill States](#feature-4-3) [4.4 Line Item Ordering](#feature-4-4)

Record Numbering

[5.1 Project Numbering](#feature-5-1) [5.2 Resource Numbering](#feature-5-2) [5.3 Vendor Numbering](#feature-5-3)

Field Mapping & Account Codes

[6.1 Account Code Mapping](#feature-6-1) [6.2 Complete Field Mapping Reference](#feature-6-2) [6.3 Mapping Validation](#feature-6-3) [6.4 Validate Mapping Tool](#feature-6-4)

Synchronized Object Fields

[7.1 Project Sync Fields](#feature-7-1) [7.2 Task Sync Fields](#feature-7-2) [7.3 Financial References](#feature-7-3) [7.4 Resource References](#feature-7-4) [7.5 Sync Result Messages](#feature-7-5)

Batch Processing

[8.1 Scheduled Jobs](#feature-8-1) [8.2 Batch Engine](#feature-8-2)

Logging & Error Handling

[9.1 Integration Log](#feature-9-1) [9.2 Request/Response Logging](#feature-9-2)

Advanced Features

[10.1 Multi-Currency](#feature-10-1) [10.2 Custom Field Mapping](#feature-10-2)

---

## 1. Integration Configuration & Setup

### 1.1 Integration Hub Dashboard & Visual Picker

Central dashboard providing access to all accounting integration configurations through visual picker card interface.

#### What it does

Serves as central entry point for accessing accounting system integrations with branded visual cards

#### Who it's for

System Administrators and Finance Managers

#### Why use it

Intuitive access without requiring Setup navigation knowledge

#### How to Use It

1. Click **App Launcher** (grid icon)
2. Type **Integration Hub** in search
3. Click **Integration Hub**
4. Click **Sage Intacct** card

### 1.2 Remote Site Settings & API Endpoint Configuration

HTTPS endpoint configuration enabling secure API communication.

#### What it does

Authorizes outbound HTTPS callouts to Sage Intacct XML API gateway

#### Who it's for

System Administrators

#### Why use it

Required for all API communication

#### How to Use It

1. Navigate to **Setup → Remote Site Settings**
2. Click **New Remote Site**
3. Name: **Intacct_Integartion**
4. URL: **https://api.intacct.com**
5. Check **Active**
6. Save

### 1.3 Encryption & Security Management

Automated encryption of sensitive API credentials.

#### What it does

Auto-encrypts passwords and displays as *** on Integration Hub Sage Intacct page

#### Who it's for

System Administrators and Security Officers

#### Why use it

Prevents credential exposure

## 2. Authentication & Credentials Management

### 2.1 API Authentication Credentials

Five credential fields for secure connection.

#### What it does

Stores Company Id, Sender Id/Password, User Id/Password

#### Who it's for

System Administrators

#### Why use it

Required for API authentication

### 2.2 Credential Encryption & Password Masking

Automatic password encryption with masked display.

#### What it does

Encrypts passwords and displays as ***

#### Who it's for

All users with Hub access

#### Why use it

Security and credential protection

## 3. Data Synchronization Controls

### 3.1 Project & Task Sync

One-way synchronization of projects, tasks, and assignments from Klient to Sage Intacct.

#### What it does

Syncs project hierarchy when "Send to Intacct" enabled

#### Who it's for

Project Managers and Finance Managers

#### Why use it

Eliminates manual project creation in Intacct

### 3.2 Resource & Employee Sync

Sync Project Resources as Sage Intacct Employees.

#### What it does

Converts resources to employees with auto-generated IDs

#### Who it's for

HR Managers and Finance Managers

#### Why use it

Synchronized employee lists for tracking

### 3.3 Financial Data Sync

Sync invoices, expenses, and vendor bills with GL routing.

#### What it does

Syncs financial transactions on status change

#### Who it's for

Finance Managers and Controllers

#### Why use it

Eliminates manual financial data entry

### 3.4 Invoice Mode Selection

Choose between AR Invoice or Order Entry modes.

#### What it does

Toggle for AR Invoice vs Order Entry workflow

#### Who it's for

Finance Managers

#### Why use it

Matches your accounting workflow

### 3.5 Entity Level Sync Configuration

Multi-entity organization support.

#### What it does

Routes records to correct entity based on location

#### Who it's for

Multi-entity Finance Managers

#### Why use it

Prevents entity commingling

## 4. Default Values & Global Configuration

### 4.1 Default Company & Department Settings

Fallback values for incomplete records.

#### What it does

Provides fallback Company Id and Department

#### Who it's for

System Administrators

#### Why use it

Prevents sync failures

### 4.2 Default Account Codes

Default GL account codes for transactions.

#### What it does

Fallback GL accounts for unmapped transactions

#### Who it's for

Controllers and Finance Managers

#### Why use it

Catch-all for unmapped items

### 4.3 Default Bill & Order Entry States

Initial state configuration for bills and orders.

#### What it does

Controls Draft vs Submit/Closed default states

#### Who it's for

Finance Managers

#### Why use it

Aligns with approval workflows

### 4.4 Invoice Line Item Ordering Configuration

Custom field for line item sequencing.

#### What it does

Sorts invoice lines by custom field value

#### Who it's for

Finance Managers

#### Why use it

Controls presentation order

## 5. Record Numbering & Auto-Generation

### 5.1 Project Record Numbering

Auto-generated project ID configuration.

#### What it does

Generates project IDs using prefix and number

#### Who it's for

System Administrators

#### Why use it

Prevents ID conflicts

### 5.2 Resource Record Numbering

Auto-generated employee ID configuration.

#### What it does

Sequential employee ID generation

#### Who it's for

HR Managers

#### Why use it

Employee ID standards

### 5.3 Vendor Record Numbering

Auto-generated vendor ID configuration.

#### What it does

Generates vendor and bill IDs

#### Who it's for

AP Managers

#### Why use it

AP numbering standards

## 6. Field Mapping & Account Code Configuration

### 6.1 Account Code Mapping Object & Configuration

Custom object for mapping Klient data to Sage Intacct GL accounts.

#### What it does

Field-level mapping between Klient and Sage Intacct GL

#### Who it's for

Controllers and System Administrators

#### Why use it

Precise GL posting control

#### How to Use It

1. Navigate to **App Launcher → Account Code Mappings**
2. Click **New**
3. Select **Klient Object**
4. Enter **Klient Field API Name**
5. Enter **Accounting System Field API Name**
6. Select **Unit of Measurement**
7. Save

### 6.2 Complete Klient-to-Intacct Field Mapping Reference

Comprehensive reference documenting all synchronized objects and field-level mappings between Klient PSA and Sage Intacct, including sync triggers, data types, and processing sequence.

#### What it does

Documents field-by-field mappings for all 12 synchronized objects with complete technical details

#### Who it's for

System Administrators, Integration Specialists, Finance Managers planning implementations

#### Why use it

Complete reference for troubleshooting, configuration planning, and understanding exact data flow between systems

#### Complete Object & Field Mapping Tables

##### 1. Account (Customer) Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Intacct_Customer_Id__c` | `CUSTOMERID` | Auto-populated when customer syncs |
| `Name` | `NAME` | Customer display name |

**Klient Object:** `Account` (Standard Salesforce)
**Sage Intacct Object:** Customer
**Sync Trigger:** Automatic when related Project syncs

##### 2. Project Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Send_to_Intacct__c` | N/A | Checkbox - triggers sync |
| `Krow__Intacct_Project_Id__c` | `PROJECTID` | Auto-populated after sync |
| `Krow__Intacct_Record_Number__c` | Project Number | Auto-populated after sync |
| `Krow__Intacct_Parent_Project_Id__c` | `PARENTKEY` | Project hierarchy support |
| `Name` | `NAME` | Project name |
| `Krow__Status__c` | `STATUS` | "Not Started" → "On Hold"<br>"Complete" → "Completed" |
| `Location` / `Organization.Accounting_Company_Id` | `LOCATIONID` | Entity routing (multi-entity) |

**Klient Object:** `Krow__Project__c`
**Sage Intacct Object:** Project
**Sync Trigger:** `Send_to_Intacct__c = true` AND `Sync_Projects__c` enabled

##### 3. Task Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Intacct_Task_Id__c` | `TASKID` | Auto-populated after sync |
| `Krow__Intacct_Record_Number__c` | Task Number | Auto-populated after sync |
| `Krow__Intacct_Utilized__c` | `BILLABLE` | Checkbox - billable flag |
| `Krow__Intacct_Item_Id__c` | `ITEMID` | **DEPRECATED** |
| `Name` | `NAME` | Task name |

**Klient Object:** `Krow__Task__c`
**Sage Intacct Object:** Task
**Sync Trigger:** Parent project `Send_to_Intacct__c = true` AND `Sync_Tasks__c` enabled

##### 4. Resource (Employee) Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Intacct_Employee_Id__c` | `EMPLOYEEID` | Auto-generated from starting number |
| `Krow__Intacct_Contact_Name__c` | `CONTACTNAME` | Employee display name |
| `Name` / `User.FirstName`, `User.LastName` | `PERSONALINFO` | Name from User or parsed |
| `User.Email` | `EMAIL` | Email from Salesforce User |

**Klient Object:** `Krow__Project_Resources__c`
**Sage Intacct Objects:** Employee + Contact
**Sync Trigger:** `Sync_Resources__c` enabled AND `Intacct_Employee_Id__c` empty

##### 5. Invoice Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Intacct_Invoice_Id__c` | `RECORDNO` / `DOCID` | AR Invoice or Order Entry ID |
| `Krow__Sync_Result__c` | N/A | Status message field |
| `Krow__Invoice_Serial_Number__c` | `RECORDNO` | Invoice number |
| `Krow__Invoice_Date__c` | `DATECREATED` | Invoice date |
| `Krow__Total_Tax_Amount__c` | `TAXAMOUNT` | Tax total |
| `Krow__Organization__c` | `CUSTOMERID` | Customer lookup |
| `Krow__Due_Date__c` | `DATEDUE` | Payment due date |
| `Krow__Status__c` | `STATE` | Draft/Pending/Closed (Order Entry) |
| `Krow__Invoice_Account__c` | `ACCOUNTNO` | GL account code |
| `Krow__Notes__c` | `MESSAGE` | Invoice memo |
| `CurrencyIsoCode` | `CURRENCY` | Multi-currency support |
| `Krow__Payment_Schedule__c` | `TERMNAME` | Payment terms |

**Klient Object:** `Krow__Invoice__c`
**Sage Intacct Objects:** AR Invoice OR Order Entry (configurable)
**Sync Trigger:** `Status = "Posted"` AND (`Sync_Invoices__c` enabled(For AR Invoice Creation) OR `Krow__Sync_Klient_Invoice_with_Order_Entry__c` enabled(For Order Entry Creation)) AND Customer ID exists

##### 6. Invoice Line Item Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| Via `Account_Code_Mapping__c` | `ACCOUNTNO` | GL account from mapping |
| `Krow__Quantity__c` | `QUANTITY` | Line quantity |
| `Krow__Unit__c` | `UNIT` | Unit of measurement |
| Line items: `Krow__Bill_Rate__c`; fixed fee and additional items: `Krow__Sales_Price_Unit_Price__c` (else `Krow__Amount__c`); expense items: `Krow__Amount__c` | `PRICE` | Unit price. When line items are grouped, the grouped amount divided by the grouped hours. |
| `Krow__Project__c` | `PROJECTID` | Project reference |
| `Krow__Task__c` | `TASKID` | Task reference |
| Custom fields | Via mapping | Through Account_Code_Mapping__c |

**Klient Objects:** `Krow__Invoice_Line_Item__c`, `Krow__Invoice_Fixed_Fee_Item__c`, `Krow__Invoice_Expense_Item__c`, `Krow__Invoice_Additional_Item__c`
**Sage Intacct Objects:** Invoice Line Items / Order Entry Line Items
**Sync Trigger:** With parent invoice sync

##### 7. Expense Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Intacct_Expense_Id__c` | `RECORDNO` | Auto-populated after sync |
| Each Expense Line's Expense Type: `Krow__Expense_Type__r.Krow__Account_Code__c` (Account Code) | `EXPENSETYPE` | Falls back to Default Expense Type (`Krow__Default_Expense_Type__c`) in the Intacct Integration settings when the Expense Type has no Account Code |
| Each Expense Line's Pre-Tax Amount (`Krow__Pre_Tax_Amount__c`) | `AMOUNT` | Sent per expense line, before tax |
| `Krow__Project_Resource__c` → `Krow__Intacct_Employee_Id__c` | `EMPLOYEEID` | Intacct Employee Id of the expense's Project Resource |

**Klient Object:** `Krow__Expense_Krow__c` (Expense) and its `Krow__Expense_Line__c` records
**Sage Intacct Object:** Expense Report
**Sync Trigger:** `Approval Status = "Approved"` AND `Sync_Expense__c` enabled

##### 8. Vendor (Organization) Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Intacct_Vendor_Id__c` | `VENDORID` | Auto-populated after sync |
| `Name` | `NAME` | Vendor name |

**Klient Object:** `Krow__Organization__c`
**Sage Intacct Object:** Vendor
**Sync Trigger:** `Sync_Vendors__c` enabled

##### 9. Vendor Payment (AP Bill) Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Intacct_Bill_Id__c` | `RECORDNO` | Auto-populated after sync |
| `Default_Bill_Action__c` (config) | `ACTION` | Draft or Submit state |

**Klient Object:** `Krow__Vendor_Payment__c`
**Sage Intacct Object:** AP Bill
**Sync Trigger:** `Sync_Vendors__c` enabled

##### 10. Project Assignment (Resource Allocation) Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Intacct_Resource_Id__c` | `EMPLOYEEID` | Links to Employee |

**Klient Object:** `Krow__Project_Assignment__c`
**Sage Intacct Object:** Project Resource
**Sync Trigger:** `Sync_Project_Assignments__c` enabled

##### 11. Task Assignment Synchronization

| Klient Field | Sage Intacct Field | Notes |
| --- | --- | --- |
| `Krow__Intacct_Resource_Id__c` | `EMPLOYEEID` | Links to Employee |

**Klient Object:** `Krow__Task_Assignment__c`
**Sage Intacct Object:** Task Resource
**Sync Trigger:** `Sync_Task_Assignments__c` enabled

##### 12. Batch Processing Sequence Order

When `IntacctIntegrationScheduler` executes, objects sync in this dependency order to maintain referential integrity:

1. **Resources** (Employees) → Must sync first for employee IDs
2. **Accounts** (Customers) → Required for invoice customer references
3. **Projects** → Core project data
4. **Project Assignments** → Requires projects + resources synced first
5. **Tasks** → Requires parent projects synced first
6. **Task Assignments** → Requires tasks + resources synced first
7. **Vendors** → Vendor/organization data
8. **Invoices** → Requires customers + projects synced first
9. **Expenses** → Requires employees + GL mappings configured

##### 13. Deprecated Fields & Objects

| Klient Object | Deprecated Field | Status |
| --- | --- | --- |
| `Krow__Timesheet__c` | `Krow__Intacct_Timesheet_Id__c` | **DEPRECATED** - Sync toggle removed |
| `Krow__Baseline_Task__c` | `Krow__Intacct_Item_Id__c` | **DEPRECATED** |
| `Krow__Expense_Line__c` | `Krow__Intacct_Item_Id__c` | **DEPRECATED** |
| `Intacct_Integration__c` | `Sync_Timesheets__c` | **DEPRECATED** toggle |

##### Summary

- **Total Synchronized Objects:** 12 active (3 deprecated)
- **Total Intacct Fields:** 28+ across all objects
- **Sync Sequence:** 10-step dependency chain

#### How to Use This Reference

1. Review object mappings when planning Account Code Mapping configurations
2. Verify Klient field API names match exactly (case-sensitive)
3. Check sync triggers before enabling sync toggles in Integration Hub
4. Avoid deprecated fields when creating custom mappings
5. Follow batch sequence order for troubleshooting sync dependencies

#### Tips

- All Klient custom objects and fields use `Krow__` namespace prefix
- Sage Intacct field names are all caps (e.g., `PROJECTID`, `CUSTOMERID`)
- Auto-populated fields cannot be manually edited
- Currency mapping must use `CurrencyIsoCode` (NOT `Krow__Currency__c`)
- Batch sequence is automatic and cannot be changed

### 6.3 Mapping Validation & Status Tracking

Integration Status field tracks validation results with detailed error messages.

#### What it does

Displays Success/Error from Validate Field Mapping tool

#### Who it's for

System Administrators

#### Why use it

Identifies invalid mappings before production

### 6.4 Validate Field Mapping Tool

Visualforce page validating mappings against live Sage Intacct API.

#### What it does

Real-time validation of field existence and compatibility

#### Who it's for

System Administrators

#### Why use it

Prevents sync failures

## 7. Synchronized Object Fields & References

### 7.1 Project Sync Fields

Send to Intacct checkbox, Intacct Project Id, Record Number, and Parent Project Id.

#### What it does

Controls sync behavior and stores Intacct references

#### Who it's for

Project Managers and Finance Managers

#### Why use it

User control over project sync

### 7.2 Task Sync Fields

Intacct Task Id, Record Number, and billability tracking.

#### What it does

Stores task references and billable flags

#### Who it's for

Project Managers

#### Why use it

Task-level financial tracking

### 7.3 Financial Record References

Customer, Invoice, Expense, and Vendor ID fields.

#### What it does

When records are synced from Klient to Sage Intacct, the corresponding Intacct record IDs are stored back on the Klient record for cross-reference and to prevent duplicate syncing.

#### Who it's for

Finance Managers and Accountants

#### Why use it

Prevents duplicates and enables lookup

### 7.4 Resource & Assignment References

Employee Id, Contact Name, and Resource Id fields.

#### What it does

Links resource data to employee records

#### Who it's for

Project Managers and HR Managers

#### Why use it

Resource-level cost tracking

### 7.5 Sync Result & Status Messages

Integration response messages for each sync attempt.

#### What it does

Displays success or error details

#### Who it's for

All users viewing synced records

#### Why use it

Immediate sync feedback

## 8. Batch Processing & Scheduling

### 8.1 Scheduled Integration Jobs

IntacctIntegrationScheduler for automated execution.

#### What it does

Scheduled sync on configured frequency

#### Who it's for

System Administrators

#### Why use it

Eliminates manual triggering

### 8.2 Batch Processing Engine

Sequential processing with operation chaining.

#### What it does

Processes in dependency order with error handling

#### Who it's for

System Administrators

#### Why use it

Maintains referential integrity

## 9. Logging, Monitoring & Error Handling

### 9.1 Integration Log & Audit Trail

Comprehensive audit trail of all sync operations.

#### What it does

Stores timestamps, status, and affected records

#### Who it's for

System Administrators and Auditors

#### Why use it

Compliance and troubleshooting

### 9.2 Request/Response Logging

Full XML payloads for failed operations.

#### What it does

Captures SOAP XML for technical troubleshooting

#### Who it's for

Technical Support

#### Why use it

Root cause diagnosis

## 10. Advanced Features

### 10.1 Multi-Currency Invoice Support

International invoicing with currency mapping.

#### What it does

Maps CurrencyIsoCode to Intacct currency fields

#### Who it's for

Global Finance Managers

#### Why use it

Accurate international billing

### 10.2 Custom Field Mapping for Order Entries

Custom field sync to Order Entry line items.

#### What it does

Syncs custom fields to Order Entry mode

#### Who it's for

System Administrators

#### Why use it

Custom business process support

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 6.2 | Complete Field Mapping Reference | Field Mapping | **12 objects, 28+ field mappings** |

**Total:** 32 capabilities | 12 active objects | 28+ field mappings
