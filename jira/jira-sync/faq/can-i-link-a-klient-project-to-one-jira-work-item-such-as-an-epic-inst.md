---
title: "Can I link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpVh0AI"
keywords: "Link to Epic, link work item, Jira Epic to Klient project, Link Jira Project, Link Work Item, Next: Choose Work Item, work item link, share one Jira project, JIRA Issue Key"
---

# Can I link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project?

> Yes. Link Jira Project can link a Klient project to one work item of any type except a sub-task, and task sync then imports only the items under it.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpVh0AI)*

---

## Question

Can I link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project?

## Answer

Yes. On the Klient project, click Link Jira Project, select the Jira project, choose Link to one top-level work item in it (e.g. an Epic), click Next: Choose Work Item, select the item and click Link Work Item. Any work type except a sub-task can be linked; turn on Show sub-level work items to see items that sit under another one. Task sync then imports everything under that item (its children, their children and sub-tasks), not the item itself, so several Klient projects can share one Jira project. A Klient project is linked to either a whole Jira project or one work item, never both; for a work-item link, Klient doesn't create Jira issues for tasks added in Klient, and renaming or deleting the Klient project never changes Jira. To create a new Klient project from a work item, use Sync Now on the Klient Jira Sync tab and choose One top-level work item in it.

**Question:** Can I link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project?

**Answer:** Yes. On the Klient project, click Link Jira Project, select the Jira project, choose Link to one top-level work item in it (e.g. an Epic), click Next: Choose Work Item, select the item and click Link Work Item. Any work type except a sub-task can be linked; turn on Show sub-level work items to see items that sit under another one. Task sync then imports everything under that item (its children, their children and sub-tasks), not the item itself, so several Klient projects can share one Jira project. A Klient project is linked to either a whole Jira project or one work item, never both; for a work-item link, Klient doesn't create Jira issues for tasks added in Klient, and renaming or deleting the Klient project never changes Jira. To create a new Klient project from a work item, use Sync Now on the Klient Jira Sync tab and choose One top-level work item in it.
