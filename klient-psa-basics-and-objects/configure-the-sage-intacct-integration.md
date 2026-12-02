---
title: "Configure the Sage Intacct Integration"
type: "Help Article"
feature: ""
category: ""
published: "2024-09-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000031XRKAY"
keywords: ""
---

# Configure the Sage Intacct Integration

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000031XRKAY)*

---

##### Table Of Contents

- [Prerequisites](#FXAACAapPjk)

  - [Required Version](#FXAACAlNN8I)
  - [User Permissions](#FXAACABclIo)
  - [Existing Data](#FXAACAoqr4C)

- [Integration Setup](#FXAACAhBb7m)

  - [Fields and Page Layouts](#FXAACAiIL7w)
  - [Remote Site](#FXAACASFqQU)
  - [Web Services Authorization](#FXAACAg41DE)
  - [Web Service User](#FXAACAeEVUe)
  - [Currencies](#FXAACA5sjM6)
  - [Payment Terms](#FXAACAMvqzk)
  - [Organizations](#FXAACAZajed)
  - [Project Types and Statuses](#FXAACAsCial)

    - [Add Klient Project Types to Sage Intacct](#FXAACApqdBd)
    - [Add Klient Project Statuses to Sage Intacct](#FXAACAMqc0l)

  - [Task Statuses](#FXAACAZaqik)
  - [Expense Types](#FXAACAMUNEJ)
  - [Account Code Mapping](#FXAACAaIFur)
  - [Integration Hub](#FXAACAW2SA2)

    - [Good to Know:](#FXAACAbc7cd)

  - [Related Articles](#FXAACApwkkN)

---

# Configure the Sage Intacct Integration

If you manage your organization’s finances with **Sage Intacct**, Klient offers powerful integration capabilities that can help you keep your data up to date on both platforms. By connecting Klient to your Sage Intacct account, you can sync key information, thus reducing the need for error-prone manual data entry.

​

Our Sage Intacct integration allows you to sync records from the following Klient objects:

  - Accounts
  - Organizations
  - Invoices
  - Vendor Invoices
  - Expenses
  - Klient Projects
  - Project Assignments
  - Klient Tasks
  - Task Assignments
  - Project Resources

​

Before you can benefit from our integration with Sage Intacct, you must perform some configuration steps in your Salesforce environment. Read on for more details about connecting Klient to your Sage Intacct account.

# Prerequisites

## Required Version

This feature is available as of Klient v49.2.2. However, some elements presented in this article may not be available in earlier versions. See the **Notes for earlier Klient versions** below for more details.

## User Permissions

To set up the Sage Intacct integration, Users need a **System Administrator** profile in both Klient and Sage Intacct. They also need to be added to the **Klient Admin** permission set group in Klient.

## Existing Data

To enable this integration, you need an active **Sage Intacct** account.

# Integration Setup

There are a few elements you need to configure before you can start syncing your data with Sage Intacct:

  - **Fields and Page Layouts:** Verify that all necessary fields are added to relevant object page layouts.
  - **Remote Site:** Make sure that Sage Intacct is added to your list of external sites.
  - **Web Service User**: Create a dedicated Web Service User in your Intacct org that will be used to connect the two systems.
  - **Currencies:** Verify that available currencies are aligned on both platforms.
  - **Organizations:** Add your Sage Intacct integration ID to relevant Klient Organizations.
  - **Project Types and Statuses:** All active Project Types and Project Status available in Klient must be added to your Sage Intacct account.
  - **Task Statuses:** Your Klient Task Status picklist values must be aligned with the options available in Sage Intacct.
  - **Expense Types:** All active Expense Types defined in Klient must be added to your Sage Intacct account.
  - **Account Code Mapping:** If you sync Klient Invoices with Sage Intacct Order Entry, you need to create an Account Code Mapping record for each Inventory Item you will be using on Order Entry Lines.
  - **Integration Hub:** You must configure a few settings in the Klient Integration Hub.

​

## Fields and Page Layouts

When you sync your Klient data with Sage Intacct, some object fields display information about the corresponding Sage Intacct record and the status of the sync. These fields may not appear on your default page layouts. We recommended to add them to your page layouts to ease the configuration and tracking of the sync process to fully benefit from the connection between the two platforms.

​

[Click here](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions on adding fields to a page layout and refer to the following table for the list of fields used by the Intacct integration:

| Object Name | Field Label & Buttons | Use Case |
| --- | --- | --- |
| Account | Intacct Customer Id | Indicates that an Account exists as an Intacct customer. Used by most part of the integration where data linked to a customer is created in Intacct. |
| Account | Sync Result | Displays an error in case the record could not be created or updated in Intacct and the last sync date. |
| Account Code Mapping | Account Code | Only relevant if Sync Invoices is enabled. <br>Account Code refers to an Intacct Items ID. |
| Account Code Mapping | Intacct Unit of Measurement | Only relevant if Sync Invoices is enabled.<br>The Unit of Measurement of the Item ID referenced in the Account Code field. |
| Account Code Mapping | Klient Object | Only relevant if Sync Invoices and Sync Klient Invoice with Order Entry are enabled.<br>Required if you need to send data to additional fields beyond the standard integration |
| Account Code Mapping | Klient Field API Name | Only relevant if Sync Invoices and Sync Klient Invoice with Order Entry are enabled.<br>Required if you need to send data to additional fields beyond the standard integration |
| Account Code Mapping | Accounting System Field API Name | Only relevant if Sync Invoices and Sync Klient Invoice with Order Entry are enabled.<br>Required if you need to send data to additional fields beyond the standard integration |
| Account Code Mapping | Integration Status | Only relevant if Sync Invoices and Sync Klient Invoice with Order Entry are enabled.<br>Displays the integration status of a custom mapping that sends data to additional fields beyond the standard integration. |
| Account Code Mapping | Integration Status Error | Only relevant if Sync Invoices and Sync Klient Invoice with Order Entry are enabled.<br>Displays an error message if the integration status failed for a custom mapping that sends data to additional fields beyond the standard integration. |
| Account Code Mapping | Validate Mapping [Button] | Only relevant if Sync Invoices and Sync Klient Invoice with Order Entry are enabled and you need to send data to additional fields beyond the standard integration. |
| Expense | Intacct Expense Id | Only relevant if Sync Expense is enabled. <br>Indicates that an Expense exists as an Intacct Expense. |
| Expense | Sync Result | Only relevant if Sync Expense is enabled. Displays an error in case the record could not be created in Intacct. |
| Invoice | Account Number | Only relevant if Sync Invoices is enabled. |
| Invoice | Intacct Invoice Id | Only relevant if Sync Invoices is enabled. |
| Invoice | Sync Result | Only relevant if Sync Invoices is enabled. <br>Displays an error in case the record could not be created in Intacct. |
| Invoice Additional Item | Account Code Mapping | Only relevant if Sync Invoices is enabled.<br>References the Account Code Mapping record detailing the Intacct ItemID of the line. Requires to sync an Invoice to Order Entry. |
| Invoice Expense Item | Account Code Mapping | Only relevant if Sync Invoices is enabled.<br>References the Account Code Mapping record detailing the Intacct ItemID of the line. Requires to sync an Invoice to Order Entry. |
| Invoice Fixed-Fee Item | Account Code Mapping | Only relevant if Sync Invoices is enabled.<br>References the Account Code Mapping record detailing the Intacct ItemID of the line. Requires to sync an Invoice to Order Entry. |
| Invoice Line Item | Account Code Mapping | Only relevant if Sync Invoices is enabled.<br>References the Account Code Mapping record detailing the Intacct ItemID of the line. Requires to sync an Invoice to Order Entry. |
| Klient Project | Intacct Project Id | Only relevant if Sync Projects is enabled. |
| Klient Project | Intacct Record Number | Only relevant if Sync Projects is enabled. |
| ​ | Parent Intacct Project Id | Only relevant if Sync Projects is enabled. |
| Klient Project | Send to Intacct | Only relevant if Sync Projects is enabled. |
| Klient Project | Update Accounting System Data | Only relevant if Sync Projects is enabled. <br>When a synced field is changed on a Project record that exists in Intacct, the box is automatically checked and the matching Intacct project is updated the next time the scheduled sync process runs. The box is unchecked once the Intacct record has been updated. It can be manually checked if a system administrator wants to force a sync the next time the scheduled sync process runs. |
| Klient Project | Sync Result | Only relevant if Sync Projects is enabled. <br>Displays an error in case the record could not be created or updated in Intacct and the last sync date. |
| Klient Task | Intacct Task Id | Only relevant if Sync Tasks is enabled. |
| Klient Task | Update Accounting System Data | Only relevant if Sync Tasks is enabled. <br>When a synced field is changed on a Task record that exists in Intacct, the box is automatically checked and the matching Intacct task is updated the next time the scheduled sync process runs. The box is unchecked once the Intacct record has been updated. It can be manually checked if a system administrator wants to force a sync the next time the scheduled sync process runs. |
| Klient Task | Sync Result | Only relevant if Sync Tasks is enabled. <br>Displays an error in case the record could not be created or updated in Intacct and the last sync date. |
| Organization | Accounting Company Id | ​ |
| Organization | Main Contact | ​ |
| Organization | Vendor | Only relevant if Sync Vendors is enabled. |
| Organization | Intacct Vendor Id | Only relevant if Sync Vendors is enabled. |
| Organization | Vendor Type | Only relevant if Sync Vendors is enabled. |
| Organization | Update Accounting System Data | When a synced field is changed on an Organization record that exists in Intacct, the box is automatically checked and the matching Intacct Vendor record is updated the next time the scheduled sync process runs. The box is unchecked once the Intacct record has been updated. It can be manually checked if a system administrator wants to force a sync the next time the scheduled sync process runs. |
| Organization | Sync Result | Displays an error in case the record could not be created or updated in Intacct and the last sync date. |
| Project Assignment | Update Accounting System Data | Only relevant if Sync Project Assignments is enabled. |
| Project Assignment | Intacct Resource Id | Only relevant if Sync Project Assignments is enabled. |
| Project Assignment | Update Accounting System Data | Only relevant if Sync Project Assignments is enabled.<br>When a synced field is changed on a Project Assignment record that exists in Intacct, the box is automatically checked and the matching Intacct Project Resource is updated the next time the scheduled sync process runs. The box is unchecked once the Intacct record has been updated. It can be manually checked if a system administrator wants to force a sync the next time the scheduled sync process runs. |
| Project Assignment | Sync Result | Only relevant if Sync Project Assignments is enabled.<br>Displays an error in case the record could not be created or updated in Intacct and the last sync date. |
| Project Resource | Intacct Contact Name | Only relevant if Sync Resources is enabled. |
| Project Resource | Intacct Employee Id | Only relevant if Sync Resources is enabled. |
| Project Resource | Update Accounting System Data | Only relevant if Sync Resources is enabled.<br>When a synced field is changed on a Project Resource record that exists in Intacct, the box is automatically checked and the matching Intacct Employee is updated the next time the scheduled sync process runs. The box is unchecked once the Intacct record has been updated. It can be manually checked if a system administrator wants to force a sync the next time the scheduled sync process runs. |
| Project Resource | Sync Result | Only relevant if Sync Resources is enabled. <br>Displays an error in case the record could not be created or updated in Intacct and the last sync date. |
| Task Assignment | Update Accounting System Data | Only relevant if Sync Task Assignments is enabled. |
| Task Assignment | Intacct Resource Id | Only relevant if Sync Task Assignments is enabled. |
| Task Assignment | Update Accounting System Data | Only relevant if Sync Task Assignments is enabled.<br>When a synced field is changed on a Task Assignment record that exists in Intacct, the box is automatically checked and the matching Intacct Task Resource is updated the next time the scheduled sync process runs. The box is unchecked once the Intacct record has been updated. It can be manually checked if a system administrator wants to force a sync the next time the scheduled sync process runs. |
| Task Assignment | Sync Result | Only relevant if Sync Task Assignments is enabled.<br>Displays an error in case the record could not be created or updated in Intacct and the last sync date. |
| Vendor Invoice | Account Number | Only relevant if Sync Vendor is enabled. |
| Vendor Invoice | Intacct Bill Id | Only relevant if Sync Vendor is enabled. |
| Vendor Invoice | Sync Result | Displays an error in case the record could not be created Intacct. |
| Vendor Additional Item | Account Code Mapping | Only relevant if Sync Vendors is enabled.<br>References the Account Code Mapping record detailing the Intacct ItemID of the line. Requires to sync a Vendor Invoice. |
| Vendor Expense Item | Account Code Mapping | Only relevant if Sync Vendors is enabled.<br>References the Account Code Mapping record detailing the Intacct ItemID of the line. Requires to sync a Vendor Invoice. |
| Vendor Line Item | Account Code Mapping | Only relevant if Sync Vendors is enabled.<br>References the Account Code Mapping record detailing the Intacct ItemID of the line. Requires to sync a Vendor Invoice. |

As part of the syncing process, specific Klient fields are paired with corresponding fields in Sage Intacct so that the data is organized logically. However, some fields marked as **Required** in Sage Intacct are associated with **optional Klient fields**.

​

When your data is synced, records may not be created in Sage Intacct if a required field is left blank in Klient. To avoid issues and missing records, we recommend marking the fields listed below as **Required** in your Klient page layouts. [Click here](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout#EditingFieldProperties) for detailed instructions.

​

| Object Name | Field Label |
| --- | --- |
| Expense | Expense Description |
| Expense | Project |
| Expense | Project Resource |
| Expense Line | Expense Type |
| Invoice | Project |
| Klient Project | Project Name |
| Klient Project | Currency |
| Project Assignment | Project Resource |
| Project Resource | Role |
| Project Resource | User |

## Remote Site

Next, you must register the Sage Intacct website as a **Remote Site** in your Salesforce environment so that Apex processes are able to call that external site:

  - Navigate to **Setup > Remote Site Settings**.
  - Click the **New Remote Site** button.
  - Enter a meaningful name in the **Remote Site Name** field.
  - In the **Remote Site URL** field, enter `[https://api.intacct.com](https://api.intacct.com)`.
  - Optionally, enter a **Description** for your remote site.
  - Make sure the **Active** box is checked, then click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IkpZz&d=%2Fa%2FN3000001cIRZ%2FSPGPoIARL7H6uUNcBxnswxqbbLJvDY1K6o.LDelWdbc&asPdf=false)

​

## Web Services Authorization

Follow these steps to add our intacct web service into your Authorized web services.

​

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IkrTg&d=%2Fa%2FN3000001cIUn%2FlnuQ0hamWAr54PcWnrRfY0aj5aZQ1ZJReiG4iiqVjzs&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Iku9l&d=%2Fa%2FN3000001cIY1%2FDPNdKxyOm2fOFd2IUfQOjlSSne9sLl3UeLlLD9N7H5g&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IkoHR&d=%2Fa%2FN3000001cIZd%2FcHhAQ38cjmTnOZtsutUJfbAwdiaebxD.CWx9nNHrCNI&asPdf=false)

​

## Web Service User

A Web Service user must be created in Intacct to connect the two systems.

​

As per Intacct’s documentation, Web Service users have the following characteristics by default :

  - Can’t have single-sign-on or multifactor authentication
  - Because Web Services users are programmatic and never log in to the UI, both single-sign on and multifactor authentication are automatically disabled for them.

To create a Web Service user, access the **Admin **tab under your top company and select **Web Service users**. Only one Web Service user is required even if you have multiple companies configured in Intacct.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Il86F&d=%2Fa%2FN3000001cIbF%2FM8hzaT0P1WSraZhuBd45q4RWqAisuemsxju97S9AolI&asPdf=false)

Fill in the necessary information, paying special attention to the following fields:
**User ID**: You can indicate any user ID. This User ID will be used to configure the **Integration Hub** settings.

**Account Email Address**: Make sure that you use a valid Email Address as the instructions to set the password of the new user will be sent to that email address. The password that you will set will be used to configure the **Integration Hub** settings.

**User Type**: Select Business

**Admin privileges**: Select Full

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IkNSQ&d=%2Fa%2FN3000001cIg5%2FwOVxydwb0Up5FQ1ZRnminlW1kYkwzfwvjD7PSHnRkkk&asPdf=false)

​

> **Note:** The **User ID** and **Password **of this Web Service userwill be required to configure the **Integration Hub** settings. See [Integration Hub](#IntegrationHub) below for more information.

​

## Currencies

To prevent syncing issues, all currencies enabled in your Sage Intacct account must be added to your Klient environment, and vice versa.

​

If you need to enable additional currencies in Sage Intacct, [click here](https://www.intacct.com/ia/docs/en_US/help_action/Multi-entity/Multi-base_currencies/enable-multi-base-currency.htm) for detailed instructions from the Sage Intacct support site.

​

To add a currency in Klient, follow the steps below:

  - Navigate to **Setup > Company Information > Edit**.
  - Under **Currency Settings**, check the **Activate Multiple Currencies** box.

    - ***Note:** It is highly recommended to read Salesforce’s [Considerations for Enabling Multiple Currencies](https://help.salesforce.com/s/articleView?id=sf.admin_enable_multicurrency_implications.htm&type=5) before turning on this setting.*

  - Click **Save**; you will be taken back to the **Company Information** page.
  - Click **Currency Setup**.
  - Under **Active Currencies**, click **New**.
  - Select the desired currency in the **Currency Type** drop-down menu.
  - Enter the **Conversion Rate** and the number of **Decimal Places** in the appropriate fields.
  - Click **Save**.

​

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Ikc4v&d=%2Fa%2FN3000001buE0%2FijpIXYpDB.zUcRJt_u5R1DkAdYWs_vXROp6OTrLo8ZU&asPdf=false)

​

## Payment Terms

Klient and Sage Intacct use slightly different values for payment terms. Payment term labels need to match for the integration to function properly. You can adjust the labels on either side. The instructions below explain how to adjust Klient values to match Sage Intacct values.

  - In Klient, navigate to **Setup > Object Mananger > Invoice > Fields & Relationships**.
  - Search for an click the field **Payment Schedule**.
  - Scroll down to the list of values and click **Edit **next to the value Upon Receipt.
  - Change both the label and API Name for** Due Upon Receipt**, which is the value Sage Intacct can recognize.
  - Click **Save**.

![2024-05-10_14-57-32.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IkjMV&d=%2Fa%2FN3000001cIjJ%2FXBG5P6rSHQUbzrpg6hx.STiSYPAPWE35of29TwSXMgQ&asPdf=false)

​

Klient has the ability to derive the default Payment Schedule of an invoice based on the associated Organization or customer Account. If you are using the Payment Schedule field on either the Organization or Account objects, repeat steps 1-5 above to also adjust the Payment Schedule values on the Organization and Account objects.

​

Also repeat steps 1-5 above for the Vendor Invoice object of you are synching Vendor Invoices with Sage Intacct.

​

You may encounter the following error while syncing an Invoice or Vendor Invoice with Sage Intacct:

​

> `The Term Name is not valid.`

​

This can happen if the selected Payment Schedule on the Klient Invoice does not have a matching Term in Sage Intacct. Verify that Klient Payment Schedule options and Sage Intacct Terms use the exact same labels.

​

You can find the list of payment terms configured in your Sage Intacct account by navigating to **Account Receivable > Setup > Terms **(under ‘More’).

​

## Organizations

In Klient, the Organization object typically represents any entity from which you deliver and bill services. Your Sage Intacct Company Id must be specified on all the Klient Organizations that you wish to sync with Sage Intacct. If you do not add an **Accounting Company ID**, the **Default Intacct Company Id** specified in your **Integration Hub** settings ([see below](#IntegrationHub)) will be used to sync Project Resources, Klient Projects, Invoices and Expenses related to this Organization.

  - In Klient, open the desired **Organization** record.
  - Scroll down to the **Accounting Connector** section and click the **pencil icon** next to the **Account Company Id** field.
  - If your Sage Intacct org is configured with multiple entities, enter the Sage Intacct **Company Id **of the specific entity this organization refers to. Otherwise leave blank.

    - You can find this information in your Sage Intacct account, by navigating to **Company > Setup > Entities**

  - Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IkZwk&d=%2Fa%2FN3000001c3nW%2FPZhPtQj8LpljezB7TZZrzRdDS76cUSfDgW5rZ1tr8So&asPdf=false)

​

Repeat this process for all Organization records you wish to sync with Sage Intacct.

​

> **Note:** Organizations for which the **Vendor** field is checked in Klient will sync as Vendors in Sage Intacct. In this case, the **Accounting Company ID** Klient field is mapped to the **Location** of the Sage Intacct Vendor.

​

## Project Types and Statuses

If you plan on syncing Klient Projects with Sage Intacct, make sure that all **Project Type** and **Project Status** fields’ values have been added to the corresponding fields in Sage Intacct.

### Add Klient Project Types to Sage Intacct

  - In Klient, Navigate to **Setup > Object Manager > Klient Project > Fields & Relationships**.
  - Click **Project Type** in the field list.
  - Note the project types listed in the **Values** section.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IlLl0&d=%2Fa%2FN3000001cIkv%2FbV_5kV0FfUhqy6i1LjF8nii0hu9IGC.10UUqMDQRdfw&asPdf=false)

  - In Sage Intacct, navigate to **Projects > Setup > Projects > Types**.
  - Verify that all the values from step 3 are in the list of project types. If a value is missing, click **Add**.
  - Enter the **Project Type name** and make sure the Status is set to **Active**.

    - ***Note:** The names of Project Types on both platforms must match exactly.*

  - Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IlL1u&d=%2Fa%2FN3000001cImX%2Fxofz8Emba1AuIwTz9tNMzfSKZwmqoFPKqYLnb612NuI&asPdf=false)

You may have additional project types in your Sage Intacct account, as long as all Klient values are present in the list.

​

### Add Klient Project Statuses to Sage Intacct

  - In Klient, Navigate to **Setup > Object Manager > Klient Project > Fields & Relationships**.
  - Click **Project Status** in the field list.
  - Note the statuses listed in the **Values** section.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Ikmya&d=%2Fa%2FN3000001cIpl%2FKNdJqiOVpGfQkptC.mVP.ptqIebCMGyzW3tRidWhc.E&asPdf=false)

  - In Sage Intacct, navigate to **Projects > Setup > Projects > Status**.
  - Verify that all the values from step 3 are in the list of statuses. If a value is missing, click **Add**.
  - Enter the **Name** and make sure the Status is set to **Active**.

    - ***Note:** The names of Project Statuses in both platforms must match exactly.*

  - Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IlDh5&d=%2Fa%2FN3000001cIrN%2FU2uL5T2nvK15xO15i3VejYNE.1ZRodW8sGQF65O7sWs&asPdf=false)

You may have additional project statuses in your Sage Intacct account, as long as all Klient values are present in the list.

​

## Task Statuses

In Sage Intacct, available picklist values for a Task’s **Status** cannot be modified. To avoid syncing issues, we therefore recommend that you align your **Klient Task Statuses** with Sage Intacct values:

  - In Klient, Navigate to **Setup > Object Manager > Klient Task > Fields & Relationships**.
  - Click **Status** in the field list.
  - Scroll down to the **Values** section and click **Deactivate** next to each value that does not appear in the Sage Intacct **Task Status** picklist.

    - To view the picklist, go to edit any task in your Sage Intacct account, go to the **Additional info** tab and look for the **Task Status** field:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Il7Ld&d=%2Fa%2FN3000001cIsz%2FfEMljoqeOHegfTzSD7z6irz7vnXm4WPccV0Juj853SE&asPdf=false)

​

  - Optionally, you may add any picklist option that is available in Sage Intacct, but not in Klient, such as On hold.

    - ***Note:** The names of Task Statuses in both platforms must match exactly.*

​

## Expense Types

When a Klient Expense is sent to Sage Intacct, the system routes each Expense Line to the proper Sage Intacct account by looking at the **Account Code** defined for the related Expense Type. It is therefore essential that the names of your Expense Types match in both platforms:

  - In the Klient **App Launcher**, search for `Expense Types`.
  - In the **List View** menu, select **All**.
  - Take note of each **Expense Type Name**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Il3Mq&d=%2Fa%2FN3000001cIub%2FOgS8Rii7EFEpSMvXIdgordu8akjJEwI5N_bD3249ywY&asPdf=false)

  - In Sage Intacct, navigate to **Time & Expenses > Setup > Expenses > Types**.
  - Verify that all the values from step 3 are in the list of expense types. If a value is missing, click **Add**.
  - Enter a **Name**, **Description** and **Account Number** for the Expense type and make sure the Status is set to **Active**.

    - ***Note:** The names of Expense Types in both platforms must match exactly.*

  - Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IlF7y&d=%2Fa%2FN3000001cFn4%2FRZxCCyNTt_cUnm4qw7EK0mvLcd.Nh9Klqt71Yt_YQh0&asPdf=false)

You may have additional expense types in your Sage Intacct account, as long as all Klient values are present in the list. You can also modify the name of Klient Expense Types so that they match existing values from Sage Intacct.

​

> **Note:** If there is no specified Expense Type on an Expense Line, the **Default Expense Type** from the **Integration Hub settings** will be used. See [Integration Hub](#IntegrationHub) below for more information.

​

## [Integration Hub]

To use Klient’s integration with Sage Intacct, you need to specify some information about your Sage Intacct account in the **Integration Hub**:

  - In the **App Launcher**, search for `Integration Hub`.
  - Click the **Sage Intacct** logo.
  - On the next screen, enter your Sage Intacct account settings as described in the table below.
  - Click **Save**.

| Setting | Required? | Data format | Description | Location in Sage Intacct |
| --- | --- | --- | --- | --- |
| Company Id | Yes | Text | The Company ID of the Sage Intacct org you are connecting with. **The Company Id is case sensitive. ** | Company > Setup > Configuration > Company |
| Default Department | No | 3-digit code | The ID of the Sage Intacct **Department** used for the integration. | Company > Setup > Departments |
| Default Expense Type | Yes | Text | The Sage Intacct **Expense Type Name** to be used if no Expense Type is specified when syncing Expenses. | Time & Expenses > Setup > Expenses > Types |
| Default Intacct Company Id | Yes | 3-digit code | For organizations with multiple entities, the Sage Intacct **Entity ID** to be used when syncing transactions. | Company > Setup > Configuration > Entities |
| Default Invoice Account Code | Yes | 5-digit code | The Sage Intacct **Receivable Account number** to be used if no Account Code is specified when syncing Invoices. | General Ledger > General Ledger Accounts |
| Default Item Id | No | Text | The ID of the Sage Intacct **Item** that will be used when a Klient Invoice line item does not have a specific Account Code Mapping. | Inventory Control > Setup > Items |
| Enable Entity Level Sync | Yes | Checkbox | If checked, Klient data can be synced with specific entities in your Sage Intacct account. Otherwise, Klient will sync with your top-level Sage Intacct company. | - |
| Project Record Prefix | No | Text | A prefix appended to the beginning of the Project Id of all Project records created in Sage Intacct from synced Klient records. | - |
| Project Record Starting Number | No | Number | The number used in the ID of the next Project record created in Sage Intacct from Klient records. | - |
| Resource Starting Number | No | Number | The number used in the ID of the next Employee record created in Sage Intacct from Klient record. | - |
| Sender Id | Yes | Text | An identifier provided by Klient for integration purposes. This Sender Id is case sensitive. | Contact your Klient account manager to get these credentials. |
| Sender Password | Yes | Text | A password provided by Klient for integration purposes. | Contact your Klient account manager to get these credentials. |
| Sync Expense | No | Checkbox | If checked, Expenses will sync as Expenses in Sage Intacct when marked as **Approved**. | - |
| Sync Invoices | No | Checkbox | If checked, Invoices will sync with Sage Intacct when their status is set to **Posted**. | - |
| Sync Klient Invoice with Order Entry | No | Checkbox | If checked, posted Klient Invoices will sync as **Order Entries** in Sage Intacct. Otherwise, they will sync as **Accounts Receivable Invoices**. | - |
| Sync Projects | No | Checkbox | If checked, eligible new or updated Klient Projects will sync as Projects in Sage Intacct. | - |
| Sync Project Assignments | No | Checkbox | If checked, new or updated Project Assignment records will sync as Project Resources in Sage Intacct if the related Klient Project and Project Resource are also synced. | ​ |
| Sync Resources | No | Checkbox | If checked, new or updated active Project Resources will sync as Employees in Sage Intacct | - |
| Sync Tasks | No | Checkbox | If checked, new or updated Klient Tasks will sync as Task Resources in Sage Intacctif the related Klient Project, Klient Task and Project Resource are also synced. | - |
| Sync Task Assignments | No | Checkbox | If checked, new or updated Task Assignment records will sync with Sage Intacct if the related Klient Task is also synced. | - |
| Sync Vendors | No | Checkbox | If checked, new or updated Organizations identified as Vendors in Klient will sync as Intacct Vendors in Sage Intacct. | - |
| User Id | Yes | Text | The User ID of the Web Service user that will allow Klient to connect to your Sale Intacct org. **The User ID is case sensitive.** | Web Service User credentials from previous steps |
| User Password | Yes | Text | The Password of the Web Service user that will allow Klient to connect to your Sale Intacct org. | *Web Service User credentials from previous steps* |
| Vendor Record Prefix | No | Text | A prefix appended to the beginning of the Vendor Id of all Vendor records created in Sage Intacct from synced Klient records. | - |
| Vendor Record Starting Number | No | Number | The number used in the ID of the next Vendor record created in Sage Intacct from Klient records. | - |

### Good to Know:

  - **Integration Hub** settings apply to your entire organization. They cannot be customized for individual users.
  - You can come back to the **Integration Hub** and edit those settings anytime as required.
  - The **Default Intacct Company Id** is the entity to which Klient data is sent when a synced record’s **Accounting Company Id** is left blank. You can find the 3-digit code in the top left corner of your Sage Intacct account:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IlM5y&d=%2Fa%2FN3000001cIwD%2F_hZu6FrLXcRvEHit0YJKyWNNB8ZFJjUU6wkXWTr3tpc&asPdf=false)

​

  - The **Project Record Starting Number**, **Resource Starting Number** and **Vendor Record Starting Number** will auto-increment each time a new record is created, but you can set the initial values as desired to align with your existing Sage Intacct data.
  - The **User Id** and **User Password** must be associated with a Sage Intacct **Administrator** profile.

​

# Related Articles

[Sync Klient Data with Sage Intacct](https://klient.quip.com/fRz1AavlYnt1)
