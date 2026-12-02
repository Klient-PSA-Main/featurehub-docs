---
title: "Review and Approve Timesheets"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLAyCAO"
keywords: "approve timesheets, mass approve timesheets, timesheet approval tool, manager approve hours, bulk approve time, review submitted hours, timesheet manager review, approve time entries, timesheet mass approval, accept timesheets, sign off timesheets"
---

# Review and Approve Timesheets

> Find out how to review and approve the Timesheets submitted by other users in your Klient environment.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLAyCAO)*

---

##### Table Of Contents

- [Overview](#fbDACAnWjzJ)
- [Prerequisites](#fbDACALPei1)

  - [Required Version](#fbDACAfmOEe)
  - [User Permissions](#fbDACAQ5uxF)
  - [Field Sets and Custom Settings](#fbDACAuQ0WI)
  - [Existing Data](#fbDACAYIAtL)

- [Who Can Approve Timesheets?](#fbDACA53D5D)
- [Approve Timesheets](#fbDACAZmfYu)

  - [Approve Timesheets Individually](#fbDACAe30BR)
  - [Mass Approve Timesheets](#fbDACAsjZp6)

- [Related Articles](#fbDACAcX2bw)

---

# Review and Approve Timesheets

# Overview

It is generally considered a good business practice to have resources’ timesheets approved by a manager, especially if they include billable time that is invoiced to your customers. This is why Klient offers some tools that accelerate the approval of timesheets, giving you the time to focus on more important tasks.

In this article, we will explain how to approve Timesheet records individually and how to use the **Timesheet Mass Approval** tool.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To review and approve Timesheets, users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

You may also need additional permissions in order to access other users’ Timesheets. See [Who Can Approve Timesheets?](#WhoCanApproveTimesheets) below for more details.

## []Field Sets and Custom Settings

The field sets listed below impact the display of the **Timesheet Mass Approval** tool. [Click here](https://klient.force.com/customer/s/article/Edit-a-Klient-Object-Field-Set) for more information about editing felds sets.

Review the following **Timesheet** object field set:

- **MassTimeSheetFieldSet:** determines the columns displayed in the Timesheet Mass Approval search results.

Review the following **Timesheet Detail** object field sets:

- **MassTimeSheetRollupFieldSet:** Determines the summary information displayed in the header of the Mass Approval search results.
- **MassTimeSheetSplitRollupFieldSet:** Determines the summary information displayed in the header of the Mass Approval search results when **Mass Timesheet Approval By Split** is enabled.

Review the following **Timesheet Split** object field set:

- The **Timesheet Split** object field set **MassTimeSheetSplitFieldSet** determines the columns displayed in the Timesheet Mass Approval search results when **Mass Timesheet Approval by Split** is enabled.

You should also review the following custom settings, found under **Klient Configuration**:

- **Mass Timesheet Approval By Split:** Checking this setting allows users to review each Timesheet Split individually in the Timesheet Approval tab.

It is also recommended to review the following **Klient Timesheet Configuration** custom settings:

- **Allow Timesheet Self Approval:** If this setting is checked, users will be able to select themselves in the **Resource** picklist of the **Timesheet Mass Approval** tool.
- **Custom Validation Flow: **Enter the **API name** of a custom flow to have it trigger whenever a user attempts to submit a timesheet.
- **Share Timesheet with Manager:** Check this setting if timesheets are to be approved by a resource’s manager.
- **Share Timesheet with Project Manager:** Check this setting if timesheets are to be approved by the Klient Project’s manager.
- **Timesheet Message:** The text you enter here will display on **My Timesheets**, right above the **Save** and **Submit** buttons.

##
Existing Data

In order to review and approve Timesheets, you will need the following data in your Klient system:

- At least one **Timesheet** record with an Approval Status of **Submitted**

Moreover, if you plan on using a resource’s manager as their Timesheet approver, verify that all users have the proper **Manager** in the system. To edit this setting, go to **Setup > Users > Edit > Approval Settings** and review the **Manager **field.

# [] Who Can Approve Timesheets?

Timesheets are typically Private, meaning that only the owner of a record (usually, its creator) can access it. As a consequence, you need specific permissions to be able to view other users’ submitted Timesheets. Those permissions will depend on who is defined as a **Timesheet Approver** as per your organization’s Approval Process.

In most scenarios, Timesheet Approvers will be one of the following:

- The **Manager** of a user who creates Timesheets
- The **Owner** of the Klient Project against which time entries are logged
- One or several users who are designated as **Approvers** for all Timesheets within your organization

If Timesheets are to be approved by **Managers**, make sure that the **Share Timesheet with Manager** custom setting is enabled and that each user in your environment has a defined manager in their profile.

If Timesheets are to be approved by **Project Owners**, make sure that the **Share Timesheet with Project Manager** custom setting is enabled.

If **specific users** are in charge of approving all Timesheets, they will need **View All** and **Modify All** permissions on the Timesheet object. These permissions are namely included in the **Klient Admin** Permission Set Group.

Ask a system administrator about your current Approval Process, or read [Configure a Timesheet Approval Process](https://krowsoftware.my.site.com/customer/s/article/Configure-a-Timesheet-Approval-Process) for more information.

# Approve Timesheets

Every work week, for each Project Resource that uses **My Timesheets** in Klient, one Timesheet record is created for each Klient Project against which time is logged. As a result, you may have several Timesheets to approve for each resource or each project under your supervision.

These Timesheets can be reviewed and approved either individually, or in block with our Timesheet Mass Approval tool.

## Approve Timesheets Individually

Depending on your organization’s Timesheet Approval Process, you may receive an email or a notification whenever a Timesheet is submitted for your approval.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSMa&d=%2Fa%2F4z000000Lv2T%2F5LuU0w1ifv6vy8h.XJ39mI0CN557put6_JnsbggWZOg&asPdf=false)

​

This notification will take you directly to the **Approval Request** (as illustrated below). If you do not receive a notification, you can still access all your Approval Requests by searching for `Approval Requests` in the **App Launcher**. This will open a list of your current **Items to approve**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSMp&d=%2Fa%2F4z000000Lv2Y%2Fs67vQHHvqw0EjJY8DIfqzhFnXjk6ANmAAaBOx5USVn8&asPdf=false)

Click any Timesheet record in the **Related To** column to review the corresponding **Approval Request**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSMu&d=%2Fa%2F4z000000Lv2d%2FsRxVVS5q4i5SOzq2oj2dRUwNgnqo2omn1BqYPf1d3r4&asPdf=false)

On this page, you will find the details of the Timesheet, including the covered dates, the related Account and Project, and the number of hours worked (both billable and non-billable).

You can take action using any of the three buttons in the top right toolbar.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSNO&d=%2Fa%2F4z000000Lv2i%2FkGJsxsyyklJ43r_wypUl2JRtsXkUa7X.5I.PRBGT430&asPdf=false)

If you select **Approve**:

- The Timesheet’s **Approval Status** will be set to Approved.
- If you choose to leave a comment, it will appear in the **Approver Comment** field and be visible to anyone with access to the Timesheet record.
- Depending on your organization’s Timesheet Approval Process, the Timesheet owner may be **notified **of the approval.
- The approved time entries will be **locked **to prevent further editing.
- Any included billable hours will be available for **invoicing**.

If you select **Reject**:

- The Timesheet’s **Approval Status** will be set to Rejected.
- If you choose to leave a comment, it will appear in the **Approver Comment** field and be visible to anyone with access to the Timesheet record.
- Depending on your organization’s Timesheet Approval Process, the Timesheet owner may be **notified **of the rejection. They will be able to edit the Timesheet and resubmit it.

If you select **Reassign**:

- Choose another user to **transfer** the Approval Request.

  - **Note:** Reassigning an Approval Request to another user does not automatically grant them access to the Timesheet record. Before reassigning a Timesheet Approval, verify that the new approver can view the record.

- The selected user will be **notified** that a Timesheet record is awaiting their approval.

##
Mass Approve Timesheets

> **Note:** The elements presented in this section reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

​

The **Timesheet Approval** tab allows you to approve or reject multiple timesheets at once. Here is how to use this tool:

1. In the **App Launcher**, search for the `Timesheet Approval` tab.
2. In the header, select a **Start Date** and an **End Date**. By default, the date range is set to retrieve Timesheets from the current month.
3. Enter any desired search parameter(s) in the **Resource**, **Account**, **Project** and **Project Owner** fields. You may leave any or all of these fields blank to search for all Timesheets.
4. Under **Approval Status**, leave the default value of **My Approvals**. This will return unapproved Timesheets corresponding to your search parameters that are pending your approval.

  - Alternatively, depending on your Organization’s approval process, you may select **Submitted** to view submitted timesheets independently of who the designated approver is.

5. Click **Search**.

> **Note:** Your selected search criteria will be saved and used by default the next time you access the Timesheet Approval tool. You can also click the **Reset** button at the right end of the search bar to restore the initial default values.

A list of all Timesheets corresponding to your search criteria will appear:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSNs&d=%2Fa%2F4z000000Lv2n%2F3JIXyCV3RKoHVu_SVwnT3v3KQtPGJ361TGpmKGnA.xo&asPdf=false)

In this view, each row represents an individual Timesheet or Timesheet Split, depending whether the **Mass Timesheet Approval By Split** custom setting is enabled (see [Field Sets and Custom Settings](#FieldSetsCustomSettings) above for more details). The rows are grouped as per the value selected in the **Group by** menu:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSNx&d=%2Fa%2F4z000000Lv2s%2FMNER.x_iZOyNgWT_uc4RDYjIFDyADVNG9Tb9fw0eFJc&asPdf=false)

The summary values in the header of each grouping represent the totals for all the rows in this grouping. Each row presents information taken directly from the Timesheet record.

Click the **sheet icon** to read any notes associated with a Timesheet, or click the **clock icon** to view the details of all related time entries.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSO2&d=%2Fa%2F4z000000Lv2x%2Fnk7e.Xl26AoXaxQ_UEWBI2hAl1r4k.AFvlS7i8m5sRk&asPdf=false)

​

There may be multiple pages of Timesheets to review and approve. You will see a **Next **button in the bottom left corner if your search returns more than one page. Adjust the **No. Of Cards** search parameter to view more or fewer Timesheet groupings on a single page.

To approve or reject multiple timesheets at once:

1. **Check the box** in each row whose approval status you wish to update, or check the box in the header to select all rows in the corresponding group.
2. Optionally, write a comment in the **Approver Comment** column of the desired rows.
3. In the bottom right corner of the page, select a value in the **Approval Status** drop-down menu.
4. Click **Submit**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RfSOH&d=%2Fa%2F4z000000Lv32%2FKGftoMV5aQuQnLuSYAjBqDvcfabcehqvN4xO6g04KFI&asPdf=false)

The Approval Status of all selected Timesheets will be updated accordingly. You can then repeat the process for any row that is still pending approval.

Depending on your search criteria, updated Timesheet rows may disappear from the Mass Approval search results after you update their status. You can always review any updated rows by going back to the search parameters and changing the value under **Approval Status**.

Once they are approved, Timesheets are locked and cannot be further modified unless you have permission to **Modify All **Timesheet records. System Administrators and users with the **Klient Admin** Permission Set Group are typically the only ones who can modify approved Timesheets.

​

# Related Articles

[Log Time Against a Klient Project](https://krowsoftware.my.site.com/customer/s/article/Log-Time-Against-a-Klient-Project)
[Configure a Timesheet Approval Process](https://krowsoftware.my.site.com/customer/s/article/Configure-a-Timesheet-Approval-Process)
