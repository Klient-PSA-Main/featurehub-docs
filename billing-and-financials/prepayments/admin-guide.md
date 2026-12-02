---
title: "Prepayments - Admin Guide"
type: "Admin Guide"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L5FKAU"
keywords: "prepayment setup, configure prepayments, permission sets for prepayments, add the apply prepayment button, prepayment component on project, troubleshoot prepayment not created, deposit configuration, balance formula issue"
---

# Prepayments - Admin Guide

> Admin setup guide for Prepayments in Klient PSA. Covers permission sets, page layout configuration for upgrades, and troubleshooting common issues.

*Admin Guide · [Prepayments](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L5FKAU)*

---

Admin Guide

# Prepayments

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

### Step 1: Assign Permission Sets

▼

**Why:** Grant prepayment access to finance users so they can create, view, and manage prepayment records.

Assign the appropriate permission set to each user based on their role:

| Permission Set | Access Level | Use For |
| --- | --- | --- |
| **Klient PS4 Admin** | Full access | Full CRUD on `Krow__Prepayment__c` and related objects |
| **Klient PS4 User** | Standard access | Standard user access to create and manage prepayments |
| **Klient PS4 RO** | Read-only | View prepayment records without edit capability |

1. Navigate to **Setup → Permission Sets**
2. Select the appropriate permission set (e.g., **Klient PS4 Admin**)
3. Click **Manage Assignments**
4. Click **Add Assignments** and select the users who need prepayment access
5. Click **Assign**

![Salesforce Setup Permission Sets list with the Klient Billing And Invoicing Admin, Read Only, and User permission sets highlighted — the sets that grant prepayment access](https://klient.com/wp-content/uploads/2026/07/prepayments-a1-permission-sets-scaled.png)

### Step 2 (Upgrade Only): Add Apply Prepayment Button to Invoice Page Layout

▼

**Why:** Only needed when upgrading from a version prior to the prepayment feature launch. New installs include this button by default.

1. Navigate to **Setup → Object Manager → Krow__Invoice__c → Page Layouts**
2. Select the active Invoice page layout
3. In the layout editor, locate the **Salesforce Mobile and Lightning Actions** section
4. Drag the **Apply Prepayment** quick action into the **Salesforce Mobile and Lightning Actions** section
5. Click **Save**

### Step 3 (Upgrade Only): Add Prepayment Component to Project Page Layout

▼

**Why:** Only needed when upgrading from a version prior to the prepayment feature launch. New installs include this component by default.

1. Navigate to **Setup → Object Manager → Krow__Project__c → Lightning Record Pages**
2. Select the active Project Lightning Record Page and click **Edit**
3. In the Lightning App Builder, locate the page actions section
4. Add the **Create Prepayment** quick action to the actions section
5. Click **Save** and **Activate** if prompted

## 2. Troubleshooting

### Common Issues

#### Issue: "Prepayment was not created. Please check your permissions."

**Cause:** The user does not have the required permission set assigned.

**Solution:**

1. Verify the user has **Klient PS4 Admin** or **Klient PS4 User** permission set assigned
2. Navigate to **Setup → Permission Sets** and confirm the assignment

#### Issue: Balance goes negative or resets to zero after applying prepayment

**Cause:** The Balance field is a formula (`Credit Amount + Debit Amount`). If either source field is incorrect, the balance displays an unexpected value.

**Solution:**

1. Navigate to the Prepayment record
2. Click the **Update Balance** quick action on the Prepayment record
3. This recalculates the balance from the child records, correcting any discrepancy

#### Issue: Prepayment component not visible on Project record

**Cause:** The Create Prepayment quick action has not been added to the Project page layout.

**Solution:**

1. Follow **Step 3** above to add the Create Prepayment quick action to the Project Lightning Record Page
2. Ensure the page is saved and activated
