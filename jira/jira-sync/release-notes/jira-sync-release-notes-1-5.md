---
title: "Jira Sync - Release Notes - 1.5"
type: "Release Notes"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4GrKAK"
keywords: "Jira Sync, Salesforce Jira integration, Klient Jira Sync, Jira Cloud integration, Bidirectional Jira sync, Salesforce Jira REST API, Project sync Jira Salesforce, Jira issue sync to Salesforce, Auto-Sync Jira Klient, Account Code Mapping Jira, Jira custom field mapping Salesforce, Klient PSA Jira"
---

# Jira Sync - Release Notes - 1.5

> Jira Sync 1.5 adds configurable status and priority value mapping, a Project record Quick Action, UI-driven scheduling, and reliable multi-project auto-sync.

*Release Notes · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4GrKAK)*

---

Release 1.5 — Enhancements

# Jira Sync

Bidirectional integration between Klient PSA and Atlassian Jira Cloud for seamless project and task synchronization via REST API.

#### What's New

Release 1.5 puts Status and Priority sync in the admin's hands with configurable picklist value mapping, brings the auto-sync schedule and per-project actions into the Lightning interface, and makes long multi-project sync runs reliable. Admins no longer need Anonymous Apex to manage the schedule, project managers can sync any Klient Project without leaving the record, and customers whose Jira workflows differ from the old hardcoded values can finally translate values both directions through a single textarea.

### Key Capabilities

- **Picklist Value Mapping for Status and Priority** — Configure bidirectional translations between Klient and Jira picklist values through the new **Jira Picklist Value Mapping** field on Account Code Mapping, with support for many-to-one collapsing and direction-specific overrides.
- **Jira Sync Quick Action on Project Records** — Turn Auto-Sync on or off, view the Task Summary, and run Sync Tasks from any Klient Project record without leaving the page; unlinked projects display a clear hint pointing to the existing **Link Jira Project** action.
- **Schedule Auto-Sync from the Interface** — The Scheduled Job Status modal now exposes **Every 15 Minutes**, **Hourly**, and **Unschedule All** buttons so admins manage the auto-sync schedule directly from Lightning.
- **Reliable Multi-Project Auto-Sync and Complete Field Discovery** — Scheduled runs chain through every auto-synced project in one tick, and the Task Summary now surfaces every available Jira custom field with its data type so admins pick the right Klient field type when creating a mapping.

Where to find it: the **Jira Sync** Quick Action on any synced Klient Project record, and the **Scheduled Job** button on the Jira Sync page, which opens the **Scheduled Job Status** window.

#### 🚨 Upgrade Considerations 🚨

- **Status and Priority sync are now opt-in.** Customers upgrading from 1.4 or earlier will lose automatic Status syncing, and those upgrading from 1.3 or earlier will also lose automatic Priority syncing, until an admin creates Account Code Mapping records targeting the Jira **status** and **priority** fields with translations defined in the new **Jira Picklist Value Mapping** field. The Admin Guide includes a starter six-line status mapping covering Not Started, Pending Review, Blocked, In Progress, Completed, and Cancelled.
- **The Jira Sync Quick Action must be added to the Project page layout.** The Quick Action ships with the package but Salesforce does not place it on layouts automatically. Edit the Klient Project page layout, drag the **Jira Sync** Mobile and Lightning Action onto the Salesforce Mobile and Lightning Experience Actions section, and save.

*Release 1.5*
