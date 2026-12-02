---
title: "Generate Invoice API"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LK2oCAG"
keywords: "automate invoice creation with flow, invocable action for invoices, create invoices programmatically, apex action generate invoice, flow invoice automation, batch invoice generation, invoice api parameters, generate invoices by project or account, custom invoicing automation"
---

# Generate Invoice API

> Find out all the details and parameters of the GenerateInvoiceAPI Apex Action.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LK2oCAG)*

---

##### Table Of Contents

- [Description](#NEFACAIAxY8)
- [User Permissions](#NEFACA3aXAA)
- [Parameters](#NEFACArpIuk)

  - [Good to Know](#NEFACA3yopY)

- [Return Parameters](#NEFACA6hcct)
- [Errors](#NEFACAszjLh)

---

# GenerateInvoiceAPI

## Required Version

This feature is available as of Klient version 46.0.1.

##
Description

The **GenerateInvoiceAPI** invocable Apex Action allows you to build custom automation to generate one or several **Invoice** records.

- If only one value is sent in the Account Id or Project Id collection variable, the Apex Action returns the ID of the newly created Invoice record.
- If the collection variable contains multiple Ids, the Apex Action runs asynchronously and its results are sent by email once the batched process is completed.

![image (2).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMLn&feoid=00N1P00000A2Spm&refid=0EM4z000005Rq2U)

> **Note:** You must enable the **Include** toggle for all fields, otherwise the flow will not run properly.

## User Permissions

To run this API, Users must be added to one of the following Permission Sets:

- Klient Billing And Invoicing Admin
- Klient Billing And Invoicing User

##
Parameters

| **API Name** | **Parameter** | **Data Type** | **Value Format** | **Required** |
| --- | --- | --- | --- | --- |
| accountIds | Account Id | Text Collection | Variable | No |
| approvalStatus | Approval Status<br> (timesheets and expenses) | Text | Approved<br> Not Approved | Yes |
| email | Processing Confirmation Email | Text | Email address | No |
| endDate | End Date | Date | MM/DD/YYYY | Yes |
| invoicesGroupedBy | Invoices Grouped By | Text | Project<br> Account | Yes |
| orgId | Organization Id | Text | Salesforce record ID | Yes |
| projectIds | Project Id | Text Collection | Variable | No |
| startDate | Start Date | Date | MM/DD/YYYY | Yes |

###
Good to Know

- If no **Project IDs** or **Account IDs** are specified, all available Invoices for the specified date range will be created.
- You can enter **either** one or several Project IDs, or one or several Account IDs, but not both at the same time.
- The **Approval Status **parameter is used to filter Timesheet Splits and Expense Lines to include on the generated invoice(s).
- The confirmation email **will not be sent** if no invoices are generated as a result of the process.
- If multiple Ids are provided, but no **Processing Confirmation Email** is entered, the email will be sent to the user who launched the process.
- If the **Invoices Grouped By** value is invalid, Invoices will be grouped by **Project**.

##
Return Parameters

- If multiple Invoices are generated, the results are sent by email and there are no return parameters.
- If only one Invoice is created, the process will return the parameters below.

| **Parameter** | **Data Type** | **Description** |
| --- | --- | --- |
| Invoice Id | Text | The ID of the newly created Invoice record. |
| Error Message | Text | A description of any error that occurred in the process. |

##
Errors

| **Error Message** | **Error Field** | **Description** |
| --- | --- | --- |
| Approval Status: Invalid String | Approval Status | The Approval Status is invalid. Please make sure your input matches one of the values defined in the Parameters grid, under Value Format. |
| No Invoiceable record found | Any | There are no invoiceable records for the specified parameters. Please review your input. |
| Organization Id: Invalid Id | Organization Id | The Organization ID is invalid. Please review your input. |
| Project Id: Invalid Id | Project Id | The Project ID is invalid. Please review your input. |
| Cannot enter Project Ids and Account Ids | Project Id, Account Id | You cannot generate invoices for both Project Ids and Account Ids at the same time. Please enter only one type of value. |
| Cannot enter Account Ids and group by Project | Invoices Grouped By, Account Id | You cannot specify Account Ids if the Invoices are grouped by Project. Please specify Project Ids. |
| Cannot enter Project Ids and group by Account | Invoices Grouped By, Project Id | You cannot specify Project Ids if the Invoices are grouped by Account. Please specify Account Ids. |
| Week End Date: Invalid Date | End Date | The Start Date is invalid. Please check the date format. |
| Week Start Date: Invalid Date | Start Date | The Start Date is invalid. Please check the date format. |
