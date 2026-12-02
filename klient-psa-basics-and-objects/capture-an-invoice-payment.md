---
title: "Capture an Invoice Payment"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxH1CAK"
keywords: "record a payment, log a customer payment, enter an invoice payment, apply payment to invoice, track payments received, payment object klient, mark invoice as paid, capture payment manually, outstanding balance payment"
---

# Capture an Invoice Payment

> Keep track of your finances by entering payments sent by customers into the platform.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxH1CAK)*

---

##### Table Of Contents

- [Overview](#FQcACAM8fFo)
- [Prerequisites](#FQcACAMfQeG)

  - [Required Version](#FQcACAcH9Vv)
  - [User Permissions](#FQcACA8L5nx)
  - [Existing Data](#FQcACAb44P4)

- [Creating a Payment Manually](#FQcACA66tMH)

  - [Navigation](#FQcACAVAXEu)
  - [Create a Payment](#FQcACA9VUv8)

- [Related Articles](#FQcACAV6rVz)

---

# Capture an Invoice Payment

# Overview

Creating and sending Invoices is only one side of your bookkeeping efforts; on the other hand, you also need to collect payments and log them into your system to make sure your accounts balance.

In Klient, the **Payment** object is used to represent payments received from your customers. Payment records are linked to the corresponding Invoice so that you are always up to date on your projects’ finances.

In this article, we will focus on manually adding Payments in the system and associating those payments with the proper Invoice. If you use an external accounting platform such as AccountingSeed, Intacct, Sage or Xero, you may be able to use our accounting integrations to sync your accounts and automatically enter payments in Klient. To learn more, read our series on how to [Connect Klient to Your Accounting System](https://krowsoftware.my.site.com/customer/s/article/Connect-Klient-to-Your-Accounting-System).

#
Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To manually enter a Payment in Klient, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient Admin

##
Existing Data

In order to capture a Payment, you will need the following data in your Klient system:

- At least one **Invoice** record with an outstanding balance

#
Creating a Payment Manually

## Navigation

There are two places in Klient from where you can manually enter payments: on an **Invoice record**, or directly from the **Payments tab**.

The **Invoice record** is the ideal place to log a payment for a specific invoice. It gives you direct access to the invoice details if you wish to review them after creating the Payment.

To create a Payment, scroll down to the **Payments** related list and click the **New** button:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdhZw&d=%2Fa%2F4z000000Lulh%2Fb0bPwEp4svE6VDwf9gGD3BJZiVIyDdDGwpHOWu24PSU&asPdf=false)

If you want to log several payments for multiple invoices, you can easily do so in the **Payments tab**, accessible from the **App Launcher**. Simply click the **New** button in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rdha1&d=%2Fa%2F4z000000Lulm%2FgcOy7CzBVQnwddA9Ko8ZozZbAJOzYRU32RYj2X1DaSA&asPdf=false)

##
Create a Payment

Both methods will take you to the same **New Payment form**.

![image (44).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rdha6&d=%2Fa%2F4z000000Lulr%2FGM8XBboAQsjr2cX2LjhvyxAKKgqXDbxPlBTIB8gfgd0&asPdf=false)

Follow these steps to fill out the form:

1. Select the customer **Account **that made the payment.
2. Select the **Invoice **towards which the payment will be applied.

  - Once you select an Invoice, an Invoice Information section will appear at the bottom of the page, indicating the **Invoice Total** as well as the current **Paid** and **Balance** amounts.
  - The **Payment** field will also auto-populate with the full Balance amount.

3. Verify the **Payment** amount and edit it as required.
4. Specify the **Date** on which the payment was made.
5. Click **Save**.

Once the payment is created, it will appear in the Payments tab. You can also see it in the Payments related list on the Invoice record.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdhaB&d=%2Fa%2F4z000000Lulw%2FqtAgOTyEnAVx4.obB7yZ7j04t5ypo5jgLo_UCzmWP.A&asPdf=false)

The **Balance** and **Paid** fields of the Invoice are also updated to reflect the new payment:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000RdhaG&d=%2Fa%2F4z000000Lum1%2F4ZcJulQbc1YKx2YPcT2IxIVTeRZjwJzim3zk2ONSQhw&asPdf=false)

Be mindful of the Balance amount when you add multiple payments to an Invoice. If the sum of all Payments linked to an Invoice is larger than the Invoice Total, the Invoice Balance will be a negative value. For example, if the Total amount of an invoice is $500 and your customer sends payments for $100, $200 and $300 (total of $600), then the Invoice Balance will be -$100.

Inversely, you can create a Payment with a negative Amount to offset an overage or cancel a payment. In the example above, you would create an additional payment of -$100 to represent the reimbursement issued to your customer.

Lastly, when the Invoice Balance is paid in full, remember to set the Invoice’s **Status** to **Paid**, as it does not update automatically.

​

# Related Articles

[Generate Customer Invoices](https://krowsoftware.my.site.com/customer/s/article/Generate-Customer-Invoices)
[Payment - Object](https://krowsoftware.my.site.com/customer/s/article/Payment-Object)
