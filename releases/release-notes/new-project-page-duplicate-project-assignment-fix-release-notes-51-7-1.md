---
title: "New Project Page - Duplicate Project Assignment Fix - Release Notes - 51.7.1"
type: "Release Notes"
feature: ""
category: ""
published: "2026-07-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ARtNKAW"
keywords: ""
---

# New Project Page - Duplicate Project Assignment Fix - Release Notes - 51.7.1

> Release notes for Klient PSA v51.7.1. Fixed: when the resource creating a project was also a member of the team assigned to it, two Project Assignments were created for that resource. The New Project Page now creates a s

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ARtNKAW)*

---

51.7.1 Release — Fix

# New Project Page: Duplicate Project Assignment Fix

**Fixed:** When the resource creating a project is also part of the team assigned to it, the New Project Page no longer creates two Project Assignments for that resource. A single assignment is now created.

#### What was happening

When a resource created a project and was also included in the team assigned as project contributors, two Project Assignments were created for the same resource — one as the project owner and one as a contributor. To reproduce: create a team that includes Resource A, log in as Resource A, then create a project using that team.

### The fix

Deduplication logic was added to the project-creation path: a contributor assignment is skipped when the resource is already assigned as the project owner. This holds whether the owner is passed as a User ID or as a Project_Resource ID.

**No new fields, settings, or permissions. No upgrade action required.**

*Release 51.7.1*
