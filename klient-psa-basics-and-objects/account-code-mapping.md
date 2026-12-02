---
title: "Account Code Mapping"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXAnKAO"
keywords: "gl code, ledger account, accounting code, chart of accounts mapping, quickbooks account code, xero account code, intacct field mapping, revenue account, map to accounting system, integration code, account code on invoice line"
---

# Account Code Mapping

> Reference for Krow__Account_Code_Mapping__c: account codes for QuickBooks/Xero plus Sage Intacct custom field mappings, with field dictionary and validation rule.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXAnKAO)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Fields added by Klient Jira Sync](#jira-sync-fields)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Validate Mapping](#btn-validate-mapping)

  - [Validation Rules](#validation-rules)

    - [Missing Custom Field Mapping Details](#vr-missing-mapping)

- [Related Articles](#related-articles)

---

# Account Code Mapping Object - Klient PSA Basics

Account Code Mappings store the account codes and custom field mappings used to sync Klient PSA billing data with external accounting systems.

---

# Description

The **Account Code Mapping** object (`Krow__Account_Code_Mapping__c`) holds the reference data that links Klient PSA records to an external accounting system. Each record stores an **Account Code** that can be applied to Klient Tasks and to invoice and vendor invoice line items. When financial data is sent to **QuickBooks**, **Xero** or **Sage Intacct**, the Account Code tells the accounting system which account, item or class to use. With Sage Intacct, the Account Code is sent as the item on invoice lines and as the account number on vendor bill lines.

The object also supports **custom field mappings** for the Sage Intacct integration: for invoices sent to Sage Intacct Order Entry, and for vendor invoices sent to Sage Intacct as bills. In this mode, a record defines a Klient object and field whose value should be sent to a named field in Sage Intacct, along with the verification status of that mapping.

​

## Good to know

- An Account Code Mapping is referenced from billing records through a **lookup** field. Klient Task, the Invoice line item objects (Line Item, Expense Item, Additional Item, Fixed-Fee Item), and the Vendor line item objects (Line Item, Expense Item, Additional Item) can all point to an Account Code Mapping. The four Invoice line item objects also have a second lookup, **Entity Account Code Mapping**, which holds the account code for the mapped entity (sent to QuickBooks as the class of the line).
- The simplest use of the object is the **Account Code** field, which carries an account code from an accounting system such as **QuickBooks**, **Xero** or **Sage Intacct** onto the related billing record.
- The **custom field mapping** fields (Klient Object, Klient Field API Name, Accounting System Field API Name, Integration Status and Integration Status Error) are used by the **Sage Intacct** integration and, when the Klient Jira Sync add-on is installed, by Jira field mappings (see [Fields added by Klient Jira Sync](#jira-sync-fields)). The **Intacct Unit of Measurement** field is separate: it sets the unit (Each or Hours) sent to Sage Intacct Order Entry for the item in the Account Code field.
- To create a valid custom field mapping you must populate all three of **Klient Object**, **Klient Field API Name**, and **Accounting System Field API Name** — a validation rule enforces this.
- Use the **Validate Mapping** button to verify the Accounting System Field API Name. When valid, the **Integration Status** is set to *Verified*; otherwise the Integration Status is set to *Error* and the reason is written to **Integration Status Error**.
- Once a mapping shows the status **Verified**, the mapped Klient field value is sent to Sage Intacct the next time a Klient Invoice's Status is set to *Posted* (for Invoice mappings) or a Vendor Invoice's Status is set to *Posted* (for Vendor Invoice mappings).
- When a custom field mapping is saved, Klient PSA checks that the Klient Field API Name exists on the selected Klient Object and shows the error "Klient Field API Name not found. Please verify that the selected Klient Object and Field API Name are entered correctly." if it does not. A new mapping starts with the Integration Status *Draft*. If you change the Klient Object, Klient Field API Name or Accounting System Field API Name on a Verified mapping, its status goes back to *Draft* and you must click **Validate Mapping** again.
- Each Sage Intacct field can only be mapped once per Klient Object. If the field is already part of the standard integration or is already used by another Verified mapping, validation fails with the message "The specified Accounting Field API Name is already either part of the default integration or mapped in a verified custom field mapping record. You cannot map this field twice."

​

## Data Model

The Account Code Mapping object is referenced by several billing objects. Each of the following objects has a lookup to an Account Code Mapping record:

| **Referencing Object** | **API Name** | **Description** |
| --- | --- | --- |
| Klient Task | `Krow__Task__c` | References an Account Code Mapping to carry an account code used with integrations such as QuickBooks. |
| Invoice Line Item | `Krow__Invoice_Line_Item__c` | References the Account Code Mapping applied to a time-based invoice line item. |
| Invoice Expense Item | `Krow__Invoice_Expense_Item__c` | References the Account Code Mapping applied to an expense invoice line item. |
| Invoice Additional Item | `Krow__Invoice_Additional_Item__c` | References the Account Code Mapping applied to an additional invoice line item. |
| Invoice Fixed-Fee Item | `Krow__Invoice_Fixed_Fee_Item__c` | References the Account Code Mapping applied to a fixed-fee invoice line item. |
| Vendor Line Item | `Krow__Vendor_Line_Item__c` | References the Account Code Mapping applied to a vendor invoice line item. |
| Vendor Expense Item | `Krow__Vendor_Expense_Item__c` | References the Account Code Mapping applied to a vendor expense line item. |
| Vendor Additional Item | `Krow__Vendor_Additional_Item__c` | References the Account Code Mapping applied to an additional vendor line item. |
| Invoice Line Item | `Krow__Invoice_Line_Item__c` | Second lookup, **Entity Account Code Mapping**: holds the account code for the mapped entity on a time-based invoice line item, sent to QuickBooks as the class of the line. |
| Invoice Expense Item | `Krow__Invoice_Expense_Item__c` | Second lookup, **Entity Account Code Mapping**: holds the account code for the mapped entity on an expense invoice line item, sent to QuickBooks as the class of the line. |
| Invoice Additional Item | `Krow__Invoice_Additional_Item__c` | Second lookup, **Entity Account Code Mapping**: holds the account code for the mapped entity on an additional invoice line item, sent to QuickBooks as the class of the line. |
| Invoice Fixed-Fee Item | `Krow__Invoice_Fixed_Fee_Item__c` | Second lookup, **Entity Account Code Mapping**: holds the account code for the mapped entity on a fixed-fee invoice line item, sent to QuickBooks as the class of the line. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Account_Code_Mapping__c | ***Account Code Mapping*** | ***a0X*** | ***16*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Account Code Mapping Name | Text(80) | The name of the mapping. For QuickBooks and Xero, when Account Code is blank Klient PSA looks up the item in the accounting system by this name, so it must match the item name there exactly. |
| `Krow__Account_Code__c` | Account Code | Text(255) | The accounting-system code that lines using this mapping post to. You enter it; Klient PSA never fills it in. QuickBooks: the item ID. Xero: the item code when the mapping is on a task, the account code when it is on an invoice or vendor invoice line. Sage Intacct: the Item ID on invoice lines, the GL account number on vendor bill lines. If blank, QuickBooks and Xero look the item up by Account Code Mapping Name; Sage Intacct uses the Default Item Id setting.<br>⚙ **Setting: Sent to QuickBooks, Xero or Sage Intacct on each line that uses this mapping** — [How it works](#calc-codes) |
| `Krow__Description__c` | Description | Long Text Area(32768) | Free-text notes about this mapping, for your own reference. It is not sent to the accounting system. |
| **Custom Field Mapping (Sage Intacct)** |  |  |  |
| `Krow__Klient_Object__c` | Klient Object | Picklist | For Sage Intacct custom field mappings: the Klient PSA object whose field is sent (Klient Jira Sync mappings use Klient Task). Invoice, Invoice Line Item, Invoice Expense Item, Invoice Fixed-Fee Item and Invoice Additional Item go with customer invoices (Order Entry); Vendor Invoice, Vendor Line Item, Vendor Additional Item and Vendor Expense Item go with vendor bills. Fill in with Klient Field API Name and Accounting System Field API Name, or leave all three blank.<br>⚙ **Setting: Decides which Sage Intacct record the mapped field is sent with** — [How it works](#calc-mapping) |
| `Krow__Klient_Field_API_Name__c` | Klient Field API Name | Text(255) | API name of the field on the chosen Klient Object to send to Sage Intacct, copied exactly from Object Manager. Saving checks the field exists on that object; Validate Mapping checks its type is compatible. |
| `Krow__Accounting_System_Field_API_Name__c` | Accounting System Field API Name | Text(255) | The Sage Intacct field that receives the value. It must not be one the standard integration already sends or another Verified mapping uses. Vendor objects allow only taxsolutionid, docnumber, description (Vendor Invoice) or entrydescription (lines). |
| `Krow__Integration_Status__c` | Integration Status | Picklist | Whether a Sage Intacct custom field mapping is ready to use. Values: Draft, Error, Verified. Only Verified mappings are sent: invoice mappings when a Klient Invoice is posted to Sage Intacct Order Entry, vendor mappings when vendor invoices are sent as bills. Klient PSA sets it: Draft on first save, Verified or Error from Validate Mapping, back to Draft if you change any of the three mapping fields on a Verified mapping.<br>⚙ **Setting: Only Verified mappings are sent; set on save and by Validate Mapping** — [How it works](#calc-mapping) |
| `Krow__Integration_Status_Error__c` | Integration Status Error | Text(255) | Why the last Validate Mapping check failed, or a note on a Verified mapping. Only Validate Mapping updates it, so an old message stays when the status goes back to Draft.<br>⚙ **Set by the Validate Mapping button** — [How it works](#calc-mapping) |
| `Krow__Intacct_Unit_of_Measurement__c` | Intacct Unit of Measurement | Picklist | Unit sent to Sage Intacct Order Entry with this mapping’s Account Code on invoice lines: count (each) sends Each, time (hour) sends Hours. If blank, invoice line items (time) go as Hours, other invoice items as Each. Not used for vendor bills. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique identifier for the record. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the record. Klient PSA does not use it. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The record’s currency in multi-currency orgs. Klient PSA does not use it for account code mappings. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the record. |
| `CreatedDate` | Created Date | Date/Time | When the record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the record. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When the record was last changed. |

## Fields added by Klient Jira Sync

These fields come with the Klient Jira Sync add-on package and exist only in orgs where it is installed. A Jira field mapping is an Account Code Mapping with Klient Object set to Klient Task, the Jira field ID (e.g. customfield_10042, or status) in Accounting System Field API Name and the Klient Task field in Klient Field API Name. Jira mappings do not use Integration Status or Validate Mapping. See the [Jira Sync Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA) for how mappings are applied.

​

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| `Klient_JiraSync__Jira_Sync_Direction__c` | Jira Sync Direction | Picklist | Which way the Jira mapping applies: Both, Klient to Jira or Jira to Klient. Default: Both.<br>⚙ **Setting: Direction of the Jira mapping** |
| `Klient_JiraSync__Jira_Picklist_Value_Mapping__c` | Jira Picklist Value Mapping | Long Text Area(32768) | Translates picklist values, one pair per line as Klient Value => Jira Value. Lines starting with # are ignored. When several Klient values map to one Jira value, the first matching line is used coming from Jira. Needed to sync Status or Priority. |
| `Klient_JiraSync__Jira_Region__c` | Jira Region | Multi-Select Picklist | Limits the Jira mapping to tasks whose project’s Region is one of the selected values; All applies to every Region. Values must match Region names. A mapping scoped by Region and Practice wins over one scoped by either; an unscoped mapping is used last. |
| `Klient_JiraSync__Jira_Practice__c` | Jira Practice | Multi-Select Picklist | Limits the Jira mapping to tasks whose project’s Practice is one of the selected values; All applies to every Practice. Values must match Practice names. Ranks like Jira Region. |
| `Klient_JiraSync__Jira_Project_Keys__c` | Jira Space Keys | Text(255) | Limits the Jira mapping to work items from specific Jira spaces (projects). Enter space keys separated by commas, e.g. TLE, REVQ. A colon before a key excludes that space: :TLE applies to every space except TLE. Blank applies to every space. When several mappings for the same Jira field match a work item, one that names its space wins over one that only excludes spaces, which wins over a blank one; Jira Region and Jira Practice rank mappings within the same level. |

​

## How Calculated Fields Work

An Account Code Mapping record is used in one of two ways: as a plain **account code** that billing lines point to, or as a Sage Intacct **custom field mapping**. Fields with a **⚙** line in the Field Dictionary are explained here.

### 1. How the Account Code reaches the accounting system

Each invoice line, expense, fixed-fee and additional item, and each vendor line, expense and additional item has its own **Account Code Mapping** field. When an invoice line item is created or saved with that field blank and it has a task, Klient PSA copies the task’s Account Code Mapping onto it.

| **Integration** | **Account Code is sent as** | **If Account Code is blank** |
| --- | --- | --- |
| QuickBooks | The item on the line, from the line’s own mapping, else the task’s mapping. The **Entity Account Code Mapping** on invoice items is sent as the Class. | The item is looked up by Account Code Mapping Name; if none is found, no item is sent |
| Xero (invoices) | Item Code from the task’s mapping (for fixed-fee items, the task in Item Name). The line’s own mapping gives the Account Code, replacing the one from the project’s Billing Type. | The item is looked up by Account Code Mapping Name |
| Xero (vendor bills) | Account Code, from the vendor line’s mapping | — |
| Sage Intacct (invoices, Order Entry) | Item ID of each item, with the unit from **Intacct Unit of Measurement** | The **Default Item Id** in the Intacct Integration settings |
| Sage Intacct (vendor bills) | GL account number of each vendor line | — |

**Example.** An invoice line for task *Design* has no mapping of its own; the task’s mapping is *Consulting* with Account Code 42. On save the line picks up *Consulting*, and in QuickBooks it posts to item **42**. If Account Code were blank, Klient PSA would look for a QuickBooks item named *Consulting*.

**Example.** With Sage Intacct, an expense item whose mapping has Intacct Unit of Measurement blank is sent as **Each**; set the unit to time (hour) and it is sent as **Hours**. An invoice line item (time) with the unit blank is sent as **Hours**.

### 2. Sage Intacct custom field mappings and Integration Status

A custom field mapping sends the value of a Klient field (**Klient Object** + **Klient Field API Name**) to a Sage Intacct field (**Accounting System Field API Name**). Only mappings with Integration Status **Verified** are sent: invoice-family objects when an invoice is posted to Sage Intacct Order Entry, vendor-family objects when a vendor invoice is sent as a bill.

| **When** | **Integration Status** | **Integration Status Error** |
| --- | --- | --- |
| Saved with Klient Object and Klient Field API Name filled in | Save is blocked if the field does not exist on that object; otherwise **Draft** if blank | Unchanged |
| Validate Mapping, when Sage Intacct is not set up with Sync Invoices plus Sync Klient Invoice with Order Entry, or Sync Vendors | **Error** | "Mapping validation is available for custom field mapping within the Sage Intacct integration only." |
| Validate Mapping: field not supported or not found, already sent by the standard integration or another Verified mapping for the same object, or incompatible type | **Error** | The reason |
| Validate Mapping: all checks pass | **Verified** | Blank |
| Validate Mapping: invoice header mapped to a custom Sage Intacct field | **Verified** (no type check) | A note that validation cannot be performed |
| Klient Object, Klient Field API Name or Accounting System Field API Name changed on a Verified mapping | **Draft** — not sent until validated again | Unchanged (an old message may remain) |

Validate Mapping does nothing on a mapping that is already Verified.

**Example.** You map the Invoice field `Krow__PO_Number__c` to Sage Intacct *referenceno* and save: status **Draft**. Validate Mapping finds a text field mapped to a text field: **Verified**. The next invoice set to Posted sends the PO number to Sage Intacct. Later you change the Klient field: the status returns to **Draft** and the value stops being sent until you click Validate Mapping again.

**Example.** A second mapping for Invoice also targets *referenceno*. Validate Mapping sets it to **Error**, because the field is already used by a Verified mapping for the same object.

​

## Buttons & Components

### Validate Mapping

Use this button to verify that the Accounting System Field API Name entered for a custom account code mapping is valid. Klient PSA checks that the field exists in Sage Intacct, that it is not already part of the standard integration or used by another Verified mapping for the same Klient Object, and that the Klient field and the Sage Intacct field have compatible types. If the field is valid, the Integration Status is set to "Verified"; otherwise, the Integration Status is set to "Error" and the reason appears in the Integration Status Error field.

Validation only runs when the Sage Intacct connection is set up and either **Sync Invoices** together with **Sync Klient Invoice with Order Entry**, or **Sync Vendors**, is turned on in the Intacct Integration settings; otherwise the mapping is set to Error with the message "Mapping validation is available for custom field mapping within the Sage Intacct integration only." A mapping that is already Verified is left unchanged. For Vendor Invoice mappings only a small set of Sage Intacct fields is supported (see Accounting System Field API Name). The button is not on the standard page layout; an administrator must add it.

​

## Validation Rules

### Missing Custom Field Mapping Details

To map custom fields, you must specify the Klient Object, the Klient Field API Name, and the Accounting System Field API Name. If any one of these three fields is populated, all three are required. Error message: "Some custom field mapping details are missing. Please enter a value in the 3 following fields: Klient Object, Klient Field API Name, Accounting System Field API Name."

---

# Related Articles

[Invoice Additional Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-additional-item-object-reference&tab=helparticle)
[Invoice Expense Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-expense-item-object-reference&tab=helparticle)
[Invoice Fixed-Fee Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-fixed-fee-item-object-reference&tab=helparticle)
[Invoice Line Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-line-item-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
