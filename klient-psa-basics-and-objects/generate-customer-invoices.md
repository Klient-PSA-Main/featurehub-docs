---
title: "Generate Customer Invoices"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxGhCAK"
keywords: "bill my customer, create an invoice from a project, invoicing hours worked, how to invoice clients, generate billing, invoice by date range, combine projects on one invoice, billing time and expenses, raise an invoice, invoice generation tab, charge customer for work, create a bill"
---

# Generate Customer Invoices

> Select a Project, Account and date range to create new invoices instantly.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxGhCAK)*

---

##### Table Of Contents

- [Overview](#RQQACAYJ0FS)
- [Prerequisites](#RQQACAPAfZR)

  - [Required Version](#RQQACAVssqM)
  - [User Permissions](#RQQACAfjQp8)
  - [Existing Data](#RQQACA3ZT3K)

- [Generate an Invoice](#RQQACAl0obH)

  - [Invoice Field Mapping](#InvoiceFieldMapping)

- [Understanding the Invoice](#RQQACAJPpSn)

  - [Details](#RQQACA2oNFP)
  - [Taxes & Accounting](#RQQACA8eEPE)
  - [Financial Information](#RQQACADMXQI)
  - [Invoice Formatting](#RQQACAw5Dka)
  - [Invoice Items](#RQQACAT0Vf5)

    - [Invoice Line Items](#RQQACA7crzj)
    - [Invoice Expense Items](#RQQACAkU5rv)
    - [Invoice Fixed-Fee Items](#RQQACAqnq79)
    - [Invoice Additional Items](#RQQACAH1QFl)

  - [Payments](#RQQACAolpLC)

- [Related Articles](#RQQACA87I6z)

---

# Generate Customer Invoices

# Overview

Manually keeping track of your projects’ financials is a tricky endeavor, especially considering all the variables that need to be accounted for. When it is time to invoice your customers, you need to compile hours worked by different resources, add in any one-time charges, and sort through your company expenses... all while making sure nothing is accidentally double-billed!

Thankfully, with Klient, everything you need is already in the system, and the **Generate Invoices** tab is where the magic truly happens. It helps you create detailed invoices effortlessly. When your projects are well-managed on a platform like Klient, generating invoices for your customers is as simple as a few clicks.

Read on to learn more about creating invoices for your customers in Klient.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To generate an Invoice, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient Admin

##
Existing Data

To create an Invoice record, you will need the following data in your Klient system:

- At least one **Klient Project** with related **Klient Tasks**
- At least one **Account** related to a **Klient Project**

#
Generate an Invoice

There are different ways to bill your customers for the services you provide them. For instance, you can:

- Send a full invoice upon completion of the project
- Send partial invoices when specific project milestones are reached
- Send invoices periodically for all the work performed

Klient’s **Generate Invoices** tab can be used for all of these invoicing scenarios, or any combination of them.

To access the **Generate Invoices** tab, search for `Generate Invoices` in the **App Launcher**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdOJI&d=%2Fa%2F4z000000LujW%2FUqfTmJzcgeSpP6bD_.4eHXSZiEkkm2mdQ.lUYR0stUM&asPdf=false)

​

The first step of the Invoice generation process is to locate the records for which you want to create Invoices. The Generate Invoices tab lets you define various search criteria:

- **Search By:** You can either generate separate invoices for individual **Klient Projects**, or group multiple projects of a customer **Account **on a single invoice.
- **Start and End Date:** The date range defined here will determine the time entries, expenses, and Project Billing Lines included in your Invoices. Completed milestone tasks are included whatever their date.
- **Search For:** You have the option to search for specific types of Klient Projects, based on their Billing Type.
- **Approval Status:** Indicate whether you want to include only Approved records in your invoice, or all submitted records.
- **Region:** Optionally restrict the results to Klient Projects belonging to one or more Regions.
- **Practice:** Optionally restrict the results to Klient Projects belonging to one or more Practices.
- **Organization:** Optionally restrict the results to Klient Projects belonging to one or more Organizations, so that each legal entity bills only its own work. Projects with no Organization set are excluded while this filter is in use. Selecting a single Organization also fills in the Organization column on every result row for you. This filter is hidden if your company has only one Organization.

When you click **Search**, the system returns a list of all Klient Projects or Accounts with **invoiceable records** corresponding to your search criteria. Invoiceable records include:

- **Project Billing Lines** that have not been invoiced yet and whose Date falls within the date range
- Completed **Klient Tasks** marked as Milestones with a specified **Milestone Payment** that has not been invoiced yet, whatever their date
- Billable **Timesheet Splits** that have not been invoiced yet
- Billable **Expense Lines** that have not been invoiced yet

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdOJY&d=%2Fa%2F4z000000Lujb%2FuoQ4k5Qne.dXUZLpZC9CfPOW2kPHM3eXzUIzsxOCB_Q&asPdf=false)

> **Note: **Some of the columns illustrated above may not appear in the search results if you selected a specific billing type in the **Search For** drop-down menu.

​

In the **Fixed** column, you can see the total invoiceable amounts coming from Milestone Tasks and Project Billing Lines associated with projects using an applicable Billing Type.

The **Time** column displays the total number of invoiceable hours logged against Time and Expense projects. It also indicates the corresponding billable amount based on the Bill Rate for each included Timesheet Split.

The **Expense** column shows the total amount for all invoiceable Expense Line records related to the project.

The **Organization** column is pre-populated with the organization associated with the Klient Project.

Check the box next to the projects for which you want to create an invoice. If you opt to search by Account, all invoiceable Klient Projects will be grouped under their respective account, and a single Invoice will be created for all listed projects.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdOJd&d=%2Fa%2F4z000000Lujg%2FQ.PqqQqwXIJg2iYW7ICHR3lP2xUQxY5vOlkNz_ZqKMs&asPdf=false)

When you have made your selection, click **Create Invoices**. The process may take a few minutes to complete, depending on the number of selected records.

Once the invoice generation process is completed, you can see a list of newly created invoices. Click on an Invoice Number to view the **Invoice Details** page.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdOJi&d=%2Fa%2F4z000000Lujl%2Fu8QwjoaT.dzvqa2MF2h_X36dOqy1_x3aoO27AlPhc6k&asPdf=false)

> **Note:** After you close the Generate Invoices tab, your new Invoices will remain accessible from **List Views** on the Invoices tab.

## []Invoice Field Mapping

When new Invoice records are created in Klient, the configuration data is taken from the **Account** and **Organization** records related to the Klient Project being invoiced, following a specific hierarchy. The system uses the following rules to populate Invoice fields:

1. If the related **Account** has a corresponding field AND that field is populated, the Invoice field uses that value.
2. If the Invoice field has no corresponding Account field OR if the Account field is blank, the system uses the value from the corresponding **Organization** field.
3. If a field is **blank** on both the related Account and Organization records, then the corresponding Invoice field is left blank.
4. **Checkbox** fields are checked on the Invoice record if either the corresponding Account OR Organization field is checked. In other words, they only remain unchecked on the Invoice record if the corresponding field is unchecked on both the related Account and Organization records.

**Example:**
Roxanne Green has completed a project for the **Acme** Account with her Organization, **Brainstorm Box**. The **Payment Schedule** field is set to **Net 15** for Acme and to **Net 30** for Brainstorm Box. When she generates the Invoice, the Payment Schedule value is **Net 15**, as per the value for the Acme Account.

She also creates an Invoice for another customer, **Plainum**. On this Account record, the **Payment Schedule** field is blank. As a result, the Invoice is generated with the **Net 30** value taken from the **Brainstorm Box** Organization.

# Understanding the Invoice

The **Invoice Details** page presents a lot of information about your invoice. At the top of the page, you will see a timeline indicating the current **Status** of the Invoice:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdOJn&d=%2Fa%2F4z000000Lujq%2F1SVDsaFInBs52zeQtoMLLP97AD.WfRQe2PYRt.yliV0&asPdf=false)

##
Details

The **Details** section presents basic information about the Invoice such as the payment due date, the customer account, and the related Klient Project. You can edit these details as needed while the Invoice’s status is set to **Draft**. You should not edit an Invoice once it has been sent to the customer.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdOJs&d=%2Fa%2F4z000000Lujv%2FgdAiuyhfNd5PHMcuESQPSeFK71HYkVWn1a2QFtApEGM&asPdf=false)

​

- The **Invoice Name** is an auto-incrementing value generated by Klient and cannot be edited.
- The **Balance** field shows the difference between the **Invoice Total** and the **Paid** amount. It cannot be edited.
- The **Invoice subtotal** represents the sum of all Invoice Items amounts. The **Invoice Total** is the subtotal, plus any applicable taxes.
- The **Due Date** is automatically calculated based on the **Invoice Date** and the selected **Payment Schedule**.

  - The default value of the Payment Schedule field is taken from the related **Organization**.

- The **Start Date** and **End Date** fields correspond to the dates you entered when selecting records in the **Generate Invoices** tab. They indicate the period covered by the records included in the Invoice.

  - Changing the date range of an invoice does not update the list of time entries, expenses, and fixed fee items included in the Invoice. If items are missing from an invoice, correct the source records, delete the invoice, and generate a new one.

##
Taxes & Accounting

The **Tax percentage** is used to calculate the Tax Amount based on the Invoice Subtotal. Upon invoice creation, the information found in the **Taxes** section is taken from the related Organization record. It can be edited as needed.

The **Accounting** section is only used if you are syncing your Klient invoice with an external accounting system such as Intacct, Quickbooks, Xero or AccountingSeed.

## Financial Information

Here, you will find the total amounts for each type of **Invoice item**. Go to the [Invoice Items](#InvoiceItems) section of this article for more details about each type.

## Invoice Formatting

The settings in this section are used when creating an **Invoice PDF** that you can send to your customer. The default information is taken from the related Organization record and can be edited as needed.

## [Invoice Items]

When you create an Invoice record, every invoiceable element related to the selected Klient Project or Account within the specified date range generates a separate **Invoice Item** linked to that Invoice. There are four different types of Invoice Items:

### Invoice Line Items

An Invoice Line Item is created for each invoiceable Timesheet Split record logged against the Klient Project by any Project Resource within the specified date range.

When an Invoice Line Item is created, the related Timesheet Split record is automatically marked as **Invoiced**.

### Invoice Expense Items

When an Invoice is generated, Klient looks through all Expense reports related to the Klient Project within the specified date range and creates an Invoice Expense Item for every invoiceable Expense Line.

### Invoice Fixed-Fee Items

A distinct Invoice Fixed-Fee Item is created for each **Project Billing Line** within the Invoice’s defined parameters. A Project Billing Line represents a fixed fee related to a Klient Project, as defined by a Project Billing record.

Invoice Fixed-Fee Items are also created for each completed **Milestone Klient Task** related to the Klient Project that has not been invoiced yet, whatever its completion date, for the amount indicated in the **Milestone Payment** field.

### Invoice Additional Items

Invoice Additional Items represent any miscellaneous charges that are not related to labor, expenses or standard project fees. They are never automatically created by the Generate Invoices process. You must create them manually as needed:

1. Click the **New** button in the Invoice Additional Items section header.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdOJx&d=%2Fa%2F4z000000Luk0%2FLyXazdVL352wyE0effB9uY_UHv8vTgeIER.jBkcbRl0&asPdf=false)

1. On the **New Invoice Additional Item** form, specify the **Date** on which the charge was incurred.
2. Optionally, add a **Description** of the item. Keep in mind that this description will be visible on your customer’s invoice.
3. Enter the billed amount in the **Amount** field.
4. Click **Save**.

Back on the Invoice Details page, you will notice that the **Invoice Total** has been updated to include your newly created Invoice Additional Item.

When you write off an item from the **Invoice Workspace**, the system automatically creates a corresponding Invoice Additional Item of the negative amount to offset the original line item. Read [Edit Invoices in the Invoice Workspace](https://krowsoftware.my.site.com/customer/s/article/Edit-Invoices-in-the-Invoice-Workspace) to learn more.

​

## Payments

When you receive a payment from your customer, you can enter it into the system by creating a new Payment record related to the corresponding Invoice. The Invoice’s **Balance** and **Paid** fields automatically update to reflect the payment amount.

Payment records can also be generated automatically when you import data from an external accounting platform through Klient’s integrations.

To learn more about payments, read our [Capture an Invoice Payment](https://krowsoftware.my.site.com/customer/s/article/Capture-an-Invoice-Payment) help article.

# Related Articles

[Invoice - Object](https://krowsoftware.my.site.com/customer/s/article/Invoice-Object)
[Organization - Object](https://krowsoftware.my.site.com/customer/s/article/Klient-Setup-Object-Organization)
[Send an Invoice PDF to Your Customer](https://krowsoftware.my.site.com/customer/s/article/Send-an-Invoice-PDF-to-Your-Customer)
