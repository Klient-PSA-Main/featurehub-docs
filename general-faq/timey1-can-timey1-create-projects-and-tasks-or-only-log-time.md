---
title: "TIMEY1 - Can TIMEY1 create projects and tasks, or only log time?"
type: "FAQ"
feature: ""
category: ""
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGe9KAG"
keywords: ""
---

# TIMEY1 - Can TIMEY1 create projects and tasks, or only log time?

> Both. Timey creates projects and tasks from chat and updates any field by its label, and a project it creates is one you can log time to straight away.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGe9KAG)*

---

## Question

Can TIMEY1 create projects and tasks, or only log time?

## Answer

Both. You can create a project with its first tasks in a single request, add a task or subtask to a project that already exists, and assign someone while you do it. You can also update any field on a project or task by the label you read on the record page, including custom fields your org added — TIMEY1 validates picklist values and shows you the options rather than guessing when a name, field or value is ambiguous. A project TIMEY1 creates also puts you on the project team, which matters: a project created any other way than through the Klient PSA New Project screen has no project assignment, and without one it is invisible to Log Time, so you could not book time to what you just created.

**Both.** You can create a project with its first tasks in a single request, add a task or subtask to a project that already exists, and assign someone while you do it.

You can also update any field on a project or task by the label you read on the record page, including custom fields your org added. TIMEY1 validates picklist values and shows you the options rather than guessing when a name, field or value is ambiguous.

**A rename waits while a timesheet draft is open.** TIMEY1 will not rename a project or task, or move a task to another project, while you have a timesheet draft open, or when the record is named only by a row reference such as "3" or "task of 3". Nothing is changed, and TIMEY1 tells you how to change the draft row instead. Other fields still update. To rename the record itself, name it by its name and, if a draft is open, say **cancel** to close the draft, then ask again.

A project TIMEY1 creates also puts you on the project team, which matters: a project created any other way than through the Klient PSA New Project screen has no project assignment, and without one it is invisible to Log Time — so you could not book time to what you just created.

**Klient PSA requires a role on a project assignment**, so TIMEY1 uses the role you name, or the one on your own resource record. If neither can be resolved the project is still created but nobody is added to the team, and TIMEY1 reports that as a warning rather than letting you discover it when you try to log time.

**Some fields are Klient PSA's to decide.** TIMEY1 reports what the record holds after the write, not what you asked for: clearing a due date puts one straight back, a due date earlier than the task's start date is moved to the start date, and a task on a non-billable project cannot be made billable. In each case TIMEY1 names the stored value and says the change did not take.
