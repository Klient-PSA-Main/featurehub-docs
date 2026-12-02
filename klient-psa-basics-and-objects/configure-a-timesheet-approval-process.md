---
title: "Configure a Timesheet Approval Process"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxZ5CAK"
keywords: "set up timesheet approvals, timesheet approval workflow, create approval process timesheet, approval routing timesheets, timesheet manager notification, configure approval steps, approval process setup, timesheet sign-off process, build approval flow, timesheet approval email alerts, who approves timesheets"
---

# Configure a Timesheet Approval Process

> Find out how to create a basic Approval Process for the Timesheets submitted by your users in Klient.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxZ5CAK)*

---

##### Table Of Contents

- [Overview](#ZCUACAkegst)
- [Prerequisites](#ZCUACAfAuIf)

  - [Required Version](#ZCUACAVcmPO)
  - [User Permissions](#ZCUACAYa2wk)
  - [Custom Settings](#ZCUACABz9Mw)
  - [Existing Data](#ZCUACA3R49a)

- [Configure an Approval Process](#ZCUACAmlnNO)

  - [Create the Approval Process](#ZCUACASyqsc)
  - [Set Up Email Alerts](#ZCUACAsW5Rn)
  - [Set Up the Status Field Update](#ZCUACAWlNev)
  - [Activate the Approval Process](#ZCUACAyt4zs)

- [Related Articles](#ZCUACAfogQL)

---

# Configure a Timesheet Approval Process

# Overview

Before hours logged by users in My Timesheets can be billed to your customers, they must be approved by the appropriate resource. To make sure that the procedure is as smooth as possible, Klient lets you configure a custom, predefined **Timesheet Approval Process**.

An approval process is a guided flow that prompts users to take action through a series of preconfigured steps. Once a step is completed – for example, when a user submits their Timesheet – Klient automatically notifies the user who needs to perform the next step, as per the settings defined for the process.

If you do not set up a Timesheet Approval Process, managers will not be notified when newly submitted hours need their approval, which might cause some delays in project reporting and billing. It is therefore essential to add this mechanism in your Klient environment before your team starts working on projects.

This article explains how to create a simple approval process for your users’ timesheets. You can create as many processes as you need, using different entry criteria for all the user profiles within your Klient environment. For more information about Approval Processes, go to [Set Up Approval Processes](https://help.salesforce.com/s/articleView?id=sf.approvals_getting_started.htm&type=5) on the Salesforce help site.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To configure an approval process, users need a **System Administrator** profile. Non-admin users with the **Customize Applications** System Permission will also be able to perform the steps described below.

## Custom Settings and Field Sets

Before configuring a Timesheet Approval Process, verify the following **Klient Timesheet Configuration** Custom Settings:

- **Allow Timesheet Self Approval:** If this setting is checked, users will be able to select themselves in the **Resource** picklist of the **Timesheet Mass Approval** tool.
- **Custom Validation Flow:** Enter the **API name** of a custom flow to have it trigger whenever a user attempts to submit a timesheet.
- **Disable Time Approval:** Make sure that this setting is *unchecked*, otherwise the **Submit** button will be hidden from My Timesheets.
- **Share Timesheet with Manager: **By default, Timesheets are private and only visible to the resource who logs time. Check this setting if timesheets are to be approved by a resource’s manager (defined on the user record)..
- **Share Timesheet with Project Manager:** By default, Timesheets are private and only visible to the resource who logs time. Check this setting if timesheets are to be approved by the Project manager (record owner) of the Klient Projects against which time is being logged.
- **Timesheet Message:** The text you enter here will display on **My Timesheets**, right above the **Save** and **Submit** buttons.

You should also verify the following **Klient Configuration** Settings:

- **Disable Timesheet Approval Submission:** If this setting is checked, Timesheets will not go through an Approval Process.
- **Mass Timesheet Approval By Split:** If this setting is checked, all Timesheet Splits will display on separate lines in the Mass Approval search results.

The field sets listed below can have an impact on the layout of the Timesheet Mass Approval tool. [Click here](https://krowsoftware.my.site.com/customer/s/article/Edit-a-Klient-Object-Field-Set) for instructions on how to edit field sets.

Review the following **Timesheet** object field set:

- **MassTimeSheetFieldSet:** Determines the data columns for the Mass Approval search results and their display order.

Review the following **Timesheet Detail** object field sets:

- **MassTimeSheetRollupFieldSet:** Determines the summary information displayed in the header of the Mass Approval search results.
- **MassTimeSheetSplitRollupFieldSet:** Determines the summary information displayed in the header of the Mass Approval search results when **Mass Timesheet Approval By Split** is enabled.

Review the following **Timesheet Split** object field set:

- **MassTimeSheetSplitFieldSet:** Determines the data columns for the Mass Approval search results and their display order when **Mass Timesheet Approval By Split** is enabled.

## Existing Data

If you plan on using a resource’s manager as their Timesheet approver, verify that all users have the proper **Manager** in the system. To edit this setting, go to **Setup > Users > Edit > Approval Settings** and ensure that the **Manager** field if filled.

# Configure an Approval Process

## Create the Approval Process

Follow the steps below to create a Timesheet approval process:

1. Navigate to **Setup > Approval Processes**.
2. In the **Manage Approval Processes For** drop-down menu, select **Timesheets**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RehJ9&d=%2Fa%2F4z000000Luru%2FUuox2VxU_CDGIFRloEzK_IMdB2glHAZRXkW8eumJcgA&asPdf=false)

1. Click **Create New Approval Process** and select the **Jump Start Wizard** option.
2. Give a **Name** to your approval process, e.g. **Timesheet Approval**.
3. Click the **lookup icon** next to **Approval Assignment Email Template** to select the template that will be sent to the approver.

  - In the lookup window, select **Krow PSA** in the drop-down menu, then select the **Timesheet Approval** template.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RehJJ&d=%2Fa%2F4z000000Lurz%2FQS0IrmZdjHrgOMuHUC_eD8q5zK0mb3iVfWxsQLIQi74&asPdf=false)

​

1. Under **Select Approver**, choose the appropriate approver:

  - **Owner of the related Klient Project:** Check **Automatically assign to approver(s)**, then select **Related User** and **Project Owner**.
  - **Manager of the submitting user:** Check **Automatically assign an approver using a standard or custom hierarchy field**, then select **Manager**. Each timesheet then goes to the user in the **Manager** field on the submitting user's record (**Setup > Users**). Project Resource records have no Manager field.
  - **One specific user for all Timesheets:** Check **Automatically assign to approver(s)**, then select **User** and enter the desired user’s name.

    - If you add multiple approvers, you must indicate whether you want to approve or reject timesheets based on the first response, or if you want timesheets to require approval from all selected approvers.

2. Click **Save**.

You will be taken to the **Approval Process Details Page** for the process you just created. On this page, you can notice that the **Active** field is still unchecked. There are a few more steps to perform before we can activate the process.

## Set Up Email Alerts

Email alerts are automatically sent to notify users that an action was completed or must be completed as part of the approval process.

In this basic Approval Process, we will set up two email alerts: one to notify a user that their timesheet was **approved**, and one to notify them that it was **rejected**. Both emails contain a summary of the Timesheet’s details as well as a direct link to the Timesheet record.

1. On the Approval Process Details Page, scroll down to **Final Approval Actions**.
2. Click **Add New**, then select **Email Alert**.
3. Enter a meaningful name in the **Description** field.
4. Click the **lookup icon** next to the** Email Template** field.

  - In the lookup window, select **Krow PSA** in the drop-down menu, then select the **Timesheet Approved** template.

5. Under **Recipient Type**, select **Creator**.
6. Add **Record Creator** to the list of **Selected Recipients**.
7. Click **Save**.

Next, repeat the same process for the **Final Rejected Actions**, selecting the **Timesheet Rejected** email template at step 4.

![image (3).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RehJO&d=%2Fa%2F4z000000Lus4%2F96dU9h4GgAGj5LvRncxFJVdYr.CwG.glMrSwD8vFCss&asPdf=false)

## Set Up the Status Field Update

This next step ensures that the Timesheet’s **Approval Status** field is automatically updated when the Timesheet is approved or rejected.

1. On the Approval Process Details Page, scroll down to **Final Approval Actions**.
2. Click **Add New**, then select **Field Update**.
3. Enter a meaningful name in the **Description** field.
4. Under Field to Update, select **Approval Status**.
5. In the **Specify New Field Value** section that appears, check **A specific Value**, then select **Approved**.
6. Click **Save**.

Next, repeat the same process for the **Final Rejected Actions**, selecting **Rejected** as the specific value at step 5.

![image (4).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RehJT&d=%2Fa%2F4z000000Lus9%2FBq6ZKVzqLXY7Hgqcp.GFrZbDSGZar7bfeYYKTrgPzx8&asPdf=false)

## Activate the Approval Process

Now that everything is set up, you are ready to activate the approval process. Simply click the **Activate** button on the Approval Process Details Page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RehJd&d=%2Fa%2F4z000000LusE%2FnKX1MRybRiOJYnSpFxaydzZGrf0JbASsoBJ6Ok7HidQ&asPdf=false)

> **Note:** Once activated, your Approval Process will run for newly submitted records only. Timesheets that were submitted before the activation will not go through the process.

# Related Articles

[Review and Approve Timesheets](https://krowsoftware.my.site.com/customer/s/article/Review-and-Approve-Timesheets)
[Log Time Against a Klient Project](https://krowsoftware.my.site.com/customer/s/article/Log-Time-Against-a-Klient-Project)
[Timesheet - Object](https://krowsoftware.my.site.com/customer/s/article/Timesheet-Object)
