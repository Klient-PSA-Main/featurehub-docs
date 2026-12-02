---
title: "Project Workspace - Milestone Duration - Release Notes"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000009iLBKAY"
keywords: "milestone duration, point-in-time milestone, milestone diamond, gantt milestone, klient configuration, project workspace, milestone configuration"
---

# Project Workspace - Milestone Duration - Release Notes

> Release notes for Milestone Duration support in the Project Workspace. Covers the new Milestone Duration setting in Klient Configuration, 0-duration milestone behavior, predecessor link handling, and duration preservation on convert/unmark.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000009iLBKAY)*

---

# Project Workspace — Milestone Duration Release Notes

This article documents the Milestone Duration feature introduced in the Project Workspace, including support for 0-duration milestones, a new org-level configuration setting, and related fixes to date synchronization and predecessor link handling.

**🚨 Upgrade Considerations**

A new **Enable Point-in-Time Milestones** checkbox (API name *Milestone_Duration__c*) has been added to **Klient Configuration** (Setup → Custom Settings → Klient Configuration). As of release 51.7 this checkbox is **enabled by default**, so newly created milestone tasks are given a 0-day (point-in-time) duration.

To keep the legacy behaviour of defaulting milestones to 1-day duration, an administrator must **uncheck Enable Point-in-Time Milestones** in Klient Configuration. Review this setting after upgrading to confirm it matches your intended scheduling behaviour. No data migration is required, and the duration of existing milestone tasks is not changed.

## New Feature

**Workspace: Support for 0-duration milestone tasks and Milestone Duration configuration**

Milestone tasks in the Workspace Gantt now support a duration of 0, representing a point-in-time achievement displayed as a diamond ♦ on the timeline. Previously, milestone tasks were constrained to a minimum duration of 1 day.

Users can set a milestone task's duration to 0 in the Duration column of the Workspace. The task displays as a diamond on the Gantt timeline, and its Due Date automatically stays in sync with its Start Date.

**New Enable Point-in-Time Milestones setting in Klient Configuration**

A new org-level setting — **Enable Point-in-Time Milestones** — has been added to Klient Configuration. It controls the default duration assigned to milestone tasks when they are first created or when an existing task is converted to a milestone in the Workspace:

- **Checked** (default from 51.7) — All new milestones default to 0-day (point-in-time) duration
- **Unchecked** — Preserves the legacy behaviour of defaulting new milestones to 1-day duration

When a task is converted back from milestone to a regular task, its duration is preserved. If it is re-marked as a milestone, the configured default is applied again.

## Predecessor Link Behaviour

**0-duration milestones: Finish-to-Start links align to predecessor due date**

When creating a Finish-to-Start dependency from a regular task to a 0-duration milestone, the milestone is automatically positioned on the same day as the predecessor task's due date. The lag value in the link dialog shows 0, indicating same-day alignment. Existing lag values are preserved when a task is converted to a milestone.

Additional handling included:

- Milestone date correctly advances to the next business day when the predecessor's due date falls on a weekend
- Changing the predecessor's duration or end date cascades correctly to the linked milestone
- Dragging the predecessor task updates the linked milestone date without corrupting the lag value

## Bug Fixes

**Workspace: Milestone duration no longer resets on link, move, or unmark**

Previously, performing certain operations — creating a predecessor link, moving a task, or unchecking the Milestone checkbox — could reset a milestone's duration back to 1 even when **Enable Point-in-Time Milestones** was checked. This has been fixed. The configured duration is now preserved across all these operations.

**Workspace: Due Date and Start Date stay in sync for 0-duration milestones**

For 0-duration milestones, editing the Due Date now correctly keeps the Start Date in sync, and vice versa. Previously, editing one date could leave the other out of step, causing the task to display incorrectly on the timeline.
