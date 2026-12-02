---
title: "SKILL Project1 - Release Notes - 1.1.1"
type: "Release Notes"
feature: ""
category: ""
published: "2026-09-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEpFKAW"
keywords: ""
---

# SKILL Project1 - Release Notes - 1.1.1

> Documentation update for SKILL Project 1: states MCP Data 1 1.2.0 as the recommended minimum, because earlier servers could complete the wrong task when it is named rather than selected.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEpFKAW)*

---

Release 1.1.1 — Patch

# SKILL Project 1 — Server Version Requirement

A documentation-only patch that tells you which MCP Data 1 version this skill needs, and why it matters.

**What's Changed in 1.1.1**

The skill's guidance is unchanged — no new capabilities, no altered behaviour. The install instructions now state **Klient MCP Data 1 1.2.0 or later** as the recommended minimum, and explain the correctness problem on earlier servers.

### Why the version matters

SKILL Project 1 uses the server's *completeTask* and *findTask* operations. On MCP Data 1 versions **before 1.2.0**, a task referred to by **name** was resolved with a loose match and the first result was used silently. On a project with several similarly named tasks — a "Go-Live" in each phase is the common shape — asking to complete a task by name could mark the **wrong task** complete, with nothing to indicate anything had gone wrong.

From 1.2.0, a write against a task name requires either a record Id or exactly one exact name match. Anything looser returns the candidate tasks and writes nothing, so you choose the one you meant.

### What you should do

- **Upgrade Klient MCP Data 1 to 1.2.0 or later** if you have not already. This is the substantive fix; the skill patch only documents it.
- Replace your `klient-skill-project1` folder with v1.1.1 to pick up the updated install notes.
- Until you upgrade the server, prefer selecting tasks explicitly over naming them when completing work on projects with repeated task names.

**Upgrade**

Drop-in update — no new install steps and no change to how you use the skill. Download SKILL Project 1 v1.1.1 from the Klient Customer Community (My Products) and replace your `~/.claude/skills/klient-skill-project1` folder.

*Release 1.1.1 — September 2, 2026*
