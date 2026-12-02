---
title: "51.14.1 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-11-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eDrN0AU"
keywords: "release summary, 51.14.1, Klient PSA, patch, what's fixed, upgrade, cheat sheet, Resource Planner Draft Mode, My Deadlines, Snap Workspace, Surveys, Invoice PDF, Advisory Bar"
---

# 51.14.1 — Release Summary

> Primary Snap opens by default, Draft Mode totals that add up, and a My Deadlines calendar that matches its chips — see what's fixed in Klient PSA 51.14.1.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eDrN0AU)*

---

## Klient PSA 51.14.1

A patch release on the 51.14 line: ten fixes across the Resource Planner, My Deadlines, Snap Workspace, Surveys, invoices and in-app help.

## What's New

## About this release

51.14.1 is a patch, generally available on 11 November 2026. It mostly corrects behaviour that shipped in earlier releases. The biggest group is Resource Planner Draft Mode, where moves and deletes now give totals that add up. One change is new: Snap Workspace on a project now opens the Primary Snap for you. Three changes are worth a look after upgrading; see the cheat sheet below.

### More new this release

#### ⚠️ Snap Workspace: Primary Snap opens by default

When you open Snap Workspace on a project, the dashboard now loads the project's Primary Snap. If the project has no Primary Snap, it loads the most recently created snap. You no longer land on an empty dashboard. You can still pick any other snap from the list.

### Resource Management

#### Resource Planner Draft Mode: totals correct after a move

After you move blocks in Draft Mode, the project row and the resource's total row now show what they will show after Save: the source weeks lose the moved hours and the destination weeks gain them.

#### Resource Planner Draft Mode: moving a grouped block

Moving a block that belongs to a group no longer leaves the totals on screen different from the totals before the move.

#### Resource Planner Draft Mode: Delete on several selected blocks

When you select several blocks and choose Delete from the right-click menu, every selected block is now removed and staged as a draft change, the same way Move works on the whole selection.

#### ⚠️ Resource Planner: Day view percentages with Holiday/PTO shown

With Hide Holiday/PTO off, a project row now counts the person's working day in the capacity as well as the time off, so the percentage is right. A resource row with time off shows hours and a percentage instead of a bare number. The same hours now show the same percentage on every row.

### Project Management

#### My Deadlines: Calendar View matches the chip counts

In Calendar View, each chip (Today, This Week, Next Week and the others) now shows the tasks the chip counts. This Week no longer skips the earlier days of the week, and Today no longer shows tomorrow's tasks when your browser is in a time zone behind UTC.

#### My Deadlines: open a predecessor from Ready to Work

Clicking the predecessor column in Ready to Work now opens the Predecessors tab in the task side panel.

### Customer Collaboration

#### 🚨 Surveys: labels kept after a drag-and-drop reorder

Saving a survey after reordering its questions no longer damages the custom rating labels on the question you moved.

### Billing & Financials

#### Invoice PDF: no blank page before an A4 receipt

When an invoice's first expense receipt is an A4-size PDF, the printed invoice no longer has a page that holds only the "Expenses Receipts" heading.

### Klient PSA Basics

#### Advisory Bar: help links open on Feature Hub

The help-article cards in the Advisory Bar (in the Onboarding Wizard and on record pages) now open the right article on Feature Hub instead of a "Login Required" page.

## Upgrade Cheat Sheet

| Customer Collaboration |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Surveys: labels kept after a drag-and-drop reorder** — Saving after a reorder no longer damages the moved question's rating labels. | If you reordered survey questions and saved since 51.12, open each of those surveys in Configure Survey and save it once. Labels saved in the damaged form are repaired on that save. Then check the moved questions' labels and retype any that are still wrong. |
| Reports & Analytics |  |  |
| Status | What's New | Action Needed |
| Done N/A | **⚠️ Snap Workspace: Primary Snap opens by default** — On a project, the dashboard opens the Primary Snap, or else the newest snap. | No action. Users will notice the Snap Workspace on a project opens a snap straight away instead of an empty dashboard. |
| Resource Management |  |  |
| Status | What's New | Action Needed |
| Done N/A | **⚠️ Resource Planner: Day view percentages with Holiday/PTO shown** — Project and resource rows use the same capacity, so the same hours show the same percentage. | No action. Users will notice some planner numbers change: percentages are worked out from the real hours, a booking under 1 hour keeps its decimals instead of showing 0h, and 6.5h shows as 7h on every row. |
