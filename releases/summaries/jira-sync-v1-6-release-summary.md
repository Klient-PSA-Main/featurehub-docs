---
title: "Jira Sync - V1.6 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpsH0AQ"
keywords: "release summary, Jira Sync - V1.6, Klient Jira Sync, Jira Sync 1.6, what's new, upgrade, cheat sheet, link a project to a Jira work item, Klient Jira Sync tab, Project Auto-Sync, Enable Jira Project Delete, permission safeguards, sync overwrites fix"
---

# Jira Sync - V1.6 — Release Summary

> Link a project to one Jira work item, a Klient Jira Sync tab, Project Auto-Sync and safer project deletes — see what’s new in Klient Jira Sync 1.6.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpsH0AQ)*

---

## Klient Jira Sync 1.6

Link a Klient project to one Jira work item, open Jira Sync from its own tab, and keep Jira projects safe from accidental deletes.

## What's New

### 🔥 Spotlight

#### [Jira Sync: Link a Project to a Jira Work Item](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-link-project-to-work-item-release-notes-1-6)

You can now link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project, so several Klient projects can share one Jira project.

## About this release

Four release notes, released as a beta on October 8, 2026. This release links projects to single Jira work items, adds a packaged Klient Jira Sync tab, and makes deletes and permissions safer by default.

### More new this release

#### [Jira Sync: Klient Jira Sync Tab and Project Auto-Sync](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-klient-jira-sync-tab-project-auto-sync-release-notes-1-6)

Before, admins built a Lightning page in App Builder to reach Jira Sync. Now the package installs a Klient Jira Sync tab, and the Task Summary has a Project Auto-Sync toggle.

#### [Jira Sync: Project Delete and Permission Safeguards](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-project-delete-permission-safeguards-release-notes-1-6)

Before, deleting a linked Klient project also deleted its Jira project. Now that happens only when an admin turns it on, and Jira Sync actions follow each user’s Salesforce sharing and field permissions.

### In this release

Jira

[Jira Sync: Sync Overwrites and Re-Linking Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-sync-sync-overwrites-relinking-fix-release-notes-1-6)

## Upgrade Cheat Sheet

| Jira |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Jira Sync: Klient Jira Sync Tab and Project Auto-Sync** — A packaged Klient Jira Sync tab replaces the App Builder page; Project Auto-Sync toggle in the Task Summary. | Add Klient Jira Sync to your Klient PSA app in Setup → App Manager → Edit → Navigation Items. If your org grants Jira Sync access through its own permission sets, make the Klient Jira Sync tab visible in them. |
| Done N/A | **🚨 Jira Sync: Link a Project to a Jira Work Item** — Link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project. | Add the JIRA Issue Key, JIRA Issue Type and JIRA Issue URL fields to the Klient Project page layout. If your org grants Jira Sync access through its own permission sets, give them read and edit access to the JIRA Issue ID, JIRA Issue Key, JIRA Issue Type and JIRA Issue URL fields on Klient Project. |
| Done N/A | **🚨 Jira Sync: Project Delete and Permission Safeguards** — Deleting a Klient project deletes its Jira project only when an admin turns it on; Jira Sync follows each user’s sharing and field permissions. | To keep deleting the Jira project when its Klient project is deleted, check Enable Jira Project Delete in Setup → Custom Settings → Krow User Configuration → Manage (off by default). Give everyone who runs project or task syncs the Klient Jira Sync permission set and edit access to the Klient projects and tasks they sync. Users without edit access now get an error when they link, import into or push a project or task. |
| Done N/A | **⚠️ Jira Sync: Sync Overwrites and Re-Linking Fix** — Syncing no longer overwrites data on either side, and a linked project can’t be linked again. | No action. A task’s assignee and reporter reach Jira only when its Jira issue is created, so later Task Assignment changes are no longer sent when the task is saved. |
