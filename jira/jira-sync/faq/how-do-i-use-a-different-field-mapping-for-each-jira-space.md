---
title: "How do I use a different field mapping for each Jira space?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiOv0AI"
keywords: "Jira Space Keys, field mapping per Jira space, different statuses per Jira project, Account Code Mapping, Jira Picklist Value Mapping, exclude a Jira space"
---

# How do I use a different field mapping for each Jira space?

> Enter the space keys in Jira Space Keys on each Account Code Mapping: TLE, REVQ limits it to those spaces, :TLE excludes TLE, blank applies to every space.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiOv0AI)*

---

## Question

How do I use a different field mapping for each Jira space?

## Answer

Use the Jira Space Keys field on the Account Code Mapping. Create one mapping per Jira space for the same Jira field, and in Jira Space Keys enter the key of the space it applies to; separate several keys with commas, for example TLE, REVQ. Put a colon before a key to exclude that space: :TLE applies the mapping to every space except TLE. A blank value applies to every space. Give each mapping its own Jira Picklist Value Mapping when the spaces use different statuses or picklist values. When several mappings fit a work item, the one that names its space is used, then one that only excludes spaces, then a blank one. If the field is not on the page, ask an administrator to add Jira Space Keys to the Account Code Mapping page layout; editing it requires the Klient Jira Sync Admin permission set.

**Question:** How do I use a different field mapping for each Jira space?

**Answer:** Use the Jira Space Keys field on the Account Code Mapping. Create one mapping per Jira space for the same Jira field, and in Jira Space Keys enter the key of the space it applies to; separate several keys with commas, for example TLE, REVQ. Put a colon before a key to exclude that space: :TLE applies the mapping to every space except TLE. A blank value applies to every space. Give each mapping its own Jira Picklist Value Mapping when the spaces use different statuses or picklist values. When several mappings fit a work item, the one that names its space is used, then one that only excludes spaces, then a blank one. If the field is not on the page, ask an administrator to add Jira Space Keys to the Account Code Mapping page layout; editing it requires the Klient Jira Sync Admin permission set.
