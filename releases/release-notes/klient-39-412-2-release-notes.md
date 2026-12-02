---
title: "Klient 39.412.2 - Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzleCAA"
keywords: ""
---

# Klient 39.412.2 - Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzleCAA)*

---

# Table of Contents

### [**Release Notes**](#Release_Notes)
**[Improvements](#Improvements)**

- [Calendar Events](#Calendar_Events)
- [Accounting Seed Integration](#Accounting_Seed)
- [Quick Time](#Quick_Time_Entry)

### [**Bug Fixes**](#Bug_Fixes)
[**Known Issues**](#Known_Issues)
[**Installation URL**](#Installation_URLs)

---

# [Release Notes]

Klient PSA 39.412.2 is small but mighty! We focused on improvements and fixes to Calendar Events, Accounting Seed Integration, Quick Time Entry (QTE), Survey, and the Assignment UI.

# [Improvements]

## [Calendar Events]

- Project Name now appends to the Task Name for events that get created by the system when **Create Event** on Klient Task is checked/enabled. The format is "Task Name - Project Name."
- We’re also providing the Klient Project URL link in the Description field of the created Event. Users can easily navigate to the Klient Project from the Event; and, you’ll find this particularly helpful if your organization leverages an integration with Google Calendar, where Klient passes the Event Description field into the Google Calendar Description field.

![Calendar Event Name Display by Month and Day Views](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9k&feoid=00N1P00000A2Spm&refid=0EM4z000002PQ14)

![Event Fields.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9k&feoid=00N1P00000A2Spm&refid=0EM4z000002PQ19)

## [Accounting Seed Integration]

- Customers leveraging the Accounting Seed Integration have new flexibility to change the mapping of **Proprietary Billing Number**.

  - By default, AcctSeed__Proprietary_Billing_Number__c maps to **Invoice Number** (Invoice_Serial_Number__c)
  - You can add a new field to the Accounting Seed Integration custom setting called **Proprietary_Billing_Number__c** to specify the API name of another field

## [Quick Time]

- Devotees of Quick Time Entry (QTE) will notice better alignment between the Task and the QTE component where the Billable flag is concerned. If the Billable field is visible on the QTE component, the flag auto-populates based on these two factors:

  1. Project selection - based on the Project, whether the time entered is billable or not. If the Project is billable, the flag will default to TRUE/checked as well. Converesly, if the Project is not billable, the QTE entry will default to FALSE/unchecked.
  2. Task selection - if the Project is billable but the selected Task is not, the Billable flag will default to FALSE/unchecked

- Users have the option to manually override the Billable flag on the QTE component before saving

# [Bug Fixes]

- **Next Survey Sent** on the **Scheduled Klient Survey** record now calculates from the** Last Survey Sent** date when the Survey is sent in the interval-based scheduling mode. This resolves an issue whereby Next Survey Sent date was not recalculating when in interval mode.
- When the custom setting **Order Task Option by Project** is selected, the tasks in My Timesheet are shown based on their order in the Gantt WBS.

![Display Tasks in WBS Sequence](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9k&feoid=00N1P00000A2Spm&refid=0EM4z000002PQ1E)

- Create time entries on the Task Time tab from the Task Planner. We resolved an issue reported whereby Users received an error “You are not assigned this Task to enter time” when navigating to the Time tab from the Task Planner.

![Enter Time from Task Planner](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9k&feoid=00N1P00000A2Spm&refid=0EM4z000002PQ1d)

- The **Subtotal **function now calculates the sum of all child tasks + the parent task.

![Subtotal](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9k&feoid=00N1P00000A2Spm&refid=0EM4z000002PQ1i)

- We corrected an issue in Gantt views which caused the UI to scroll-up after committing changes.
- When Subtotal mode is ON, the Gantt Assignment UI is now editable.

# [Known Issues]

- QTE Users whose organization has **Klient Configuration **custom setting **Show Project/Task as Picklist on Mobile **enabled, will not yet benefit from the Account filtering or Billable Flag improvement. While the current implementation doesn’t account for this setting,which changes the behavior of the Project/Task lookup field to a picklist,we have the feature planned for future release so that you, too, can benefit from the QTE improvements.

# [Installation URL]

Production: [https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaFu](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaFu)
Sandbox: [https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaFu](https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaFu)
