---
title: "Jira Sync - Task Sync Follows the Project's Jira Link and Your Access - Release Notes - 1.8"
type: "Release Notes"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dplp0AA"
keywords: "Jira Sync, Sync All Tasks, Sync Specific Task, Task Summary, linked Jira project, not linked to Jira, link the project again, mapped fields read access on save, Jira Sync 1.8, Task Summary field access, record access"
---

# Jira Sync - Task Sync Follows the Project's Jira Link and Your Access - Release Notes - 1.8

> Task syncs now always use the Jira project or work item stored on the Klient project, and they follow each user's Salesforce access: you see and push only the Klient tasks and fields you can read.

*Release Notes · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dplp0AA)*

---

Release 1.8 — Update

# Jira Sync: Task Sync Follows the Project's Jira Link and Your Access

Task syncs now always use the Jira project or work item stored on the Klient project, and they follow each user's Salesforce access: you see and push only the Klient tasks and fields you can read.

- **Sync Specific Task** refuses an issue that isn't in the Jira project linked to the Klient project, and a project that isn't linked shows "This Klient project is not linked to Jira."
- The **Task Summary** needs read access to the Klient project and lists only the tasks you can read. If you can't read a task's name, status or due date, pushing it shows an error instead of sending it.
- When a link is refused because the Jira project or work item is already linked, the message names the other Klient project only if you can see it.

**Users will notice:** pushing a task from the Task Summary or saving a task sends to Jira only the mapped Klient fields that person can read.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** give users who push or save tasks to Jira read access to every Klient field used in a Klient to Jira Account Code Mapping.

*Learn more: [Jira Sync Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA)*

*Release 1.8 — Beta: October 30, 2026*
