---
title: "How to Use the Multi-Lingual PDF Invoice"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkGlCAK"
keywords: "invoice pdf in other languages, translate invoice, multilingual invoice, invoice in french german spanish dutch, translation workbench invoice, custom labels invoice, organization default language, invoice language field, localized invoice pdf, foreign language invoice"
---

# How to Use the Multi-Lingual PDF Invoice

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkGlCAK)*

---

##### Table Of Contents

- [Overview](#TLfACAUi3fK)
- [Prerequisites](#TLfACAOPzZ3)

  - [Required Version ](#TLfACAUCSgj)
  - [User Permissions ](#TLfACAOjQgG)
  - [Existing Data ](#TLfACAtrIo9)

- [How to Configure](#TLfACAPrKeF)

  - [Objects, Page Layouts, Buttons, & Fields](#TLfACAwjWUi)

    - [Organization](#TLfACAkIDeF)
    - [Invoice](#TLfACAm0OIF)

  - [Settings](#TLfACAArfpz)

    - [Translation Language Settings](#TLfACAQD1S2)
    - [Custom Labels](#TLfACAZnlzk)
    - [Translation Workbench](#TLfACAncV04)

  - [How to Use](#TLfACAglRJv)

    - [Organization](#TLfACApqSc5)
    - [Invoice](#TLfACAM9pwP)

---

# How to Use the Multi-Lingual PDF Invoice

# Overview

Klient is now supporting Invoice PDF in the following languages

    -

      - English
      - French
      - German
      - Hindi
      - Spanish
      - Dutch

​

# Prerequisites

## **Required Version**

This feature is available as of Klient 43.0.1

​

## **User Permissions**

To use the Multi-Lingual Invoice PDF, the user needs the following Permission Sets added to their User Record:

    - Klient Admin (or whatever custom permission set you have that grants access to Invoices)

## **Existing Data**

Using the the Multi-Lingual Invoice PDF requires the following data to be in your Klient system:

    - **Organization Record** - An Organization must be created
    - **Invoice Record **- An invoice record that was created from Klient

​

# How to Configure

## Objects, Page Layouts, Buttons, & Fields

### Organization

The below field needs to be added to your active Organization page layout

    - Default Language

### Invoice

The below field needs to be added to your active Invoice page layout

    - Language

## Settings

### Translation Language Settings

You must enable the languages you wish to use under Translation Language Settings. Use the below link to enable this setting on the Salesforce platform.

​

[https://help.salesforce.com/s/articleView?id=sf.customize_wbench.htm&type=5](https://help.salesforce.com/s/articleView?id=sf.customize_wbench.htm&type=5)

​

Once you enable the languages, you can assign Translator rights to users. This grants specific users the ability to translate fields in a specific language. See below Salesforce article on assigning translators to specific languages.

​

[https://help.salesforce.com/s/articleView?id=sf.adding_and_editing_translated_languages.htm&type=5](https://help.salesforce.com/s/articleView?id=sf.adding_and_editing_translated_languages.htm&type=5)

​

** Note that your System Administrator must grant you access to update Translations

### Custom Labels

Once you have languages assigned to translators, the final step is to translate the fields on the invoice. This is completed through Custom Labels from the setup screen. Please see the below article on how to translate labels.

​

[https://help.salesforce.com/s/articleView?id=sf.cl_translate_edit.htm&type=5](https://help.salesforce.com/s/articleView?id=sf.cl_translate_edit.htm&type=5)

​

For reference purposes, below is a list of default fields displayed on the invoice PDF that you will need to translate:

    - Project: Invoice_Project
    - Payment Schedule: Invoice_Field_Payment_Schedule
    - Invoice Date: Invoice_Field_Invoice_Date
    - Invoice Number: Invoice_Field_Invoice_Serial_Number
    - Due Date: Invoice_Field_Due_Date
    - Start Date:
    - End Date:
    - Task: Invoice_Task
    - Notes: Invoice_Notes
    - Invoice To: Invoice_Invoice_To
    - Description: Invoice_Description
    - Qty: Invoice_Quantity
    - Amount: Invoice_Amount
    - Tax: Invoice_Tax
    - Tax Amount:
    - Total: Invoice_Total
    - Sub Total: Invoice_Subtotal
    - Total Due: Invoice_Total_Due

### Translation Workbench

** Optional Configuration

​

If you have any custom fields on your invoice that have picklist values, you have the ability to translate those values.

​

    - Navigate to the setup window
    - Under the Quick Find, type and then click on Translate

![2022-04-15_12-10-53.png](https://krowsoftware.my.salesforce.com/sfc/servlet.shepherd/document/download/0694z00000GBL2mAAH?operationContext=S1)

​

    - Choose your language you are translating
    - Choose Picklist under Setup Component
    - Choose Invoice for Object

      - Picklist fields will appear below

    - Click on the plus (+) to the left of the field you want to translate
    - Double click in the Picklist Value Label Translation and type in your translation value

![ga.png](https://krowsoftware.my.salesforce.com/sfc/servlet.shepherd/document/download/0694z00000GBKzUAAX?operationContext=S1)

​

    -  Click Save

​

# How to Use

## Organization

    - Navigate to the Organization Object
    - Open up an Organization
    - Double Click on the Default Language field where you can edit the value
    - Choose the Language you wish to have displayed on your Invoices
    - Click Save

## Invoice

    - Navigate to the Invoice Object
    - Open an Invoice
    - Double check the Language field to ensure it’s in the desired Language

      - The Default Language set on the Organization should be reflected in this field automatically

    - Click the Generate/Preview button to view your translated PDF invoice
