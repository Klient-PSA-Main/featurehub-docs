---
title: "Jira Time Tracker - Release Notes - Baseline"
type: "Release Notes"
feature: "Jira Time Tracker"
category: "Jira"
published: "2026-05-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABwfKAG"
keywords: "jira time tracker, klient psa jira, log time jira, jira timesheet salesforce, jira klient psa integration, release notes baseline"
---

# Jira Time Tracker - Release Notes - Baseline

> Introducing the Klient PSA Time Tracker for Jira — log time and manage timesheets directly from Jira issues, connected to Salesforce in real time.

*Release Notes · [Jira Time Tracker](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABwfKAG)*

---

Baseline Release — New

# Jira Time Tracker

Log time to Klient PSA directly from Jira issues — no context switching, no manual data entry.

#### What's New

The Klient PSA Time Tracker for Jira brings time logging and timesheet management into your Jira workflow. Open any Jira issue and log billable hours to the right Klient PSA project and task — with the Jira issue details automatically captured in the time entry. Consulting teams and developers can now track time where the work happens, keeping PSA data accurate without leaving Jira.

### Key Capabilities

- **Log Time from Any Jira Issue** — Select a project, task, role, date, and hours directly from the Jira issue panel. The Jira issue key, summary, and URL are automatically attached to every entry.
- **Live Salesforce Data** — Project and task dropdowns load in real time from Klient PSA, ensuring you always log to valid, open records.
- **Weekly Timesheet View** — Review, edit, and manage all time entries for the week in the **My Timesheet** tab, with a billable/non-billable hours summary.
- **Timesheet Approval Workflow** — Submit timesheets for manager approval and recall them if corrections are needed, with full approval status tracking.
- **Secure OAuth Authentication** — Connects to Salesforce via a one-time device flow verification — no passwords stored, sessions refresh automatically.

![Jira issue glance panel displaying the Klient PSA Time Tracker with project dropdown, task dropdown, date picker, hours field, and Log Hours button](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-r1-log-time-panel-Wrapped.png)

#### Access

Open any Jira issue → locate the **Klient PSA Time Tracker** panel in the issue glance view (labeled **Log Time**).

#### 🚨 Upgrade Considerations 🚨

- **Salesforce Connected App required** — A Connected App with OAuth 2.0 Device Flow must be created in your Salesforce org before users can authenticate. See the Admin Guide for setup steps.
- **Forge app installation required** — A Jira administrator must install and configure the app before it appears on Jira issues.
- **Klient PSA licenses** — Users must have active Klient PSA licenses to access project and task data through the app.

*Baseline Release*
