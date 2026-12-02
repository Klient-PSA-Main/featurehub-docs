---
title: "51.13.1 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000clXN0AY"
keywords: "release summary, 51.13.1, Klient PSA, patch, what's fixed, upgrade, cheat sheet, Global Workspace"
---

# 51.13.1 — Release Summary

> Billing Type and Task Scheduled Hours are back on the Global Workspace, and a picked column now sticks — see what's fixed in Klient PSA 51.13.1.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000clXN0AY)*

---

## Klient PSA 51.13.1

A patch release — one regression found after 51.12 is fixed on the 51.13 line.

## What's New

## About this release

51.13.1 is a patch. It contains no new capabilities: it returns the Global Workspace columns to the behaviour customers expect. The same fix ships on the 51.12 line as 51.12.2, so an org on either line gets it. There is one thing for an administrator to check after upgrading — see the cheat sheet below.

### In this release

Project Management

[Global Workspace: Billing Type Column and Column Picker Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=global-workspace-billing-type-column-picker-fix-release-notes-51-13-1)

## Upgrade Cheat Sheet

| Project Management |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Global Workspace: Billing Type Column and Column Picker** — Billing Type and Task Scheduled Hours were blank on every project row, a picked project column vanished on refresh, and the Assignment view headers showed five extra fields. | The Assignment view headers go back to Resource, Role and Bill Rate. To keep any of the Cost Rate, Project Hours, Start Date, End Date and Status headers 51.12 added, add them to the AssignmentUI_Fields field set on Project Assignment. |
