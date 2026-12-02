---
title: "PLANNY1 - Bulk Plan Save and Data-Grounded Task Answers - Release Notes - 0.12.0"
type: "Release Notes"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-09-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cGRx0AM"
keywords: ""
---

# PLANNY1 - Bulk Plan Save and Data-Grounded Task Answers - Release Notes - 0.12.0

> PLANNY1 0.12.0 saves a whole pasted plan in one call with its nesting and dependencies intact, and answers task questions from the task data by any field instead of from a list's order.

*Release Notes · [PLANNY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cGRx0AM)*

---

Release 0.12.0 — Update

# PLANNY1: Bulk Plan Save and Data-Grounded Task Answers

PLANNY1 0.12.0 takes a plan you already have and saves it whole — every task, its nesting and the dependencies between its rows — in a single call. And it answers questions about your tasks from the task data itself, by any field you name, instead of from the order of a list.

## Save a whole plan in one call

Paste an existing schedule into the chat and PLANNY1 writes all of it at once: the tasks, their parent and child structure, any field your org has, the assignments, and the dependencies between rows. Everything is validated before a single record is written, so a plan with a problem in it changes nothing at all rather than leaving half of it saved.

The reply reports what the **database** did — separate counts for tasks created, changed, re-parented, sequenced and assigned. An update that altered nothing says so. A plan that came back with no dependencies says the work is not sequenced, however the pasted text reads.

It also tells you what it could not keep. A row whose assignee matches nobody in your org is named as unassigned rather than guessed at, and a row carrying a duration but no start date is reported as lost — Klient works out duration from the span between the dates, so a duration with nothing to anchor it stores as zero.

Dependencies can now be expressed rather than only chained: a row can wait on several others, in finish-to-start, start-to-start, finish-to-finish or start-to-finish, with a lag. A dependency type PLANNY1 does not recognise is refused rather than defaulted, because a wrong type reschedules the plan while reporting success. Self-dependencies, duplicates and loops are each refused by name.

## The paste no longer truncates

The chat box previously stopped accepting a paste at 2,000 characters with no error and no visual cue, so a long schedule arrived cut off and the reply described only the part that landed. The limit is now **32,000 characters**, matching SCOPEY.

## Task questions answered from the data

Ask which task was created most recently, which are due soonest, or which open tasks run over twenty estimated hours — and the answer comes from the task records rather than from wherever a list happened to start.

Task results can now be shaped by **Fields**, **Sort By** and **Filter**, each naming task fields by the label they carry on your own layout, custom fields included. Conditions use the same wording your administrator writes in Agent Instructions, so a question and a rule that say the same thing select the same tasks.

Every task carries its created and last modified time to the second, in your time zone. Every answer includes a **recent activity** line naming the newest and most recently changed task, whatever the sort — and when several tasks tie, it says so outright instead of presenting the first one alphabetically as the latest. An unsorted list tells you it is in name order. A field PLANNY1 does not recognise is refused with the closest real names, never guessed.

Looking up a task by name now names its project, and can be scoped to one project. Asking to list tasks with no name at all is refused and pointed at the right action, so tasks from one project can no longer be presented as another project's.

Across all fourteen topics, the agent is now instructed never to attribute a record to another project, never to infer age from a name or a position in a list, to state ties, and — when challenged — to re-check the data rather than switch to a different confident answer.

## 🚨 Upgrade Considerations 🚨

- This release requires the **PLANNY1 0.12.0.2** package version. The changes are not available until it is installed.
- A new agent action and its function schema ship with this version, so the agent must be **re-activated** after upgrade.
- Status and percent complete are not carried across from a pasted plan. Rows that read Complete land as Not Started at 0% and need setting afterwards.
- A single save writes up to **200 tasks**, and the chat box accepts **32,000 characters**. Both are deliberate limits; a larger schedule must be split.

**Learn more:** [PLANNY1 Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACW9KAO)
