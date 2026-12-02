---
title: "Will deleting a Klient project delete its Jira project?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpc90AA"
keywords: "Delete Klient project, delete Jira project, Enable Jira Project Delete, Krow User Configuration, cascading delete, opt-in delete, work item link, Klient Jira Sync Admin"
---

# Will deleting a Klient project delete its Jira project?

> No, not by default: a Klient project delete reaches Jira only when Enable Jira Project Delete is checked, and never for a project linked to one work item.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpc90AA)*

---

## Question

Will deleting a Klient project delete its Jira project?

## Answer

Not by default. Deleting a Klient project deletes its linked Jira project, with every work item in it, only when Enable Jira Project Delete is checked in Setup → Custom Settings → Krow User Configuration; it is off by default. It never applies to a Klient project linked to one Jira work item: deleting that project leaves Jira unchanged. The setting is read-only with the Klient Jira Sync permission set, so a System Administrator or a user with Klient Jira Sync Admin changes it. Deleting tasks is controlled separately by Enable Jira Issue Delete.

**Question:** Will deleting a Klient project delete its Jira project?

**Answer:** Not by default. Deleting a Klient project deletes its linked Jira project, with every work item in it, only when Enable Jira Project Delete is checked in Setup → Custom Settings → Krow User Configuration; it is off by default. It never applies to a Klient project linked to one Jira work item: deleting that project leaves Jira unchanged. The setting is read-only with the Klient Jira Sync permission set, so a System Administrator or a user with Klient Jira Sync Admin changes it. Deleting tasks is controlled separately by Enable Jira Issue Delete.
