---
title: "Why wasn't a mapped field sent to Jira when I saved or pushed a task?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpYv0AI"
keywords: "Mapped field not sent, custom field not syncing to Jira, Account Code Mapping, field-level security, read access, Update Task In Jira, Task Summary push, Jira Sync Direction"
---

# Why wasn't a mapped field sent to Jira when I saved or pushed a task?

> Mapped Klient fields that the pushing user can't read are left out of a push to Jira; the rest of the task is still sent.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpYv0AI)*

---

## Question

Why wasn't a mapped field sent to Jira when I saved or pushed a task?

## Answer

A push to Jira sends only the mapped Klient fields that the person pushing can read: the user who saves the task, or who pushes it from the Task Summary. If you can't read a field used in an Account Code Mapping, that field is left out and the rest of the task still goes to Jira; ask your administrator for read access to it. Also check that the mapping's Jira Sync Direction is Both or Klient to Jira, that its Jira Region and Jira Practice (if set) match the project's, and, for a change saved on an existing task, that Update Task In Jira is checked.

**Question:** Why wasn't a mapped field sent to Jira when I saved or pushed a task?

**Answer:** A push to Jira sends only the mapped Klient fields that the person pushing can read: the user who saves the task, or who pushes it from the Task Summary. If you can't read a field used in an Account Code Mapping, that field is left out and the rest of the task still goes to Jira; ask your administrator for read access to it. Also check that the mapping's Jira Sync Direction is Both or Klient to Jira, that its Jira Region and Jira Practice (if set) match the project's, and, for a change saved on an existing task, that Update Task In Jira is checked.
