---
title: "Where can I specify the merchant’s name on an Expense?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJM4CAO"
keywords: "merchant name on expense, display merchant field, supplier name on expense, vendor on expense line, expense type merchant, merchant picklist values, add merchant to expense, xero contact field, direct supplier expense, expense from a supplier, capture merchant details"
---

# Where can I specify the merchant’s name on an Expense?

> To allow this, you first need to enable Merchants for specific Expense Types. In the example illustrated below, we created a new expense type named **From a Supplier**, then checked the **Display Merchant** box. ![image.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJM4CAO)*

---

## Question

I need to process expenses that come directly from a supplier. Where can I specify the merchant’s name on the Expense record?

## Answer

To allow this, you first need to enable Merchants for specific Expense Types.

In the example illustrated below, we created a new expense type named **From a Supplier**, then checked the **Display Merchant** box.
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMSM&feoid=00N1P00000A2Sfm&refid=0EM4z000005PwOy)

> **Note:** You might need to add the **Display Merchant** field to your **Expense Type** page layout.
Once this is set up, every time you select this **Expense Type** when creating a new Expense Line, you will be prompted to select a **Merchant**:

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMSM&feoid=00N1P00000A2Sfm&refid=0EM4z000005PwOz)

> **Note:** The Merchant picklist needs to be prepopulated and maintained with all your merchant names.
To add or delete values in the Merchant Picklist:

1. Go to Setup > Object Manager > Expense Line > Fields & Relationships > Merchant.
2. Scroll down to the **Values** section and click **New**.
3. Enter one or several Merchant names, then click **Save**.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMSM&feoid=00N1P00000A2Sfm&refid=0EM4z000005PwP0)
When approved expenses are sent to Xero, the Expense Lines with a specified Merchant will send over an additional field in Xero called **<Contact>**. The Merchant name will also be included in the Description.
