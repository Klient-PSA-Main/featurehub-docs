---
title: "SKILL Assignment1 - Release Notes - 1.2.1"
type: "Release Notes"
feature: "SKILL Assignment1"
category: "AI Agents"
published: "2026-09-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cEpx0AE"
keywords: ""
---

# SKILL Assignment1 - Release Notes - 1.2.1

> SKILL Assignment 1 v1.2.1 adds guidance for what Klient changes after you save a booking — task-date movement, relocated non-working-day hours, planner rounding, approved time off, and the org week-start guard.

*Release Notes · [SKILL Assignment1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cEpx0AE)*

---

Release 1.2.1 — Update

# SKILL Assignment 1 — Know What Klient Changes After You Save

New guidance so a booking you confirm is the booking the org actually holds.

**What's New in 1.2.1**

The skill now accounts for the package behaviours that rewrite a booking *after* a successful save — the write returns `success: true` either way, so without checking first you could report a booking the org no longer holds. A third safe-booking rule and a new reference Section K make these effects visible in the preview before you commit.

### What Changed

- **Rule 3 — "Know what Klient moves after you save."** A **task** booking can move the task's Start/Due dates and re-spread the other people already on that task; hours placed on a non-working day get relocated to the next working day unless *Include Weekends* is on. The skill now checks the task's dates and scheduling mode *before* booking and calls out the effect in the preview.
- **New reference Section K (K1–K6)** — task-date movement & re-spread, non-working-day relocation, matching the Resource Planner's day-pattern split and rounding (and `Effort %`), stating approved time off as fact, why multi-week bookings made here aren't grouped, and guarding the org's week-start setting.
- **Previews shaped like the planner** — hours are distributed from the assignment's own day pattern first, then the person's Work Schedule, using the planner's rounding so the numbers reconcile with the Klient UI.

**Upgrade**

Drop-in update — the tools and verbs are unchanged; the skill just previews and books more faithfully. Download SKILL Assignment 1 v1.2.1 from the Klient Customer Community (My Products) and reinstall it.

*Release 1.2.1 — September 23, 2026*
