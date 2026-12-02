---
title: "PLANNY1 0.11.0.1 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-09-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cDAj0AM"
keywords: "release summary, PLANNY1 0.11.0.1, what's new, upgrade, cheat sheet, How the briefs work, task dependencies, Link Tasks"
---

# PLANNY1 0.11.0.1 — Release Summary

> See the rules behind every brief, and build task dependencies just by asking — see what's new in PLANNY1 0.11.0.1.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cDAj0AM)*

---

## PLANNY1 0.11.0.1

PLANNY1 shows you the rules behind every brief it writes, and builds task dependencies on request instead of only reporting them.

## What's New

### 🔥 Spotlight

#### [PLANNY1: Brief Rules and Task Dependencies](https://krowsoftware.my.site.com/featurehub/article?urlName=planny1-brief-rules-and-task-dependencies-release-notes-0-11-0)

A new How the briefs work panel, opened from the help button in the chat header, pairs the rules behind the Morning Brief, Night Recap, Week Ahead and Priority List with a sample of what each produces, and it reads the same thresholds the briefs run on, so it cannot drift from them. PLANNY1 can also create task dependencies in one request: it chains a run of tasks in order and nests subtasks when it creates a project. It supports finish-to-start, start-to-start, finish-to-finish and start-to-finish links with optional lag days. Every link is confirmed in words that name both tasks, so a reversed dependency is obvious straight away.

## About this release

PLANNY1 0.11.0 was released on September 11, 2026. It adds a Link Tasks action and topic, so re-activate the agent and refresh the Klient PLANNY 1 permission set after upgrading. Work through the cheat sheet below before rolling it out.

## Upgrade Cheat Sheet

| AI Agents |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 PLANNY1: Brief Rules and Task Dependencies** — publishes the rules behind its briefs in a How the briefs work panel, and creates, chains, nests and removes task dependencies on request. | Re-activate the agent after upgrading so dependency requests reach the new Link Tasks action and topic. Re-assign or refresh the **Klient PLANNY 1** permission set so users pick up the new capabilities. Removing a dependency needs delete access to task dependency records, which the permission set does not grant. That access must come from the user's profile or another permission set. The deprecated Predecessor lookup on Task can no longer be set by the word "predecessor" alone, so update any saved instruction that relies on the short name. |
