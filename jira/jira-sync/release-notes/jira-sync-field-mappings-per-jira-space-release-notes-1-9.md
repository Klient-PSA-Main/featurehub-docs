---
title: "Jira Sync - Field Mappings per Jira Space - Release Notes - 1.9"
type: "Release Notes"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiWz0AI"
keywords: "Jira Sync, Jira Space Keys, field mapping per Jira space, Account Code Mapping, Jira Picklist Value Mapping, different statuses per Jira project, exclude a Jira space, Jira Sync 1.9"
---

# Jira Sync - Field Mappings per Jira Space - Release Notes - 1.9

> A field mapping can now apply to specific Jira spaces only, so two spaces that use different statuses or picklist values for the same Jira field can each have their own mapping.

*Release Notes · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiWz0AI)*

---

Release 1.9 — Update

# Jira Sync: Field Mappings per Jira Space

A field mapping can now apply to specific Jira spaces only, so two spaces that use different statuses or picklist values for the same Jira field can each have their own mapping.

- In **Jira Space Keys** on an Account Code Mapping, enter the keys of the spaces the mapping applies to, separated by commas, for example TLE, REVQ.
- Put a colon before a key to exclude that space: :TLE applies the mapping to every space except TLE.
- When several mappings target the same Jira field, the one that names the work item's space is used, then one that only excludes spaces, then one with no keys.

As before, a mapping with Jira Space Keys left blank applies to every space.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** to use the field, add Jira Space Keys to the Account Code Mapping page layout in Setup → Object Manager → Account Code Mapping → Page Layouts; editing it requires the Klient Jira Sync Admin permission set.

*Learn more: [Jira Sync Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA)*

*Release 1.9 — Beta: November 25, 2026*
