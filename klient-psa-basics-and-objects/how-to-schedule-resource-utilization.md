---
title: "How to Schedule Resource Utilization"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g0AKCAY"
keywords: "schedule utilization job, automate utilization calculation, resourceutilizationscheduler, run utilization automatically, utilization reporting job, disable resource utilization trigger, schedule apex utilization, nightly utilization batch, recurring utilization job, utilization not updating, set up utilization scheduler, utilization custom setting"
---

# How to Schedule Resource Utilization

> Scheduling your Utilization calculation job takes the onus off of your team in having to manually run utilization for reporting purposes. It is recommended that if you have more than 20 resources entering timecards, you 

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g0AKCAY)*

---

##### Table Of Contents

- [Overview](#ZRVACAVtUi8)
- [Prerequisites](#ZRVACAts9dV)

  - [Required Version ](#ZRVACAG3xyJ)
  - [User Permissions ](#ZRVACAaXhBP)
  - [Custom Settings](#ZRVACABM63O)

- [How to Create](#ZRVACAkgMt9)

  - [Scheduling the Job](#ZRVACA4tRim)
  - [Confirming the Job is Scheduled](#ZRVACAy5dF0)

---

# How to Schedule Resource Utilization

# Overview

Scheduling your Utilization calculation job takes the onus off of your team in having to manually run utilization for reporting purposes. It is recommended that if you have more than 20 resources entering timecards, you should schedule your resource utilization process. Scheduling also allows for consistent reporting. The following help article walks you through the steps on how to schedule the Resource Utilization job.

​

# Prerequisites

## **Required Version**

Klient v39.0

​

## **User Permissions**

To schedule the Resource Utilization job, you must have the following Profile:

  - System Administrator

## Custom Settings

To preserve data integrity, it is HIGHLY recommended to set the **Disable Resource Utilization** Klient Trigger Settings custom setting. This also disables the ability for a user to run resource utilization manually.

  - Search for **Custom Settings** from the Quick Find Menu on the Setup page
  - Navigate to **Klient Trigger Settings** and click **Manage**
  - Click **Edit**
  - Set the **Disable Resource Utilization **to TRUE (box is checked)
  - Click **Save**

![ka04z000000g8HyAAI-Screen Shot 2022-02-03 at 2.25.18 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMVV&feoid=00N1P00000A2Spm&refid=0EM4z0000046Tlz)

​

# How to Create

## Scheduling the Job

  - Search for **Apex Classes **in the Quick Find Menu on the Setup page

![ka04z000000g8HyAAI-Screen Shot 2022-02-03 at 1.54.28 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMVV&feoid=00N1P00000A2Spm&refid=0EM4z0000046Tm4)

​

  - Click on the **Schedule Apex** button

![ka04z000000g8HyAAI-Screen Shot 2022-02-03 at 1.59.06 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMVV&feoid=00N1P00000A2Spm&refid=0EM4z0000046TmJ)

  - Name your job (i.e. K Resource Utilization)
  - Apex Class: Search for and select **ResourceUtilizationScheduler**
  - Choose your **Frequency **and **Recurrence**

    - *Recommendation is to run weekly and check-off every day if you have a large user base (greater than 20 resources), otherwise weekly should be fine.*

  - Choose your** Preferred Start Time**

    - *Recommendation is to run late/early morning at night so it doesn’t conflict other processes*

![ka04z000000g8HyAAI-Screen Shot 2022-02-03 at 2.04.56 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMVV&feoid=00N1P00000A2Spm&refid=0EM4z0000046TmT)

  - Click **Save**

​

## Confirming the Job is Scheduled

  - Navigate to **Scheduled Jobs f**rom the Quick Find Menu

![ka04z000000g8HyAAI-Screen Shot 2022-02-03 at 2.11.18 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMVV&feoid=00N1P00000A2Spm&refid=0EM4z0000046TmY)

​

  - Look for your job under **All Scheduled Jobs**

![ka04z000000g8HyAAI-Screen Shot 2022-02-03 at 2.12.28 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMVV&feoid=00N1P00000A2Spm&refid=0EM4z0000046Tmd)

  - *The Next Scheduled Run should be the date/time you chose above*
