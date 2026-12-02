---
title: "Create a Calendar Event from a Time Off request"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g09vCAA"
keywords: "sync time off to calendar, pto calendar event, vacation on salesforce calendar, create event from time off, time off outlook sync, absence on calendar, create event from time-off setting, holiday calendar event, time off google calendar"
---

# Create a Calendar Event from a Time Off request

> The calendar sync gives users the ability to create Salesforce Events from Time Off requests automatically

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g09vCAA)*

---

##### Table Of Contents

- [Overview](#HZfACAPrAhQ)
- [Prerequisites](#HZfACAR2AVe)

  - [Required Version ](#HZfACA2Wft3)
  - [User Permissions ](#HZfACA61x91)
  - [Existing Data ](#HZfACAklYBE)

- [How to Configure](#HZfACAdT3JP)

  - [Navigating to Custom Settings](#HZfACAgLIq7)
  - [Update Custom Settings](#HZfACAMZg45)

- [How to Use](#HZfACAQq2Iy)

  - [How to Create a Salesforce Event from a Time Off Request](#HZfACAZfvS0)

---

# **Create a Calendar Event from a Time Off request**

# **Overview**

The calendar sync gives users the ability to create Salesforce Events from Time Off requests automatically

​

With this integration, customers can configure Calendar integrations to Salesforce such as Microsoft Outlook or Google Calendar (plug-in required), to synchronize calendar events with Klient. Here is a link to the trailhead on Salesforce.

​

[https://trailhead.salesforce.com/en/content/learn/modules/lightning-scheduler-customization/set-up-calendar-integration](https://trailhead.salesforce.com/en/content/learn/modules/lightning-scheduler-customization/set-up-calendar-integration)

​

​

# **Prerequisites**

## **Required Version**

This feature is available as of Klient 39.1

​

## **User Permissions**

To create Salesforce Events from Klient, the user needs one of the following Permission Sets added to their User Record

  - Klient Admin
  - Klient User

​

## **Existing Data**

Using the **Calendar Sync** requires the following data to be in your Klient system:

  - **Time Off record** - A time off request needs to exist
  - **Time Off (Project) Resources** - Since time off requests can only be assigned to project resources

    - Project resource roles should be **Active** so that they appear
    - Project resource MUST have a Salesforce User record

​

# **How to Configure**

## **Navigating to Custom Settings**

  - Search for Custom Settings in Quick Find Menu from the Setup page
  - Click on Manage

![Screen Shot 2021-12-27 at 3.37.59 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTv&feoid=00N1P00000A2Spm&refid=0EM4z000005Pnlz)

​

## **Update Custom Settings**

  - Click Edit from the Klient User Configuration page
  - Search for the following options and check accordingly

    - *Create Event from Time-Off *– if checked, creates a Salesforce Event entry from the approved time-off record

![Screen Shot 2022-01-03 at 2.25.27 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTv&feoid=00N1P00000A2Spm&refid=0EM4z000005Pnm4)

  - Click on Save when done

# **How to Use**

## **How to Create a Salesforce Event from a Time Off Request**

  - Navigate to the Time Off object
  - Click on the New button

![Screen Shot 2022-01-03 at 2.47.36 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTv&feoid=00N1P00000A2Spm&refid=0EM4z000005Pnm9)

  - Populate the required fields and click on Save

![Screen Shot 2022-01-03 at 2.49.57 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTv&feoid=00N1P00000A2Spm&refid=0EM4z000005PnmE)

​

  - Once approved, navigate to your Salesforce Calendar to see the event created. Please note that it’s an all-day event and the naming convention is the Time Off Type

![Screen Shot 2022-01-03 at 2.58.52 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTv&feoid=00N1P00000A2Spm&refid=0EM4z000005PnmJ)

​
