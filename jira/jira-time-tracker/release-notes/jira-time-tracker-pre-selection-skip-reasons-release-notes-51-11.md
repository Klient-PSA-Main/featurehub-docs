---
title: "Jira Time Tracker - Pre-Selection Skip Reasons - Release Notes - 51.11"
type: "Release Notes"
feature: "Jira Time Tracker"
category: "Jira"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Au0vKAC"
keywords: "jira time tracker, default project, default task, pre-selection, closed for time entry, archived project, log time, warning message, jira issue fields"
---

# Jira Time Tracker - Pre-Selection Skip Reasons - Release Notes - 51.11

> When a Jira issue's default Klient project or task can't be used, the Log Time form now names the record and explains why instead of silently skipping it.

*Release Notes · [Jira Time Tracker](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Au0vKAC)*

---

Release 51.11 — Update

# Jira Time Tracker: Know Why a Default Project or Task Wasn't Pre-Selected

**What changed:** When a Jira issue's Default Klient Project or Default Klient Task can't be used, the Log Time form now names the record and explains why, instead of silently ignoring the default and leaving you to work out what went wrong.

- Messages name the record they refer to — for example, *“Task 'Design Review' is closed for time entry. Please pick a task manually.”*
- Covers each reason a default is rejected: the task is closed for time entry, its project is closed for time entry, the project is archived, or the record can't be found or isn't accessible to you.
- Every message ends with what to do next, so you can pick a project or task manually and carry on logging time.

#### 🚨 Upgrade Considerations 🚨

- Pre-selection and these messages both require the **Enable Sync for Jira Time Tracker App** setting (`Krow_Configuration__c.Enable_Sync_for_Jira_Time_Tracker_App__c`). When it is off, no default is applied and no message is shown.
- Messages are supplied by Klient PSA and displayed by the Jira Time Tracker app — they appear only on a Jira app version that renders them.

**Learn more:** [Jira Time Tracker Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC1VKAW)

*Release 51.11 — August 20, 2026*
