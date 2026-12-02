---
title: "How do I create a Payment Schedule?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKN3CAO"
keywords: "payment terms net 14, add payment schedule option, custom payment terms, net 30 net 60 setup, invoice due date terms, payment schedule picklist, create payment term, due date calculation days"
---

# How do I create a Payment Schedule?

> You can add options to the Payment Schedule picklist according to your business needs. In the following example, we will create a Payment Schedule picklist option called **Net 14** and with a set term of **14 days**. How

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKN3CAO)*

---

## Question

How can I create a new Payment Schedule option, e.g. Net 14?

## Answer

You can add options to the Payment Schedule picklist according to your business needs.

In the following example, we will create a Payment Schedule picklist option called **Net 14** and with a set term of **14 days**. However, you can use the same method to create any other Payment Schedule.

First, you need to add the **Net 14** value to the Payment Schedule picklist fields of 4 different objects:

- Organization
- Account
- Invoice
- Vendor Invoice

On the **Setup** page, search for **Payment Schedule** to quickly find all four, or simply go to each individual object with the Object Manager to edit the Payment Schedule field picklist values.

![1.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMQm&feoid=00N1P00000A2Sfm&refid=0EMN3000008KgBN)

![2.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMQm&feoid=00N1P00000A2Sfm&refid=0EMN3000008KgEb)

Secondly, you need to set the term days for this new option.

1. Go to **App launcher > Klient Config > Project Status Mapping**, then scroll down to **Invoice Due Dates**.

  - Net 14 (or the name you chose) should be listed once you add it properly to all object picklists.

2. Set the desired term length, in days.
3. Click **Save**.

![3.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMQm&feoid=00N1P00000A2Sfm&refid=0EMN3000008KXw7)

**Note:** In the end, these term days are saved in a custom setting that you can edit it directly via **Custom Settings**, as long a you respect the saved data convention for this field. See example here:

![4.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMQm&feoid=00N1P00000A2Sfm&refid=0EMN3000008KOWE)

To test your new Payment Schedule option, select **Net 14 **on an invoice; the **Due Date** should change according to the newly defined term length. i.e., 14 days.
