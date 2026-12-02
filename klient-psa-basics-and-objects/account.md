---
title: "Account"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXp7KAG"
keywords: "customer, client, company, customer account, client account, account custom fields, klient fields on account, customer record, account billing defaults, crm account"
---

# Account

> Account is a standard Salesforce object. Klient PSA adds custom fields to support project delivery, billing, and resource management. This reference documents the Klient (Krow__) customizations on Account.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXp7KAG)*

---

##### Table Of Contents

- [Description](#description)
- [Data Model](#data-model)
- [Field Dictionary (Klient Customizations)](#fields)
- [How Calculated Fields Work](#calc)
- [Buttons & Components](#buttons)
- [Related Articles](#related-articles)

# Account

Account is a standard Salesforce object. Klient PSA adds fields to it for invoicing and billing (invoice formatting, payment schedule, invoice language, rates on invoices), timesheet notes, customer surveys, and syncing with accounting and CRM systems (QuickBooks, Intacct, HubSpot, Pipedrive, Zendesk Sell). This reference documents the Klient (Krow__) customizations on Account.

---

# Data Model

Klient objects that link to Account. All links are lookups: if the Account is deleted, the link on the related record is cleared.

| **Related Object** | **API Name** |
| --- | --- |
| Service Contract (two links: Account and Billing Account) | `Krow__Contract__c` |
| Expense Line | `Krow__Expense_Line__c` |
| Invoice | `Krow__Invoice__c` |
| Organization | `Krow__Organization__c` |
| Payment | `Krow__Payment__c` |
| Prepayment | `Krow__Prepayment__c` |
| Klient Project | `Krow__Project__c` |
| Proposal | `Krow__Proposal__c` |
| Revenue Recognition Detail | `Krow__Revenue_Recognition_Detail__c` |
| Klient Survey Schedule Dates | `Krow__Scheduled_Klient_Survey__c` |
| Klient Survey Configuration | `Krow__Survey_Configuration__c` |
| Klient Survey Response | `Krow__Survey_Response__c` |
| Klient Task | `Krow__Task__c` |
| Timesheet Detail | `Krow__Timesheet_Detail__c` |
| Timesheet Split | `Krow__Timesheet_Split__c` |

---

# Field Dictionary (Klient Customizations)

The following `Krow__` fields are added to Account by Klient PSA. Standard Salesforce Account fields are not listed here. Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Krow__Formatting__c` | Formatting | Picklist | Default layout for time lines on this customer’s invoices: Group by Person, then Task; Group by Task; Group by Task with Subtotal; or Group by Role, then Task. When a new invoice is created for this account with no Formatting of its own, it takes this value, falling back to the Organization’s Formatting. Changing it later does not update existing invoices. An invoice with no Formatting at all prints as Group by Task with Subtotal. |
| `Krow__Summarize__c` | Summarize | Picklist | Default summary style for this customer’s invoice PDF: Totals Only, Summarize by Person, Summarize by Project or Summarize by Role. When a new invoice is created for this account with no Summarize value of its own, it takes this value, falling back to the Organization’s Summarize. Changing it later does not update existing invoices. |
| `Krow__Active__c` | Active | Picklist | Not used by Klient PSA. |
| `Krow__Exclude_From_Survey_Scheduler__c` | Exclude From Survey Scheduler | Checkbox | Tick to keep this account out of every Account-based Survey Scheduler, whatever the scheduler’s criteria. Once the account is saved with the box ticked, any pending scheduled survey for it is removed from active schedules. Untick it and save to bring the account back in, if it meets the scheduler’s criteria. Unticked by default. This field cannot be used as a scheduler criterion.<br>⚙ **Setting: controls whether Survey Schedulers include this account** — [How it works](#calc-survey) |
| `Krow__Invoice_Default_Language__c` | Invoice Default Language | Picklist | Language this customer’s invoice PDFs are generated in by default. When a new invoice is created with no Language of its own, Klient PSA uses the project’s Invoice Language first, then this field, then the Organization’s Default Language. If none of these are set, the PDF is produced in English. Changing it later does not update existing invoices. |
| **Financial & Billing** |  |  |  |
| `Krow__Display_Timesheet_Notes__c` | Display Timesheet Notes | Checkbox | Tick to show timesheet notes on this customer’s invoices by default. When a new invoice is created for this account, the invoice’s Display Timesheet Notes box is ticked if this box or the Organization’s Display Timesheet Notes is ticked. Unticking it here cannot switch notes off when the Organization’s box is ticked; untick it on the invoice instead. Existing invoices are not changed. |
| `Krow__Payment_Schedule__c` | Payment Schedule | Picklist | This customer’s payment terms: Net 15, Net 30, Net 45, Net 60 or Upon Receipt. New invoices for this account take this Payment Schedule, falling back to the Organization’s Payment Schedule when it is blank. The invoice Due Date is then set to the Invoice Date plus that term’s days, which are set in Invoice Payment Schedule Term Days in Klient Configuration. Changing it later does not update existing invoices. |
| `Krow__Include_Rate__c` | Include Rate | Checkbox | Tick to show bill rates on this customer’s invoice PDFs by default. When a new invoice is created for this account, the invoice’s Include Rate box is ticked if this box or the Organization’s Include Rate is ticked. Unticking it here cannot switch rates off when the Organization’s box is ticked; untick it on the invoice instead. Existing invoices are not changed. |
| **Integration Fields** |  |  |  |
| `Krow__QB_Customer_Id__c` | QB Customer Id | Text(25) | ID of this account’s customer in QuickBooks Online, used when its invoices, payments and billable expenses sync. Filled in by the integration; edit only to re-link to another QuickBooks customer.<br>⚙ **Set by the QuickBooks integration** — [How it works](#calc-quickbooks) |
| `Krow__Intacct_Customer_Id__c` | Intacct Customer Id | Text(30) | ID of this account’s customer in Sage Intacct, filled in the first time one of its projects syncs. Invoices are only sent to Intacct when their Invoice Account has this ID.<br>⚙ **Set by the Sage Intacct integration** — [How it works](#calc-intacct) |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area(32768) | Outcome of the last attempt to create this account as a Sage Intacct customer: the sync date plus success or the Intacct error. Written by the integration; each attempt overwrites it.<br>⚙ **Set by the Sage Intacct integration** — [How it works](#calc-intacct) |
| `Krow__Hubspot_Customer_Id__c` | Hubspot Customer Id | Text(100) | Legacy field from the retired HubSpot deal sync. No longer used. |
| `Krow__PipeDrive_Customer_Id__c` | PipeDrive Customer Id | Text(100) | Legacy field from the retired Pipedrive deal sync. No longer used. |
| `Krow__Zendesksell_Customer_Id__c` | Zendesksell Customer Id | Text(100) | Legacy field from the retired Zendesk Sell deal sync. No longer used. |

---

# How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by an accounting integration or change how Klient PSA treats the account. The invoice settings on Account are defaults: they are copied onto an invoice when it is created, so changing them later does not update existing invoices.

### 1. Keeping an account out of Survey Schedulers

Exclude From Survey Scheduler overrides the criteria of every Account-based Survey Scheduler.

| **Exclude From Survey Scheduler** | **Scheduler with criteria** | **Scheduler without criteria** |
| --- | --- | --- |
| Unticked (default) | Included when the account meets the criteria | Always included |
| Ticked | Left out. When the account is saved, Klient PSA re-checks it in the background against every active, unsent, non-archived Account-based schedule and removes its pending scheduled survey and recipients. |  |

The field cannot be picked as a scheduler criterion; it always applies on its own.

**Example.** An Account-based Survey Scheduler with no criteria covers 50 accounts, 5 of them ticked: **45** accounts get a scheduled survey. Tick the box on one more account and save: its pending survey is removed and **44** remain. Untick one of the original 5 and save: it is included again, giving **45**.

### 2. QB Customer Id (QuickBooks Online)

When an invoice syncs to QuickBooks, Klient PSA picks the QuickBooks customer in this order:

1. The Invoice Account’s QB Customer Id.
2. Otherwise the project Account’s QB Customer Id.
3. Otherwise a QuickBooks customer with the same name as the account.
4. Otherwise a new customer is created in QuickBooks, and its ID is saved in QB Customer Id.

Payments and billable expense lines for the account use the same ID, and purchases imported from QuickBooks are matched back to the account by it.

**Example.** A project for Acme Ltd is invoiced; the Invoice Account is also Acme Ltd, its QB Customer Id is blank and QuickBooks has no customer called Acme Ltd. The sync creates the customer; if QuickBooks returns ID **58**, QB Customer Id becomes 58 and later invoices and payments for Acme Ltd go to customer 58.

**Example.** The same project’s next invoice has Invoice Account Globex (QB Customer Id **12**). It is sent to customer **12**: the Invoice Account wins over the project Account.

### 3. Intacct Customer Id and Sync Result (Sage Intacct)

When a project is synced to Sage Intacct and its Account has no Intacct Customer Id, Klient PSA asks Intacct to create the customer. Both fields are written at the same time, and each attempt overwrites the previous Sync Result.

| **Outcome** | **Intacct Customer Id** | **Sync Result** |
| --- | --- | --- |
| Success | The customer ID returned by Intacct | Last Synced Date : YYYY-M-D, then Record Synced Successfully |
| Failure | Stays blank | Last Synced Date : YYYY-M-D, then Error :- and the Intacct error message |

Projects, invoices and billable expenses are then sent under this customer. An invoice is only sent when its Invoice Account has an Intacct Customer Id.

**Example.** A project for Acme Ltd syncs on 28 September 2026 and Intacct creates the customer. Intacct Customer Id is filled in and Sync Result reads `Last Synced Date : 2026-9-28 Record Synced Successfully`. An invoice for Acme Ltd can now be sent; an invoice whose Invoice Account has no Intacct Customer Id is held back.

### 4. Invoice defaults taken from the Account

When a new invoice is created and a field is still blank (or unticked), Klient PSA fills it in this order:

| **Invoice field** | **Taken from** |
| --- | --- |
| Formatting, Summarize, Payment Schedule | The Invoice Account, else the Organization. An invoice with no Formatting at all prints as Group by Task with Subtotal. |
| Language | The project’s Invoice Language, else the Invoice Account’s Invoice Default Language, else the Organization’s Default Language; English if none is set. |
| Display Timesheet Notes, Include Rate | Ticked if the box is ticked on the Invoice Account **or** the Organization. To switch it off, untick it on the invoice. |

**Example.** Payment Schedule = Net 30 with the standard term days: an invoice dated 1 March gets a Due Date of **31 March**. With Net 45 the Due Date is **15 April**; with Upon Receipt (0 days) it is **1 March**.

**Example.** The project has no Invoice Language, the account’s Invoice Default Language is French and the Organization’s Default Language is German: the invoice PDF is in **French**. Include Rate is unticked on the account but ticked on the Organization: the invoice shows rates.

---

# Buttons & Components

**Send Survey**

Button on the Account page that opens the Send Survey screen. You choose an email template and a survey (both required), pick one or more of the account's contacts that have an email address (the primary contact is preselected), and can add extra email addresses. A Review and Confirm window shows the survey, recipients, template and an email preview before you click Send. Each recipient receives the survey invitation by email, and a Klient Survey Response record linked to the Account is created for them.

---

# Related Articles

[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Expense Line](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-line-object-reference&tab=helparticle)
[Invoice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-object-reference&tab=helparticle)
[Organization](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=organization-object-reference&tab=helparticle)
[Payment](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=payment-object-reference&tab=helparticle)
[Klient Survey Response](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-survey-response-object-reference&tab=helparticle)
