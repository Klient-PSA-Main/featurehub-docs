---
title: "Will deleting a task in Klient delete the linked issue in Jira?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4TlKAK"
keywords: "Cascading delete, Enable Jira Issue Delete, Enable Jira Project Delete, Krow User Configuration, opt-in delete, task deletion, Klient Jira Sync Admin"
---

# Will deleting a task in Klient delete the linked issue in Jira?

> No, not by default: a Klient task delete reaches Jira only when Enable Jira Issue Delete is checked in Krow User Configuration.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4TlKAK)*

---

## Question

Will deleting a task in Klient delete the linked issue in Jira?

## Answer

Not by default. Deleting a Klient task deletes its linked Jira issue only when Enable Jira Issue Delete is checked in Setup → Custom Settings → Krow User Configuration; it is off by default and, when on, applies to every Klient task that has a Jira issue. Even then, a Jira issue is kept while another Klient task is still linked to it. Deleting a Klient project is controlled by a separate setting, Enable Jira Project Delete, also off by default. Both settings are read-only with the Klient Jira Sync permission set: a System Administrator or a user with Klient Jira Sync Admin changes them. Turn them on only if your team wants a delete in Klient to remove the Jira history too.

**Question:** Will deleting a task in Klient delete the linked issue in Jira?

**Answer:** Not by default. Deleting a Klient task deletes its linked Jira issue only when Enable Jira Issue Delete is checked in Setup → Custom Settings → Krow User Configuration; it is off by default and, when on, applies to every Klient task that has a Jira issue. Even then, a Jira issue is kept while another Klient task is still linked to it. Deleting a Klient project is controlled by a separate setting, Enable Jira Project Delete, also off by default. Both settings are read-only with the Klient Jira Sync permission set: a System Administrator or a user with Klient Jira Sync Admin changes them. Turn them on only if your team wants a delete in Klient to remove the Jira history too.
