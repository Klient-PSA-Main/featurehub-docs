---
title: "PLANNY1 - Accuracy and Name Matching Fixes - Release Notes - 0.13.0"
type: "Release Notes"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cTfJ0AU"
keywords: ""
---

# PLANNY1 - Accuracy and Name Matching Fixes - Release Notes - 0.13.0

> PLANNY1's totals, counts and name matching now reflect your real data.

*Release Notes · [PLANNY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cTfJ0AU)*

---

Release 0.13.0 — Fix

# PLANNY1: Accuracy and Name Matching Fixes

PLANNY1's totals, counts and name matching now reflect your real data.

- **Overdue totals:** before, the priority list showed a capped number and Week Ahead missed overdue work; now both count every overdue task.
- **Project Health:** before, tasks due today counted as overdue and all open work as In Progress; now counts follow real dates and statuses.
- **Portfolio:** before, overdue work didn't affect the order; now every active project is listed, worst first.
- **Names:** before, PLANNY1 could answer about the wrong project or miss a named task; now it asks which project and finds tasks first time.
- **Links in chat:** before, quotes in a task name broke its link; now it is one link, and names always show as plain text.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** after upgrading, deactivate and reactivate the PLANNY1 agent so it uses the updated topics and actions.
- **Admin action:** if your org uses its own task statuses, list them in PLANNY1's Agent Instructions with "closed task statuses:" and the new "in progress statuses:", then ask PLANNY1 to check its agent instructions to confirm how each status is read.

*Release 0.13.0*
