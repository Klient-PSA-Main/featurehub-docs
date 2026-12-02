---
title: "51.12.2 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cjP70AI"
keywords: "release summary, 51.12.2, Klient PSA, patch, what's fixed, upgrade, cheat sheet, Global Workspace, Resource Utilization"
---

# 51.12.2 — Release Summary

> Billing Type and Task Scheduled Hours on the Global Workspace, and Utilization % in seven pre-built reports — see what's fixed in Klient PSA 51.12.2.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cjP70AI)*

---

## Klient PSA 51.12.2

A patch release — two regressions found after 51.12 are fixed.

## What's New

## About this release

51.12.2 is a patch. It contains no new capabilities: it returns the Global Workspace columns and the pre-built utilization reports to the behaviour customers expect. Both fixes need a look from an administrator after upgrading — see the cheat sheet below.

### In this release

Resource Management

[Resource Utilization: Utilization % Column in Pre-Built Reports Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-utilization-utilization-percent-column-pre-built-reports-fix-release-notes-51-12-2)

Project Management

[Global Workspace: Billing Type Column and Column Picker Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=global-workspace-billing-type-column-picker-fix-release-notes-51-12-2)

## Upgrade Cheat Sheet

| Resource Management |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Resource Utilization: Utilization % Column in Pre-Built Reports** — Seven pre-built utilization reports showed utilization under a column labelled “Deprecated”; they now show Utilization %, same values, same position. | Upgrades don't change reports already in your org. Edit the seven packaged utilization reports, and any copies your team saved, replacing the Deprecated column with Utilization % (same Sum or Average), repoint any chart, and save. |
| Project Management |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Global Workspace: Billing Type Column and Column Picker** — Billing Type and Task Scheduled Hours were blank on every project row, a picked project column vanished on refresh, and the Assignment view headers showed five extra fields. | The Assignment view headers go back to Resource, Role and Bill Rate. To keep any of the Cost Rate, Project Hours, Start Date, End Date and Status headers 51.12 added, add them to the AssignmentUI_Fields field set on Project Assignment. |
