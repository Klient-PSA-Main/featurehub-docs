---
title: "Why does the sync result say an assignee was not set?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiQX0AY"
keywords: "assignee not set, A Role is required when assigning a resource to a task, Task Assignment refused, imported task has no assignee, sync message warning"
---

# Why does the sync result say an assignee was not set?

> Klient refused the Task Assignment of an imported task, for example because the assignee's Project Resource has no Project Role. The task was still created.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiQX0AY)*

---

## Question

Why does the sync result say an assignee was not set?

## Answer

Because Klient refused the Task Assignment for a task created from Jira. The task itself was created, and the other assignments were saved. The message gives Klient's reason, for example "1 assignee not set (A Role is required when assigning a resource to a task.)", which means the assignee's Project Resource has no Project Role. Sync All Tasks shows it in the project's sync message; syncing one task and adding selected work items show it as a warning. Correct the cause Klient names, then assign the task in Klient yourself: the Jira assignee is applied only when a work item is first imported.

**Question:** Why does the sync result say an assignee was not set?

**Answer:** Because Klient refused the Task Assignment for a task created from Jira. The task itself was created, and the other assignments were saved. The message gives Klient's reason, for example "1 assignee not set (A Role is required when assigning a resource to a task.)", which means the assignee's Project Resource has no Project Role. Sync All Tasks shows it in the project's sync message; syncing one task and adding selected work items show it as a warning. Correct the cause Klient names, then assign the task in Klient yourself: the Jira assignee is applied only when a work item is first imported.
