---
title: "Jira Time Tracker - Quick Start"
type: "Quick Start Guide"
feature: "Jira Time Tracker"
category: "Jira"
published: "2026-05-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABztKAG"
keywords: "jira time tracker quick start, log time jira, jira klient psa getting started, jira timesheet tutorial, connect jira salesforce time tracking"
---

# Jira Time Tracker - Quick Start

> Start logging time to Klient PSA directly from Jira issues in minutes — connect to Salesforce, log your first entry, and manage your weekly timesheet.

*Quick Start Guide · [Jira Time Tracker](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABztKAG)*

---

Quick Start Guide

# Jira Time Tracker

Start logging time to Klient PSA directly from Jira issues in minutes — connect to Salesforce, log your first entry, and manage your weekly timesheet.

### In This Guide

- [1. Connect to Salesforce](#connect)
- [2. Log Time on a Jira Issue](#log-time)
- [3. View Your Timesheet](#timesheet)
- [4. Edit or Delete a Time Entry](#edit-delete)
- [5. Submit Your Timesheet](#submit)
- [6. Quick Reference](#quick-reference)
- [7. Troubleshooting](#troubleshooting)

---

## 1. Connect to Salesforce

The first time you use the app, you'll connect it to your Salesforce org. This is a one-time setup — the connection persists automatically after that.

1. Open any Jira issue
2. Locate the **Klient PSA Time Tracker** panel (labeled **Log Time**) in the issue glance view
3. Enter your **Salesforce Organization URL** (e.g., `https://yourcompany.my.salesforce.com`)
4. Enter the **Connected App Client ID** and **Client Secret** provided by your administrator
5. Click **Continue to Verification**
6. Click the **Open** link to open Salesforce in a new tab
7. Log in to Salesforce if prompted, then enter the verification code shown in the panel
8. Return to Jira and click **Complete Setup**

#### Already set up by your admin?

If your organization has already been configured, the app will skip credential entry and take you directly to the verification step — or connect automatically if your session is still active.

![Salesforce connection setup form in the Jira issue panel with fields for organization URL, client ID, and client secret](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-q1-credential-entry-screen.png)

## 2. Log Time on a Jira Issue

1. Open the Jira issue you worked on
2. Expand the **Klient PSA Time Tracker** panel
3. Select a **Project** from the dropdown (type to search)
4. Optionally select a **Task** within that project
5. Optionally select a **Role** (appears only when the project has roles configured)
6. Set the **Date** (defaults to today)
7. Enter the number of **Hours** worked
8. Optionally add **Notes** describing the work
9. Click **Log Hours**

#### Jira context is attached automatically

The Jira issue key, summary, and link are automatically included in the time entry — you don't need to reference them manually.

#### Project and task already filled in?

If the fields are pre-filled and grayed out, this Jira issue is already linked to a Klient PSA task. Use the **Change Linked Task** toggle to override if needed.

![Klient PSA Time Tracker Log Time form showing a selected project, optional task dropdown, date picker set to today, hours field, and the Log Hours button](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-q2-log-time-form-filled.png)

## 3. View Your Timesheet

1. In the **Klient PSA Time Tracker** panel, click the **My Timesheet** tab
2. Use the **7-day calendar bar** at the top to navigate between weeks
3. Review the hours summary: total, billable, and non-billable hours for the selected week
4. Scroll to see individual time entry cards — each shows project, task, Jira issue, and approval status

## 4. Edit or Delete a Time Entry

### Edit an Entry

1. Locate the entry in the **My Timesheet** tab
2. Click the **Edit** button on the entry card
3. Update the **Hours**, **Notes**, or **Billable** toggle as needed
4. Click **Save**

### Delete an Entry

1. Locate the entry in the **My Timesheet** tab
2. Click the **Delete** button on the entry card
3. Confirm the deletion in the dialog

#### Holiday and PTO entries

Entries marked as Holiday or PTO are system-managed and cannot be edited or deleted.

## 5. Submit Your Timesheet

1. In the **My Timesheet** tab, review your entries for the week
2. Click **Submit** to send the timesheet for manager approval
3. Entries change to **Submitted** status (shown in blue)

If you need to make corrections after submitting, click **Recall** to pull the timesheet back before it is approved.

## 6. Quick Reference

| Action | How |
| --- | --- |
| Log time | Panel → **Log Time** tab → fill fields → **Log Hours** |
| View timesheet | Panel → **My Timesheet** tab |
| Navigate weeks | Click a day in the 7-day calendar bar |
| Edit an entry | Entry card → **Edit** → update → **Save** |
| Delete an entry | Entry card → **Delete** → confirm |
| Submit timesheet | **My Timesheet** → **Submit** |
| Recall timesheet | **My Timesheet** → **Recall** |
| Override linked task | Enable **Change Linked Task** toggle |

## 7. Troubleshooting

### Common Issues

#### Issue: Project or task dropdown is empty

**Cause:** The project may be archived or have time entry closed, or your Klient PSA permissions may not include those records.

**Solution:**

1. Ask your Salesforce administrator to verify the project's **Archived** and **Close Time Entry** settings in Klient PSA
2. Confirm you have the appropriate Klient PSA license and project access

#### Issue: Verification code doesn't work or has expired

**Cause:** Device flow verification codes expire after a set time (typically 15 minutes).

**Solution:**

1. Return to the panel and click to generate a new verification code
2. Complete the Salesforce verification within the time limit shown
3. Make sure you're logged into the correct Salesforce org before entering the code

#### Issue: "Failed to log hours" error after clicking Log Hours

**Cause:** The time entry could not be saved — often due to a validation rule in Klient PSA or a permission issue.

**Solution:**

1. Check that the **Hours** field contains a positive number
2. Confirm the **Date** is in a valid period
3. Contact your administrator if the error message references a specific validation rule
