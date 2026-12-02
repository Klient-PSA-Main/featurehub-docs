---
title: "Why didn't a task I created in Klient appear in Jira?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpkD0AQ"
keywords: "Task not created in Jira, Create Task In Jira, Sync Message, Project is linked to a Jira work item, JIRA Project Key is required, Klient task to Jira issue, work item link"
---

# Why didn't a task I created in Klient appear in Jira?

> Klient creates the Jira issue only when Create Task In Jira is checked and the project is linked to a whole Jira project; the task's Sync Message says why not.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpkD0AQ)*

---

## Question

Why didn't a task I created in Klient appear in Jira?

## Answer

Check the task's Sync Message first. "Project is linked to a Jira work item - create the issue in Jira" means the project is linked to one Jira work item, and Klient doesn't create Jira issues for those projects: create the work item in Jira and it comes into Klient on the next task sync. "JIRA Project Key is required" means the Klient project isn't linked to Jira yet. For a project linked to a whole Jira project, the task is created in Jira only when Create Task In Jira is checked as you create the task, or checked later, or when you push it from the Task Summary; Enable Jira Integration must also be on.

**Question:** Why didn't a task I created in Klient appear in Jira?

**Answer:** Check the task's Sync Message first. "Project is linked to a Jira work item - create the issue in Jira" means the project is linked to one Jira work item, and Klient doesn't create Jira issues for those projects: create the work item in Jira and it comes into Klient on the next task sync. "JIRA Project Key is required" means the Klient project isn't linked to Jira yet. For a project linked to a whole Jira project, the task is created in Jira only when Create Task In Jira is checked as you create the task, or checked later, or when you push it from the Task Summary; Enable Jira Integration must also be on.
