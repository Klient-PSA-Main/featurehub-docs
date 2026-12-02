---
title: "Create a Klient Task from a Calendar Event"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g0A0CAI"
keywords: "create klient task from calendar event, salesforce event to task, meeting to task, sync outlook event to klient task, create task from event setting, associate task to project, bulk create tasks from events, calendar to task automation"
---

# Create a Klient Task from a Calendar Event

> The calendar sync gives users the ability to create multiple Klient Tasks from multiple Salesforce Calendar Events. In this two-step process, you create the events first, then you navigate to the Klient Task object to as

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g0A0CAI)*

---

##### Table Of Contents

- [Create a Klient Task from a Calendar Event ](#YXdACAMGhCJ)
- [Overview](#YXdACAvqllp)
- [Prerequisites](#YXdACAW76hY)

  - [Required Version ](#YXdACADyx50)
  - [User Permissions ](#YXdACAh4436)
  - [Existing Data ](#YXdACAChKG7)

- [How to Configure](#YXdACAw1GsT)

  - [Navigating to Custom Settings](#YXdACAhTFNv)
  - [Update Custom Settings](#YXdACAeRv8k)

- [How to Use](#YXdACAmUmZr)

  - [How to Create a Salesforce Event](#YXdACACmhVP)
  - [How to Associate Klient Task to Project](#YXdACAQgJwx)

---

# Create a Klient Task from a Calendar Event

# **Overview**

The calendar sync gives users the ability to create multiple Klient Tasks from multiple Salesforce Calendar Events. In this two-step process, you create the events first, then you navigate to the Klient Task object to associate those newly created tasks to Klient Projects.

​

# **Prerequisites**

## **Required Version**

This feature is available as of Klient 39.1.

​

## **User Permissions**

To create Salesforce Events from Klient, the user needs one of the following Permission Sets added to their User Record:

  - Klient Admin
  - Klient User

##
**Existing Data**

Using the Create Task from Event automation requires the following data to be in your Klient system:

  - **Project resource **- A project resource to exist

​

# **How to Configure**

## **Navigating to Custom Settings**

  - Search for Custom Settings in the Quick Find Menu from the Setup page

![Screen Shot 2021-12-27 at 3.35.22 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTw&feoid=00N1P00000A2Spm&refid=0EM4z000005PnnR)

​

  - Click on Manage to the left of Klient User Configuration

![Screen Shot 2021-12-27 at 3.37.59 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTw&feoid=00N1P00000A2Spm&refid=0EM4z000005PnnW)

## **Update Custom Settings**

  - Click Edit from the Klient User Configuration page
  - Search for the following options and check accordingly

    - *Create Task from Event *– if checked, creates a Klient Task from an Salesforce Event entry

![Screen Shot 2022-01-03 at 2.25.36 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTw&feoid=00N1P00000A2Spm&refid=0EM4z000005Pnnb)

  - Click on Save when done

​

# **How to Use**

## **How to Create a Salesforce Event**

  - Navigate to your Salesforce Calendar
  - Create a NEW event
  - Populate the required fields plus optional description and SAVE

    - Do **NOT** populate the Related To field

![Screen Shot 2022-01-03 at 5.13.54 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTw&feoid=00N1P00000A2Spm&refid=0EM4z000005Pnng)

![Screen Shot 2022-01-03 at 5.14.06 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTw&feoid=00N1P00000A2Spm&refid=0EM4z000005Pnmt)

  - Click Save, which will trigger the creation of the new Klient Task

## **How to Associate Klient Task to Project**

  - Navigate to the Klient Tasks Object
  - Choose the All list view
  - Sort the list view by Created Date Descending

![Screen Shot 2022-01-03 at 5.22.31 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTw&feoid=00N1P00000A2Spm&refid=0EM4z000005Pnnl)

  - Associate each task to its proper project

![Screen Shot 2022-01-03 at 5.27.34 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTw&feoid=00N1P00000A2Spm&refid=0EM4z000005Pnnv)

  - Navigate to the Project and open the Project Workspace to view the new tasks.

![Screen Shot 2022-01-03 at 5.29.02 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMTw&feoid=00N1P00000A2Spm&refid=0EM4z000005Pno0)

​
