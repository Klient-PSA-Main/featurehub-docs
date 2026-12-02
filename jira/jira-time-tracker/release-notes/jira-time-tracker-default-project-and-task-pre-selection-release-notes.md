---
title: "Jira Time Tracker - Default Project & Task Pre-Selection - Release Notes - 51.9"
type: "Release Notes"
feature: "Jira Time Tracker"
category: "Jira"
published: "2026-06-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AVDpKAO"
keywords: "jira time tracker, default project, default task, pre-selection, prefill, jira issue fields, log time, enable sync jira"
---

# Jira Time Tracker - Default Project & Task Pre-Selection - Release Notes - 51.9

> Jira issues can now carry a default Klient Project and Task, so the Log Time form pre-fills the right project and task automatically.

*Release Notes · [Jira Time Tracker](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AVDpKAO)*

---

Release 51.9 — Update

# Jira Time Tracker: Default Project & Task Pre-Selection

**What changed:** A Jira issue can now carry a default Klient Project and Task, so the Log Time form pre-fills the right project and task automatically instead of making users pick them every time.

- Two new fields on the Jira issue — **Default Klient Project** and **Default Klient Task** (each with help text).
- When set, the Jira Log Time form pre-selects that project/task automatically.
- If both are set and they don't match, the **Task takes precedence**.

#### What value to enter in these fields

Each field expects the **Salesforce record ID** of the project or task — not its name:

- **Default Klient Project** → the Salesforce **Project ID** (the `Krow__Project__c` record Id, starts with `a0H…`).
- **Default Klient Task** → the Salesforce **Task ID** (the `Krow__Task__c` record Id, starts with `a0M…`).

You can copy the ID from the end of the record's URL in Salesforce (e.g. `.../Krow__Task__c/**a0M…**/view`).

#### 🚨 Upgrade Considerations 🚨

- Pre-selection is gated by the **Enable Sync for Jira Time Tracker App** setting (`Krow_Configuration__c.Enable_Sync_for_Jira_Time_Tracker_App__c`) — it must be enabled for defaults to apply.
- Populate the new *Default Klient Project* / *Default Klient Task* fields on the Jira issues where you want a default pre-selection. Enter the Salesforce **Project ID** (`a0H…`) and **Task ID** (`a0M…`) respectively — the record IDs, not the names.

**Learn more:** [Jira Time Tracker Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC1VKAW)

*Release 51.9 — July 17, 2026*
