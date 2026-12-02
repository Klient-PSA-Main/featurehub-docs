---
title: "Configure the Advisory Bar"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLBmCAO"
keywords: "add support bar to pages, in-app help widget, advisory bar not showing, contact support from interface, add lightning component to page, klient advisory tab access, help articles video tutorials in app, release notes tab, support resources component"
---

# Configure the Advisory Bar

> Add the Advisory Bar Lightning component to your page layouts and give your users a quick and easy way to access our support resources.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLBmCAO)*

---

##### Table Of Contents

- [Overview](#HZJACAjc71T)
- [Prerequisites](#HZJACA1vcSs)

  - [Required Version](#HZJACA90IOJ)
  - [User Permissions](#HZJACAvQcUt)

- [How to Configure](#HZJACA1K2Bi)

  - [Navigating to the Lightning Record Page](#HZJACAzLDyf)
  - [Updating the Record Page](#HZJACAgKFOq)
  - [Good to Know](#HZJACAS3dIp)

- [Related Articles](#HZJACAO54vZ)

---

# Configure the Advisory Bar

# Overview

The **Advisory Bar** is designed to help you get the support you need directly from the Klient interface. With this convenient tool, users can:

- Reach out to the Klient Support team in a few clicks
- Find useful help articles pertaining to the page they are on
- Watch easy-to-follow video tutorials
- Read the latest product Release Notes

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000UGr2q&d=%2Fa%2F4z000000Qn3x%2FRJX1Uo1CyRpq6ZDxPh46GWy2buxuUC_SxET9v3qnSNc&asPdf=false)

The Advisory Bar is a collapsible Lightning Web Component that you can add to most pages within your Klient PSA environment. This gives you the flexibility to choose how and where your users can access the tool.

Keep reading for instructions on how to configure the Advisory Bar and make it visible to your users.

# Prerequisites

## Required Version

This feature is available as of **Klient version 46**. However, some elements presented in this article may not be available in versions prior to **Klient v48.1**. See the **Notes for earlier Klient versions** below for more details.

## User Permissions

- To configure the Advisory Bar, you need a **System Administrator** user profile.
- Users from all Klient Permission Set Groups can access the Advisory Bar’s **Help Articles**, **K-University,** and **Release Notes** tabs.
- The **Klient Advisory** tab is accessible to users added to either:

  - The **Klient Advisory Bar - Access to Klient Advisory Tab** Permission Set
  - The **Klient Admin** Permission Set group
  - Any of the following Permission Sets:

    - Klient Estimate And Forecast Admin
    - Klient Project Management Admin
    - Klient Execution And Delivery Admin
    - Klient Billing And Invoicing Admin

#
How to Configure

In Salesforce,** Lightning Web Components** such as the Advisory Bar are custom web elements that can be integrated to record pages in order to enhance the user experience. By default, the Advisory Bar is accessible from the following Klient pages:

- Home Page
- Klient Project record pages
- Klient Task record pages
- Onboarding Wizard

​

> **Note for earlier Klient versions:** If you are upgrading to Klient v48.1 or later from an earlier version, the Advisory Bar will only be added to Klient default Lightning pages. It will not appear on custom Lightning record pages cloned or created by your organization. A system administrator will need to add the Lightning component manually on those page layouts as explained below.

If you do not need to add the Advisory Bar on other pages, no further action is required from you. Otherwise, you can follow the procedure below to add or remove the component from your environment’s Lightning record pages, depending on how you want your users to access it.

In the following instructions, we will be adding the Advisory Bar to the right side of the **Klient Project** Lightning record page, as illustrated in the Overview section above. However, remember that you can add it anywhere, on any number of Lightning record pages in your Klient environment.

## Navigating to the Lightning Record Page

First, you need to locate the record details page on which you want to add the Advisory Bar:

1. Click the **cog icon** in the top right corner to open the **Setup** interface.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000UGr2v&d=%2Fa%2F4z000000Qn42%2FrwVG0UGXd_JB64Q.zZ74bHOhJxbADhRCCXnhlRbSp3Q&asPdf=false)

​

1. In the **Object Manager** tab, go to the search bar and enter the name of the object you wish to edit.
2. Click the desired object in the search results.

![image (1).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000UGr30&d=%2Fa%2F4z000000Qn47%2Fla.21pMGBxtW_bQkUcJ5lacrRdU4mfvD7DFrxjgyjvA&asPdf=false)

1. In the left sidebar, select the **Lightning Record Pages** section.
2. Click the desired record page in the list. Unless you’ve previously customized Klient Lightning record pages, there should only be one page per object.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000UGqyz&d=%2Fa%2F4z000000Qn4C%2FxvZCKmTIgX9h_57.jaxKBHxvXJ3UvNidukhQZ_QoRL8&asPdf=false)

1. On the **Lightning Page Details** page, click **Edit**.

  - If you do not see the Edit button, use the **Clone** option. This will create a duplicate of the existing page where you can make all required changes.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000UGr3P&d=%2Fa%2F4z000000Qn4H%2FHokHhZHR87raWvkkKyCuKstetlkn2_9uD96W9Nne0eE&asPdf=false)

##
Updating the Record Page

The **Record Page Edit** screen has an intuitive interface where you can easily drag and drop elements in the desired location.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000UGr3U&d=%2Fa%2F4z000000Qn4M%2FrMzn8csg_l3GoQaoYIPYhxdaEyRJJ6rfPsFR997ymgw&asPdf=false)

To add the Advisory Bar to a page:

1. In the left sidebar, go to the **Components** tab.
2. Scroll down to the **Custom** section and locate the **Advisory Bar** in the list, or search for **Advisory Bar** in the search field.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000UGr3Z&d=%2Fa%2F4z000000Qn4R%2FB_LWR_l6fD6F.BuUMC0Q1pNcDoSRcv79LtWfroJV2aI&asPdf=false)

​

1. Click and drag the Advisor Bar component to the desired location in the page builder layout.

![User-added image](https://krowsoftware.file.force.com/sfc/dist/version/renditionDownload?rendition=ORIGINAL_Gif&versionId=0684z00000UGr4D&operationContext=DELIVERY&contentId=05T4z00001SwRal&page=0&d=/a/4z000000Qn4b/MfypY3hPDMFOTFFFkj7EyYx3lkoiomecgHpGn4rCwEM&oid=00D1a000000ZDhf&dpt=null&viewId=)

1. Click **Save** in the top right corner to confirm your changes.
2. If you used the **Clone** option instead of the Edit option, you will be asked to **Activate **the page upon saving:

  1. In the popup window, click **Activate**.
  2. Select the desired Lightning page assignment. To learn more, read this Salesforce article about [Lightning Page Activation](https://help.salesforce.com/s/articleView?id=sf.lightning_app_builder_customize_lex_pages_activate.htm&type=5).
  3. When you have made your selection, click **Close**.

> **Note:** To remove the Advisory Bar from a page layout, simply hover over the component in the page builder, click the **trash can icon** and save your changes.

##
Good to Know

- The color of the Advisory Bar is the hexadecimal value defined in your default Organization’s **Brand Color** field. If no value is entered in the field, the Advisory Bar will display in blue (#177DE9).

  - A system administrator may need to add the Brand Color field to the Organization object Page Layout for it to be visible in your environment.

#
Related Articles

[Salesforce: Introducing Lightning Web Components](https://developer.salesforce.com/docs/component-library/documentation/en/lwc)
[Salesforce: Activate Lightning Experience Record Pages](https://help.salesforce.com/s/articleView?id=sf.lightning_app_builder_customize_lex_pages_activate.htm&type=5)
