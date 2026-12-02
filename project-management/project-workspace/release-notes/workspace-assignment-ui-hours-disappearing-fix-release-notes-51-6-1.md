---
title: "Workspace — Assignment UI — Hours Disappearing Fix — Release Notes — 51.6.1"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000A7BVKA0"
keywords: "hours disappear after a refresh, assignment overwrites another resource, task assignment lost on save, entered hours vanish in the workspace, multiple resources on a task hours gone, assignment ui bug, hours not saving, 51.6.1 fix, new resource hours replaced"
---

# Workspace — Assignment UI — Hours Disappearing Fix — Release Notes — 51.6.1

> Bug fix for the Workspace Assignment UI in Klient PSA v51.6.1. Entering hours for a new resource now correctly adds a Task Assignment rather than overwriting the last existing one. Hours no longer disappear after a page refresh.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000A7BVKA0)*

---

# Workspace — Assignment UI — Hours Disappearing Fix — Release Notes 51.6.1

This article documents a bug fix for the Assignment UI in the Project Workspace in Klient PSA version 51.6.1.

## Bug Fix

**Workspace: Entering hours for a new resource in the Assignment UI no longer overwrites an existing resource's hours**

When entering hours for a resource that did not yet have a Task Assignment on the task, the system was incorrectly replacing the last existing Task Assignment in the list rather than creating a new one. This caused previously entered hours to disappear after a page refresh — with multiple resources on the same task, entries appeared to vanish in rotation as each new entry overwrote the previous last one.

The fix ensures that when hours are entered for a resource with no existing Task Assignment, a new Task Assignment is correctly added to the list rather than replacing an existing entry. Hours for all resources on a task now persist as expected after a refresh.
