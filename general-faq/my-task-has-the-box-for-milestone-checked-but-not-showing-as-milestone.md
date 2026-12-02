---
title: "My task has the box for milestone checked but not showing as milestone on timeline view in workspace, why?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wzhKAA"
keywords: "milestone missing on timeline, checked milestone not diamond, milestone showing as bar, milestone box checked but not milestone, task not showing as milestone, milestone with subtasks, milestone spanning multiple days, why isn't my milestone showing, milestone marker gantt, diamond not appearing, milestone renders as group"
---

# My task has the box for milestone checked but not showing as milestone on timeline view in workspace, why?

> There are two conditions that can prevent a milestone from rendering as a milestone on the timeline, even with the box checked: ***1. The task has child tasks*** If the task has any subtasks, it renders as a group, or pr

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wzhKAA)*

---

## Question

My task has the box for milestone checked but not showing as milestone on timeline view in workspace, why?

## Answer

There are two conditions that can prevent a milestone from rendering as a milestone on the timeline, even with the box checked:

***1. The task has child tasks***
If the task has any subtasks, it renders as a group, or project phase, type instead of a milestone — even if `Milestone__c = true`.

***2. The task duration is more than 1 day***
If the task has no subtasks, but its duration spans more than 1 day, it falls back to rendering as a regular task.

So a task only renders as a milestone on the timeline when **all three** are true:

- `Milestone__c *= true*`
- No subtasks
- Duration = 1 day (or no duration)

Check if your task has any subtasks attached, or if its start and due date span more than one day — either of those would be the cause.
