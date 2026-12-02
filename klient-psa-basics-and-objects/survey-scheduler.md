---
title: "Survey Scheduler"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA3gCAE"
keywords: "send surveys automatically, recurring survey, automate feedback requests, schedule csat survey, automatic survey distribution, survey cadence, set up survey recurrence, periodic surveys, timed survey sending, survey automation, auto-send nps, schedule feedback emails"
---

# Survey Scheduler

> Klient makes it easy to create, send, and report on surveys to gather feedback so that you can best serve your customers. Go one step further and schedule Klient Surveys to send automatically at the frequency your busine

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA3gCAE)*

---

## Table of Contents

[Schedule a Survey](#Schedule_Survey)
[Configuration Consideration(s)](#Configuration_Considerations)

Create Survey Schedules through the Klient Survey Scheduler to establish a routine cadence upon which Surveys are automatically delivered via email based on user-defined criteria.

- Schedule a recurrence to send surveys that repeat over days, weeks, or months.
- Preview the recipients of the scheduled survey
- Schedule survey distribution based on projects or accounts
- Use custom filter logic to send surveys with criteria that you define
- Quickly enable or disable scheduled surveys
- Add additional emails as (non-contact) survey recipients

```
**Note**: Klient Surveys and an active Site must already exist to leverage the Survey Scheduler.
```

### [**Schedule a Survey**]

1. Search for and select** Klient Survey Scheduler** from the **App Launcher**

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH5&feoid=00N1P00000A2Spm&refid=0EM4z000000lcxY)

1. Klient opens the Survey Scheduler UI

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH5&feoid=00N1P00000A2Spm&refid=0EM4z000000lcxi)

Initially, the Scheduler Status is **Inactive **until a User manually toggles the Scheduler Status to **Active**. Once the Scheduler is activated, the **Create New Schedule** button is enabled and available.

1. Click on the **Scheduler Status** toggle to Activate, then **Create New Schedule**

![Scheduler is Active.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH5&feoid=00N1P00000A2Spm&refid=0EM4z000000lcyM)

**Note: **Once Active, the Scheduler cannot be set to Inactive from the Survey Scheduler UI. Rather, if necessary, delete the Scheduled Job from **Setup **> **Scheduled Jobs**.

1. Klient displays the Create New Schedule form and path to select the Survey, define the schedule and criteria, specify recipients, and preview the job.
2. **Select Survey** - Enter a **Name **for the Scheduled Survey, select the appropriate **Survey **(all active Surveys are available), set the Status to **Active. **If you’re not quite ready to move forward with the automatic distribution, consider setting the Status to Inactive. Optionally specify an **Org-Wide Email Address** to populate as the From address on the Survey email. Click **Next**.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH5&feoid=00N1P00000A2Spm&refid=0EM4z000000lcxn)

1. **Define Schedule** - Specify the **Start Date**, **End Date**, and **Recurrence Frequency** as appropriate, click **Next**

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH5&feoid=00N1P00000A2Spm&refid=0EM4z000000lcxs)

**Start Date** - Specify the date from when we need to being sending the Survey
**End Date** - Set the date the Scheduler should stop sending the Survey
**Recurrence Frequency** - Send Once (send the survey only one time, based on the Start Date) or Repeat distribution Daily (default), Weekly, or Monthly, on a specific day of the Week
**Interval - **Send surveys based on specific time period. After selecting Interval, define criteria in the next step (for example, 8 weeks after Project Start Date).

1. **Set Criteria** - Select from where Surveys should be sent (Project or Account Object), and whether or not conditions are required. Click **Next**.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH5&feoid=00N1P00000A2Spm&refid=0EM4z000000lcxx)

>

**Note:** Accounts and Klient Projects for which the **Exclude From Survey Scheduler** field is checked are not taken into account by the Survey Scheduler process.

1. **Select Recipients -** Select which Project-related Contact(s) should receive the Survey and the specific **Email Template** for the job. **Other Email Addresses **can be added optionally. Click **Next**.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH5&feoid=00N1P00000A2Spm&refid=0EM4z000000lcy2)

1. **Preview **- Review your New Schedule, making corrections as needed via the **Back **button; otherwise, **Save Schedule**

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH5&feoid=00N1P00000A2Spm&refid=0EM4z000000lcyC)

1. The new Schedule Record displays in Survey Scheduler for further management (if necessary) and status monitoring along with other Schedule Records.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMH5&feoid=00N1P00000A2Spm&refid=0EM4z000000lcyH)

**Action **- There are two Action icons:

**Edit **- Edit Inactive Schedule Records. The **Edit icon** will not be enabled if the Status is Active. Inactive Schedule Records will open in edit mode for further updates to the Schedule Record Detail.

**Preview **- Click on the **Preview icon** to open the Schedule Record in preview mode and, if necessary, update the the Status. Once the Status is set to Inactive, the Edit icon is enabled and updates can be made.

**Process Status** - Indicates status of the Schedule Record

**Completed - **Record processed successfully

**Error - **Record did not processed successfully

**In Progress - **Record is in progress

**Recipients **- Click the **View All **to display allrecipients scheduled to receive Survey emails for the Schedule Record

### [**Configuration Consideration(s)**]

To add this feature, permissions must be granted to the object(s) and all related fields.

**Objects: **

1. Krow__Klient_Survey_Schedule__c
2. Krow__Scheduled_Klient_Survey__c
3. Krow__Scheduled_Klient_Survey_Recipient__c
4. Krow__Scheduler_Criteria__c

**Visualforce Pages:**

1. Klient Survey Schedule - NewKlientSurveyScheduleRecordPage
2. Scheduled Klient Survey - NewScheduledKlientSurveyPage
3. Scheduled Klient Survey Recipient - ScheduledKlientSurveyRecipientPage
4. Scheduler Criteria - NewSchedulerCriteriaRecordPage

**Permission Sets: **Klient Survey Scheduler

**Version**: 39.4 and above
