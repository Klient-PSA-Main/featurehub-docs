---
title: "Why do I get an error when posting an Invoice to QuickBooks? (Klient v39 and earlier)"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxHkCAK"
keywords: "quickbooks invalid grant error, qb sync error posting invoice, oauth token expired quickbooks, reauthorize quickbooks connection, invoice not syncing to quickbooks, qb integration reauthorize, quickbooks connection expired, sync message invalid grant, v39 quickbooks error"
---

# Why do I get an error when posting an Invoice to QuickBooks? (Klient v39 and earlier)

> An `qb:invalid_grant` error message means that your **OAuth tokens** have expired and that the connection between Klient and Quickbooks Online needs to be reauthorized. > **Note:** These instructions only apply to **Klie

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxHkCAK)*

---

## Question

When I post a Klient Invoice to Quickbooks Online, the **Sync Message** field returns `qb:invalid_grant`. The **QB Invoice Id** field remains empty and no Invoice is created in my Quickbooks account. How can I fix this error?

## Answer

An `qb:invalid_grant` error message means that your **OAuth tokens** have expired and that the connection between Klient and Quickbooks Online needs to be reauthorized.

>

**Note:** These instructions only apply to **Klient version 39.412.x** and earlier. If you are experiencing authentication issues on later Klient versions, [click here](https://klient.force.com/customer/s/article/How-do-I-fix-a-QuickBooks-authentication-error) for instructions.

A system administrator can follow these steps to update the OAuth tokens:

1. From the **App Launcher**, navigate to **QB Integration Details**.
2. Take note of your Integration Details' **Consumer Key**, **Consumer Secret** and **API URL**.
3. Delete the existing **QB Integration Details**.
4. From here on, follow the same procedure required to setup a fresh QuickBooks integration in your Klient environment.

  - Use the information from Step 2.
  - ***Note:** You need an Admin access to your QuickBooks account to perform this setup.*

5. On the **Invoice** you are attempting to post, clear the **Sync Message** field.
6. Try posting the Invoice again.
