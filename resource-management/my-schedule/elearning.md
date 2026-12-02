---
title: "My Schedule - eLearning"
type: "eLearning"
feature: "My Schedule"
category: "Resource Management"
published: "2026-03-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Me1KAE"
keywords: "my schedule training, elearning, course, tutorial, Klient PSA, schedule management"
---

# My Schedule - eLearning

> Interactive course on My Schedule: read your personal planner board, understand estimated vs scheduled hours and variance, filter and navigate the timeline, and save the view as a preset.

*eLearning · [My Schedule](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Me1KAE)*

---

My Schedule is your own personal planner board. It shows every task assignment you have across every project as bars on a daily timeline, so you can see your week at a glance and spot a clash before it becomes a problem.

It runs on the same engine as the Resource Planner, but pre-filtered to you — you never have to pick yourself out of a resource list.

## In this course you'll learn

- What the planner board shows and how to open it
- How to read a task assignment row — dates, estimated hours, scheduled hours and variance
- How to move through time and narrow the board to one project
- When you can edit your own schedule, and what happens when you do
- How to group by role and save the view you like as a preset

## What My Schedule Is

My Schedule displays your task assignment schedule records as horizontal bars across a daily timeline. Each bar is time booked against one task, and the daily hours are printed on the bar itself so you can scan a week without clicking anything.

The planner respects your organization's working days and hours configuration, so non-working days are not presented as if they were available.

![My Schedule showing a personal resource schedule with task assignment rows, daily scheduled hour cells and the filter controls.](https://klient.com/wp-content/uploads/2026/07/my-schedule-s1-planner-daily-scheduled-hours-v2-scaled.png)

### Open it

1. Open the **App Launcher** and select the **Klient PSA** app.
2. On the **Home** page, click the **/ MY SCHEDULE** tab.
3. The planner loads already filtered to you — there is nothing to select.

The board is built from three areas. Page through them below.

#### Left panel — your task assignments

One row per task assignment, listed by project, showing the task name, its project and role, and the schedule metrics for that task. Click a row to expand it for more detail.

#### Centre — the Gantt timeline

Coloured bars showing scheduled hours per day. Bar colour can vary by project so different assignments stay visually distinct. Hover any segment for a tooltip with the exact hours, project and dates.

#### Toolbar — navigation and filters

Date-range arrows, a **Today** button, the project filter and your preset controls. The resource filter is deliberately absent here — see the next lesson.

Rows are grouped by project by default, so everything for one client sits together.

## Read a Task Assignment Row

Every row carries four numbers, and together they answer one question: *is this task properly scheduled?* Hovering a row shows them in a tooltip. Open each below.

![The My Schedule planner with a task assignment row tooltip open, showing Status, Start Date, End Date, Role and Total Schedule Hours.](https://klient.com/wp-content/uploads/2026/07/my-schedule-f1-task-metrics-tooltip-v2-scaled.png)

#### Start and Due Date — when does this run?

The start and due dates of the schedule entry, shown beside the task in the left panel. They correspond to where the bar begins and ends on the timeline.

If a task runs beyond the visible window the bar simply extends to the edge of the timeline — hover it for the true range rather than assuming it stops there.

#### Estimated Hours — the target

The hours originally planned for the task, pulled from the parent task record. This is your planning baseline, not something you set in the planner.

If it is blank the task has no estimate yet — that is a conversation with your project manager, not something to fix from here.

#### Scheduled Hours — what you have actually booked

The sum of every daily value you have on the timeline for that task. The bars show the daily breakdown; this metric is the total, so you never have to add them up yourself.

If editing is enabled, this recalculates the moment you change a daily value.

#### Variance — the gap, and which way it points

The difference between Estimated and Scheduled Hours. **Zero** means the task is scheduled exactly to its estimate.

A **positive** value means hours still need scheduling — you are *under*-scheduled. A **negative** value means you have booked more than the estimate — *over*-scheduled.

Work the large positive variances first; those are the tasks with time still unplanned. Negative variance is not automatically a problem, as some tasks genuinely need more than was first estimated.

## Move Through Time and Narrow the Board

Two controls do most of the work: the date-range arrows and the project filter.

![My Schedule in board layout with the date range navigation and the project filter panel open, four projects selected.](https://klient.com/wp-content/uploads/2026/07/my-schedule-q1-board-date-nav-project-filter-v2-scaled.png)

#### Date range — look ahead, look back, come home

Click the **right arrow** to move the window forward and the **left arrow** to move it back; the planner reloads the schedules that fall in the new window. **Today** jumps you straight back to the current range.

How much time a step covers depends on your current zoom level — day, week or month.

#### Project filter — one client at a time

Pick a project from the **Project** dropdown and everything else disappears from the timeline. Clear it to go back to all projects.

The dropdown only lists projects where you have an active project assignment, so it stays short. Combine it with the date arrows to review one project across several weeks.

#### Why there is no resource filter

My Schedule runs the planner in personal mode, which pre-filters everything to your own resource record — so a resource picker would have nothing useful to do. It is hidden on purpose, and that also buys the timeline more width.

If you need to see somebody else's schedule, that is the **Resource Planner**, not My Schedule.

## Editing — Only If Your Admin Turned It On

**Read-only is the default.** In most orgs My Schedule is somewhere you look, not somewhere you change things, because schedule management sits with project managers. In read-only mode every viewing feature still works — navigation, filters, tooltips, presets — you simply cannot alter a value.

Editing becomes available only when an administrator enables **Enable Editable My Schedule** in Krow Configuration. Even then your own permissions still apply: a read-only user stays read-only.

#### Change the hours on a day

Click the cell in the timeline for the day you want, type the new hours, and it saves. Scheduled Hours and Variance for that row update straight away.

#### Add a schedule entry that does not exist yet

Click an **empty** cell in the timeline to open the create dialog. Choose the **Project** and **Task**, set the **Start Date** and **End Date**, enter the **Hours**, then **Save**.

The dialog pre-fills the date from the cell you clicked. You can only add entries for projects you are actually assigned to.

#### The confirmation step

Changes raise a confirmation dialog showing the old and the new value before anything is committed. **Confirm** saves it; **Cancel** discards it and puts the timeline back as it was.

It exists because it is easy to click through several cells quickly and not notice a mistake.

## Make the View Your Own

Two customizations turn the planner from something you re-configure every morning into something that opens the way you want it.

### Group and sort by role

![The My Schedule planner settings panel with Group By set to Role and Sort Grid By set to Role Ascending, and the grid grouped under a role header.](https://klient.com/wp-content/uploads/2026/07/my-schedule-s2-group-and-sort-by-role-v2-scaled.png)

Switch the grouping to organize your assignments by project role instead of by project. If you work one role across several projects, this collects that work together and makes the shape of your week much clearer.

### Save it as a preset

Once the board is filtered, grouped and zoomed the way you like, save it as a **preset** so it comes back that way next time instead of resetting to the default.

A good habit: set up one preset for your normal week, and a second filtered to whichever project is busiest right now. Switching between them is faster than re-applying filters by hand.

My Schedule shows the schedules of everyone on your projects.

- True
- False

False. My Schedule runs the planner in personal mode and pre-filters to your own resource record — which is why the resource picker is hidden entirely. To view other people's schedules, use the **Resource Planner** instead.

A task shows a **positive** Variance. What does that tell you?

- Fewer hours are scheduled than estimated — the task is under-scheduled and needs more time booked
- More hours are scheduled than estimated — the task is over-allocated
- The task is finished ahead of its estimate
- The task has no estimate set

Variance is Estimated minus Scheduled, so positive means there are still hours to place on the timeline. Zero means the task is scheduled exactly to estimate, and negative means you have booked beyond it. Clear the large positive variances first — those are the genuinely unplanned ones.

You click a schedule cell to change your hours and nothing happens. What is the most likely reason?

- The task has no estimated hours
- Editing has not been enabled — **Enable Editable My Schedule** is off in Krow Configuration, which is the default
- You are looking at a date in the past
- A project filter is applied

Read-only is the default state for My Schedule. An administrator has to switch on **Enable Editable My Schedule** in Krow Configuration, and even then your own permissions still apply — a read-only user cannot edit regardless of the setting.

Which of these can you do from My Schedule without any administrator involvement? Select all that apply.

- Move the date range forward and back, and jump to Today
- Filter the board down to a single project
- Group and sort your assignments by role
- Save your current view as a preset
- Change the daily hours booked on a task

Navigation, filtering, grouping and presets are all available in the default read-only mode. Only editing the hours themselves is gated behind **Enable Editable My Schedule**.

Match each metric on a task assignment row to what it tells you.

- Estimated HoursThe planning baseline, taken from the task record
- Scheduled HoursThe total you have actually booked on the timeline
- Variance of 0Scheduled exactly to the estimate
- Negative VarianceBooked beyond the estimate — not always a problem
- Start and Due DateWhere the bar begins and ends on the timeline

Estimated is the target, Scheduled is reality, and Variance is the gap between them. The dates bound the bar — and when a task runs past the visible window the bar stops at the edge of the timeline, so hover it rather than reading the edge as the true end date.
