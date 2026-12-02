---
title: "Jira Sync - Sync Overwrites and Re-Linking Fix - Release Notes - 1.6"
type: "Release Notes"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpib0AA"
keywords: "Jira Sync, Jira summary truncated, Jira description formatting lost, edits lost during push, re-link Jira project, Link Jira Project already linked, assignee reporter Jira create only, Jira Sync 1.6 fix"
---

# Jira Sync - Sync Overwrites and Re-Linking Fix - Release Notes - 1.6

> Syncing with Jira no longer overwrites data on either side, and a Klient project that is already linked can no longer be linked again.

*Release Notes · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dpib0AA)*

---

Release 1.6 — Fix

# Jira Sync: Sync Overwrites and Re-Linking Fix

Syncing with Jira no longer overwrites data on either side, and a Klient project that is already linked can no longer be linked again.

- **Summaries and descriptions in Jira:** before, a sync from Jira sent them straight back, cutting long summaries and stripping formatting; now, they stay as written.
- **Edits during a push:** before, changes to a task or project while it was being pushed to Jira could be undone; now, they are kept.
- **Re-linking:** before, linking an already-linked Klient project to another Jira project was accepted; now, it is refused and Link Jira Project shows the current link.

**Users will notice:** a task's assignee and reporter reach Jira only when its Jira issue is created, so Task Assignment changes made after that are no longer sent when the task is saved.

*Release 1.6 — Beta: October 8, 2026*
