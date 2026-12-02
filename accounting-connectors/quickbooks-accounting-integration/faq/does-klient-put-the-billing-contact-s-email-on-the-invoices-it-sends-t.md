---
title: "Does Klient put the billing contact’s email on the invoices it sends to QuickBooks?"
type: "FAQ"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-10-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cVQz0AM"
keywords: "quickbooks invoice email, quickbooks billing contact email, billing contact email quickbooks, quickbooks send invoice email, quickbooks online invoice email address, quickbooks customer email, invoice email not in quickbooks, klient quickbooks integration email, billing contact"
---

# Does Klient put the billing contact’s email on the invoices it sends to QuickBooks?

> No. When Klient PSA posts an invoice to QuickBooks Online it sends no email address, so the project’s Billing Contact never reaches the invoice in QuickBooks.

*FAQ · [Quickbooks Accounting Integration](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cVQz0AM)*

---

## Question

Does Klient put the billing contact’s email on the invoices it sends to QuickBooks?

## Answer

No. When Klient PSA posts an invoice to QuickBooks Online it sends no email address, so the project’s Billing Contact never reaches the invoice in QuickBooks.

The invoice carries the QuickBooks customer, the project, the dates, the lines and the tax, and its email status is left as not set. Klient PSA never sends the invoice by email from QuickBooks either.

- The project’s **Billing Contact** (Krow__Contact__c on Krow__Project__c) is only used for emails sent from Salesforce. A Predefined Field Value on a Salesforce Send Email action, such as Krow__Invoice__c.Krow__Project__r.Krow__Contact__c, fills the recipient of that Salesforce email. It does not change anything in QuickBooks.
- No setting or field mapping sends a contact’s email to QuickBooks invoices.
- When Klient PSA creates the QuickBooks customer for an account, it sends the name, phone and billing address but no email address, and it never updates a customer that already exists in QuickBooks.

If you send invoices from QuickBooks, maintain the email address you want in QuickBooks, for example on the customer, and check the address on the invoice before you send it. If you send invoices from Salesforce, set the Billing Contact on the project. Klient PSA resets the Billing Contact to the account’s primary contact each time a project is saved, unless **Disable Contact Auto Populated** (Krow__Disable_Contact_Auto_Populated__c) is checked in the Klient Configuration custom setting.

For example, the Acme Website project’s Billing Contact is Jane Smith (jane@acme.com). The invoice Klient PSA posts to QuickBooks still has no email address, so to email it from QuickBooks, add jane@acme.com in QuickBooks first.

Question: Does Klient put the billing contact’s email on the invoices it sends to QuickBooks? Answer: No. When Klient PSA posts an invoice to QuickBooks Online it sends no email address, so the project’s Billing Contact never reaches the invoice in QuickBooks. The invoice carries the QuickBooks customer, the project, the dates, the lines and the tax, and its email status is left as not set. Klient PSA never sends the invoice by email from QuickBooks either. - The project’s Billing Contact (Krow__Contact__c on Krow__Project__c) is only used for emails sent from Salesforce. A Predefined Field Value on a Salesforce Send Email action, such as Krow__Invoice__c.Krow__Project__r.Krow__Contact__c, fills the recipient of that Salesforce email. It does not change anything in QuickBooks. - No setting or field mapping sends a contact’s email to QuickBooks invoices. - When Klient PSA creates the QuickBooks customer for an account, it sends the name, phone and billing address but no email address, and it never updates a customer that already exists in QuickBooks. If you send invoices from QuickBooks, maintain the email address you want in QuickBooks, for example on the customer, and check the address on the invoice before you send it. If you send invoices from Salesforce, set the Billing Contact on the project. Klient PSA resets the Billing Contact to the account’s primary contact each time a project is saved, unless Disable Contact Auto Populated (Krow__Disable_Contact_Auto_Populated__c) is checked in the Klient Configuration custom setting. For example, the Acme Website project’s Billing Contact is Jane Smith (jane@acme.com). The invoice Klient PSA posts to QuickBooks still has no email address, so to email it from QuickBooks, add jane@acme.com in QuickBooks first.
