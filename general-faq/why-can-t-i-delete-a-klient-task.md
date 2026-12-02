---
title: "Why Can't I Delete a Klient Task?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI2BCAW"
keywords: "cannot delete task, task delete error, invoiced task cannot delete, time logged cannot delete task, delete task permission, project admin delete task, remove klient task, task owner delete, why unable to delete task"
---

# Why Can't I Delete a Klient Task?

> When you delete a Klient Task, Klient runs three checks in order. The first two are hard stops that no permission level overrides. ## 1. The task is invoiced If the **Invoiced** checkbox is ticked on the task, deletion i

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI2BCAW)*

---

## Question

Why am I unable to delete a specific Klient Task?

## Answer

When you delete a Klient Task, Klient runs three checks in order. The first two are hard stops that no permission level overrides.

## 1. The task is invoiced

If the **Invoiced** checkbox is ticked on the task, deletion is refused with *"Invoiced Task(s) can't be deleted."*

## 2. Time has been logged against it

If any time exists against the task **or against any of its subtasks**, deletion is refused with *"You cannot delete a Klient Task if time has been logged against it or one of its subtasks."* Removing those time entries first clears this check.

## 3. You do not have permission

Only these users can delete a task:

- the **Task Owner**;
- the **Project Owner** of the project the task belongs to;
- a user with **Project Admin** ticked in the **Klient User Configuration** custom setting — set it under **Setup > Custom Settings > Klient User Configuration**;
- anyone deleting the whole project, since its tasks are removed with it.

Otherwise Klient returns *"You do not have permission to delete this task."*

>

**Note:** the order matters. Project Admin permission does *not* let you delete an invoiced task, or one that already has time logged against it — those two checks run first and cannot be overridden.

See also: **Who can delete a task**.

Why am I unable to delete a specific Klient Task?

When you delete a Klient Task, Klient runs three checks in order. The first two are hard stops that no permission level overrides.

## 1. The task is invoiced

If the **Invoiced** checkbox is ticked on the task, deletion is refused with *"Invoiced Task(s) can't be deleted."*

## 2. Time has been logged against it

If any time exists against the task **or against any of its subtasks**, deletion is refused with *"You cannot delete a Klient Task if time has been logged against it or one of its subtasks."* Removing those time entries first clears this check.

## 3. You do not have permission

Only these users can delete a task:

- the **Task Owner**;
- the **Project Owner** of the project the task belongs to;
- a user with **Project Admin** ticked in the **Klient User Configuration** custom setting — set it under **Setup > Custom Settings > Klient User Configuration**;
- anyone deleting the whole project, since its tasks are removed with it.

Otherwise Klient returns *"You do not have permission to delete this task."*

>

**Note:** the order matters. Project Admin permission does *not* let you delete an invoiced task, or one that already has time logged against it — those two checks run first and cannot be overridden.

See also: **Who can delete a task**.
