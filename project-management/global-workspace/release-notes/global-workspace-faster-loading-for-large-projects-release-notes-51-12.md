---
title: "Global Workspace - Faster Loading for Large Projects - Release Notes - 51.12"
type: "Release Notes"
feature: "Global Workspace"
category: "Project Management"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BKg9KAG"
keywords: "Global Workspace, Workspace performance, large project loading, task chunking, Klient PSA, Salesforce project management, project loading error"
---

# Global Workspace - Faster Loading for Large Projects - Release Notes - 51.12

> Large projects now always load in batches, in both the Project Workspace and the Global Workspace. If a batch is too large, the Workspace retries it with a smaller one instead of failing to load the project.

*Release Notes · [Global Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BKg9KAG)*

---

Release 51.12 — Update

# Workspace: Faster, More Reliable Loading for Large Projects

Large projects now always load in batches, in both the Project Workspace and the Global Workspace. If a batch is too large, the Workspace retries it with a smaller one instead of failing to load the project.

- Before, batching only started above a set number of tasks, so a project with many visible columns could fail to load below that number.
- A project that still can't load now shows a clear error message instead of suggesting filters.

**Users will notice:** the Workspace Task Load Threshold setting in Krow Configuration no longer has any effect, because large projects now always load in batches.

*Learn more: [Global Workspace Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LYHKA2)*

*Release 51.12 — October 9, 2026*
