---
title: "Jira Sync - Link a Project to a Jira Work Item - Release Notes - 1.6"
type: "Release Notes"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpXJ0AY"
keywords: "Jira Sync, Jira work item link, link Klient project to Epic, Jira Epic to Klient project, Link Jira Project, Link to Existing, Sync Now work item, JIRA Issue Key, several Klient projects one Jira project, Jira Sync 1.6"
---

# Jira Sync - Link a Project to a Jira Work Item - Release Notes - 1.6

> You can now link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project, so several Klient projects can share one Jira project.

*Release Notes · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpXJ0AY)*

---

Release 1.6 — Update

# Jira Sync: Link a Project to a Jira Work Item

You can now link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project, so several Klient projects can share one Jira project.

- In **Link Jira Project** on a project record, or **Link to Existing** on the **Klient Jira Sync** tab, choose the whole Jira project or one work item of any type except a sub-task.
- **Sync Tasks** and auto-sync bring in everything under the linked work item, including sub-tasks, but not the work item itself.
- **Sync Now** on the **Klient Jira Sync** tab can create a new Klient project from one work item, and **Projects Already Synced** shows each linked work item with its work type.

Klient never creates, renames or deletes their Jira project or linked work item, and tasks created in Klient for them are not created in Jira.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** to show which work item a project is linked to, add the JIRA Issue Key, JIRA Issue Type and JIRA Issue URL fields to the Klient Project page layout.
- **Admin action:** only if your org grants Jira Sync access through its own permission sets, give them read and edit access to the JIRA Issue ID, JIRA Issue Key, JIRA Issue Type and JIRA Issue URL fields on Klient Project.

*Learn more: [Jira Sync Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA)*

*Release 1.6 — Beta: October 8, 2026*
