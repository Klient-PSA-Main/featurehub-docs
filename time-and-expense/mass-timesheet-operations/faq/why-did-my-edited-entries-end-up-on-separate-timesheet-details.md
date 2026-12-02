---
title: "Why did my edited entries end up on separate timesheet details?"
type: "FAQ"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ApxJKAS"
keywords: "timesheet detail split, entries on separate timesheet details, extra timesheet after move, new timesheet created after edit, billable isolation, same date entries separate, moved time new timesheet, approved time moved new timesheet, timesheet splits separate, duplicate timesheet after mass edit"
---

# Why did my edited entries end up on separate timesheet details?

> Mass Timesheet Operations puts edited time on a separate timesheet detail, or a new timesheet, to keep approval status, the Billable flag and same-day entries apart.

*FAQ · [Mass Timesheet Operations](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ApxJKAS)*

---

## Question

Why did my edited entries end up on separate timesheet details?

## Answer

Mass Timesheet Operations puts edited time on a separate timesheet detail, or a new timesheet, to keep approval status, the Billable flag and same-day entries apart.

- **Approval status:** moved time goes to a timesheet with the same approval status. Approved or submitted time moved to another task, project or week goes on a new timesheet with that status; it is never added to an existing submitted or approved timesheet. Saved, rejected or recalled time that you move is saved as draft and can join an existing draft timesheet for the same resource, week and project.
- **Billable change:** an entry whose Billable value you change moves to a timesheet detail that holds only entries with the same Billable value. On approved or submitted time this also means a new timesheet.
- **Same date:** when two or more entries you edit together end up on the same task, week, date and approval status, each gets its own timesheet and timesheet detail, so their Jira references and notes are not merged.

Saved, rejected or recalled time moved onto an existing draft timesheet is added to the matching detail (same task and Billable value): if that detail already has hours on the same day, the hours are added together, and the moved entry's note, if it has one, replaces that day's note.

For example, moving Ana's approved Monday and Tuesday entries from Task A to Task B creates a new Approved timesheet for that week with one Task B detail. Her original timesheet keeps her other time, or is removed if nothing is left on it.

Question: Why did my edited entries end up on separate timesheet details? Answer:

Mass Timesheet Operations puts edited time on a separate timesheet detail, or a new timesheet, to keep approval status, the Billable flag and same-day entries apart.

- **Approval status:** moved time goes to a timesheet with the same approval status. Approved or submitted time moved to another task, project or week goes on a new timesheet with that status; it is never added to an existing submitted or approved timesheet. Saved, rejected or recalled time that you move is saved as draft and can join an existing draft timesheet for the same resource, week and project.
- **Billable change:** an entry whose Billable value you change moves to a timesheet detail that holds only entries with the same Billable value. On approved or submitted time this also means a new timesheet.
- **Same date:** when two or more entries you edit together end up on the same task, week, date and approval status, each gets its own timesheet and timesheet detail, so their Jira references and notes are not merged.

Saved, rejected or recalled time moved onto an existing draft timesheet is added to the matching detail (same task and Billable value): if that detail already has hours on the same day, the hours are added together, and the moved entry's note, if it has one, replaces that day's note.

For example, moving Ana's approved Monday and Tuesday entries from Task A to Task B creates a new Approved timesheet for that week with one Task B detail. Her original timesheet keeps her other time, or is removed if nothing is left on it.
