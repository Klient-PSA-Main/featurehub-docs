---
title: "Project Analytics Component - eLearning"
type: "eLearning"
feature: "Project Analytics Component"
category: "Reports & Analytics"
published: "2026-08-04"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Lq1KAE"
keywords: "project analytics, eLearning, training, course, progress ring, task summary, KPI dashboard"
---

# Project Analytics Component - eLearning

> Interactive course on the Project Analytics Component: read the completion and effort rings together, interpret the budget bar and over-budget indicator, drill from task counts into a sortable list, and know which parts 

*eLearning · [Project Analytics Component](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Lq1KAE)*

---

The Project Analytics Component is the band of rings, bars and counts that sits on a project record page. It answers three questions before you scroll: how far along is this project, is the effort tracking the progress, and is the money behaving.

Nothing here is a report you run — it reads live from the project record and refreshes as the underlying data changes.

## In this course you'll learn

- Where the component lives and why it looks different in different places
- How to read the two rings together — and the one pattern that should worry you
- How the budget bar works, and exactly when it turns red
- How to get from a task count to a sorted task list without leaving the page
- Which parts an administrator controls, so you know what to ask for

## Where It Lives and What It Shows

The component is placed on the **Project** record page. The default page ships it in the subheader region, so it is the first thing you see when a project opens.

![The Project Analytics dashboard showing the green completion ring, the blue hours ring, project information and the financial metrics.](https://klient.com/wp-content/uploads/2026/06/project-analytics-dashboard-progress-rings-kpi-scaled.png)

It comes in three size variants — **Small**, **Medium** and **Large** — chosen by an administrator in Lightning App Builder to suit the region it sits in. Large lays the panels out side by side and is the default for the subheader; Small stacks them vertically for a narrow sidebar. The information is the same; only the density changes. That is why the component can look different on two different page layouts.

Everything on it is built from three groups. Page through them below.

#### Visual indicators

Two progress rings, a budget bar that turns red on overrun, and colour-coded project status. The at-a-glance layer.

#### Information panels

The Project Info Box (Status, Project Type, Billing Type), the Project Hours Box, and the Margin Rate. The context layer.

#### Task summary

Total, Open and Completed task counts — each one clickable, opening a sortable, paginated task list in place. The drill-down layer.

The Project Info Box appears in every size variant, and its fields come straight from the project record.

## The Two Rings — Read Them Together

There are two circular rings, and their value comes from comparing them rather than reading either alone.

#### The green ring — % Complete

How far along the project is, filling clockwise, with the percentage printed in the centre. It reflects the project's completion field, which is typically rolled up from task completion.

So if the ring looks wrong, the usual cause is upstream: tasks are not being marked complete. A ring at 100% means all tracked work is done.

#### The blue ring — % Logged to Estimated Hours

How much of the estimated effort has actually been logged. Same shape, same centre percentage, different question: not "how much is done" but "how much have we spent getting there".

Its denominator is configurable — see the last lesson — so two orgs can compute this ring differently on purpose.

#### The pattern that should worry you

**Blue running well ahead of green** means effort is being consumed faster than progress is being made — the classic signature of underestimation or scope creep. If the blue ring is near or past 100% while the green ring is still low, the project is likely to need more hours than were planned.

Either ring alone is easy to misread. A high blue ring is only alarming relative to a low green one, and a healthy green ring with a low blue one may just mean people have not logged their time yet — which is worth chasing, because it makes this indicator lie.

## The Money — Budget Bar and Margin

Below the rings sits a horizontal bar comparing what has actually been invoiced against what the project was expected to bring in. The left edge is zero and the right edge is the budgeted amount, so the fill is the share of budget consumed.

Both the invoiced amount and the expected revenue need to be populated on the project record for the bar to mean anything — if it looks empty or absurd, check those first.

### When it turns red

The over-budget indicator is automatic; there is nothing to configure. When the invoiced amount exceeds the expected revenue, the bar switches to red as an unmistakable warning.

One detail worth remembering: the threshold is **strictly greater than 100%**. At exactly 100% the bar stays its normal colour. Landing precisely on budget is not an overrun, and the component treats it that way.

### Status and margin

The **Project Info Box** carries the three fields you reach for most — **Status**, **Project Type** and **Billing Type** — with the status colour-coded through a configurable colour mapping, so a portfolio of projects can be read by colour alone.

Read the **Margin Rate** alongside the budget bar. The bar tells you how much of the budget is gone; the margin tells you whether what remains is still worth having.

## From a Count to the Actual Tasks

The Task Summary Card shows three numbers built from the project's tasks: **Total**, **Open** and **Completed**. They update in real time as tasks are created, completed or deleted. Clicking a number opens the tasks behind it.

![The Task Summary modal showing a sortable data table with Task Name, Status, Due Date and Owner columns.](https://klient.com/wp-content/uploads/2026/06/task-summary-modal-sortable-task-list-pagination.png)

They are not just labels — **each count is clickable**, and that is the part people miss.

1. Click any of the three counts on the Task Summary Card.
2. A modal opens with the matching task list — Total, Open or Completed depending on which number you clicked.
3. Sort by clicking a column header. Sorting is handled server-side, so it orders the whole set rather than only the page you are looking at.
4. Use the pagination controls to move through the list.
5. Close the modal and you are still on the project record — you never navigated away.

Read the ratio, not just the totals. A lot of Open against few Completed late in a project is a delivery-risk signal, and Total Tasks is a quick way to compare the scope of two projects.

## What an Administrator Controls

Several things you see are configuration rather than data. Knowing which is which tells you when to raise a ticket instead of hunting for a bug.

#### How the blue ring is calculated

The estimated-hours denominator has three options in Klient Configuration: **Task Estimated Hours** (summed across tasks), **Task Scheduled Hours** (summed across tasks), or **Project Estimated Hours** (set directly on the project).

They produce genuinely different numbers, and the right one depends on whether your organization plans at task level, schedules resources, or sets a project-level budget. This is the single most common reason the blue ring "looks wrong" — it is measuring against a different baseline than you assumed.

#### Size variant

Small, Medium or Large, set on the component in Lightning App Builder to match the page region. Large for a full-width subheader, Small for a sidebar.

#### Status colours

Which colour each project status displays as is a configurable colour mapping. If your organization's statuses do not match the colours you expect, that mapping is where it is decided.

#### Field mapping and currency

The component supports custom field mapping, so it can read your organization's fields rather than only the defaults, and it supports multi-currency. Amounts follow the record's currency rather than being assumed.

The budget bar turns red as soon as the invoiced amount reaches 100% of expected revenue.

- True
- False

False. The over-budget indicator triggers on **strictly greater than** 100%. At exactly 100% the bar keeps its normal colour — landing precisely on budget is not an overrun.

The blue ring is close to 100% while the green ring is still around 30%. What does that most likely mean?

- The project is ahead of schedule
- Effort is being consumed faster than progress is being made — underestimation or scope creep
- The project has gone over budget financially
- Nobody has logged any time yet

Green is how much is done; blue is how much of the estimated effort has been spent. Blue far ahead of green means the work is costing more hours than planned. Financial overrun is a different signal — that is the budget bar, not the rings.

A project manager says the blue ring "doesn't match how we plan". What should you check first?

- Whether the project record has an invoiced amount
- The Hours Completion Calculation setting — Task Estimated, Task Scheduled or Project Estimated produce different denominators
- The size variant set in Lightning App Builder
- The status colour mapping

The blue ring's denominator is configurable in Klient Configuration with three options, and they give genuinely different results. Matching it to how your organization actually plans — task estimates, resource schedules, or a project-level budget — is what makes the ring trustworthy.

Which of these can you do directly from the Task Summary Card? Select all that apply.

- Click a count to open the matching task list in a modal
- Sort the task list by clicking a column header
- Page through the tasks with pagination controls
- Edit a task's estimated hours inline
- Reassign a task to a different resource

The counts are clickable and open a sortable, paginated task list without leaving the project record — sorting is server-side, so it orders the whole set rather than just the visible page. The modal is for reviewing tasks, not editing them.

Match each element of the component to what it tells you.

- Green ringHow much of the project is complete
- Blue ringHow much of the estimated effort has been logged
- Horizontal barInvoiced amount against expected revenue
- Red barInvoiced has passed budget — strictly over 100%
- Project Info BoxStatus, Project Type and Billing Type

The rings are about work and effort; the bar is about money. Keeping those two lanes separate is the whole skill of reading this component — a project can be perfectly on budget and badly behind on effort, or the reverse.
