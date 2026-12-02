---
title: "Xero Integration Overview"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PyCXCA0"
keywords: "connect xero to klient, xero accounting integration, sync invoices to xero, xero setup, export invoices to xero, xero payments import, accounting software integration, link xero account, xero oauth configuration, account code mapping xero, xero sync, streamline invoicing with xero"
---

# Xero Integration Overview

> Find out how to connect Klient to your Xero account and streamline your invoicing process.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PyCXCA0)*

---

##### Table Of Contents

- [Overview](#cTcACAxV8KF)
- [Prerequisites](#cTcACAKywnM)

  - [Required Version](#cTcACAHY9Az)
  - [User Permissions](#cTcACAYc1qb)
  - [Existing Data](#cTcACAK4ivm)

- [Integration Setup](#cTcACAPDRR4)

  - [What are Named Credentials?](#cTcACANhvWw)
  - [Step 1: Create a Xero App](#cTcACA4nRrv)
  - [Step 2: Get Authentication Keys](#cTcACA0L0U5)
  - [Step 3: Create a Salesforce Authentication Provider](#cTcACAbLezJ)
  - [Step 4: Set URLs](#cTcACAXUp1F)
  - [Step 5: Create Salesforce Named Credentials](#cTcACAv58Jk)
  - [Step 6: Enable Xero in Your Environment](#cTcACAFuakZ)
  - [Step 7: Connect your Xero account to Klient](#cTcACAHzp6J)

- [Additional Klient Setup](#cTcACAj1V8S)

  - [Fields and Field Sets](#cTcACAFkvvA)
  - [Invoice Tax Picklist](#cTcACAMS3rH)
  - [Account Code Mapping Setup](#cTcACARKcrB)
  - [Currency Setup](#cTcACA2Y7gk)

- [Sync Klient Data With Xero](#cTcACANQeRQ)

  - [Invoices](#cTcACAfZElk)
  - [Payments](#cTcACAuNDQR)

    - [Sync Payments entered in Klient](#cTcACAsyvPo)
    - [Sync Payments entered in Xero](#cTcACAcLsTM)

  - [Expenses](#cTcACArJdik)
  - [Account Code Mapping](#cTcACADhAuU)

    - [Add an Account Code Mapping to a Klient Task](#cTcACABmgnt)
    - [Add an Account Code Mapping to an Invoice Item](#cTcACAHklpM)

  - [Related Articles](#cTcACAvR93P)

---

# Xero Integration Overview

# Overview

If you use **Xero **to manage your organization’s finances, Klient’s extensive integration capabilities can simplify your daily work by syncing key data between the two platforms. This helps you avoid repetitive manual tasks while ensuring that your data is always accurate and up to date in all your systems.

By connecting your accounts, you can perform the following:

  - Export Klient **Invoices**, **Vendor Invoices**, **Payments**, **Expenses** and **Accounts** into Xero
  - Import Xero **Payments** into Klient
  - Map **Invoice Items** to the proper Xero bank account

This article explains the configuration steps required to benefit from Klient’s integration with Xero.

-
-

# Prerequisites

## Required Version

This feature is available on all Klient versions.

-
-

## User Permissions

To set up the Xero integration, users need a **System Administrator** profile in both Klient and Xero.

-
-

## Existing Data

To enable this integration, you need an active **Xero** account.

-
-

# Integration Setup

There are a few configuration steps you need to perform before you can start syncing data between Klient and Xero. Here is a summary of the process:

  1. **[Set up an app on the Xero Developer platform](#Step1):** The app will access specific data in your Xero account, allowing you to share it with authorized external platforms such as Klient.
  2. **[Get authentication keys for your Xero app](#Step2):** OAuth 2.0 compliant credentials ensure a secure connection between Klient and Xero.
  3. **[Setup a Remote Site in Salesforce](#Step3): **Configuring a Remote Site allows Salesforce applications to access external websites such as Xero.
  4. **[Create an Authentication Provider in your Salesforce environment](#Step4):** Salesforce uses authentication providers to securely grant external applications access to your information.
  5. **[Create Named Credentials in Salesforce](#Step5): **A Named Credential encrypts and stores your Salesforce authentication tokens so that they can be securely shared with Xero as part of the integration.
  6. **[Enable the Xero integration in your environment](#Step6):** Before connecting your Xero account, you need to verify some custom settings.
  7. **[Connect your Xero Account to Klient](#Step7):** Once the configuration is complete, you are ready to connect your accounts!

## What are Named Credentials?

In Salesforce, a **Named Credential** is an authentication method used in various types of callouts. It helps keep sensitive information safe in communications with external systems while making callouts easier to maintain. To learn more, read [Named Credentials](https://help.salesforce.com/s/articleView?id=sf.named_credentials_about.htm&type=5) on the Salesforce help site.

Starting with **version 43**, Klient requires a new configuration for its Xero integration that uses Named Credentials. This requires retrieving information from your Xero account and entering it into Salesforce, and vice-versa. As such, when performing the steps described below, we recommend you to keep both accounts open in separate tabs, so you can easily navigate from one to the other.

If you are using an earlier version of Klient, you do not need to use Named Credentials to connect your account to Xero. [Click here](https://krowsoftware.my.site.com/customer/s/article/How-to-Setup-Xero-Get-Payment-on-Invoice) for instructions on how to configure the Xero integration with older Klient versions.

## []Step 1: Create a Xero App

The first thing you need to do in order to connect your Klient environment to Xero is to create an app on the **Xero Developer platform**.

> **Note:** If you have already created an app in your Xero account, you can skip this step and move on to [Get Authentication Keys](#Step2) below.
-
-

>

  1. Go to [https://developer.xero.com/](https://developer.xero.com/) and login using your Xero credentials.
  2. In the **My apps** tab, click **New app**.
  3. Enter a meaningful **App name**.
  4. Under **Integration type**, select **Web app**.
  5. Under **Company or application URL**, enter the domain of your Salesforce org.

    - **IMPORTANT:** You must enter a Salesforce Classic URL. In your Klient environment, click on your avatar in the top right corner, then select Switch to Salesforce Classic.
    - Example: [https://yourdomain--krow.vf.force.com/](https://yourdomain--krow.vf.force.com/)

  6. Under **Redirect URI**, add the link of your salesforce org which includes the domain name and the integration page.

    - Example: [https://yourdomain--krow.vf.force.com/apex/XeroIntegration_new](https://yourdomain--krow.vf.force.com/apex/XeroIntegration_new)

  7. Accept the terms and conditions and click **Create app**.

-

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhuk8&d=%2Fa%2F4z000000JsVj%2FO7XA8RUul5UgbAQTHO_7wT9Wv7Sb7gc.nldwzsbpJ_w&asPdf=false)

​

## []Step 2: Get Authentication Keys

Your Xero Authentication Keys are available from the app you just created:

  1. From the app you just created, go to **App Details**.
  2. Select the **Configuration** tab.
  3. Locate the **Client ID** and **Client secret**.

> **Note:** If you do not see a Client secret, click **Generate a secret** to create one.

​

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000XhukN&d=%2Fa%2F4z000000JsVo%2F372ecbkDVeEfevPLW9ZfvZDtqOINjijbaPVfBKymETM&asPdf=false)

Take note of these values as you will need to enter them into Salesforce in the next step.

-
-

## []Step 3: Create a Salesforce Authentication Provider

  1. Navigate to the **Setup** window and search for `Auth. Providers`.

![Screen Shot 2022-02-01 at 9.24.53 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000XhukS&d=%2Fa%2F4z000000JsVt%2Fs3r8xJF0XHdappcu2etGZuRJLEPlFB2TlXNX592tdnA&asPdf=false)

​

  1. Click on **New** to create an Auth. Provider:

    - Select **Open ID Connect** as a **Provider Type**.
    - Give a meaningful **Name** to your Auth. Provider.
    - Under **Consumer Key**, enter the **Client ID** from your Xero account.
    - Under **Consumer Secret**, enter the **Client Secret** from your Xero account.
    - For the **Authorize Endpoint URL**, enter [`https://login.xero.com/identity/connect/authorize`](https://login.xero.com/identity/connect/authorize)
    - For the **Token Endpoint URL**, enter `[https://identity.xero.com/connect/token](https://identity.xero.com/connect/token)`
    - Set **Default Scopes** to `openid profile email accounting.transactions accounting.contacts accounting.settings offline_access`

  2. Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000XhukX&d=%2Fa%2F4z000000JsVy%2FWSXLfjTXvKkzjaXhnIsOcDARTy5I_DN0yYZMzpMxu2M&asPdf=false)

​

## []Step 4: Set URLs

After creating the Auth. Provider, Salesforce will automatically generate a URL that needs to be added in Xero.

  1. Go to the Auth. Provider you just created and, in the **Salesforce Configuration** section, locate the **Callback URL**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhukc&d=%2Fa%2F4z000000JsW3%2FNoY03YDMnMCY2sPVhPxHaVMFvCn6P.hKBQE6_PbbHoU&asPdf=false)

​

  1. Back into your Xero App, click **Add another URI**.

    - If you accidentally closed the window, go to [https://developer.xero.com/](https://developer.xero.com/), then navigate to **My Apps > [Name of your app] > Configuration**.

  2. Copy-paste the **Callback URL** from step 1.
  3. Click **Save**.

## []Step 5: Create Salesforce Named Credentials

You need to create two sets of Named Credentials in Salesforce. The only difference between the two is the Label and the URL.

  1. In Salesforce, navigate to **Setup > Named Credentials**.
  2. Click **New Legacy**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhukh&d=%2Fa%2F4z000000JsW8%2FyVSgtURhlpjUaJft4iET2Mx.OewlQF0OXZCbNcAJ8bw&asPdf=false)

  1. Under **Label**, enter a significant name for your Named Credential (e.g. Xero Integration).

    - The first Named Credential will be used to to establish a connection between the platforms.
    - The second Named Credential will be used to share data between the platforms.

  2. Enter the **URL**:

    - For the first Named Credential, use `[https://api.xero.com/connections](https://api.xero.com/connections)`
    - For the second Named Credential, use `[https://api.xero.com/api.xro/2.0/](https://api.xero.com/api.xro/2.0/)`

  3. In the **Identity Type** picklist, select **Named Principal**.
  4. Set the **Authentication Protocol** to **OAuth 2.0**.
  5. For **Authentication Provider**, click the magnifying glass icon and select the Auth. Provider you set up in the previous section.
  6. Click **Save**.

This will authenticate Klient with Xero and the following screen should appear:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhukm&d=%2Fa%2F4z000000JsWD%2F6Xcz44NSfI26yndH2_qc2RLDjl7YcnY3q.lN3UFRDu4&asPdf=false)

​

Click **Allow access**. You will be taken back to the **Named Credentials** screen. The **Authenticated Status** should read **Authenticated**, indicating that the connection was successful:

-
-

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhukr&d=%2Fa%2F4z000000JsWI%2FzL.xNiXC3qQJl0rPx1jUGXCa7zJ5DfUpJrZ.QxhlNk0&asPdf=false)

​

Once you have created the first set of Named Credentials, repeat these steps to create the second one, using the other URL specified at step 4 of these instructions.

-
-

## []Step 6: Enable Xero in Your Environment

Before the final step of the integration, you must configure your Klient custom settings to enable the connection with Xero.

Go to **Setup > Custom Settings > Klient Invoice** and make sure that **Enable Xero Integration** is checked.

-
-

![cs.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhukw&d=%2Fa%2F4z000000JsWN%2F5GDLmpaO5e9Bnrr8AQjjGzP4ikIvMILOkKyA4zjusdk&asPdf=false)

-
-

## []Step 7: Connect your Xero account to Klient

  1. In the **App Launcher**, search `Integration Hub`.
  2. On the next screen, select **Xero**.
  3. Click **New** and fill out the integration form:

    - Under **Named Credential**, select the first Named Credential you created under [Create Salesforce Named Credentials](#Step5).
    - Under **Named Credential for Data**, select the second Named Credential you created.

  4. Click **Authorize**.

A success message will appear, prompting you to select default integration settings:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhul1&d=%2Fa%2F4z000000JsWS%2F6dxiNSTaHl1hiQSbkBYBz9eGJUNyM5OEVvIznhm4asQ&asPdf=false)

  1. Select the default values in the **Default Invoice Account**, **Default Expense Account**, **Default Expense User** and **Default Payment Account** drop-down menus.

    - Available accounts correspond to values in your **Xero Chart of Accounts**. Available Users correspond to users in your Xero organization.

  2. Click **Save**.

A new line will appear under **Authorized Xero Organization(s)**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhul6&d=%2Fa%2F4z000000JsWX%2Fq.VDCd.KnhoD2I4VTO960YsFisMCWQ.F1JRw43DMWo4&asPdf=false)

-
-

# Additional Klient Setup

## []Fields and Field Sets

When you sync your Klient data with Xero, some object fields display the ID of the corresponding Xero record, for easy reference. Since these fields may not be added to the default page layouts, it is highly recommended to add them, in order to fully benefit from the connection between the two platforms.

[Click here](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions and refer to the fields in the following table:

| **Object Name** | **Element Type** | **Label** |
| --- | --- | --- |
| Invoice | Button | Get Xero Payments |
| Invoice | Field | Xero Invoice Id |
| Invoice | Field | Sync Message |
| Vendor Invoice | Field | Xero Reference Id |
| Organization | Field | Accounting Company ID |
| Organization | Field | Xero Organization |
| Expense | Field | Xero Id |
| Expense | Field | Sync Result |
| Payment | Field | Payment ID |
| Invoice Line Item | Field | Account Code Mapping |
| Invoice Expense Item | Field | Account Code Mapping |
| Invoice Fixed-Fee Item | Field | Account Code Mapping |
| Invoice Additional Item | Field | Account Code Mapping |
| Vendor Line Item | Field | Account Code Mapping |
| Vendor Expense Item | Field | Account Code Mapping |
| Vendor Additional Item | Field | Account Code Mapping |
| Xero Integration Detail | Field | Enable Get Payment from Xero |
| Xero Integration Detail | Field | Last Xero Sync Date |

## Invoice Tax Picklist

When syncing Invoices, sales tax will be applied in Xero based on account code and/or a specific Tax Type. As part of this process, the value selected in the Klient Invoice related items **Tax Type** field must correspond to a **Tax Type** in your Xero account. This can be done by editing the Tax Type picklists to match the exact names of applicable Tax Types in Xero. If no Tax Type is specified at the line level, Xero will use the default Tax Type for the selected Account Code.

Follow the instructions in [this help article](https://krowsoftware.my.site.com/customer/s/article/Update-the-Picklist-Values-of-a-Field) to update the values of the **Invoice and related item** object’s **Tax Type** picklist. As a reference, use the list of [Xero default Tax Types](https://developer.xero.com/documentation/api/accounting/types#tax-types), or look for your custom Tax Types.

-
-

## []Account Code Mapping Setup

In Klient, the Account Code Mapping object is used to establish a link between a Klient Invoice item and a Xero General Ledger (GL) account. It stores the Id of a GL account from your Xero Chart of Accounts. Then, when you add an Account Code Mapping record to an Invoice Item in Klient, the amount for that item is routed to the corresponding item (and GL account) in Xero.

[Click here](https://krowsoftware.my.site.com/customer/s/article/Account-Code-Mapping-Object) for more information about the Account Code Mapping object in Klient.

You should create one Account Code Mapping record for each Xero account that you intend to use with Klient. Each account’s code can be found in your Xero **Chart of Accounts**, under the **Code** column.

​

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000XhulB&d=%2Fa%2F4z000000JsWc%2FrzJ68EGbQ0c_T0bXvsBjR.MOwzNekStHBgkpMsELt6k&asPdf=false)

​

Here is how you can create an Account Code Mapping in Klient:

  1. In the **App Launcher**, search for **Account Code Mapping**.
  2. Click **New**.
  3. Give your **Account Code Mapping** a significant Name and, optionally, add a **Description**.
  4. In the **Account Code field**, enter the Account code of the desired Xero account.
  5. Click **Save**.

## Currency Setup

In order to sync financial data between Klient and Xero, you need to make sure that the corresponding organizations are using the same currency in both accounts.

Here is how you can verify the currency associated with your organization in Klient:

  1. In the **Klient App Launcher**, search for `Organizations`., then select the desired organization in the List View.
  2. Under **Invoice Config**, locate the **Currency** field.
  3. Click the **pencil icon** next to the field to update it, as required.
  4. Click **Save**.

Next, verify the currency used in Xero:

  1. Click on the name of your organization in the top left corner, then select **Settings**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000XhulG&d=%2Fa%2F4z000000JsWh%2FWkKjnJxizr.7HEaScBjUki8P8UF9Pd2g9B6wkeAcKF0&asPdf=false)

​

  1. Click on **Currencies**.
  2. On the next screen, you will see a list of all currencies used by your organization. If you do not see the same currency you specified in Klient, click **Add Currency**.
  3. In the drop-down menu, select the corresponding currency, then click **Add Currency**.

# Sync Klient Data With Xero

When you connect your Klient environment to Xero, some key data from your Klient records is sent over to Xero, and vice versa. The sections below describe how specific fields of relevant Klient objects are mapped in Xero.

-
-

## Invoices

To send an Invoice created in Klient over to your Xero account:

  1. In Klient, open an existing **Invoice** record or create a new one.
  2. In the **Taxes** section, select the applicable **Tax** type.
  3. Set the Invoice’s Status to **Posted**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000XhulL&d=%2Fa%2F4z000000JsWm%2FpQUucsOKOBRfLkyUPYEaFjb9s1PVW5tYm_zoqqDOEIc&asPdf=false)

This triggers the following actions:

  - A new **Invoice** record is created in Xero using the values of the Klient Invoice as described in the table below.

    - Xero **Items** are also created for all Klient Invoice Items related to the Invoice.

  - Xero looks for a **Customer Contact** record that corresponds to the Invoice’s related **Account**:

    - If the related Klient **Account Name** matches an existing Contact’s **Name** in Xero, the new Invoice will be related to that Contact.
    - If the related Klient **Account Name** does not match an existing Contact in Xero, a new Contact will be created with the information described in the table below, and the Invoice will be related to that Contact.

  - Once the Invoice is synced, some fields in the **Accounting** section will be updated in Klient:

    - **Xero Invoice ID** will indicate the ID of the corresponding Invoice in your Xero account.
    - If any issue occurs during the sync, an error message will display in the **Sync message** field.

| **Xero​** | **Klient​** |  |  |
| --- | --- | --- | --- |
| **Object** | **Field Name** | **Object** | **Field Name or Value** |
| Invoice | Currency Code | Invoice | Currency |
| Invoice | Contact Name | Invoice | Account |
| Invoice | Date | Invoice | Invoice Date |
| Invoice | Due Date | Invoice | Due Date |
| Invoice | Invoice Status | ​ | Authorised |
| Invoice | Line Amount Types | ​ | Exclusive |
| Item​​​ | Description​​​ | Invoice Line Item | Date + Resource Name + Task Name + Line Item Name |
| Invoice Expense Item | Expense Type + ": Expense" |  |  |
| Invoice Fixed-Fee Item | Task Name + ": Fixed Fee" |  |  |
| Invoice Additional Item | Description + ": Additional Item" |  |  |
| Item​​​ | Quantity​​​ | Invoice Line Item | Hours |
| Invoice Expense Item | 1 |  |  |
| Invoice Fixed-Fee Item | 1 |  |  |
| Invoice Additional Item | 1 |  |  |
| Item​​​ | Unit Amount​​​ | Invoice Line Item | Bill Rate |
| Invoice Expense Item | Amount |  |  |
| Invoice Fixed-Fee Item | Amount |  |  |
| Invoice Additional Item | Amount |  |  |
| Item​​​ | Line Amount​​​ | Invoice Line Item | Total Amount​​​ |
| Invoice Expense Item |  |  |  |
| Invoice Fixed-Fee Item |  |  |  |
| Invoice Additional Item |  |  |  |
| Item​​​ | Tax Amount​​​ | Invoice Line Item | Total Tax Amount​​​ |
| Invoice Expense Item |  |  |  |
| Invoice Fixed-Fee Item |  |  |  |
| Invoice Additional Item |  |  |  |
| Contact | Name | Account | Name |
| Contact | Billing Address | Account | Billing Address |
| Contact | Delivery Address | Account | Shipping Address |

## Payments

Klient’s Xero integration allows you to decide which platform will become your source of Payment data. In other words, you can decide whether you prefer inputting payment details in Xero and sending them over to Klient, or vice-versa.

The sync direction is determined by a key setting at the integration level:

  1. In the **App Launcher**, search for `Integration Hub`.
  2. Select Xero.
  3. Under **Integration Details**, verify the setting for **Enable Get Payment from Xero**:

    - **Check** the box if you wish to sync Payments from Xero to Klient.
    - **Uncheck** the box if you wish to sync Payments from Klient to Xero.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000XhulQ&d=%2Fa%2F4z000000JsWr%2FVcQmsXssHQJGqhPDxQtD8BjmFNJz6JIaxvfc019Zuz4&asPdf=false)

​

  1. Click **Save**.

> **Note:** This setting only affects Payments and does not impact your ability to sync **Invoices** with Xero.
-
-
-

>

### Sync Payments entered in Klient

When **Enable Get Payment from Xero **is disabled as described above, payments entered in Klient are automatically synced with Xero for Invoices whose status is set to **Posted**.

Syncing a Klient Payment triggers the creation of a new **Payment** record in your Xero account. The Payment’s fields are populated with values from the Klient Payment record, as described in the table in the next section.

​

> **Note:** Any Payment entered in Klient while the **Enable Get Payment from Xero **setting is checked will not sync with Xero, even if you uncheck the setting afterwards. You will need to add those Payments manually in Xero.
-
-
-

>

### Sync Payments entered in Xero

###

If you prefer entering your customer payments directly into Xero, you can easily import those payments into Klientto keep your data up to date:

  1. Make sure the **Enable Get Payment from Xero **setting is checked as explained above.
  2. In Xero, go to **Business > Invoices** and select the desired Invoice.
  3. Click the **Add Payment** button in the top right corner.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000XhulV&d=%2Fa%2F4z000000JsWw%2FnL6rUapNSjDvt.gdUWTFohf1rz.zag1nmb2e5urBxZ4&asPdf=false)

-
-

  1. In the popup window, enter the **Payment Date**, **Account** and **Amount**, then click **Add**.

    - A message will appear on the screen indicating that the payment has been entered successfully.

  2. In Klient, navigate to the corresponding Invoice record and click **Get Xero Payments**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhula&d=%2Fa%2F4z000000JsX1%2Fn5zFfuOOPeCYYdlSbe8U8Tr1U6ZpwCxaGmnOG5OP16Y&asPdf=false)

A new tab opens, indicating that the payment(s) have synced successfully, triggering the following actions on the Invoice record:

  - A new **Payment** record is created and added to the Invoice’s related list. The Payment’s fields are populated with values of the Xero Payment as described in the table below.
  - The **Balance** and **Paid** fields are updated, taking the payment amount into consideration.

| **Xero​** | **Klient​** |  |  |
| --- | --- | --- | --- |
| **Object** | **Field Name** | **Object** | **Field Name or Value** |
| Payment | Contact | Payment | Account |
| Payment | Payment Date | Payment | Payment Date |
| Payment | Due Date | Invoice | Due Date |
| Payment | Payment Amount | Payment | Payment |

## Expenses

Once approved, Expenses logged in your Klient environment are automatically synced with your Xero account, triggering the following actions:

  - A new **Bill** is created in Xero using the values of the Klient Expense as described in the table below.

    - Xero **Items** are created for all Klient Expense Lines in the Klient Expense Report.
    - The Xero Account for each Bill Item is determined as follows:

      - If the corresponding Expense Line is marked as Reimbursable, the related Expense Type’s **Reimbursable Account Code** will be used.
      - If the Expense Line is not Reimbursable or if the Expense Type does not have a set Reimbursable Account Code, the Expense Type’s **Account Code** will be used.
      - If the Expense Type does not have a set Account Code, the **Default Expense Account** defined in the Xero integration settings in Klient will be used.

  - Xero looks for a **Supplier Contact** record that corresponds to the Expense’s **Project Resource**:

    - If the related Klient Project Resource’s Name matches an existing Contact’s Name in Xero, the new Invoice will be related to that Contact.
    - If the related Klient Project Resource does not match an existing Contact in Xero, a new Contact will be created with the information described in the table below, and the Bill will be related to that Contact.

  - In the Klient Expense record, the **Xero ID** will indicate the ID of the corresponding Bill in your Xero account.

| **Xer​o<br>** | **Klient​** |  |  |
| --- | --- | --- | --- |
| **Object** | **Field Name** | **Object** | **Field Name or Value** |
| Bill | From | Expense | Project Resource |
| Bill | Reference | Expense | Expense Report ID |
| Bill | Date | Expense | Expense Report Date |
| Bill | Due | Expense | Total Amount |
| Item | Description | Expense Line | Date + Type + Expense Line ID |
| Item | Quantity | ​– | *1* |
| Item | Unit Price | Expense Line | Pre-Tax Amount |
| Item | Tax | Expense Line | Tax Amount |
| Item | Amount | Expense Line | Total Amount |
| Contact | Name | Expense | Project Resource |

## Account Code Mapping

Specifying Account Code Mappings for your Invoice and Vendor Invoice items allows you to associate the related payments with the correct GL account in Xero. This means that, even within the same Invoice, each item can be routed to a different account once paid and processed.

Once your Account Code Mappings are created (see [Account Code Mapping Setup](#AccountCodeMappingSetup) above), you can add them to Klient Tasks or to any type of Invoice or Vendor Invoice item.

If you do not specify an Account Code Mapping for an Invoice item or Vendor Invoice item, the value set for the corresponding Klient Task will be used. If no such value is set for the task, the system will use the default accounts defined for your Xero integration settings in Klient.

-
-
-
-

### Add an Account Code Mapping to a Klient Task

When an Account Code Mapping is specified for a Klient Task, it is automatically added to all **Invoice Line Items** created from Timesheet Splits logged against this task.

  1. Open the desired **Klient Task** record, or create a new one.
  2. Click the pencil icon next to the **Account Code Mapping** field.

    - If you do not see the Account Code Mapping field, refer to [Fields and Field Sets](#FieldsAndFieldSets) above for instructions on adding it to the page layout.

  3. Select the desired **Account Code Mapping** record.
  4. Click **Save**.

​

To save time, you can also follow the same procedure to add the Account Code Mapping to a **Template Task** or to a Task related to a Project Template. All Klient Tasks cloned from a template will be associated with the specified Account Code Mapping.

-
-

### Add an Account Code Mapping to an Invoice Item

Account Code Mappings can also be specified individually for Invoice Items of any type:

  1. Open the desired **Invoice** record, or create a new one.

    - Read [Generate Customer Invoices](https://krowsoftware.my.site.com/customer/s/article/Generate-Customer-Invoices) for more information.

  2. In the **Related** tab, click on the desired **Invoice Line Item**, **Invoice Expense Item**, **Invoice Fixed-Fee Item** or **Invoice Additional Item**.
  3. Click the pencil icon next to the **Account Code Mapping** field.

    - If you do not see the Account Code Mapping field, refer to [Fields and Field Sets](#FieldsAndFieldSets) above for instructions on adding it to the page layout.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xhulf&d=%2Fa%2F4z000000JsX6%2F7_DDAe5er7JuHBrtbYTl7631FKxouOSASDAjtOt0jAM&asPdf=false)

  1. Select the desired **Account Code Mapping** record.
  2. Click **Save**.

When an Invoice is marked as **Posted** in Klient, any Invoice item with a specified Account Code Mapping is identified with the corresponding GL account when synced with Xero. Then, the revenues and payments associated with each item are routed accordingly.

-
-

# Related Articles

[Connect Klient to Your Accounting System](https://krowsoftware.my.site.com/customer/s/article/Connect-Klient-to-Your-Accounting-System)

[Account Code Mapping - Object](https://krowsoftware.my.site.com/customer/s/article/Account-Code-Mapping-Object)
