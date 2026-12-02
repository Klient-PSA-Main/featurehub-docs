---
title: "Create a Calendar Event from a Klient Task"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g09gCAA"
keywords: "sync klient task to calendar, create salesforce event from task, outlook calendar sync, google calendar sync, create event checkbox, all day event from task, task start end time event, calendar integration klient, push task to calendar, task to outlook event"
---

# Create a Calendar Event from a Klient Task

> The calendar sync gives users the ability to create Salesforce Events from Klient Tasks. When Events are created, it uses the Task Dates and Start/End Times on the Event. If no Start/End Times are specified, the Event wi

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g09gCAA)*

---

##### Table Of Contents

- [Overview](#HZCACAEw7K6)
- [Prerequisites](#HZCACARNqQO)

  - [Required Version ](#HZCACAfjCuu)
  - [User Permissions ](#HZCACAdWT1B)
  - [Existing Data ](#HZCACAlQLwv)

- [How to Configure](#HZCACAmZNOf)

  - [Add Fields to the Klient Task Page Layout](#HZCACAQKPH2)

- [How to Use](#HZCACAO7143)

  - [How to Create a Salesforce Event from a Klient Task](#HZCACAbmiIT)

---

# Create a Calendar Event from a Klient Task

# Overview

The calendar sync gives users the ability to create Salesforce Events from Klient Tasks. When Events are created, it uses the Task Dates and Start/End Times on the Event. If no Start/End Times are specified, the Event will be created as an All-Day Event.

​

With this integration, customers can configure Calendar integrations to Salesforce such as Microsoft Outlook or Google Calendar (plug-in required), to synchronize calendar events with Klient. Here is a link to the trailhead on Salesforce.

​

[https://trailhead.salesforce.com/en/content/learn/modules/lightning-scheduler-customization/set-up-calendar-integration](https://trailhead.salesforce.com/en/content/learn/modules/lightning-scheduler-customization/set-up-calendar-integration)

​

​

# Prerequisites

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

  - **Project record** - A project needs to exist
  - **Task records** - Since the salesforce calendar displays the list of tasks related to a project
  - **Project Resources** - Since tasks can be assigned to project resources

    - Project resource roles should be **Active** so that they appear
    - Project resource MUST have a Salesforce User record

​

# How to Configure

## Add Fields to the Klient Task Page Layout

**Create Event** - Checkbox required to initiate the sync

**Start Date** - Start date of the task

**Start Time** - Start time of the task (required for time specific calendar event)

**End Date** - End date of the task

**End Time** - End time of the task (required for time specific calendar event)

  - Navigate to Object Manager, which is to the right of Home in your Setup Window

![Screen Shot 2021-12-27 at 4.13.51 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTu&feoid=00N1P00000A2Spm&refid=0EM4z000005Pnl6)

​

  - Search for the Klient Task object
  - Click on Page Layouts
  - Add the Create Event, Start Date/Time & End Date/Time fields to your page layout

​

# How to Use

## How to Create a Salesforce Event from a Klient Task

  - Navigate to an existing Klient Project
  - Open the Project Workspace and create a Task

![Screen Shot 2022-01-03 at 12.49.19 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTu&feoid=00N1P00000A2Spm&refid=0EM4z000005PnlB)

​

  - Navigate to the Task Detail page
  - Update the Start/End & Date/Time fields
  - Make Create Event = True

![Screen Shot 2021-12-29 at 11.55.54 AM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTu&feoid=00N1P00000A2Spm&refid=0EM4z000005PnlG)

​

  - Navigate to your Salesforce Calendar to see the event created. Please note that the naming convention for the calendar event is Task Name - Project Name

![Screen Shot 2022-01-03 at 12.55.25 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTu&feoid=00N1P00000A2Spm&refid=0EM4z000005PnlL)

​

​
