---
title: "Why am I experiencing loading issues on some Klient interfaces?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000063pKAA"
keywords: "infinite loading spinner, task side panel will not load, timesheet invalid id error, schedule tab stuck loading, klient page not loading, blank project assignment, my timesheets error, loading forever, interface stuck, error invalid id, assignment missing resource, page keeps spinning"
---

# Why am I experiencing loading issues on some Klient interfaces?

> If an interface on a Klient Task never finishes loading — most often the time entry area, in the **Time** tab of the Task Side Panel or the **Quick Time Entry** utility — the usual cause is a **Project Assignment with no

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000063pKAA)*

---

## Question

Why does an interface on a Klient Task never finish loading?

## Answer

If an interface on a Klient Task never finishes loading — most often the time entry area, in the **Time** tab of the Task Side Panel or the **Quick Time Entry** utility — the usual cause is a **Project Assignment with no Project Resource** on that task's project.

Klient reads the assigned resource on every Project Assignment belonging to the project. When one of them has no Project Resource, that read fails and the component stops before it finishes rendering. A single incomplete Project Assignment is enough to affect every task on the project, which is why the problem can appear on a task that looks perfectly normal itself.

## How to check

1. Open the project and review its **Project Assignments**, or build a list view or report on the **Project Assignment** object.
2. Filter for records where **Project Resource** is blank.

## How to fix it

Assign a resource to every Project Assignment that is missing one. If nobody has been committed to the role yet, assign a **placeholder resource** — it holds the spot and keeps the assignment complete.

To correct several at once, build that filtered list view or report of Project Assignments with a blank **Project Resource** and fill them in using inline editing.

>

**Note:** this is a known limitation. Keeping **Project Resource** populated on every Project Assignment is the reliable way to avoid it.

>

**A blank Role is no longer a cause.** Earlier guidance suggested also checking for an empty **Role** on Project Assignments. Klient now populates the Role automatically when an assignment is created without one, so a blank Role is not something you need to look for.

Why does an interface on a Klient Task never finish loading?

If an interface on a Klient Task never finishes loading — most often the time entry area, in the **Time** tab of the Task Side Panel or the **Quick Time Entry** utility — the usual cause is a **Project Assignment with no Project Resource** on that task's project.

Klient reads the assigned resource on every Project Assignment belonging to the project. When one of them has no Project Resource, that read fails and the component stops before it finishes rendering. A single incomplete Project Assignment is enough to affect every task on the project, which is why the problem can appear on a task that looks perfectly normal itself.

## How to check

1. Open the project and review its **Project Assignments**, or build a list view or report on the **Project Assignment** object.
2. Filter for records where **Project Resource** is blank.

## How to fix it

Assign a resource to every Project Assignment that is missing one. If nobody has been committed to the role yet, assign a **placeholder resource** — it holds the spot and keeps the assignment complete.

To correct several at once, build that filtered list view or report of Project Assignments with a blank **Project Resource** and fill them in using inline editing.

>

**Note:** this is a known limitation. Keeping **Project Resource** populated on every Project Assignment is the reliable way to avoid it.

>

**A blank Role is no longer a cause.** Earlier guidance suggested also checking for an empty **Role** on Project Assignments. Klient now populates the Role automatically when an assignment is created without one, so a blank Role is not something you need to look for.
