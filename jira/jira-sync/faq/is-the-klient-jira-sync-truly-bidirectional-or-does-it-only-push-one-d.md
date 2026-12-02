---
title: "Is the Klient–Jira sync truly bidirectional, or does it only push one direction?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4LhKAK"
keywords: "Bidirectional Jira sync, two-way sync, Klient to Jira, Jira to Klient, Update Task In Jira, Create Task In Jira, Chatter to Jira comments, Auto-Sync, Jira work item link"
---

# Is the Klient–Jira sync truly bidirectional, or does it only push one direction?

> Yes: Jira work items come into Klient as tasks and Klient task changes go to Jira, with a few one-way parts such as Chatter comments and assignee.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4LhKAK)*

---

## Question

Is the Klient–Jira sync truly bidirectional, or does it only push one direction?

## Answer

Yes, it syncs both ways, but each direction carries different things. Jira → Klient: Sync Tasks and the scheduled auto-sync import Jira work items as Klient tasks, with their assignee, and keep the name, description, due date and any mapped Status, Priority or custom fields up to date (an existing task is updated only while its Auto-Sync is on). Klient → Jira: Create Task In Jira creates the Jira issue with its assignee and reporter, saving a task with Update Task In Jira checked sends its changed Name, Description, Due Date and mapped fields, and posts on a task with Update Chatter to Jira checked become Jira comments, which never come back to Klient. A project linked to one Jira work item takes its tasks from Jira: Klient doesn't create Jira issues for tasks added in Klient or send project changes to Jira.

**Question:** Is the Klient–Jira sync truly bidirectional, or does it only push one direction?

**Answer:** Yes, it syncs both ways, but each direction carries different things. Jira → Klient: Sync Tasks and the scheduled auto-sync import Jira work items as Klient tasks, with their assignee, and keep the name, description, due date and any mapped Status, Priority or custom fields up to date (an existing task is updated only while its Auto-Sync is on). Klient → Jira: Create Task In Jira creates the Jira issue with its assignee and reporter, saving a task with Update Task In Jira checked sends its changed Name, Description, Due Date and mapped fields, and posts on a task with Update Chatter to Jira checked become Jira comments, which never come back to Klient. A project linked to one Jira work item takes its tasks from Jira: Klient doesn't create Jira issues for tasks added in Klient or send project changes to Jira.
