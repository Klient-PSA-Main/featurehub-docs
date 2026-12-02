---
title: "Configure a Time Off Approval Process"
type: "Help Article"
feature: ""
category: ""
published: "2023-06-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxfwCAC"
keywords: "time off approval, submit for approval, time off submit action, approval process, pto approval, submit time off, time off approval setup, request time off approval"
---

# Configure a Time Off Approval Process

> Find out how to create a basic Approval Process for the Time Off requests submitted by your users in Klient.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxfwCAC)*

---

##### Table Of Contents

- [Overview](#CTPACADzSiX)
- [Prerequisites](#CTPACA8CKE1)

  - [Required Version](#CTPACA9wbam)
  - [User Permissions](#CTPACAqGs90)
  - [Custom Settings](#CTPACAdBVmI)
  - [Existing Data](#CTPACAHWBRQ)

- [Configure an Approval Process](#CTPACA0wYXt)

  - [Create the Approval Process](#CTPACAgvJ2M)
  - [Set Up Email Alerts](#CTPACACT974)
  - [Set Up the Status Field Update](#CTPACAgOUbZ)
  - [Activate the Approval Process](#CTPACAaE50O)

- [Related Articles](#CTPACAm6VJB)

---

# Configure a Time Off Approval Process

# Overview

Klient uses your resources’ schedules to determine availability and estimate project timelines, and this includes any time off taken by your team members. Since Time Off is only considered in calculations once it is approved, you need to define an **Time Off Approval Process** to generate accurate and up-to-date project estimates.

An approval process is a guided flow that prompts users to take action through a series of preconfigured steps. Once a step is completed – for example, when a user submits a Time Off request – Klient automatically notifies the user who needs to perform the next step, as per the settings defined for the process.

If you do not set up a Time Off Approval Process, users will see an error message when they try to submit some Time Off. To avoid internal reporting and scheduling issues, make sure you have a process in place before

This article explains how to create a simple approval process for your users’ Time Off. You can create as many processes as you need, using different entry criteria for all the user profiles within your Klient environment. For more information about Approval Processes, go to [Set Up Approval Processes](https://help.salesforce.com/s/articleView?id=sf.approvals_getting_started.htm&type=5) on the Salesforce help site.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To configure an approval process, users need a **System Administrator** profile. Non-admin users with the **Customize Applications** System Permission will also be able to perform the steps described below.

## Custom Settings

Before configuring an Time Off Approval Process, verify the following **Klient User Configuration** Settings:

- **Share Time-Off with Manager: **Check this setting if Time Offs are to be approved by a resource’s manager.

##
Existing Data

If you plan on using a resource’s manager as their Time Off approver, verify that all users have the proper **Manager** in the system. To edit this setting, go to **Setup > Users > Edit > Approval Settings** and check the **Manager** field.

# Configure an Approval Process

## Create the Approval Process

Follow the steps below to create an Time Off approval process:

1. Navigate to **Setup > Approval Processes**.
2. In the **Manage Approval Processes For** drop-down menu, select **Time Off**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RexiW&d=%2Fa%2F4z000000LuuF%2Fir6qkunxx_w7LYJgsz_Ij2A3oGg9VghnrtjagqJ2zIQ&asPdf=false)

​

1. Click **Create New Approval Process** and select the **Jump Start Wizard** option.
2. Give a **Name** to your approval process, e.g. **Time Off Approval**.
3. Click the **lookup icon** next to **Approval Assignment Email Template** to select the template that will be sent to the approver.

  - In the lookup window, select **Krow PSA** in the drop-down menu, then select the **Time Off Approval** template.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RexnJ&d=%2Fa%2F4z000000LuuP%2FxW.ifqeWkdKd0IZDquELPUUrYqvmj2Zi1gsxTCTcvlg&asPdf=false)

​

1. Under **Select Approver**, choose the appropriate approver:

  - **Manager of the related Project Resource:** Check **Automatically assign an approver using a standard or custom hierarchy field**, then select **Manager**.
  - **One specific user for all Time Offs:** Check **Automatically assign to approver(s)**, then select **User** and enter the desired user’s name.

    - If you add multiple approvers, you must indicate whether you want to approve or reject time off requests based on the first response, or if you want time offs to require approval from all selected approvers.

2. Click **Save**.

You will be taken to the **Approval Process Details Page** for the process you just created. On this page, you can notice that the **Active** field is still unchecked. There are a few more steps to perform before we can activate the process.

## Set Up Email Alerts

Email alerts are automatically sent to notify users that an action was completed or must be completed as part of the approval process.

In this basic Approval Process, we will set up two email alerts: one to notify a user that their Time Off was **approved**, and one to notify them that it was **rejected**. Both emails contain a summary of the Time Off’s details as well as a direct link to the Time Off record.

1. On the Approval Process Details Page, scroll down to **Final Approval Actions**.
2. Click **Add New**, then select **Email Alert**.
3. Enter a meaningful name in the **Description** field.
4. Click the **lookup icon** next to the** Email Template** field.

  - In the lookup window, select **Krow PSA** in the drop-down menu, then select the **Time Off Approved** template.

5. Under **Recipient Type**, select **Creator**.
6. Add **Record Creator** to the list of **Selected Recipients**.
7. Click **Save**.

Next, repeat the same process for the **Final Rejected Actions**, selecting the **Time Off Rejected** email template at step 4.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rexnd&d=%2Fa%2F4z000000LuuZ%2FV_U6Tsz0yxNKUjyQbsyS9G5R8taNNXQBgTztzOZFtls&asPdf=false)

​

## Set Up the Status Field Update

This next step ensures that the Time Off’s **Approval Status** field is automatically updated when the Time Off is approved or rejected.

1. On the Approval Process Details Page, scroll down to **Final Approval Actions**.
2. Click **Add New**, then select **Field Update**.
3. Enter a meaningful name in the **Description** field.
4. Under Field to Update, select **Approval Status**.
5. In the **Specify New Field Value** section that appears, check **A specific Value**, then select **Approved**.
6. Click **Save**.

Next, repeat the same process for the **Final Rejected Actions**, selecting **Rejected** as the specific value at step 5.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rexni&d=%2Fa%2F4z000000Luue%2FFPqWZla.Xj.m_MyZap9k6x7Hgn9wG3s3Dgl1kqgouhU&asPdf=false)

​

## Activate the Approval Process

Now that everything is set up, you are ready to activate the approval process. Simply click the Activate button on the Approval Process Details Page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rexnn&d=%2Fa%2F4z000000Luuj%2F.xaN_Mk_l0VNuUw_UTsjXguNIrNQjPHTNq1zoFW56Bk&asPdf=false)

> **Note:** Once activated, your Approval Process will run for newly submitted records only. Time Offs that were submitted before the activation will not go through the process.

# Related Articles

[Time Off - Object](https://klient.force.com/customer/s/article/Time-Off-Object)
