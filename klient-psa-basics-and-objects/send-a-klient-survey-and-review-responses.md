---
title: "Send a Klient Survey and Review Responses"
type: "Help Article"
feature: ""
category: ""
published: "2023-09-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PxusCAC"
keywords: ""
---

# Send a Klient Survey and Review Responses

> Send your customized Klient Surveys to customers and analyze their responses in order to make better business decisions.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PxusCAC)*

---

##### Table Of Contents

- [Overview](#WXNACAQKUsb)
- [Prerequisites](#WXNACAUqz5N)

  - [Required Version](#WXNACAZUqvu)
  - [User Permissions](#WXNACA0BLQv)
  - [Custom Settings and Configuration](#WXNACA2XFL3)
  - [Existing Data](#WXNACAU1ebZ)

- [Send a Klient Survey](#WXNACAYzU2B)
- [Review Responses](#WXNACAjEzG7)

  - [Klient Survey Objects](#WXNACAxyEjw)
  - [Resend a Survey](#WXNACA4hPU5)
  - [Review Survey Answers](#WXNACALq1jO)

- [Related Articles](#WXNACAYUyjs)

---

# Send a Klient Survey and Review Responses

# Overview

Asking the right questions is a crucial part of the survey process, but it is equally important to make sure those questions are asked to the right people – and at the right time. Even more crucial is how you interpret the results.

With Klient, you can send surveys by email to your contacts in a few easy steps, and gather results directly in the platform. We also provide you with all the tools you need to extract insightful data from responses and turn this data into informed business decisions.

This article explains how to send surveys to your users, and then look at the responses. Read on to find out everything you need to know.

# Prerequisites

## Required Version

This feature is available as of **Klient version 35.3.10**. However, some elements presented in this article may not be available on versions prior to **Klient v48.3**. See the **Notes for earlier Klient versions** below for more details.

​

## User Permissions

To send a Klient Survey, users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

## Custom Settings and Configuration

Make sure that Klient Surveys have been properly configured by a system administrator in your environment. Read [Configure Klient Surveys](https://krowsoftware.my.site.com/customer/s/article/Configure-Klient-Surveys) for more details.

## Existing Data

In order to send a Klient Survey, you will need the following data in your Klient system:

- At least one **Klient Survey** record
- At least one **Survey email template** (you can use Klient’s default template)
- At least one **Contact** record

​

# Send a Klient Survey

There are two places from which you can send surveys: the **Klient Project record page**, and the **Account record page**. The Klient Survey will be linked to whichever record you choose to send it from.

When you send a Klient Survey from an **Account’s page**, all Contacts related to that Account appear in the list of available contacts to whom you can email the survey. If you send it from a **Klient Project’s page**, the list includes all Contacts related to the Account associated with the project as well as the Billing Contact, who is pre-selected in the recipient list.

It is recommended to send a survey from a Klient Project if you want to get feedback about that specific project. If you are gathering general impressions about your overall organization, you should send the survey from an Account.

Here is how you can send a Klient Survey:

1. Navigate to the desired **Klient Project** or **Account** record.
2. In the toolbar drop-down menu, select **Send Survey**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrHKn&d=%2Fa%2F4z000000JsJi%2F4HHvY23bWpI2ia2OI1B3a0vjQRTlFjZuN5paPBFIEMQ&asPdf=false)

1. In the next screen, select an **Email template** and a **Survey**.
2. Check the desired contact(s) in the **Contact List**, then use the arrows to move them to the **Selected Contact** field.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrHKo&d=%2Fa%2F4z000000JsJj%2Fr5CL4W0F5.dpwIKuFKv052GXlTYrI0Ovwv6XqhVT9es&asPdf=false)

1. Optionally, you can send the survey to other parties by entering their address in the **Additional Email** field.

  - You can type multiple email addresses in this field by separating them with commas.
  - ***Note:** Some merge variables related to Contacts will not display any data when the email is directly sent to an address. Make sure to use an appropriately configured email template if you plan to send surveys to email addresses.*

2. Click **Send Survey**, review the information in the popup window, then click **Send**.

​

> **Note: **If a survey recipient is unable to access your survey from the email they receive, it might be because the **Survey Site Guest User** profile has not been properly configured in your Klient environment. Ask a System Administrator to review [these configuration steps](https://krowsoftware.my.site.com/customer/s/article/Configure-Klient-Surveys#EQZACAdieNu) from our Klient Survey Configuration help article.

#

# Review Responses

## Klient Survey Objects

In Klient, there are several custom objects that come into play in the survey process. It is important to understand how these objects interact with each other when working with surveys.

When you send a survey, a **Klient Survey Response** record is instantly created for each survey recipient. Then, for each answer provided by the recipient for a specific question, the system generates a **Klient Survey Answer** record linked to the corresponding survey response, survey question, and recipient.

You can access Klient Survey Response records from the **Related** tab of the corresponding **Klient Survey** record:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrHKs&d=%2Fa%2F4z000000JsJn%2FjD.SHFMItxmN1fA12s7n3zbjKeoBgdQpIhKXRZxNMfY&asPdf=false)

​

By default, the **Related** tab only displays the ID field of related records. It is possible to select other object fields to add as columns in these lists. Read [Customize Related Lists](https://help.salesforce.com/s/articleView?id=sf.customizing_related_lists.htm&type=5) on the Salesforce Support site for further instructions.

The presence of a survey response in the list does not necessarily mean that the related recipient has submitted a response. To find out, click on the Survey Response record’s name to open it, then verify the **Status** field:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrHKx&d=%2Fa%2F4z000000JsJs%2F_WZ5XaT4X4dtls1xrWco6rN63Zbv4MlkJtLVVII1DX8&asPdf=false)

- If the Status is set to **Sent**, the recipient has not yet clicked the link in the survey email.
- If the Status is set to **Draft**, the recipient has opened the survey and has begun answering, but has not submitted their response yet.
- If the Status is set to **Completed**, the recipient has submitted their response to the survey.

​

## Resend a Survey

In order to drive participation, you can send recipients a reminder email if they have not responded to your survey after some time:

1. Navigate to the desired **Klient Survey** record.
2. In the **Related** tab, click on the desired **Survey Response** record.
3. Click the **Resend Survey Invitation** button in the top right corner.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrGxW&d=%2Fa%2F4z000000JsJx%2FoynwQ3Y7I.NmKuU8UppWHo082_9SvlH_H9GFmYWXZ2s&asPdf=false)

1. In the popup window, click **OK**.

The survey email will be resent to the recipient associated with this response.

If you resend a survey email to a recipient who has already submitted a response, a new Klient Survey Response record will be created and linked to the recipient’s new answers.

## Review Survey Answers

You can view a respondent’s survey answers individually in the **Related** tab of the corresponding Klient Survey Response record:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrHL2&d=%2Fa%2F4z000000JsK2%2FA8nXL84q5qNhKNM59WNeamZi_hIEGNRiH5DKNu_dx.4&asPdf=false)

Click each answer to review its details.

Another great way to monitor your survey results is to create **Reports**. The predefined **NPS Survey Response** report is available out of the box to users who need to keep track of their Net Promoter Score.

Several report types involving survey objects are also available in Klient:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000VrHL7&d=%2Fa%2F4z000000JsK7%2FvhnuHyfJXYJ30mmo5v244ipDANaWZJS.xNDdnpgWglQ&asPdf=false)

​

To learn more about creating reports, read [Reports](https://help.salesforce.com/s/articleView?id=sf.rd_reports_overview.htm&type=5) on the Salesforce support site.

# Related Articles

[Configure Klient Surveys](https://krowsoftware.my.site.com/customer/s/article/Configure-Klient-Surveys)

[Create a Klient Survey](https://krowsoftware.my.site.com/customer/s/article/Create-a-Klient-Survey)
