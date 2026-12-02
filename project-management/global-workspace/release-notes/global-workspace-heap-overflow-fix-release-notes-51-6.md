---
title: "Global Workspace — Heap Overflow Fix — Release Notes — 51.6"
type: "Release Notes"
feature: "Global Workspace"
category: "Project Management"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A79tKAC"
keywords: "global workspace wont load, json string exceeds heap size limit, workspace fatal error on large org, project assignment payload too big, workspace slow to load, heap size error fix, coachmark on workspace error, many project assignments load failure, 51.6 workspace performance"
---

# Global Workspace — Heap Overflow Fix — Release Notes — 51.6

> Improvements to Global Workspace in Klient PSA v51.6. PA payload reduced ~64% for faster loads across all orgs. A coachmark now guides users if a heap size limit is still encountered.

*Release Notes · [Global Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A79tKAC)*

---

# Global Workspace — Heap Overflow Fix — Release Notes 51.6

This article documents improvements to the Global Workspace in Klient PSA version 51.6 that significantly reduce the likelihood of heap size errors and improve the experience when one does occur.

## Bug Fixes

**Workspace: Project Assignment data is now significantly leaner, reducing the risk of heap size errors in the Global Workspace**

On orgs with a large number of Project Assignments, opening the Global Workspace could fail with a fatal error:

> *"System.LimitException: JSON string exceeds heap size limit"*

The root cause was that Project Assignment records were being serialized to JSON with Salesforce's internal `attributes` metadata included automatically. This metadata added significant overhead to every PA record in the payload.

The fix strips the `attributes` metadata from PA records before serialization, reducing the PA payload size by approximately 64%. This makes the heap size limit substantially harder to reach, and **all customers benefit from faster Global Workspace load times** due to the leaner data transfer.

**Workspace: A coachmark now guides users when the Global Workspace cannot load due to a heap size limit**

In cases where the heap size limit is still reached (very large orgs with an exceptionally high number of Project Assignments), the Global Workspace now displays a coachmark explaining the issue and guiding the user on how to work around it — rather than showing a generic system error.
