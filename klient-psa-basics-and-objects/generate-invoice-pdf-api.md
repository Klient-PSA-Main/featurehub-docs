---
title: "Generate Invoice PDF API"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLECCA4"
keywords: "automate invoice pdf generation, apex action invoice pdf, create invoice pdf in flow, invoice pdf api, bulk generate invoice pdfs programmatically, invocable action invoice, generateinvoicepdfapi parameters, flow to make invoice pdf, invoice pdf automation, batch invoice pdf, api generate pdf invoice"
---

# Generate Invoice PDF API

> Find out all the details and parameters of the GenerateInvoicePDFAPI Apex Action.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLECCA4)*

---

##### Table Of Contents

- [Required Version](#SecACAL1Hj9)
- [Description](#SecACAOut6P)
- [User Permissions](#SecACAeVpjI)
- [Parameters](#SecACAnIDiS)
- [Return Parameters](#SecACAHY2mF)
- [Errors](#SecACAr1qKF)

---

# Generate Invoice PDF API

## Required Version

This feature is available as of **Klient version 47.0.1**.

>

**Note:** Starting in **Klient version 49**, the API uses the new invoice template made generally available in **Klient version 48.8**.

## Description

The **GenerateInvoicePDFAPI** invocable Apex Action allows you to automatically create one or several **Invoice PDFs** for Invoice records.

The Invoice PDFs created as a result of this process are stored in the **Files** related list of the corresponding Invoice records.

If only **one value** is sent in the Invoice Id collection variable, the Apex Action returns the ID of the newly created file.

If the collection contains **multiple Ids**, the Apex Action runs asynchronously and its results are sent by email once the batched process is completed. The confirmation email is sent to the address specified in the parameters, indicating the ID of all newly created files as well as any errors that occurred in the process.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OhPCh&d=%2Fa%2F4z000000Uudp%2F6ejrluaIQdXH35ktMKFibH6nbZZpcy3g_uxQDV0Sme0&asPdf=false)

​

## User Permissions

To run this API, Users must be added to one of the following Permission Sets:

- Klient Billing And Invoicing Admin
- Klient Billing And Invoicing User

##
Parameters

| **API Name** | **Parameter** | **Data Type** | **Value Format** | **Required** |
| --- | --- | --- | --- | --- |
| invoiceIds | Invoice Id | Text Collection | Variable | Yes |
| email | Processing Confirmation Email | Text | Email address (single) | No |

##
Return Parameters

- If multiple Invoice PDFs are generated, the results are sent by email and there are no return parameters.
- If only one Invoice PDF is created, the process will return the parameter below.

| **Parameter** | **Data Type** | **Description** |
| --- | --- | --- |
| File Id | Text | The ID of the newly created Invoice PDF. |

##
Errors

| **Error Message** | **Error Field** | **Description** |
| --- | --- | --- |
| Invalid Invoice Id | Invoice Id | The Invoice ID is invalid. Please review your input. |
| Missing Permission | ​ | You do not have the required permissions to perform this action. Please contact your System Administrator. |
