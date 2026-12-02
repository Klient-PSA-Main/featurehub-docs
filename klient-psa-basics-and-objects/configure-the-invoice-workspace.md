---
title: "Configure the Invoice Workspace"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkGgCAK"
keywords: "set up the invoice workspace, add invoice workspace button, configure invoice workspace, invoice workspace button missing, prevent invoice deletion setting, invoice workspace not showing, add action to invoice layout, enable invoice workspace"
---

# Configure the Invoice Workspace

> Find out how to use the Invoice Workspace to quickly create invoices for your projects.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkGgCAK)*

---

##### Table Of Contents

- [Overview](#FdQACAzim3u)
- [Prerequisites](#FdQACARfxdv)

  - [Required Version ](#FdQACAN4Pus)
  - [User Permissions ](#FdQACA0GbZH)

- [How to Configure](#FdQACAjAcCZ)

  - [Invoice Workspace Button](#FdQACAK7aeF)
  - [Custom Settings](#FdQACAXVrxM)

    - [Prevent Invoice Deletion](#FdQACAWZ9qF)

  - [Related Articles](#FdQACAbdkDw)

---

# Configure the Invoice Workspace

# Overview

The Invoice Workspace can help you determine which Invoice Lines you want to exclude or write off from your customer invoice.

​

# Prerequisites

## **Required Version**

This feature is available as of **Klient 43.0.1**.

​

## **User Permissions**

To configure the Invoice Workspace, the user needs a **System Administrator** user profile.

# How to Configure

> **Note:** If you created your Klient environment in version **43.0.1 or later**, the configuration instructions below have already been applied to your system.

##
Invoice Workspace Button

The Invoice Workspace is accessible from a toolbar button on the **Invoice Details** page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Rdavz&d=%2Fa%2F4z000000Luke%2FH64lpH7SF9woTT7oQHj.ZoMIj81RrZhllOoEGlWDJLI&asPdf=false)

​

If you do not see this button in your environment, you need to add it to the Invoice object page layout. Simply follow the instructions from [this article](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout), using the details from the table below:

| **Object Name** | **Element Type** | **Element Name** | **Position in Page Layout** |
| --- | --- | --- | --- |
| Invoice | Mobile & Lightning Action | Invoice Workspace | Salesforce Mobile and Lightning Experience Actions |

##
Custom Settings

### Prevent Invoice Deletion

A custom setting called **Prevent Invoice Deletion** has been added to Klient Configuration custom setting to prevent users from deleting an invoice. The default value of this custom setting is **False**.

# Related Articles

[Edit Invoices in the Invoice Workspace](/articles/Knowledge/Edit-Invoices-in-the-Invoice-Workspace)
