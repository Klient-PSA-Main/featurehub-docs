---
title: "Missing Timesheet Notification"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002ZRVKA2"
keywords: "timesheet reminder email, notify users missing timesheet, unsubmitted timesheet alert, remind employees to submit timesheet, late timesheet notification, automatic timesheet reminder, generate missing timesheet notifications, timesheet compliance email, exclude from missing timesheet, weekly timesheet reminder setup"
---

# Missing Timesheet Notification

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002ZRVKA2)*

---

##### Table Of Contents

- [Overview](#ZUQACABPjFa)
- [Prerequisites](#ZUQACAfaFRb)

  - [Required Version](#ZUQACAlxe31)
  - [User Permissions](#ZUQACAfD4rZ)
  - [Configuring the Missing Timesheet Notification](#ZUQACAJepxq)

    - [Additional Considerations](#ZUQACA3njcM)
    - [Automating the Notification Process](#ZUQACAmcAZz)

---

# Missing Timesheet Notification

# Overview

The Missing Timesheet Notification feature allows administrators to ensure that users submit their timesheets on time. By configuring and using this feature, you can send automated email notifications to users who have not submitted their timesheets for a specified week. This feature is particularly useful for maintaining accurate project tracking and billing.

# Prerequisites

## Required Version

This feature is available as of Klient versions 49.8.3

## User Permissions

Before setting up the Missing Timesheet Notification, ensure that:

    - You have the necessary permissions to access and execute Global Actions.
    - Ensure that you have the custom permission **Access to Generate Missing Timesheet Notifications Global Action**. By default, this permission is granted to users assigned the Klient Admin Permission Set Group and to users with the System Administrator profile.
    - The required fields on the Project Resource Object are configured with Read/Edit access:

      - **Exclude from Missing Timesheet - **When checked, project resource will be excluded from missing timesheet notifications.
      - **Total Weekly Expected Hours - **Weekly Hours expected from the Project Resource for missing timesheet notification. If blank, Work Schedule Total Hours value is used.

    - Starting in version 50.5, email templates that are used to send the notifications are saved under the Klient PSA Lightning Email Template folder. Users running the utility to send the email notifications must have read access to the **Klient PSA** Email Template folder. [Learn more about email templates folders sharing here](https://help.salesforce.com/s/articleView?id=sales.email_templates_folders_enhanced_sharing_parent.htm&type=5).

## Configuring the Missing Timesheet Notification

To configure the Missing Timesheet Notification, follow these steps:

    - **Add the Global Action to Your Environment:**

      - Navigate to **Setup > Publisher Layouts**.
      - Click **Edit** next to the desired Publisher Layout.
      - Under **Salesforce Mobile and Lightning Experience Actions**, click **Override the predefined actions**.
      - ![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kTj2W&d=%2Fa%2FN300000Dqzaz%2FZ5_tAt92QRKEJQqp_gIKffs1JHfHfnvfHLMsFPROxl0&asPdf=false)
      - Select **Mobile & Lightning Actions** in the top section.
      - Drag and drop the **Generate Missing Timesheet Notifications** action into the desired spot under Salesforce Mobile and Lightning Experience Actions.
      - Click **Save**.

    - **Generate Missing Timesheet Notifications:**

      - Once the Global Action is added, you can generate the Missing Timesheet Email Notifications.
      - Choose the **date **(today’s or a past date) and timezone of resources for whom you want to send the notifications.
      - Select the **Week Start Date** (typically Monday) for the week you wish to notify users about.
      - The system **defaults **to the logged-in user’s **timezone**, but you can change it using the dropdown menu

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kTL6l&d=%2Fa%2FN300000DqgLT%2FcitNsR2fSPgA2THYQZjriD1wn5EFJQYEPmEULItHI.o&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kTpXi&d=%2Fa%2FN300000DqzeD%2FzcGzoNwhkXTh5bmUoOkb1YmgP1C8GI4U2fItKZlbeW0&asPdf=false)

​

    - **Send the Notifications:**

      - Click **Next**. Relevant users within the selected **timezone** will receive email notifications based on the Week’s Start Date and their Total Weekly Expected Hours or Resource Work Schedule Total Hours.
      - The system considers** PTO & Holidays** for each resource.
      - If the timesheet hours are saved but not submitted according to the** Resource Work Schedule **or **Total Weekly Expected Hours**, the user will still receive a Missing Timesheet Notification Email.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kTkGL&d=%2Fa%2FN300000Dqzfp%2F5drTSri62gmqlD0b8gbgToJYFhr3KGtpt5tnMt.F0T4&asPdf=false)

### Additional Considerations

    - **Exclude from Missing Timesheet:** Resources with this field set to **True** will not receive email notifications.
    - **Email Results:** If the checkbox "Do you want to receive the results by email?" is checked, the email address configured in the custom setting **Missing Timesheet Org-Wide Email Sender** will receive a summary email.
    - **Permissions:** Ensure that you have the custom permission **Access to Generate Missing Timesheet Notifications Global Action**. By default, this permission is granted to Klient Admin PSG and System Admin profiles.
    - **Error Handling:** If the **Missing Timesheet Org-Wide Email Sender** field is blank in the Klient Configuration custom setting, an error will appear when trying to open the Global Action.

### Automating the Notification Process

System administrators can create a flow and invoke the Apex action for Missing Timesheet Notification to schedule this job. The following input parameters can be passed in the Apex action:

    - **Timezone:** Specify the timezone for which the notifications should be sent. If left empty, all active users across all time zones will receive the email notification.
    - **weekStartDate:** Define the Week Start Date for the notifications.

You can set default values for these parameters in the flow to automate the notification process according to your needs

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kTNoT&d=%2Fa%2FN300000Dqr3y%2Fqin5C7iQjsXvl_4lGg5vSbfh7S1h7QDJbqKnkF3azTk&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kTcUB&d=%2Fa%2FN300000DqsBM%2F15r.q2MZuWfELYQtRXdeh8EfQ5hakJ17vlqrb5ko8jA&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kTGDY&d=%2Fa%2FN300000Dqwre%2F1gY_c8Usc.tO2EYKC0HmAtTXGmCFNa60i4CwZFLju9Y&asPdf=false)
