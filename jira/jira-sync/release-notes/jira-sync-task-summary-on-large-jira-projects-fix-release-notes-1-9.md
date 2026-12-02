---
title: "Jira Sync - Task Summary on Large Jira Projects Fix - Release Notes - 1.9"
type: "Release Notes"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eibp0AA"
keywords: "Jira Sync, Task Summary, 10,000 issues, Already Synced stuck at 10000, large Jira project, partial lists, slow task list, Jira Sync 1.9"
---

# Jira Sync - Task Summary on Large Jira Projects Fix - Release Notes - 1.9

> The Task Summary now reads Jira projects of more than 10,000 issues to the end and opens long lists quickly.

*Release Notes · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eibp0AA)*

---

Release 1.9 — Fix

# Jira Sync: Task Summary on Large Jira Projects Fix

The Task Summary now reads Jira projects of more than 10,000 issues to the end and opens long lists quickly.

- **Count stuck at 10,000:** before, reading stopped after 10,000 issues; now the whole Jira project is read, with a running count while it loads.
- **Partial lists:** before, a read that failed part-way was shown as the whole project; now a message says the lists are partial.
- **Slow long lists:** before, thousands of rows were drawn at once; now each list shows 200 rows and adds 200 more as you scroll.

*Release 1.9 — Beta: November 25, 2026*
