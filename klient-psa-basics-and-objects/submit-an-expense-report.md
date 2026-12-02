---
title: "Submit an Expense Report"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLBICA4"
keywords: "create an expense report, log expenses in klient, add expense lines, submit expenses for approval, reimbursable expenses, travel expense report, file project expenses, billable expense entry, expense report date"
---

# Submit an Expense Report

> Send your work expenses for approval and reimbursement, and effortlessly include them in the project’s financials.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLBICA4)*

---

##### Table Of Contents

- [Overview](#NWFACALCZdC)
- [Prerequisites](#NWFACAhILLt)

  - [Required Version](#NWFACAqgN1d)
  - [User Permissions](#NWFACAT7Rgx)
  - [Existing Data](#NWFACABJj73)

- [Create an Expense Report](#NWFACAG3E0f)

  - [Navigation](#NWFACAEWBB1)
  - [Create an Expense Report](#NWFACAW7tMU)
  - [Add Expense Lines](#NWFACA7dmjG)
  - [Submit the Expense Report](#NWFACAOJQdy)

- [Related Articles](#NWFACAd8pxj)

---

# Submit an Expense Report

# Overview

In addition to worked hours, some projects may incur additional costs in the form of **Expenses**. These expenses can include a variety of things such as materials purchased to realize a project, travel and lodging costs for a business trip, and even employee perks such as a company-issued phone.

Expenses can be billable, meaning that they are added to the invoices you generate for your customers, or non-billable when they count towards the cost of a project but aren’t charged to your customer.

In Klient, expenses are logged in Expense reports. A single expense report can contain multiple line items covering the various expenses incurred by a Project Resource.

For example, if Roxanne Green travels to a 2-day industry conference, she would create one expense report and add separate Expense Lines within that report for her conference ticket, transportation, hotel room, meals, and so on. The report would then be submitted to her manager, who can approve the expenses and determine whether they can be reimbursed, and to what extent.

Read on to learn how to create an expense report from your Klient environment.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To create an Expense report, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient Admin

##
Existing Data

In order to create an expense report, you will need access to the following data in your Klient system:

- At least one **Klient Project **record
- At least one **Expense Type** record

#
Create an Expense Report

## Navigation

You can create new expense reports from the **Expenses** tab. Simply type `Expenses` in the App Launcher:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogy2v&d=%2Fa%2F4z000000Uuav%2FW.FpK7cbEOKwYY.FYn8xjVceMSEjrvruc4VmzXjI01k&asPdf=false)

​

Then, on the Expense list view, click **New** in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogy30&d=%2Fa%2F4z000000Uub0%2FnqV.2xY7T8TYr3JtsaExdTvDzAopRUcq0.N0.oDZ_1E&asPdf=false)

## Create an Expense Report

On the **New Expense** form, the only mandatory field is the **Expense Report Date**, which represents the date at which the report was created, and defaults to the current date.

If the expense is related to a Klient Project, indicate it in the **Project** field:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogy3D&d=%2Fa%2F4z000000Uub5%2FzVSkoX3S6CWlnG0hSZdE_RLxov4uKGW1DXhZa1upzTI&asPdf=false)

​

Click **Save**, and you will be taken to the details page of the Expense record you just created:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogy3I&d=%2Fa%2F4z000000UubA%2FqAYkkZXoyS3WTJcFI6opGYeEYzYqiqnNGc59jfS0wfo&asPdf=false)

At this point, there is very little information on that page. In the header, you can see the related **Project Resource**, which is set by default to the one associated with the user who created the Expense report. The **Expense Total** is currently $0.00 because you have not yet added any expenses to the report.

## Add Expense Lines

You can add individual items to your expense report in the form of **Expense Lines**. Simply fill out the fields of the **Add Expense Line** component to create them:
![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogy3c&d=%2Fa%2F4z000000UubF%2F6GnU_lMgIaAanF.JHv3yBJTEQSq8naD9aITLTZYQjbg&asPdf=false)

- **Expense Date:** The date on which the expense was incurred. Note that this might be different from the Expense report date. The default value is today’s date.
- **Expense Type:** The values available here are defined by your organization as part of the [Onboarding Wizard](https://klient.force.com/customer/s/article/Onboarding-Wizard).

  - If you select a **Mileage** Expense Type, you will be prompted to enter a distance which will be used to calculate the Expense Amount, based on the rate defined by your organization.

- **Expense Amount:** The amount paid for this Expense.

  - If your organization uses multiple currencies, you might need to specify the currency in which the item was paid as well as a conversion rate for the foreign amount.

- **Billable:** Check this box if the Expense Line is billable to the customer associated with the project.

  - Upon generation of the customer invoice, an Invoice Expense Item is created for each approved billable Expense Line, and these Expense Lines are automatically marked as **Invoiced**.

- **Reimbursable:** Check this box if the Expense Line should be reimbursed to the related Project Resource.
- **Project:** Every Expense Line associated with a project-specific Expense report is automatically associated with the same project. In this case, the Project field will be auto-populated and cannot be edited.

Depending on the selected Expense Type, you may need to upload a receipt in order to save the Expense Line:

1. Click **Attach Expense**.
2. In the popup window, go to the **Upload New File** tab.
3. Browse your device for the receipt file, then click **Save Files**.
4. Click **Close**.

> **Note:** If you are submitting several Expense Lines that appear on the same receipt, you can upload the file only once and select it from the **Select File** tab for subsequent Expense Lines.

​

When you have entered all relevant information, click **Save**. Repeat this process to add as many Expense Lines as you need to the report. Once created, Expense Lines will appear on the report in a related list:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogxwi&d=%2Fa%2F4z000000UubK%2FvrK_QkC5GGs_uvyBYx9EUsHaLxPsanTjM_qrd01rHgg&asPdf=false)

To edit an Expense Line, click on its name, then on the **Edit **button. Make any required change on the Expense Line details page and click **Save**.

As you add Expense Lines, the amounts in the **Details** section of the report update accordingly:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogy3h&d=%2Fa%2F4z000000UubP%2FcuKTFREiXugSgUVGt6zAJWVMoksSyHq8zPy_VR32gao&asPdf=false)

​

## Submit the Expense Report

> **Note:** Before submitting your expense report, make sure to **review it** thoroughly. Once a report is submitted, you can no longer edit it or add Expense Lines to it.

​

When you are ready, click the **Submit for Approval** button in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogy3m&d=%2Fa%2F4z000000UubU%2FvzBldAvj0GtYNAlMyEbKYnn6C8jiEHcutVLO8NkXZ.0&asPdf=false)

The expense report will be sent to the appropriate resource, as per the approval process defined by your organization. You can see the Approval Status of your Expense reports from **Expenses **list view.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogy3r&d=%2Fa%2F4z000000UubZ%2Fl2WUy.hPocCN8PKe16FMLa.ZESNqzA5louta0f8q93A&asPdf=false)

# Related Articles

[Expense - Object](https://krowsoftware.my.site.com/customer/s/article/Expense-Object)
[Configure an Expense Approval Process](https://krowsoftware.my.site.com/customer/s/article/Configure-an-Expense-Approval-Process) ​​​​​​​
