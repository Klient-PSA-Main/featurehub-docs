---
title: "Payment"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX17KAG"
keywords: "record a payment, receive a payment, customer payment, mark an invoice paid, apply payment to an invoice, payment received, collections, amount collected, log a payment against an invoice, quickbooks payment sync, cash received"
---

# Payment

> Reference for the Payment object (Krow__Payment__c): records an amount paid against a customer Invoice, with Account, Payment Date, and QuickBooks ID.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX17KAG)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [New Payment](#comp-new-payment)
    - [Payments Related List](#comp-related-list)
    - [Get QB Payments](#comp-get-qb-payments)
    - [Get Xero Payments](#comp-get-xero-payments)

  - [Validation Rules](#validation-rules)

- [Related Articles](#related-articles)

---

# Payment

A Payment records an amount received against a customer Invoice in Klient PSA, capturing how much was paid, when, and for which account.

---

# Description

The **Payment** object (`Krow__Payment__c`) represents a single payment recorded against a customer Invoice. It stores the amount paid, the payment date, and links to the related Account and Invoice. Each Payment is identified by an auto-generated name in the format `P{0000}`.

Payments can be entered by hand with the New button on the Payments tab or the Payments related list (in Salesforce Classic this opens the New Payment screen), or brought in automatically from your accounting system with the **Get QB Payments** or **Get Xero Payments** buttons on the Invoice. Every saved Payment updates the Paid amount on its Invoice, so you can see how much of the invoiced balance has been collected. The object also carries an external identifier (**Payment Id**) that stores the matching payment’s ID in QuickBooks or Xero when an accounting integration is in place.

​

## Good to know

- A Payment is applied against a single **Invoice** through the Invoice (`Krow__Invoice__c`) lookup, and is associated with a customer **Account** through the Account (`Krow__Account__c`) lookup.
- The **Payment** (`Krow__Payment__c`) currency field stores the amount paid for the selected Invoice, and **Payment Date** (`Krow__Payment_Date__c`) records the date of payment.
- The record name is an **Auto Number** generated in the format `P{0000}`; it is not entered manually.
- The **Payment Id** (`Krow__QB_Payment_Id__c`) field is an External ID that holds the matching payment’s ID in QuickBooks or Xero, so synced payments are matched rather than duplicated. Despite the "QB" in its API name, the Xero integration uses it too.
- Both lookups use the **Set Null** delete constraint, so deleting a related Account or Invoice clears the lookup on the Payment rather than deleting the Payment.
- Field history tracking is enabled on the object, and its custom fields are tracked.
- Saving, editing or deleting a Payment recalculates the **Paid** amount on its Invoice as the total of all Payments linked to that Invoice. When no Payments are left, Paid goes back to 0. In a multi-currency org, a Payment in a different currency from its Invoice is converted into the Invoice currency first. See [How Calculated Fields Work](#calc).
- When the QuickBooks or Xero integration is enabled, a Payment saved against an Invoice is also sent to that accounting system automatically.

​

## Data Model

The Payment object sits beneath the Invoice and Account objects in the billing model. It references the following parent objects:

| **Related Object** | **API Name** | **Relationship** | **Description** |
| --- | --- | --- | --- |
| Invoice | `Krow__Invoice__c` | Parent (Lookup) | The Invoice the payment is applied against. Each Invoice can have multiple related Payments. |
| Account | `Account` | Parent (Lookup) | The customer account associated with the payment. Each Account can have multiple related Payments. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Payment__c | ***Payment*** | ***a1Z*** | ***13*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Payment Name | Auto Number (P{0000}) | The record’s reference number, given automatically when the payment is saved (P0001, P0002, ...). It cannot be edited. |
| `Krow__Payment__c` | Payment | Currency(16, 2) | The amount received for the linked Invoice. The New Payment page pre-fills it with the invoice’s Balance; every save or delete updates the invoice’s Paid and Balance.<br>⚙ **Adds into the linked invoice’s Paid amount** — [How it works](#calc-paid) |
| `Krow__Payment_Date__c` | Payment Date | Date | The date the payment was received. Not filled in for payments you enter; payments brought in from QuickBooks or Xero take the accounting system’s date. Sent to Xero with the payment (today if blank). Does not affect Paid. |
| **Relationships** |  |  |  |
| `Krow__Invoice__c` | Invoice | Lookup(Invoice) | The invoice this payment is applied to. Only payments linked to an invoice count toward its Paid amount and Balance, and only they are sent to QuickBooks or Xero. Required on the New Payment page, which then shows the invoice’s Invoice Total, Paid and Balance and pre-fills Payment with the Balance. Any invoice can be chosen. Deleting the invoice leaves the payment with a blank Invoice.<br>⚙ **Setting: drives the linked invoice’s Paid and Balance** — [How it works](#calc-paid) |
| `Krow__Account__c` | Account | Lookup(Account) | The customer account that made the payment. Not filled in automatically when you enter a payment, and it does not affect the invoice’s Paid. It identifies the customer when the payment is sent to QuickBooks; synced payments get the Invoice Account. |
| **Integration Fields** |  |  |  |
| `Krow__QB_Payment_Id__c` | Payment Id | Text(255) (External ID) | The matching payment’s id in QuickBooks or Xero (both use this field), used to match records on sync. Do not edit it; payments removed in the accounting system are deleted here on the next sync.<br>⚙ **Set by the QuickBooks or Xero payment sync** — [How it works](#calc-sync) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique Salesforce identifier of the record, set automatically. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the payment. Payment sharing is Private, so the owner (and users above them in the role hierarchy or given access by sharing rules) can see it. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The payment’s currency in multi-currency orgs. Payments entered on the New Payment page take the invoice’s currency; any other currency is converted to it before being added to Paid.<br>⚙ **Converted into the invoice currency for the invoice’s Paid** — [How it works](#calc-currency) |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the record. For payments brought in by the scheduled QuickBooks or Xero sync, this is the user the sync runs as. |
| `CreatedDate` | Created Date | Date/Time | When the record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the record, including changes made by the QuickBooks or Xero sync. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When the record was last changed by a user or by automation. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary change the linked Invoice or are filled in by the accounting sync. A payment only has an effect when its **Invoice** is filled in.

### 1. How payments update the invoice’s Paid and Balance

Whenever a payment is created, edited or deleted, Klient PSA adds up the **Payment** amount of every payment linked to the same Invoice and writes the total to the invoice’s **Paid**. The invoice’s **Balance** is a formula: Invoice Total minus Paid.

| **What happens** | **Effect on the invoice** |
| --- | --- |
| A payment with an Invoice is saved or edited | Paid = total of all its payments; Balance follows |
| A payment is deleted | Paid is recalculated from the payments left; 0 when none are left |
| A payment has no Invoice | No effect on any invoice, and not sent to QuickBooks or Xero |
| New Payment page, Invoice chosen | Shows Invoice Total, Paid and Balance, and pre-fills Payment with the Balance (you can change it) |

**Example.** An invoice with Invoice Total 1,000.00 has two payments of 300.00 and 200.00: Paid = **500.00**, Balance = **500.00**. Choosing that invoice on the New Payment page pre-fills Payment with **500.00**. Deleting the 200.00 payment gives Paid = **300.00** and Balance = **700.00**; deleting both gives Paid = **0.00**.

### 2. Payments in another currency

In a multi-currency org, a payment entered on the New Payment page takes the invoice’s currency. If a payment’s currency differs from its invoice’s, its amount is converted into the invoice currency before it is added to Paid.

**Example.** A USD invoice receives a EUR payment of 100.00 at a rate of 1 EUR = 1.10 USD: the invoice’s Paid goes up by **110.00**.

### 3. QuickBooks and Xero payment sync

- **Sending:** with the QuickBooks integration switched on (Enable QBintegration), saving a payment that has an Invoice sends it to QuickBooks, unless that QuickBooks company has Enable Get Payment from QB ticked. With Enable Xero Integration switched on, the payment is sent to Xero when its invoice has been posted to Xero. The id returned is stored in **Payment Id**.
- **Bringing in:** the scheduled payment sync and the **Get QB Payments** / **Get Xero Payments** buttons on the invoice create or update payments, setting Payment, Payment Date, Account (the invoice’s Invoice Account) and Payment Id. Payment Id is used to update existing payments instead of creating duplicates.
- **Removing:** payments deleted or voided in QuickBooks or Xero, or no longer on the invoice there, are deleted from Klient PSA, and the invoice’s Paid is recalculated.

**Example.** An invoice posted to Xero with Invoice Total 800.00 has one payment of 250.00 in Xero. Clicking **Get Xero Payments** creates a payment of 250.00 with Xero’s payment id in Payment Id: Paid = **250.00**, Balance = **550.00**. Clicking it again updates that same payment rather than adding a second one. If the payment is then deleted in Xero, the next sync deletes it here: Paid = **0.00**, Balance = **800.00**.

​

## Buttons & Components

### New Payment

In Salesforce Classic, the New button on Payments opens the New Payment screen (titled Invoice Payment). Choose an Account and the Invoice (required) the payment is applied against. Once the Invoice is picked, the screen shows its Invoice Total, Paid and Balance, and fills the Payment amount with the remaining Balance, which you can change. Enter the Payment Date and click **Save** to create the Payment, or **Cancel** to leave without saving. In a multi-currency org the Payment takes the Invoice’s currency. In Lightning Experience, New opens the standard Salesforce new-record form instead.

​

### Payments Related List

Recorded payments appear in the **Payments** related list on the Invoice page, showing Payment Name, Account, Payment, Payment Date, Payment Id and Created Date, newest first. A Payments related list is also available for Account records; your admin can add it to the Account page layout, as Klient PSA does not add it there for you.

​

### Get QB Payments

The **Get QB Payments** button on an Invoice pulls the payments recorded against that Invoice in QuickBooks and creates or updates the matching Payment records in Klient PSA, filling in the Account, Payment Date, amount and Payment Id. Payments that were removed in QuickBooks are removed here too. If syncing payments from QuickBooks is switched off, a message asks you to enable it on the QuickBooks integration details page in the Integration Hub.

​

### Get Xero Payments

The **Get Xero Payments** button on an Invoice pulls the payments recorded against that Invoice in Xero and creates or updates the matching Payment records in Klient PSA, filling in the Account, Payment Date, amount and Payment Id. Payments that were removed in Xero are removed here too. If syncing payments from Xero is switched off, a message asks you to enable it on the Xero integration details page in the Integration Hub.

​

## Validation Rules

There are no active validation rules defined on the Payment object.

---

# Related Articles

[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Invoice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-object-reference&tab=helparticle)
