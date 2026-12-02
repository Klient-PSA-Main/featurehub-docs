---
title: "Klient 43.0.1 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkM5CAK"
keywords: ""
---

# Klient 43.0.1 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkM5CAK)*

---

##### Table Of Contents

- [Table of Contents](#bRYACA2HjqL)
- [Release Notes](#bRYACAMTCOY)
- [New Features](#bRYACAAFEF2)

  - [Invoice Workspace ](#bRYACA6AKpj)
  - [Prevent Invoice Deletion](#bRYACAD9r0u)

    - [Configuration Considerations](#bRYACA1LN8k)

  - [Multilingual Invoice PDF ](#bRYACA0FeO4)

    - [Configuration Considerations](#bRYACAtCdUz)

  - [Xero Get Payments ](#bRYACA0wW6z)

    - [Configuration Considerations](#bRYACA0I6LL)

  - [Other Improvements & Updates](#bRYACAGEDY5)
  -
  -

- [Installation URL](#bRYACAJVN79)

---

# Klient 43.0.1 Release Notes

We’re pleased to introduce highly anticipated features in this release.

​

You have a brand new Invoice Workspace to manage invoicing functions, ability to now download Invoice PDF’s in multiple languages and ability to get payments from Xero to Klient. You’ll find a few other thoughtful enhancements and, of course, bug fixes. Here we go!

# New Features

## Invoice Workspace

New LWC Invoice Workspace is introduced to perform actions related to various invoicing functions such as Including, Excluding line items to Writing & Unwriting-off invoice line items from an invoice

- On clicking `Invoice Workspace` button on the Klient Invoice object the following LWC is opened, showing details of the important time and currency fields along with line items of each invoice line item type

  - To control list of fields that display on the header, user can configure field set called `Invoice Workspace` on Klient Invoice object
  - ![ka04z000000PqIqAAK-image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA0&feoid=00N1P00000A2Spm&refid=0EM4z0000045R0G)

- User can Select All or specific line items to perform following functions

  - **Include**: To include line items to the Invoice. `Include` flag of selected line items will be updated to TRUE
  - **Un-Include**: To exclude line items from the Invoice. `Include` flag of selected line items will be updated to FALSE. If a Write-Off is present on a selected line item, the write-off will be removed as well
  - **Write-Off**: To Write-Off a line item in the Invoice. A new `negative amount` Invoice Additional Items line will be created for each corresponding line in the invoice. `Invoice total Amount` field and `Written-Off Amount` is updated to reflect the $ amount of the written off line items
  - **Un-Write-Off**: It will delete the relevant linked Written-Off `Invoice Additional Line Item and u`pdate the boolean field `Written-Off` of the relevant Line Item object to `False`. `Invoice total Amount` field and `Written-Off Amount` is updated to reflect the $ amount of the written off line items

![ka04z000000PqIqAAK-image (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA0&feoid=00N1P00000A2Spm&refid=0EM4z0000045R0Q)

## Prevent Invoice Deletion

- New custom setting called `Prevent Invoice Deletion` is now added to `Krow_Configuration` Custom setting to prevent users from Deletion an Invoice when the value of this custom setting = True

  - Default of this custom setting = FALSE

### Configuration Considerations

To add this feature, the following must be added to respective page layouts, and permissions must be granted to users:

- Add the custom button `Invoice Workspace` to the Klient Invoice Page layout.
- Users must be added to the Klient Admin or Klient User Permission Set Group.
- If you are using custom Permission Set groups, you will need to include one of the following permission sets:

  - Klient Billing and Invoicing Admin
  - Klient Billing and Invoicing User

For more details on how to enable and use this feature refer to help article: [Invoice Workspace](/articles/Knowledge/Configure-the-Invoice-Workspace).

---

## Multilingual Invoice PDF

- Klient now supports Invoice PDF in the following languages -

  - English
  - Dutch
  - French
  - German
  - Hindi
  - Spanish

- New picklist field called `Default Language` is added to the Klient `Organization` object
- New picklist field called `Language` is added to the Klient `Invoice` object
- Default value of `Language` field on the Klient `Invoice` object is copied from `Organization`’s `Default Language` field value

### Configuration Considerations

- Add the field called `Default Language` to the Klient `Organization` object pagelayout
- Add the field called `Language` to the Klient `Invoice` object
- Customer should translate all the custom labels of Invoice PDF as necessary and relevant by first enabling `Translation Workbench`

For more details on how to enable and use this feature refer to help article: [How to Use the Multi-Lingual PDF Invoice](/articles/Knowledge/How-to-Use-the-Multi-Lingual-PDF-Invoice).

---

## Xero Get Payments

- Users can now pull payment information from Xero over to Klient
- A new button called `Get Xero Payments` is available on the Invoice Object to retrieve the latest Payment Information from Xero
- A Salesforce Scheduled job can be run automatically at the desired frequency (even daily) to get new payments from Xero to Klient Payments

### Configuration Considerations

To add this feature, the following must be added to respective page layouts, and permissions must be granted to users:

​

**Object**: Krow__Xero_Integration_Detail__c

**Field**: Krow__Enable_Get_Payment_from_Xero__c & Krow__Last_Xero_Sync_Date__c

**Object: **Krow__Payment__c
**Field:** QB_Payment_Id__c (should be added to the page layout)

**Object: **Krow__Invoice__c
**Button:** Get Xero Payments (should be added to the page layout)

​

**Apex Class:**

- XeroGetPaymentController
- XeroPaymentSyncBatch
- XeroGetPaymentControllerTest
- XeroPaymentSyncBatchTest
- XeroPrivateAppConnector

**Visualforce Page:**

- XeroGetPayment

**Schedule the Sync Job:**

The scheduled job must be setup from the Salesforce UI.

- From Setup, enter `Apex `in the Quick Find box, then select **Apex Classes**
- Click **Schedule Apex**
- Enter a job name
- Click the lookup button next to Apex class and search for `XeroPaymentSyncBatch` class
- Select Daily, Weekly or Monthly for the frequency and set the frequency desired
- Select the start and end dates, and a preferred start time
- Click **Save**

For more details on how to enable and use this feature refer to help article: [How to Setup Xero Get Payment on Invoice](/articles/Knowledge/How-to-Setup-Xero-Get-Payment-on-Invoice).

---

## Other Improvements & Updates

- Default slider position of `Default` view in `Workspace` has been adjusted and moved towards center of the page
- Case [00005156](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z39XbAAJ/view): `Workspace` - Assignment UI now allows user to add same resource with different role and back-end creates a new PA
- Case[ 00001140](https://krowsoftware.lightning.force.com/lightning/r/5001P000018BbIZQA0/view): Klient now supports Account Code Mapping for Invoice Line Item, Fixed Fee Item & Expense Item

  - `Krow__Account_Code_Mapping__c` field is added to Invoice Line Item, Fixed Fee Item & Expense Item objects to sync Account Code Mapping between Klient and Quickbooks
  - On the `Invoice Line Item` `Krow__Account_Code_Mapping__c` is copied from related item (Task lookup) on creation. Users can modify its value at the invoice line item level if needed

- Case[ 00005576](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z5cTFAAZ/view): Klient now supports pushing TAXTYPE from Klient to Xero. If tax type = 'VAT' , send OUTPUT2; if tax type = null or 'none' or 'Exempt' , send ZERORATEOUTPUT else send OUTPUT
- Several updates has been done to code so users with only `Klient User` permission set assigned are able to perform basic actions such as

  - Create a new project
  - Adding a task to a project
  - Able to edit Task Assignments
  - Create baseline from Workspace
  - Create a child task in Workspace
  - Able to import from project
  - Submit their timesheet

- `Schedule` tab component is now available to be used independently
- `Task Planner` VF Page is now back in the managed package and can be used
- Improvements to Task Side panel page to better support calendar pop-ups
- Improved handling of field labels on the Task side panel for RTA type fields

## Bug Fixes

- Inline editing for `Role` in right side task panel is now working
- Time Interface in the right side task panel now auto-refreshes when a task is assigned
- Applying filter on Task Status with value `Wont't Do` now returns right results in Kanban and Workspace
- Case [00004085](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Vqgc5AAB/view): Parent task dates now match with child task dates when using Insert Task Template functionality

​

## Known Issues

- Invoice Workspace tab in console app shows `loading..` label

# Installation URL

Contact Klient Support if you would like to upgrade to this version.

​

​
