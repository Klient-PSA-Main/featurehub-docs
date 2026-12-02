---
title: "Mapping QuickBooks Online (QBO) Records to Klient Fields"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000082cXKAQ"
keywords: "map quickbooks expense types, quickbooks vendor mapping, link qbo account to expense type, qb vendor id, accounting system expense type id, sync quickbooks records, quickbooks integration setup, find quickbooks account id, map vendors klient, qbo field mapping, connect qbo bills"
---

# Mapping QuickBooks Online (QBO) Records to Klient Fields

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000082cXKAQ)*

---

This guide walks you through the process of mapping **Expense Types** and **Vendors** from QuickBooks Online (QBO) to Klient fields. Completing these mappings ensures that Klient records are correctly synchronized with their corresponding QuickBooks records.

1. **Accounting_System_Expense_Type_Id__c** on the **Expense Type** object
2. **Krow__QB_Vendor_Id__c** on the **Project Resource** object

These mappings ensure that Klient records are correctly linked to their corresponding QuickBooks records.

##
1. Prerequisites

- Access to **QuickBooks Online** with permission to view Accounts and Vendors.
- Access to the **QuickBooks Developer** portal.
- Access to **Klient/Salesforce** with permission to update:

  - Expense Type records
  - Project Resource records

## 2. Login to QuickBooks Developer

1. Log in with your **QuickBooks Developer** credentials.
2. Open your browser and go to:
**[https://developer.intuit.com/app/developer/qbo/docs/api/accounting/most-commonly-used/bill#create-a-bill](https://developer.intuit.com/app/developer/qbo/docs/api/accounting/most-commonly-used/bill#create-a-bill)**
3. Ensure you are connected to the correct **QBO company** (sandbox or production, as applicable).

## 3. Mapping `Accounting_System_Expense_Type_Id__c` on Expense Type

### 3.1 Fetch the Expense Type (Account) from QuickBooks

1. In the QuickBooks Developer UI, select the Query an account on **Account**.
2. Run a** query** “select Name, ID from Account” to get the ID you want to map as the Expense Type.![Screenshot 2025-12-08 at 1.24.14 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dM5j&feoid=00N1P00000A2Spm&refid=0EMN300000X7Esr)

### 3.2 Identify the Account Name and ID

From the query response, locate the **Name** and **Id** fields. For example:

```
"Name": "Refunds-Allowances",
"sparse": true,
"Id": "6"
```

```
Here:
```

- **Name** = `Refunds-Allowances`
- **Id** = `6`

### 3.3 Update the Expense Type in Klient

1. In Klient, open the **Expense Type** record that should correspond to this QuickBooks account.
2. In the field **Accounting_System_Expense_Type_Id__c**, enter the **Id** value from QuickBooks.

-

  - From the example above, enter: `6`

 3. Save the Expense Type record.

This links the Klient Expense Type to the QuickBooks Account with Id `6`.

## 4. Mapping `Krow__QB_Vendor_Id__c` on Project Resource

### 4.1 Fetch the Vendor from QuickBooks

1. In the QuickBooks Developer UI, select **Query a vendor** in the **Vendor**.![Screenshot 2025-12-08 at 1.26.09 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dM5j&feoid=00N1P00000A2Spm&refid=0EMN300000X7EuT)
2. Run the following query to retrieve Vendor details: "select DisplayName, Id from Vendor"

```

```

### 4.2 Identify the Vendor Name and ID

From the query response, locate the **DisplayName** and **Id** fields. For example:

```
"Id": "30",
"DisplayName": "Emma Watson"
```

```
Here:
```

- **DisplayName** = `Emma Watson`
- **Id** = `30`

### 4.3 Update the Project Resource in Klient

1. In Klient, open the **Project Resource** record that should be linked to this QuickBooks Vendor.
2. In the field **Krow__QB_Vendor_Id__c**, enter the **Id** value from QuickBooks.

-

  - From the example above, enter: `30`

 3. Save the Project Resource record.

This links the Klient Project Resource to the QuickBooks Vendor with ID `30`.
