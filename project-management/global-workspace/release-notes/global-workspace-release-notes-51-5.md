---
title: "Global Workspace - Release Notes 51.5"
type: "Release Notes"
feature: "Global Workspace"
category: "Project Management"
published: "2026-08-04"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009iQ1KAI"
keywords: "Global Workspace, release notes, 51.5, Scheduled Revenue, no currency, single currency, bug fix, Workspace"
---

# Global Workspace - Release Notes 51.5

> Release notes for the Workspace in Klient PSA v51.5. Fixes Scheduled Revenue displaying incorrect values for users in single-currency organizations.

*Release Notes · [Global Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009iQ1KAI)*

---

# Global Workspace — Release Notes 51.5

This article documents bug fixes to the Workspace in Klient PSA version 51.5.

## Bug Fixes

**Workspace: Scheduled Revenue no longer flickers for single-currency users**

In organizations where Salesforce multi-currency is not enabled, users without revenue field access would briefly see an incorrect Scheduled Revenue value in the assignment columns when editing task assignment hours. The value would appear momentarily and then revert to a dash (—) once the server confirmed the update.

This has been resolved. The Workspace now correctly skips the optimistic Scheduled Revenue update for users who do not have revenue visibility, preventing the incorrect value from appearing at all.

**Affected area:** Workspace — Assignment UI (Scheduled Revenue column)

**Affected users:** Users in single-currency Salesforce organizations without cost/bill rate field access
