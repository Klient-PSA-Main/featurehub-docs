---
title: "Project Workspace — Chunked Task Loading for Large Projects — Release Notes — 51.9"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-07-02"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E04pKAC"
keywords: "chunked task loading, large projects, task load threshold, workspace performance, heap limit, 3000 tasks, 6000 tasks, Solotech, batch loading"
---

# Project Workspace — Chunked Task Loading for Large Projects — Release Notes — 51.9

> Fixed: The Project Workspace now loads projects with thousands of tasks reliably. Tasks load in sequential 500-task batches when the project exceeds the configurable threshold, preventing heap-limit errors.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E04pKAC)*

---

**Release 51.9 — Fix**

# Project Workspace: Chunked Task Loading for Large Projects

**Fixed:** The Project Workspace now loads projects with thousands of tasks without hitting Salesforce heap-limit errors or browser timeouts. When a project exceeds the configured task threshold, tasks are fetched in sequential batches of 500 instead of all at once, resolving load failures on projects with 3,000–6,000+ tasks.

## 🚨 Upgrade Considerations 🚨

**New Custom Setting: Task Load Threshold**

A new numeric field, **Workspace_Task_Load_Threshold__c**, has been added to **Klient Configuration (Krow_Configuration__c)**.

- **Default:** 1,000 tasks
- **Behavior:** Projects with more tasks than this threshold automatically switch to chunked (batched) loading — tasks load in groups of 500 until all are fetched.
- **Action required:** No action required for most orgs. The default of 1,000 is appropriate for typical usage. Orgs with very large projects may lower this value to enable chunked loading sooner.

See the [Project Workspace Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xZBKAY) for configuration details.

*Release 51.9*
