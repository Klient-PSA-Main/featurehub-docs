---
title: "Jira Sync - V1.9 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-11-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiiH0AQ"
keywords: "release summary, Jira Sync - V1.9, Klient Jira Sync, Jira Sync 1.9, what's new, upgrade, cheat sheet, selected work items, field mappings per Jira space, Jira Space Keys, Jira Sync page tabs, Task Summary"
---

# Jira Sync - V1.9 — Release Summary

> Selected Work Items, field mappings per Jira space and a three-tab Jira Sync page — see what’s new in Klient Jira Sync 1.9.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiiH0AQ)*

---

## Klient Jira Sync 1.9

Pick the Jira work items a Klient project syncs, map fields per Jira space, and work on a Jira Sync page arranged in three tabs.

## What's New

## About this release

Released as a beta on November 25, 2026. Existing projects and field mappings keep working as before; two changes have an optional admin step, listed in the Upgrade Cheat Sheet.

### More new this release

#### [Jira Sync: Selected Work Items](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-selected-work-items-release-notes-1-9)

You can now build a Klient project from only the Jira work items you pick, from any Jira space, instead of syncing a whole space or everything under one work item such as an Epic.

#### [Jira Sync: Field Mappings per Jira Space](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-field-mappings-per-jira-space-release-notes-1-9)

A field mapping can now apply to specific Jira spaces only, so two spaces that use different statuses or picklist values for the same Jira field can each have their own mapping.

#### [Jira Sync: Three Tabs on the Jira Sync Page](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-three-tabs-on-the-jira-sync-page-release-notes-1-9)

The Klient Jira Sync page is now arranged in three tabs: Full Sync, Selected Work Items and Scheduled Job. The schedule status and buttons are on the Scheduled Job tab instead of a window opened from the page header.

#### [Jira Sync: Task Summary Status, Last Synced and Broken Links](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-task-summary-status-last-synced-and-broken-links-release-notes-1-9)

The Task Summary now shows each synced task's Klient status and when it was last checked against Jira, and it lists the Klient tasks whose link to Jira is broken.

### In this release

Jira

[Jira Sync: Task Summary on Large Jira Projects Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-task-summary-on-large-jira-projects-fix-release-notes-1-9) [Jira Sync: Assignee Not Set Message Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-assignee-not-set-message-fix-release-notes-1-9) [Jira Sync: Search Since Date Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-search-since-date-fix-release-notes-1-9) [Jira Sync: Jira Sync Page Loading and Dates Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-jira-sync-page-loading-and-dates-fix-release-notes-1-9)

## Upgrade Cheat Sheet

| Jira |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Jira Sync: Selected Work Items** — A Klient project can hold only the Jira work items you pick, from any Jira space. | Only if your org grants access through custom profiles or its own permission sets, add the Jira Sync Scope field on Project and the JiraSelectedWorkItemsController Apex class to them. With Enable Jira Issue Delete on, deleting a Klient task leaves its Jira work item in place while another Klient task is still linked to it. |
| Done N/A | **🚨 Jira Sync: Field Mappings per Jira Space** — A field mapping can apply to specific Jira spaces only. | To use the field, add Jira Space Keys to the Account Code Mapping page layout in Setup → Object Manager → Account Code Mapping → Page Layouts; editing it requires the Klient Jira Sync Admin permission set. |
