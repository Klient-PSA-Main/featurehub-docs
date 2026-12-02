---
title: "Mobile Timesheet - Feature Reference"
type: "Feature Reference"
feature: "Mobile Timesheet"
category: "Time & Expense"
published: "2026-08-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AzqDKAS"
keywords: "mobile timesheet, My Mobile Timesheet, log time on mobile, Salesforce mobile timesheet, enter hours mobile, whole week entry, log a whole week, week grid, per-day hours, bulk week save, week total, submit timesheet mobile, recall timesheet mobile, Klient PSA time entry, timesheet configuration"
---

# Mobile Timesheet - Feature Reference

> Comprehensive documentation for the Klient PSA Mobile Timesheet — access and setup, navigating the week, logging time by day or for a whole week, and submitting or recalling a timesheet.

*Feature Reference · [Mobile Timesheet](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AzqDKAS)*

---

Feature Reference

# Mobile Timesheet

Comprehensive documentation for all Mobile Timesheet capabilities organized by category, covering access and setup, navigating the week, logging time, and submitting a timesheet.

Access and Setup

[1.1 My Mobile Timesheet Tab](#feature-1-1) [1.2 Permissions](#feature-1-2) [1.3 Mobile Menu Placement](#feature-1-3) [1.4 Time Entry Form Fields](#feature-1-4) [1.5 Timesheet Configuration Settings](#feature-1-5)

Navigating the Week

[2.1 Date Picker](#feature-2-1) [2.2 Week Summary](#feature-2-2) [2.3 Daily Summaries](#feature-2-3) [2.4 Daily View](#feature-2-4) [2.5 Project View](#feature-2-5) [2.6 Work with a Single Day](#feature-2-6)

Logging Time

[3.1 New Time Entry](#feature-3-1) [3.2 Log Time for a Day or the Whole Week](#feature-3-2) [3.3 Week Grid with Per-Day Hours](#feature-3-3) [3.4 Week Navigator in the Week Grid](#feature-3-4) [3.5 Live Week Total](#feature-3-5) [3.6 Hours Input Formats](#feature-3-6) [3.7 Per-Day Validation](#feature-3-7) [3.8 Billable Handling](#feature-3-8) [3.9 One Save for the Whole Week](#feature-3-9) [3.10 Weeks Split by Month](#feature-3-10)

Submitting and Recalling

[4.1 Submit a Timesheet](#feature-4-1) [4.2 Recall a Timesheet](#feature-4-2)

---

## 1. Access and Setup

### 1.1 My Mobile Timesheet Tab

The Mobile Timesheet is reached from the Salesforce mobile app as **My Mobile Timesheet**.

#### What it does

Provides a timesheet built for a phone: a week at a glance, per-day detail, and time entry, inside the Salesforce mobile app rather than the desktop My Timesheets tab.

#### Who it's for

Consultants and field staff who log time away from a desk.

#### Why use it

Time gets logged when the work happens instead of being reconstructed at the end of the week.

#### How to Use It

1. Install the **Salesforce mobile app** and sign in.
2. Tap **Menu**.
3. Tap **My Mobile Timesheet**.

#### Tips

- Available as of **Klient 39.3**.
- If the item is not in the Menu, it can still be reached through **All Items** — see 1.3 to put it in the Menu itself.

### 1.2 Permissions

Access comes from the Klient permission set groups.

#### What it does

Members of **Klient User**, **Klient User No Currency**, or **Klient Admin** can use the Mobile Timesheet. Klient Admins have full use by default.

#### Who it's for

Salesforce administrators granting time-entry access.

#### Why use it

One permission set group assignment covers every back-end object the Mobile Timesheet needs.

#### How to Use It

1. In **Setup**, search for **Permission Set Groups**.
2. Open **Klient User**.
3. Click **Manage Assignments**, then **Add Assignments**.
4. Select the users and click **Assign**.

#### Tips

- Editing timesheet behaviour additionally needs access to the **Klient Timesheet Configuration** custom setting (see 1.5).
- Time entries are created against a **Project Resource**, so each user needs one.

### 1.3 Mobile Menu Placement

Add **My Mobile Timesheet** to the mobile Menu so users do not have to look under All Items. In **Setup**, search for **Salesforce Navigation**, move **My Mobile Timesheet** from Available to Selected, order it, and **Save**. This can be set org-wide.

### 1.4 Time Entry Form Fields

The fields on the new time entry form come from the **Mobile Timesheet Detail Fieldset** on the **Timesheet Detail** object (Setup → Object Manager → Timesheet Detail → Field Sets). Adjust that field set to change what the form asks for.

### 1.5 Timesheet Configuration Settings

The Mobile Timesheet honours a subset of the **Klient Timesheet Configuration** custom setting, so mobile and desktop behave consistently. Settings that apply include: Account Required, Allow New Time Entry After Submit, Disable Account, Disable Billable Flag, Disable Notes, Disable Completed Tasks, Disable Milestone, Disable Project, Disable Task, Disable Time Approval, Display Assigned Tasks Only, Enable Max Hour Per Day Limit, Enable Timesheet Recall, Exclude Timesheet Weekends, Include Holidays on Timesheets, Include PTO on Timesheets, Make Billable Flag Read-Only, Max Total Hours, Milestone Required, Min Total Hours, Notes Required, Project Required, Task Required, Unlock Timesheet on Approval, and Validate Against Project Hours. **Week Start Day** lives in the Klient Configuration custom setting. These can be set org-wide or per user.

---

## 2. Navigating the Week

### 2.1 Date Picker

Defaults to today and shows the full week containing today. Icons on either side move to the previous and next week.

### 2.2 Week Summary

A summary for the selected week showing the **Week Range**, **Total Hours**, **Billable Hours**, and **Non-Billable Hours**.

### 2.3 Daily Summaries

Hours worked broken down by day across the week.

### 2.4 Daily View

Summarizes time entry information by day.

### 2.5 Project View

Summarizes time entry information by project, for checking how a week was distributed across work.

### 2.6 Work with a Single Day

Tap a specific date in the week to see and work with the time entries for that day.

---

## 3. Logging Time

### 3.1 New Time Entry

Create a time entry from the Mobile Timesheet, starting with the task the time belongs to.

#### What it does

Opens the new entry form, where a task is selected and then hours and notes are captured. Which fields appear is controlled by the Mobile Timesheet Detail Fieldset (1.4) and the Timesheet Configuration settings (1.5).

#### Who it's for

Anyone logging their own time from a phone.

#### Why use it

Captures time against the right task without opening the desktop timesheet.

#### How to Use It

1. Open **My Mobile Timesheet** and start a new entry.
2. Select the **task** the time belongs to.
3. Choose whether to log for a single day or the whole week (see 3.2).
4. Enter hours, and notes if required.
5. Save.

#### Tips

- **Display Assigned Tasks Only** narrows the task list to tasks you are assigned to.
- Notes can be required or hidden entirely through Timesheet Configuration.

### 3.2 Log Time for a Day or the Whole Week

On a new time entry, choose whether it covers one day or the entire week.

#### What it does

Presents a **Log time for** choice — two buttons, **Day** and **Whole Week** — after the field-set fields and just above where hours are entered. Day is selected by default and keeps the original single-date behaviour unchanged. Whole Week replaces the single **Select a date** field with a week navigator and swaps in a per-day grid (3.3), so one task can be logged across the week in one pass.

#### Who it's for

Anyone who works the same task across several days and would otherwise repeat the add-entry flow day after day.

#### Why use it

Turns logging a week on one task into one trip through the form instead of up to seven.

#### How to Use It

1. Tap the **New Entry** button. It is available on the **Summary View** and on the **single-day** screen after tapping a date; both open the same new time entry form.
2. Select a task.
3. Under **Log time for**, tap **Day** or **Whole Week**.
4. For **Day**, enter Notes and Hours as before.
5. For **Whole Week**, fill in the days you worked (see 3.3) and save once (see 3.9).

![The new time entry form with the Log time for choice highlighted, showing the Day and Whole Week buttons below Billable and above Notes and Hours](https://klient.com/wp-content/uploads/2026/08/mobile-timesheet-whole-week-log-time-for-control-51-11-scaled.png)

#### Tips

- Single-day entry is unchanged — choosing Day behaves exactly as it did before.
- The choice appears once a task is selected. In orgs where a task is not required (**Disable Task**, **Disable Milestone**, or Task Required off), it is available from the start.
- The choice is offered on **new entries only**. Editing a saved entry keeps the single-day form.
- On the single-day screen the New Entry button follows the existing **Allow New Time Entry After Submit** rule, so it may be hidden once the week has been submitted.

### 3.3 Week Grid with Per-Day Hours

A row per day of the week, each with its own hours field and optional note.

#### What it does

Shows a labelled hours field for every day in the selected week. Leave a day blank and nothing is logged for it. Where notes are enabled, each day can carry its own note, so a single task can be described differently on different days.

#### Who it's for

Anyone logging a full week of work on one task.

#### Why use it

The whole week is visible at once, so gaps are obvious before saving rather than after.

#### How to Use It

1. Choose **Whole Week** under Log time for.
2. Enter hours against each day you worked.
3. Add a per-day **Note** where notes are enabled.
4. Leave days you did not work empty.

#### Tips

- Only days with hours produce a time entry — blanks are skipped.
- Which days appear follows the week rules already in place, including **Week Start Day** and **Exclude Timesheet Weekends**.

![The Whole Week grid with hours and a note entered against Monday 17 and the remaining days left blank](https://klient.com/wp-content/uploads/2026/08/mobile-timesheet-whole-week-grid-hours-notes-51-11-scaled.png)

### 3.4 Week Navigator in the Week Grid

The week grid carries its own back and forward controls with the week shown between them, so time can be logged for a week other than the one currently open — matching what single-day entry already allowed.

### 3.5 Live Week Total

A running **Week Total** updates as hours are typed, so the week can be checked against what was actually worked before saving.

### 3.6 Hours Input Formats

Hours fields accept decimals or clock time and normalise on exit — **1.5**, **1,5**, and **1:30** all mean an hour and a half. The same parsing applies to single-day entry and to every day in the week grid, so a comma decimal separator works without switching device settings.

### 3.7 Per-Day Validation

Each day in the week grid is validated on its own. A problem is called out in red against that day — for example *"Note required for Tue"* — and the save is held with a **"Please fix the highlighted day(s) before saving."** message until every flagged day is corrected. Existing rules still apply per day, including **Enable Max Hour Per Day Limit** and any required fields.

![Per-day validation on the Whole Week grid, showing Note required for Tue against Tuesday 18 and a message asking the user to fix the highlighted days before saving](https://klient.com/wp-content/uploads/2026/08/mobile-timesheet-whole-week-per-day-validation-51-11-scaled.png)

### 3.8 Billable Handling

Billable or non-billable is resolved for each day from the task and assignment, exactly as it is for a single-day entry, so a week logged in one pass produces the same data as seven entries made one at a time. **Disable Billable Flag** and **Make Billable Flag Read-Only** continue to apply.

### 3.9 One Save for the Whole Week

A single save commits every day entered.

#### What it does

Writes the week's entries together in one transaction, creating the timesheet and its per-day splits as needed, instead of saving each day separately.

#### Who it's for

Anyone logging a full week from a phone, where every extra round trip costs time.

#### Why use it

One save means one wait and one confirmation, and the week either lands together or not at all.

#### How to Use It

1. Fill in the days you worked in the week grid.
2. Check the **Week Total**.
3. Save once.

#### Tips

- If a day fails validation the save is held so the day can be fixed first (see 3.7).
- Single-day saves are unaffected and continue to behave as before.

### 3.10 Weeks Split by Month

When **Enable Timesheet Split By Month** is checked in Klient Configuration and a week spans two months, each saved row belongs to one month. When you edit a saved row for the week, the other month's days are greyed out and a note names them, for example "Mon belongs to the other month. Edit it on that month's line." Enter those hours on the other month's row, so they count in that month's totals and invoices.

---

## 4. Submitting and Recalling

### 4.1 Submit a Timesheet

Submits the week for approval. Once submitted the submit control disappears. It returns when further time is added to the week, so the new entries can be submitted too, where **Allow New Time Entry After Submit** permits it.

### 4.2 Recall a Timesheet

Recalls every timesheet submitted for the week, returning them to an editable state. Available when **Enable Timesheet Recall** is switched on. Approval itself happens elsewhere — see the Timesheet Approval documentation.
