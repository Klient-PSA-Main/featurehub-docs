---
title: "How do I fix a QuickBooks authentication error? (Klient v44 and later)"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000012qzKAA"
keywords: "quickbooks connection failed, reauthorize quickbooks, quickbooks 401 unauthorized, qbo sync error, refresh quickbooks credentials, quickbooks token expired, reconnect quickbooks integration, invoice will not sync to quickbooks, quickbooks login expired, named credential quickbooks, error 003200, quickbooks not syncing"
---

# How do I fix a QuickBooks authentication error? (Klient v44 and later)

> In **Klient v44** and later, Quickbooks authentication uses **Named Credentials**. After attempting to sync a Payment or an Invoice with QuickBooks, you might see the following "Unauthorized" error in your Salesforce deb

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000012qzKAA)*

---

## Question

When I **Get a Payment** or **Post an Invoice** through the QuickBooks integration, debug logs report an Unauthorized error with `errorCode=003200; statusCode=401`. ````How do I reauthorize the integration?

## Answer

In **Klient v44** and later, Quickbooks authentication uses **Named Credentials**. After attempting to sync a Payment or an Invoice with QuickBooks, you might see the following "Unauthorized" error in your Salesforce debug logs:

>

`errorCode=003200; statusCode=401`

This error means that you need to refresh the Named Credentials. A system administrator can do so by following these steps:

- From your Klient account, go to **Setup > Named Credentials**.
- Open your QuickBooks-related Named Credential.
- Click **Edit**, the click **Save** without making any changes.
- This opens up a QuickBooks login page; re-enter your QuickBooks account credentials.

  - [Click here] for detailed instructions.

Back on the Named Credentials setup page, the Status should now be **Authenticated**.

**Note: **These instructions only apply to **Klient version 44** and later. If you are experiencing authentication issues on earlier Klient versions, [click here](https://klient.force.com/customer/s/article/Why-do-I-get-an-error-when-posting-an-Invoice-to-QuickBooks) for instructions.
