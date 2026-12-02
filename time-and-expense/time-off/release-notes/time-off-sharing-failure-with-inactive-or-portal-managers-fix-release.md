---
title: "Time Off - Sharing Failure with Inactive or Portal Managers Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Time Off"
category: "Time & Expense"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AvBVKA0"
keywords: "time off, pto, manager sharing, share time off with manager, inactive manager, portal user, experience cloud, csplite, dml error, delegated approver"
---

# Time Off - Sharing Failure with Inactive or Portal Managers Fix - Release Notes - 51.11

> Creating a Time Off record no longer fails when the resource's manager is inactive or is a portal user; sharing that cannot be granted is now skipped instead of blocking the save.

*Release Notes · [Time Off](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AvBVKA0)*

---

Release 51.11 — Fix

# Time Off: Sharing Failure with Inactive or Portal Managers

**Fixed:** Creating or updating a Time Off record no longer fails when the resource's manager is inactive or is a portal user — the record now saves, and any manager sharing that cannot be granted is skipped instead of blocking the save.

#### 🚨 Upgrade Considerations 🚨

- Sharing runs only when **Share Time Off with Manager** is enabled in Klient User Configuration.
- When a manager cannot receive sharing — inactive, or a Customer Portal / Experience Cloud, Chatter-only, Guest, or Self-Service user — the Time Off saves but that manager is not granted access to it. Give those approvers access another way, such as an active standard-user manager, a Delegated Approver, or role and permission-set access.

*Release 51.11 — August 20, 2026*
