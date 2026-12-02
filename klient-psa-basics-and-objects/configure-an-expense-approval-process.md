---
title: "Configure an Expense Approval Process"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxZACA0"
keywords: "set up expense approval, expense approval workflow config, approve expenses by manager, expense submit error no process, share expense with manager setting, create approval process for expenses, email alert on expense approval, expense status field update"
---

# Configure an Expense Approval Process

> Find out how to create a basic Approval Process for the Expenses submitted by your users in Klient.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxZACA0)*

---

##### Table Of Contents

- [Overview](#PDaACAQjmsq)
- [Prerequisites](#PDaACAlABhm)

  - [Required Version](#PDaACAZt72t)
  - [User Permissions](#PDaACA8yewv)
  - [Custom Settings](#PDaACAtyvt1)
  - [Existing Data](#PDaACAfXihq)

- [Configure an Approval Process](#PDaACAd1afo)

  - [Create the Approval Process](#PDaACA6cNzX)
  - [Set Up Email Alerts](#PDaACAiqiPp)
  - [Set Up the Status Field Update](#PDaACAejjAX)
  - [Activate the Approval Process](#PDaACAtyZ1U)

- [Related Articles](#PDaACAdDAkJ)

---

# Configure an Expense Approval Process

# Overview

Whether they are related to a project or not, the expenses submitted by your team members must be reviewed and approved before they can be reimbursed or billed, as applicable. In Klient, to ensure a seamless experience for all your users, you must define an **Expense Approval Process**.

An approval process is a guided flow that prompts users to take action through a series of preconfigured steps. Once a step is completed – for example, when a user submits an Expense report – Klient automatically notifies the user who needs to perform the next step, as per the settings defined for the process.

If you do not set up a Expense Approval Process, users will see an error message when they try to submit their Expense reports. To avoid delays in billing and reporting, make sure you have an approval process in place before your team members log their expenses in the system.

This article explains how to create a simple approval process for your users’ Expenses. You can create as many processes as you need, using different entry criteria for all the user profiles within your Klient environment. For more information about Approval Processes, go to [Set Up Approval Processes](https://help.salesforce.com/s/articleView?id=sf.approvals_getting_started.htm&type=5) on the Salesforce help site.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To configure an approval process, users need a **System Administrator** profile. Non-admin users with the **Customize Applications** System Permission will also be able to perform the steps described below.

## Custom Settings

Before configuring an Expense Approval Process, verify the following **Klient User Configuration** Settings:

- **Share Expense with Manager: **Check this setting if expenses are to be approved by a resource’s manager.
- **Share Expense with Project Manager:** Check this setting if expenses are to be approved by the Klient Project’s manager.

##
Existing Data

If you plan on using a resource’s manager as their Expense approver, verify that all users have the proper **Manager** in the system. To edit this setting, go to **Setup > Users > Edit > Approval Settings** and check the **Manager** field.

# Configure an Approval Process

## Create the Approval Process

Follow the steps below to create an Expense approval process:

1. Navigate to **Setup > Approval Processes**.
2. In the **Manage Approval Processes For** drop-down menu, select **Expense**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rehnz&d=%2Fa%2F4z000000LusJ%2F5LKdXsoQyoml7YO_5LFuN6IvZjaGS2PNx0skoBDiw8c&asPdf=false)

1. Click **Create New Approval Process** and select the **Jump Start Wizard** option.
2. Give a **Name** to your approval process, e.g. **Expense Approval**.
3. Click the **lookup icon** next to **Approval Assignment Email Template** to select the template that will be sent to the approver.

  - In the lookup window, select **Krow PSA** in the drop-down menu, then select the **Expense Approval** template.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Reho9&d=%2Fa%2F4z000000LusO%2FJV2uLW_oEzEmJxpBSvFiwNiUcCQMSCToPRQ4LZBmPsE&asPdf=false)

​

1. Under **Select Approver**, choose the appropriate approver:

  - **Owner of the related Klient Project:** Check **Automatically assign to approver(s)**, then select **Related User** and **Project Owner**.

> **Note:** Expenses that are not related to a Klient Project will NOT go through the process if you select the Project Owner as the approver. You will need to create an addtional Approval Process for internal expenses, if applicable.

-

  - **Manager of the related Project Resource:** Check **Automatically assign an approver using a standard or custom hierarchy field**, then select **Manager**.
  - **One specific user for all Expenses:** Check **Automatically assign to approver(s)**, then select **User** and enter the desired user’s name.

    - If you add multiple approvers, you must indicate whether you want to approve or reject expenses based on the first response, or if you want expenses to require approval from all selected approvers.

1. Click **Save**.

You will be taken to the **Approval Process Details Page** for the process you just created. On this page, you can notice that the **Active** field is still unchecked. There are a few more steps to perform before we can activate the process.

## Set Up Email Alerts

Email alerts are automatically sent to notify users that an action was completed or must be completed as part of the approval process.

In this basic Approval Process, we will set up two email alerts: one to notify a user that their expense was **approved**, and one to notify them that it was **rejected**. Both emails contain a summary of the Expense’s details as well as a direct link to the Expense record.

1. On the Approval Process Details Page, scroll down to **Final Approval Actions**.
2. Click **Add New**, then select **Email Alert**.
3. Enter a meaningful name in the **Description** field.
4. Click the **lookup icon** next to the** Email Template** field.

  - In the lookup window, select **Krow PSA** in the drop-down menu, then select the **Expense Approved** template.

5. Under **Recipient Type**, select **Creator**.
6. Add **Record Creator** to the list of **Selected Recipients**.
7. Click **Save**.

Next, repeat the same process for the **Final Rejected Actions**, selecting the **Expense Rejected** email template at step 4.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RehoE&d=%2Fa%2F4z000000LusT%2FLmvB2mWqR7vgv3L5dh5tRkY20m8eKWc3CYQfKsDLbuI&asPdf=false)

## Set Up the Status Field Update

This next step ensures that the Expense’s **Approval Status** field is automatically updated when the Expense is approved or rejected.

1. On the Approval Process Details Page, scroll down to **Final Approval Actions**.
2. Click **Add New**, then select **Field Update**.
3. Enter a meaningful name in the **Description** field.
4. Under Field to Update, select **Approval Status**.
5. In the **Specify New Field Value** section that appears, check **A specific Value**, then select **Approved**.
6. Click **Save**.

Next, repeat the same process for the **Final Rejected Actions**, selecting **Rejected** as the specific value at step 5.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RehoJ&d=%2Fa%2F4z000000LusY%2FniYVEqiW.DghklbtKe535eykcLv6J6wQ8TxKMxFkm9k&asPdf=false)

​

## Activate the Approval Process

Now that everything is set up, you are ready to activate the approval process. Simply click the Activate button on the Approval Process Details Page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RehoT&d=%2Fa%2F4z000000Lusd%2FnEYLxwfAfjO4JwJ62idLnYUq9sIafbKFPADmISpY5jY&asPdf=false)

> **Note:** Once activated, your Approval Process will run for newly submitted records only. Expenses that were submitted before the activation will not go through the process.

#
Related Articles

[Expense - Object](https://krowsoftware.my.site.com/customer/s/article/Expense-Object)
