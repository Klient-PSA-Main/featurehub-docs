---
title: "How do I set up Status and Priority sync?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4NJKA0"
keywords: "Status sync, Priority sync, Account Code Mapping, Jira Picklist Value Mapping, opt-in status, picklist translation, Jira workflow transition, Klient Jira Sync Admin"
---

# How do I set up Status and Priority sync?

> Create one Account Code Mapping per field on the Jira status or priority field, with a Jira Picklist Value Mapping that translates the values.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4NJKA0)*

---

## Question

How do I set up Status and Priority sync?

## Answer

Status and Priority sync only through an Account Code Mapping; without one, neither field is sent to Jira or brought into Klient. Each field takes one mapping record.

**You need**

- The Klient Jira Sync Admin permission set or a System Administrator profile (the Jira fields of an Account Code Mapping are read-only otherwise).
- Your Klient status (or priority) values and the Jira status (or priority) names they match.

**Steps**

1. **Create the mapping.** Open the Account Code Mapping tab and click New.
2. **Point it at the field.** Set Klient Object to `Krow__Task__c`, Accounting System Field API Name to `status` (or `priority`), Klient Field API Name to `Krow__Status__c` (or `Krow__Priority__c`) and Jira Sync Direction to Both.
3. **Translate the values.** In Jira Picklist Value Mapping, enter one Klient value and its Jira value per line, for example:

`Not Started => To Do`

Required for Status; for Priority, needed only when the names differ.
4. **Save and test.** Changes go to Jira when a task with Update Task In Jira checked is saved, and come into Klient on the next task sync. If the Jira workflow has no transition to the mapped status, the task's Sync Message says the status transition was skipped.

For Region and Practice scoping and the full line syntax, see the [Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q4fKAA).

**Question:** How do I set up Status and Priority sync?

**Answer:** Status and Priority sync only through an Account Code Mapping; without one, neither field is sent to Jira or brought into Klient. Each field takes one mapping record.

**You need**

- The Klient Jira Sync Admin permission set or a System Administrator profile (the Jira fields of an Account Code Mapping are read-only otherwise).
- Your Klient status (or priority) values and the Jira status (or priority) names they match.

**Steps**

1. **Create the mapping.** Open the Account Code Mapping tab and click New.
2. **Point it at the field.** Set Klient Object to `Krow__Task__c`, Accounting System Field API Name to `status` (or `priority`), Klient Field API Name to `Krow__Status__c` (or `Krow__Priority__c`) and Jira Sync Direction to Both.
3. **Translate the values.** In Jira Picklist Value Mapping, enter one Klient value and its Jira value per line, for example:

`Not Started => To Do`

Required for Status; for Priority, needed only when the names differ.
4. **Save and test.** Changes go to Jira when a task with Update Task In Jira checked is saved, and come into Klient on the next task sync. If the Jira workflow has no transition to the mapped status, the task's Sync Message says the status transition was skipped.

For Region and Practice scoping and the full line syntax, see the [Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q4fKAA).
