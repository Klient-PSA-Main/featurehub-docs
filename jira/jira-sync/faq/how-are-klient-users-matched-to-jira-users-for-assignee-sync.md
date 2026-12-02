---
title: "How are Klient users matched to Jira users for assignee sync?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4QXKA0"
keywords: "User matching, Jira Username, Jira account ID, Project Resource, Task Assignment, Match with Jira User, assignee sync, reporter"
---

# How are Klient users matched to Jira users for assignee sync?

> Each Project Resource stores the person's Jira account ID in its Jira Username field, filled by the Match with Jira User action.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4QXKA0)*

---

## Question

How are Klient users matched to Jira users for assignee sync?

## Answer

Through the Jira Username field on each Project Resource, which holds the person's Jira account ID. Click Match with Jira User on a Project Resource to fill it: it searches Jira users by the resource's name and takes an exact display-name match, or the first result when there is none, so check the result; you need edit access to that Project Resource. When a Jira work item is first imported, its assignee becomes a Task Assignment for the Project Resource with that account ID. If Klient refuses that Task Assignment, for example because the Project Resource has no Project Role, the task is still created and the sync result says how many assignees were not set and why. In the other direction, the assignee (one Task Assignment, or the task owner when there is none) and the task owner as reporter are sent to Jira only when the Jira issue is created; later assignment changes in Klient don't reach Jira.

**Question:** How are Klient users matched to Jira users for assignee sync?

**Answer:** Through the Jira Username field on each Project Resource, which holds the person's Jira account ID. Click Match with Jira User on a Project Resource to fill it: it searches Jira users by the resource's name and takes an exact display-name match, or the first result when there is none, so check the result; you need edit access to that Project Resource. When a Jira work item is first imported, its assignee becomes a Task Assignment for the Project Resource with that account ID. If Klient refuses that Task Assignment, for example because the Project Resource has no Project Role, the task is still created and the sync result says how many assignees were not set and why. In the other direction, the assignee (one Task Assignment, or the task owner when there is none) and the task owner as reporter are sent to Jira only when the Jira issue is created; later assignment changes in Klient don't reach Jira.
