---
title: "Jira Sync - Selected Work Items - Release Notes - 1.9"
type: "Release Notes"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiVN0AY"
keywords: "Jira Sync, selected work items, pick Jira work items, Add Jira work items, sync some issues only, work items from several Jira spaces, Create parent tasks, Refresh synced tasks, Jira Sync Scope, Jira Sync 1.9"
---

# Jira Sync - Selected Work Items - Release Notes - 1.9

> You can now build a Klient project from only the Jira work items you pick, from any Jira space, instead of syncing a whole space or everything under one work item such as an Epic.

*Release Notes · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiVN0AY)*

---

Release 1.9 — Update

# Jira Sync: Selected Work Items

You can now build a Klient project from only the Jira work items you pick, from any Jira space, instead of syncing a whole space or everything under one work item such as an Epic.

- **Add Jira work items** opens a picker: choose a Jira space, search by key or summary, tick the work items and add them. Tick **Create parent tasks for the epic and anything above it** to nest the tasks as they are in Jira.
- **Refresh synced tasks** and the scheduled auto-sync update the picked tasks from Jira and never import a work item you didn't pick.
- The same work item can have a task in several Klient projects.

Where to find it: the **Selected Work Items** tab of the Klient Jira Sync page, or the **Jira Sync** action on a Klient project that has no Jira link.

**Users will notice:** with Enable Jira Issue Delete on, deleting a Klient task leaves its Jira work item in place while another Klient task is still linked to it.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** only if your org grants access through custom profiles or its own permission sets, add the Jira Sync Scope field on Project and the JiraSelectedWorkItemsController Apex class to them.

*Learn more: [Jira Sync Selected Work Items Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiTl0AI)*

*Release 1.9 — Beta: November 25, 2026*
