---
title: "How do I pause auto-sync for one project without losing its task settings?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpaX0AQ"
keywords: "Pause auto-sync, Project Auto-Sync, Auto-Sync All, task Auto-Sync, Task Summary, Jira Sync action, stop syncing one project, scheduled sync"
---

# How do I pause auto-sync for one project without losing its task settings?

> Turn off Project Auto-Sync in the Task Summary; the scheduled sync skips the project and each task keeps its own Auto-Sync setting.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpaX0AQ)*

---

## Question

How do I pause auto-sync for one project without losing its task settings?

## Answer

Turn off Project Auto-Sync in the project's Task Summary on the Klient Jira Sync tab, or the Auto-Sync toggle in the Jira Sync action on the project record. The scheduled auto-sync then skips that project and the Auto-Sync All and per-task toggles are disabled, but each task keeps its saved Auto-Sync setting and uses it again when you turn Project Auto-Sync back on. You can still run Sync Tasks by hand while it is off; it updates only tasks whose own Auto-Sync is on. Changes saved in Klient still go to Jira for tasks with Update Task In Jira checked.

**Question:** How do I pause auto-sync for one project without losing its task settings?

**Answer:** Turn off Project Auto-Sync in the project's Task Summary on the Klient Jira Sync tab, or the Auto-Sync toggle in the Jira Sync action on the project record. The scheduled auto-sync then skips that project and the Auto-Sync All and per-task toggles are disabled, but each task keeps its saved Auto-Sync setting and uses it again when you turn Project Auto-Sync back on. You can still run Sync Tasks by hand while it is off; it updates only tasks whose own Auto-Sync is on. Changes saved in Klient still go to Jira for tasks with Update Task In Jira checked.
