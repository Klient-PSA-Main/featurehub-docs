---
title: "Send an Invoice PDF to Your Customer"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxI9CAK"
keywords: "send invoice to client, email invoice pdf, share invoice with customer, download invoice, deliver invoice, invoice pdf to customer, mail the invoice, attach invoice pdf, generate and send invoice, provide invoice to client, billing document to customer, invoice email cc, cc address, default cc, copy invoice email, additional email"
---

# Send an Invoice PDF to Your Customer

> Once your invoice is finalized, generate a professional-looking PDF and send it to your customer in a few clicks.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxI9CAK)*

---

##### Table Of Contents

- [Overview](#MGEACAjcGqI)
- [Prerequisites](#MGEACAFOCuQ)

  - [Required Version](#MGEACAAXaVz)
  - [User Permissions](#MGEACAJemzZ)
  - [Existing Data](#MGEACAVLYpR)

- [Generate the Invoice PDF](#MGEACA5ZOiJ)
- [Share the Invoice PDF](#MGEACAwu17c)

  - [Send the Invoice PDF by Email](#MGEACAIr2xG)
  - [Save the Invoice PDF in the Related Files](#MGEACA6m6eq)
  - [Download the Invoice PDF on Your Device](#MGEACAo46fy)

- [Related Articles](#MGEACAzh9TF)

---

# Send an Invoice PDF to Your Customer

# Overview

Your Klient environment has everything you need to manage your projects’ billing and payments, from default cost and bill rates to hours and expense tracking. The platform also allows you to generate a **PDF file** of any invoice directly from the Invoice Details page. All it takes is a few clicks to create an accurate, professional-looking invoice PDF that only shows the information you want to share with your customer, keeping your sensitive data safe.

It is also just as easy to **email **your Invoice PDF from the platform, thus leaving a trail of your communications with the customer attached to the Klient invoice.

In this article, you will find instructions to generate an invoice PDF and share it with your customer.

# Prerequisites

## Required Version

This feature, as described in this article, is available starting with **Klient version 47** as a beta release, and in **Klient version 48.8 and later **as a generally available feature. Some limited functionnalities are available on earlier versions. See the **Notes for earlier Klient versions** below for more details.

## User Permissions

To generate and send Invoice PDFs, users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient Admin

## Existing Data

In order to generate an Invoice PDF, you will need the following data in your Klient system:

- At least one **Invoice** record with related **Invoice Items** of any type
- At least one **Organization** record related to that Invoice

# Generate the Invoice PDF

You can generate a PDF version of an Invoice directly from its **Details page**. Once the record has been created and thoroughly reviewed, click the **Preview PDF** button in the Invoice toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002DZEy&d=%2Fa%2FN30000001Ugn%2FSL6vFSa2GJwP0dSDpOsezwyLeRlzKxRRdsUILZ6J.gc&asPdf=false)

> **Note for earlier Klient versions:** In some Klient versions prior to v48.8, click the **Generate PDF** button to create an Invoice PDF. Some functionalities may vary.

​

The Invoice PDF will open in a new tab for you to review:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002DSOp&d=%2Fa%2FN30000001UiP%2F7ptailqGs9n0S_W.jwlitiWdBOi7m_.4ooYKYLtWBs8&asPdf=false)

The general appearance and layout of the PDF are controlled by the **Invoice Formatting** settings of the Invoice record itself. These settings are described in detail in our [Customize the Invoice PDF](https://klient.quip.com/8kZLAVPggV6Z) help article.

The Invoice PDF directly reflects the field values, settings, and related Invoice Lines of the corresponding Invoice record. Consequently, if you make changes to the record, for example, modifying the **Due Date** or writing off Invoice Lines, these changes will directly apply to the PDF preview. Simply refresh the Invoice record tab and click **Preview PDF** again to display the updated Invoice PDF.

You can edit the invoice and preview the updated PDF as many times as needed.

# Share the Invoice PDF

Once you are satisfied with your preview file, you can save and share it by using the buttons at the top of the page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002DSqG&d=%2Fa%2FN30000001Uk1%2FItixW8KVtEJqiz3x0IO05lGPpzWyIt8v2zqKHBox_9M&asPdf=false)

There are different ways to generate the Invoice PDF:

- Send it by email
- Save it in the record’s Files
- Download it on your device

​

Whichever option you select, the Invoice PDF will be generated as it appears in the preview, using the following name format: **[Account Name] #[Invoice number] - [Creation Timestamp]**.

## Send the Invoice PDF by Email

The **Email** button opens a popup where you can send the Invoice PDF by email directly from the platform:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002DVTB&d=%2Fa%2FN30000001Uld%2Fcge.ieoTHoX0.gTEFhd7vCt4xmFFnIY5Spoj06qDOpw&asPdf=false)

​

1. Select the desired **Email Template** in the drop-down menu.

  - To learn more about working with templates, read the [Email Templates](https://help.salesforce.com/s/articleView?id=sf.email_templates_lightning_parent.htm&type=5) documentation on the Salesforce support site.

2. Add the desired contacts to the **Selected Contacts** list.
3. If desired, enter other email addresses in the **Additional Email** field, separated with commas. These addresses are sent as **Cc** recipients: you will see them in the **Cc** field on the next screen.

  - ***Note:** Klient does not save a default Cc address. Enter it each time you email an invoice.*

4. Click **Next**.

  - ***Note:** Clicking **Next** will automatically generate the Invoice PDF, attach it to the email and save it in the Invoice record’s related Files.*

5. On the next screen, check the sender address and the recipients. **To** lists the contacts you selected; you can still add or change **Cc** addresses and add **Bcc** addresses. Review the email body, then click **Send**.

​

Keep in mind that the Invoice record’s **Status** does not automatically update once the email is sent. You need to update the Invoice status manually to indicate that the invoice has been sent to the customer.

![Image](https://krowsoftware.file.force.com/sfc/dist/version/renditionDownload?rendition=ORIGINAL_Gif&versionId=068N3000002DpOX&operationContext=DELIVERY&contentId=05TN3000002ouSe&page=0&d=/a/N30000001Us5/vEUdcXMstORbnqEknTiFMDkOhJK31Y_TVN.dmc62a2I&oid=00D1a000000ZDhf&dpt=null&viewId=)

​

## Save the Invoice PDF in the Related Files

The **Save to Files** button generates the PDF file and adds it to the **Files** related list of the Invoice record:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000002DmC9&d=%2Fa%2FN30000001Uor%2FddDs8RlaTomuMI7mcc1FhNuAXl4Jl2pkFRdkPCUCoM8&asPdf=false)

​

By default, the creator of the Invoice PDF is the only user who can view and access it. However, you can share the file with other users:

1. Click the name of the desired PDF in the **Files** related list.

  - If required, click **View All** to open the complete list.

2. Click the **Share** button in the PDF toolbar at the top of the screen.
3. In the **Share With** field, type the name of one or several users to add them.
4. Specify whether you want to give those users a **Viewer** or **Collaborator** access.

  - **Viewer** sharing gives users a read-only access, while **Collaborator** sharing allows users to edit (rename), download and delete the file.

5. Click **Done**.

> **Note:** If you share an Invoice PDF with a user who is assigned the **Klient User No Currency** Permission Set Group, they will be able to view the PDF, including any currency data it contains.

​

Note that saving a new version of the Invoice PDF in the related Files will not overwrite existing previous versions. To avoid confusion, we recommend that you delete all unnecessary versions.

## Download the Invoice PDF on Your Device

Lastly, the **Download** button allows you to generate the Invoice PDF and save it on your device, where you can share it with external customers and stakeholders.

> **Note:** Downloading the Invoice PDF on your device will not save it in the record’s related files.

#

# Related Articles

[How to Use the Multi-Lingual PDF Invoice](https://krowsoftware.my.site.com/customer/s/article/How-to-Use-the-Multi-Lingual-PDF-Invoice)

[Customize the Invoice PDF](https://krowsoftware.my.site.com/customer/s/article/Customize-the-Invoice-PDF)
