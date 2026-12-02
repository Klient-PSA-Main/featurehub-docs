---
title: "Mobile Timesheet"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWhSAO"
keywords: "log time on phone, mobile app timesheet, track time from mobile, submit timesheet on phone, salesforce mobile time entry, my mobile timesheet tab, enter time on the go, mobile timesheet permissions setup"
---

# Mobile Timesheet

> The Mobile Timesheet gives you a convenient way to log your time from a mobile device. Whether you’re on the road or simply prefer to log time with the Salesforce app on your phone, the Mobile Timesheet allows you to to 

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWhSAO)*

---

# Table of Contents

[**Prerequisites**](#Prerequisites)

[Required Version](#Required_Version)
[User Permissions](#User_Permissions)
[Existing Data](#Existing_Data)

[**How to Configure**](#How_to_Configure)

[Assign Permissions for Users to Access the Mobile Timesheet](#Assign_Permissions_for_Users_to_Access_the_Mobile_Timesheet)
[Add My Mobile Timesheet to the Mobile Menu](#Add_My_Mobile_Timesheet_to_the_Mobile_Menu)
[Customize Your Mobile Timesheet](#Customize_Your_Mobile_Timesheet)

[**How to Use**](#How_to_Use)

[How to Access the Mobile Timesheet](#How_to_Access_the_Mobile_Timesheet)
[Know Your Way Around the Mobile Timesheet](#Know_Your_Way_Around_the_Mobile_Timesheet)

[Date Picker](#Date_Picker)
[Week Summary](#Week_Summary)
[Daily Summaries](#Daily_Summaries)
[Daily View](#Daily_View)
[Project View](#Project_View)
[Submit and Recall a Timesheet](#Submit_and_Recall_a_Timesheet)
[Work with a Single Day](#Work_with_a_Single_Day)

---

# []Prerequisites

## []Required Version

This feature is available as of Klient 39.3.

## []User Permissions

| <br>To access **Mobile Timesheet** from the mobile app | <br>Users added to the **Klient User**, **Klient User No Currency** and **Klient Admin** permission set groups can access the **Mobile Timesheet.** |
| --- | --- |
| To configure any custom settings related to timesheets (mobile or desktop) | Access to the **Klient Timesheet Configuration** custom setting |
| To add **My Mobile Timesheet Tab** to the mobile **Menu** | **Salesforce Admins** must add the **My Mobile Timesheet** tab to the mobile **Menu** for Klient users, or set it as an org-wide default. |
| <br>To configure fields on the new time entry form | A user must have access to the **Mobile Timesheet Detail Fieldset** in the **Field Sets **section of the **Timesheet Detail** object. |

## []Existing Data

- **Tasks** - If you wish to track time entries related to task records
- **Projects** - If you wish to track time entries related to project records
- **Accounts** - If you wish to track time entries related to account records
- **Project Resources** - Since time entries are created for a project resource

# []How to Configure

## []Assign Permissions for Users to Access the Mobile Timesheet

To give individual users access to all back-end positions required to use the **Mobile Timesheet**:

1. As a **System Administrator**, click the ! icon and click **Setup**.
2. Search for `permission sets` and click **Permission Set Groups**.
3. Click **Klient User** in the **Permission Set Group Label** column.
4. Click **Manage Assignments**.
5. Click **Add Assignments**.
6. Select the users you wish to add. Click **Assign**.
7. Click **Done**.

Note: **Klient Admins** can make full use of the **Mobile Timesheet** by default.

## []Add My Mobile Timesheet to the Mobile Menu

1. As a **System Administrator**, click the ! icon and click **Setup**.
2. Search for `salesforce navigation` and click **Salesforce Navigation**.
3. Select **My Mobile Timesheet **from the **Available** list and click the **Add** arrow to move it to the **Selected** list.
4. Move it up or down as you wish.
5. Click **Save**.

!

This will allow **My Mobile Timesheet** (the **Mobile Timesheet **app) to show conveniently in the mobile **Menu**.

Without making this change, you would still be able access the** Mobile Timesheet** by clicking **All Items** in the **Menu**.

!

## []Customize Your Mobile Timesheet

You can customize the way the **Mobile Timesheet** works—at an org-wide level or for specific users—with a number of fields in the **Klient Timesheet Configuration **custom setting.

Most of the fields in this custom setting will affect the behaviour of the **My Timesheets** tab but there is a relevant subset that will also affect the behaviour of the **Mobile Timesheet. **These include:

- Account Required
- Allow New Time Entry After Submit
- Disable Account
- Disable Billable Flag
- Disable Notes
- Disable Completed Tasks
- Disable Milestone
- Disable Project
- Disable Task
- Disable Time Approval
- Display Assigned Tasks Only
- Enable Max Hour Per Day Limit
- Enable Timesheet Recall
- Exclude Timesheet Weekends
- Include Holidays on Timesheets
- Include PTO on Timesheets
- Make Billable Flag Read-Only
- Max Total Hours
- Milestone Required
- Min Total Hours
- Notes Required
- Project Required
- Task Required
- Unlock Timesheet on Approval
- Validate Against Project Hours
- Week Start Day (this field is in the **Klient Configuration** custom setting)

For additional information about these fields and more, read our help article on the [Klient Timesheet Configuration Custom Setting](https://krowsoftware.my.site.com/customer/s/article/klient-timesheet-configuration-custom-setting).

# []How to Use

## []How to Access the Mobile Timesheet

Make sure that you have the [**Salesforce mobile app**](https://trailhead.salesforce.com/en/content/learn/modules/lex_salesforce1_basics/lex_salesforce1_basics_getting_started) installed on your mobile device and that you are logged in.

1. Tap **Menu**.

!

1. Tap **My Mobile Timesheet**.

!

1. You should now see the **Mobile Timesheet **below.

!

## []Know Your Way Around the Mobile Timesheet

### []Date Picker

!

The **Date Picker **will always default to today’s date. It will show you the full week associated with today’s date.

Icons to the left and right of the date picker allow you to navigate to previous and next weeks.

### []Week Summary

!

You will also see a summary of the timesheets for that particular week.

This summary includes:

- The **Week Range** !
- The **Total Hours** ! for the week
- The **Billable Hours** ! for the week
- The **Non-Billable Hours** ! for the week

### []Daily Summaries

!

**Daily Summaries** show your hours worked by day.

### []Daily View

The **Daily View** will summarize time entry information by day.

!

### []Project View

The **Project View** will summarize time entry information by project.

!

### []Submit and Recall a Timesheet

The ! icon allows you to submit a timesheet for approval. Once submitted, this icon will disappear. The icon will reappear when you add additional time entries to your week, allowing you to submit those new entries too (if this capability is enabled in the **Timesheet Configuration** custom setting).

The ! icon allows you to recall all timesheets that were previously submitted for the week.

### []Work with a Single Day

Tap on a specific date of the week to see the time entries associated with that day.

From this view, you can enter a new time entry for the selected date using the ! icon. This will open a the page shown below.

!

You can view whether a time entry is **Billable** ! or **Non-Billable** !.

The ! icon lets you edit an existing time entry.

The ! icon shows you that there are notes associated with this time entry.

The ! icon shows you that there are no notes associated with this time entry.

If you click on a notes icon, you can edit the note for that particular time entry.

The ! icon on a time entry indicates that this time entry was submitted with a timesheet and is locked (can no longer be edited). If you recall the timesheet, you will once again be able to edit this time entry.

The ! icon on a time entry indicates that this time entry is for for vacation or PTO.
