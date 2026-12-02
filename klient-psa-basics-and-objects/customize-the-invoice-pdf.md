---
title: "Customize the Invoice PDF"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxIJCA0"
keywords: "add company logo to invoice, brand my invoices, change invoice template, invoice layout settings, show payment details on invoice, edit invoice header, invoice formatting configuration, white label invoice, put logo on pdf, invoice design, choose which fields appear on invoice, invoice pdf branding"
---

# Customize the Invoice PDF

> Configure the format of the Invoice PDF you send your customers and tailor it to your organization's branding.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxIJCA0)*

---

##### Table Of Contents

- [Overview](#PRIACAzR6xy)
- [Prerequisites](#PRIACAVr98m)

  - [Required Version](#PRIACAEoERO)
  - [User Permissions](#PRIACABZaYa)
  - [Existing Data](#PRIACAk5MBG)

- [Custom Settings](#PRIACAvWxb8)

  - [Add Fields to the Invoice and Organization Page Layouts](#PRIACAkuWwy)
  - [Add a Value to the Summarize Picklist](#PRIACAUS7jd)
  - [Edit the PDF Header Fields](#PRIACAbvxmR)
  - [Configure Custom Settings](#PRIACA1EVq7)

- [Invoice Formatting Settings](#PRIACAQD8sl)

  - [Add Your Organization Logo](#PRIACA91keK)
  - [Customize the Invoice Formatting](#PRIACAbYqsb)

- [Related Articles](#PRIACADMNn6)

---

# Customize the Invoice PDF

# Overview

The **Invoice PDF** is a shareable document that you can generate from an Invoice record. You can customize it in a number of ways such as adding your own logo for branding, selecting which fields to display, and specifying payment details for individual invoices.

When properly set up, the Invoice PDF can be generated in a matter of seconds, thus streamlining your invoicing process, minimizing delays, and maximizing cash flow.

Read on to learn more about how you can tailor the Invoice PDF to your organization’s needs.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To edit the organization’s **custom settings**, users must have the following profile:

- System Administrator

To edit the **invoice formatting fields**, users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient Admin

##
Existing Data

In order to customize an Invoice PDF, you will need the following data in your Klient system:

- At least one **Organization** record, if you wish to customize the default settings for all Invoices from that organization.
- At least one **Invoice** record, if you wish to customize settings for one specific record only.

#
Custom Settings and Field Sets

> **Note:** Depending on the Klient version you are currently using and the one you originally installed, some of the settings described below may already be configured or enabled in your environment.

To make sure that Invoice PDF runs smoothly for your organization, a System Administrator must configure the elements defined below.

## Add Fields to the Invoice and Organization Page Layouts

If you originally installed Klient version 39.1 or earlier, the **Payment Information** field might need to be added to the **Organization** and **Invoice** page layouts. To add them, follow the instructions detailed in [Add an Element to a Page Layout](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout), using the data from the table below:

| **Object Name** | **Element Type** | **Element Name** | **Position in Page Layout** |
| --- | --- | --- | --- |
| Invoice | Field | Payment Information | Invoice Formatting |
| Organization | Field | Payment Information | Invoice Config |

##
Add a Value to the Summarize Picklist

If you originally installed Klient version 39.1 or earlier, you might need to add a value to the **Summarize** picklist field of the **Organization** and **Invoice** page layouts. Follow the instructions detailed in [Update the Picklist Values of a Field](https://krowsoftware.my.site.com/customer/s/article/Update-the-Picklist-Values-of-a-Field), using the data from the table below:

| **Object Name** | **Field Name** | **Picklist Value to Add** |
| --- | --- | --- |
| Invoice | Summarize | Summarize by Project |
| Organization | Summarize | Summarize by Project |

##
Edit the PDF Header Fields

The PDF header appears on the cover of your Invoice, just below your organization’s logo and address:

!

​

You can add, remove or reorder fields in the header by editing the **Invoice Fieldset** (Krow__Invoice_Fieldset) of the Invoice object. Follow the instructions detailed in [Edit a Klient Object Field Set](https://klient.quip.com/3UswAwmgaRXW).

By default, the field set is empty, but the **Invoice Date**, **Due Date** and **Payment Schedule** fields always display because they are hard-coded into the Invoice header. Other fields, namely **Project**, **Invoice Number** and **Notes**, are not available to add to the field set, but they appear in other areas of the Invoice.

##
Configure Custom Settings

There are a few Invoice-related **custom settings** that affect the appearance of Invoice PDFs in your environment. To configure them, navigate to **Setup > Custom Settings > Klient Invoice > Manage > Edit**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdkLL&d=%2Fa%2F4z000000LumG%2F.hih2haTneU1HWB_MKRvMzLqgGUVXphkYiKTTch57NA&asPdf=false)

First, make sure that the box next to **Organization Logo By File** is checked. This will allow you to upload logo images as a file rather than an attachment so that they display properly on your invoice.

Next, you can adjust the value in the **Font Size** field to increase or decrease the size of the text on the Invoice PDF.

The **Invoice Number** and **Invoice Prefix** settings are used to define invoice numbers:

- The **Invoice Number** indicates the invoice serial number for your environment. The next invoice you generate in Klient will use this number + 1. The setting auto-increments each time you create an Invoice record, but you can adjust it manually as needed.
- Under **Invoice Prefix**, you can add any text value that will be appended to the beginning of the Invoice Number.

> **Known Issue:** In **Klient v48.10**, you cannot add a dash to the end of the Invoice Prefix. This issue has been fixed in **Klient v48.10.3**.

Klient concatenates those two values in the **Invoice Number** field of Invoice records generated through the system. This field is then used to display the Invoice ID in the top right corner of the PDF:

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH3&feoid=00N1P00000A2Spm&refid=0EMN3000003990n)

Don’t forget to click **Save** when you are done editing custom settings.

# Invoice Formatting Settings

There are three places in Klient where you can define Invoice Formatting settings: on **Account records**, **Organization records** and **Invoice records**.

The **Account-level** and **Organization-level** settings define the default format. When you create a new Invoice, the system copies the Invoice Formatting settings from the related Account and Organization into the Invoice record. You can then edit the **Invoice-level settings** to make changes that will only apply to this specific Invoice.

> **Note:** Editing the Account-level or Organization-level settings will not affect existing Invoice records. Only newly-created Invoices will use the updated settings.

When available, **Account-level settings** take precedence over the Organization defaults. More specifically, the following Invoice fields are populated with values from the related Account record:

- Display Timesheet Notes
- Formatting
- Include Rate
- Language
- Payment Schedule
- Summarize

If an Account field is blank, then **Organization-level settings** are used. Other fields that are not available at the account level are also populated on the Invoice with values from the Organization.

> **Note:Checkbox** fields are checked on the Invoice record if either the corresponding Account **OR** Organization field is checked. In other words, they only remain unchecked on the Invoice record if the corresponding field is unchecked on both the related Account and Organization records.

##
Add Your Organization Logo

To support your brand image, you can add a **logo** to your organization’s Invoice PDFs. You can add a distinct logo image for each Organization in your environment. Here are the recommended image specifications:

- JPEG, GIF or PNG format
- Transparent or white background
- Maximum width: 250px
- Square image recommended (rectangle images may appear distorted)

To add the logo file, navigate to the desired **Organization **record and click **Upload logo** in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdkLQ&d=%2Fa%2F4z000000LumL%2F5eu.ECULzVKLVJ7jEqykU8DssOM3afd8JQoPPMLC0T4&asPdf=false)

On the logo upload screen, click **Select file** to browse for the desired file on your device. Give a name to your file, then click **Save**.

The logo image will display on the Organization Details page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdkLV&d=%2Fa%2F4z000000LumQ%2F73xOadaj7at_WUQOdul8I9VL70H.OPYZT8vyN7w2r2k&asPdf=false)

> **Note:** You cannot edit the logo at the Invoice level.

You can only add **one logo image** per Organization record. Adding a new image from the **Upload Logo** tool will overwrite the existing image file.

##
Customize the Invoice Formatting

The settings in the **Invoice Formatting** section of the Organization and Invoice page control the content, format and layout of the Invoice PDF.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdkLa&d=%2Fa%2F4z000000LumV%2FBxn1EjDE8AwS4DnS4QLE3IHh7gad3.H3TlzX6MjcR.0&asPdf=false)

​

- **Show All Hours:** If checked, Invoice Line Items that are un-included from the Invoice Total will still appear in the hours breakdown.
- **Display Amount Column:** Determines whether the subtotal amount (before tax) of each line item is displayed or hidden.
- **Display Tax Column:** Determines whether the tax amount for each line item is displayed or hidden.
- **Include Rate: **Determines whether the Bill Rate of each Project Resource is displayed or hidden.
- **Display Timesheet Notes:** Determines whether notes entered by resources when they log hours for related Invoice Line Items are displayed or hidden.
- **Include Expense Receipts:** Determines whether expense receipts related to Invoice Expense Items are added to the Invoice PDF.

  - The Invoice PDF only supports image files (JPG, PNG or GIF). Expense receipt files in a PDF format cannot be included on an Invoice PDF.

- **Include Notes:** Determines whether the content of the Notes, Service Notes and Expense Notes fields on the Invoice record are displayed or hidden.
- **Summarize:** Defines how the invoice lines are grouped in the Summary section at the top of the Invoice PDF.

  - **Totals Only** hides the Summary section from the Invoice PDF.
  - **Summarize by Person** shows the total hours and amount for each Project Resource.
  - **Summarize by Project** shows the total hours and amount for each Klient Project.
  - **Summarize by Role** shows the total hours and amount for each Role.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdkLf&d=%2Fa%2F4z000000Luma%2Fnu_K3WwYPnpP1wvPg55YkmS3Kleac8C8YDqPha_1PoQ&asPdf=false)

​

- **Formatting:** Defines how the Invoice Line Items are grouped in the **Statement of Services** section of the Invoice PDF. If you leave this field blank, the Statement of Services section does not appear in your Invoice.

  - **Group by Person, then Task:** For each Project Resource, shows a list of all invoiced Timesheet Splits sorted by date.
  - **Group by Task:** Shows a list of all Klient Tasks with the total invoiced hours.
  - **Group by Task with Subtotal:** For each Klient Task, shows a breakdown of invoiced Timesheet Splits sorted by date.
  - **Group by Role, then Task:** For each Role, shows a list of all invoiced Timesheet Splits sorted by date.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdkLk&d=%2Fa%2F4z000000Lumf%2Fte7Vhxvd9vP.MmOfudaV4HSA_bp.qfKxQxC0a0.Vu2I&asPdf=false)

​

- **Expense Receipts Image View:** Defines whether receipt images for Invoice Expense Lines are shown in full size (**Default**) or as **Thumbnails**.

  - This setting will only impact the PDF’s appearance if **Include Expense Receipts** is checked.

- **Date Format:** Defines the format for all dates in the PDF.
- **Language:** Defines the display language of the Invoice PDF. Available options are English, French, German Hindi, Spanish and Dutch.

  - Before you can generate Invoice PDFs in another language, a system administrator must configure translations for that language in your environment. Read [How to Use the Multi-Lingual PDF Invoice](https://krowsoftware.my.site.com/customer/s/article/How-to-Use-the-Multi-Lingual-PDF-Invoice) to learn more.

- **Notes:** The notes entered in this field will display in the Invoice PDF header.
- **Service Notes:** The notes entered in this field will display on the **Service Hours** row in the main section of the Invoice PDF.
- **Expense Notes:** The notes entered in this field will display on the **Expenses** row in the main section of the Invoice PDF.
- **Payment Information:** You can give your customer additional information about payment procedures and available options. This text will appear on the first page of your Invoice.
- **Footer:** The text entered here will display at the bottom of every page of the Invoice PDF.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdkLp&d=%2Fa%2F4z000000Lumk%2F2IMu9bNVtn2Czwy1o_goMvHgJUY_2pC0bErwbf9mj6k&asPdf=false)

​

# Related Articles

[Generate Customer Invoices](https://krowsoftware.my.site.com/customer/s/article/Generate-Customer-Invoices)
[Send an Invoice PDF to Your Customer](https://krowsoftware.my.site.com/customer/s/article/Send-an-Invoice-PDF-to-Your-Customer)

​
