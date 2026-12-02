---
title: "51.10.1 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-07-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AtCvKAK"
keywords: "release summary, 51.10.1, what's new, upgrade, cheat sheet, Snap Workspace, Daily Snaps, Scheduled Revenue, Scheduled Cost, Create Snap job, Reports & Analytics"
---

# 51.10.1 — Release Summary

> Accurate Scheduled Revenue and Cost on Daily Snaps, and unchanged snaps left untouched — see what's new in Klient PSA 51.10.1.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AtCvKAK)*

---

## Klient PSA 51.10.1

A maintenance release that makes daily snapshot revenue and cost values accurate, and leaves unchanged snaps alone.

## What's New

## About this release

Klient PSA 51.10.1 is a maintenance release focused on Snap Workspace Daily Snaps. Scheduled Revenue and Scheduled Cost now populate correctly on Daily Snaps — daily cost is calculated from each day's hours and cost rate, and scheduled revenue is included for all billing types — so incremental daily-snap updates match a full rebuild. And when a schedule is added or changed, only the affected Daily Snaps are updated: Daily Snaps with no actual change are left untouched, so their last-modified date and downstream automation are no longer disturbed. Daily Snaps created before this release keep their previous Scheduled Revenue and Scheduled Cost values — see the cheat sheet below for the one-time rebuild that corrects them.

### In this release

Reports & Analytics

[Snap Workspace — Scheduled Revenue & Cost on Daily Snaps](https://krowsoftware.my.site.com/featurehub/article?urlName=snap-workspace-scheduled-revenue-cost-daily-snaps-release-notes-51-10-1) [Snap Workspace — Only Update Changed Daily Snaps](https://krowsoftware.my.site.com/featurehub/article?urlName=snap-workspace-only-update-changed-daily-snaps-release-notes-51-10-1)

## Upgrade Cheat Sheet

| Reports & Analytics |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Snap Workspace: Scheduled Revenue & Cost on Daily Snaps** — Scheduled Revenue and Scheduled Cost now populate correctly on Daily Snaps, so incremental daily-snap updates match a full rebuild. | Daily Snaps created before this release keep their previous Scheduled Revenue and Scheduled Cost values. To correct existing data, delete the existing Daily Snaps and run the Create Snap job once to perform a full rebuild — this regenerates all Daily Snaps with the corrected values. Daily Snaps created or updated after the rebuild remain correct automatically. |
