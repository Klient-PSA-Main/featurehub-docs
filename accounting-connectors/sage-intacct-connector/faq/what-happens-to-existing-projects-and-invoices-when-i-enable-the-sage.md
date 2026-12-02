---
title: "What happens to existing projects and invoices when I enable the Sage Intacct integration?"
type: "FAQ"
feature: "Sage Intacct Connector"
category: "Accounting Connectors"
published: "2026-03-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095A9KAI"
keywords: "existing data, migration, sync behavior, Sage Intacct, adoption"
---

# What happens to existing projects and invoices when I enable the Sage Intacct integration?

> Existing records are NOT automatically synced.

*FAQ · [Sage Intacct Connector](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095A9KAI)*

---

## Question

What happens to existing projects and invoices when I enable the Sage Intacct integration?

## Answer

Existing records are NOT automatically synced. Only records created after configuration or those with the 'Send to Intacct' checkbox enabled will sync. For projects, you must check 'Send to Intacct' on each project you want synchronized. Previously synced records cannot be updated once they have an Intacct ID.

Question: What happens to existing projects and invoices when I enable the Sage Intacct integration? Answer: Existing records can be synced using the Sync Utility or Scheduler. When using the Sync Utility, all records without an Intacct ID are automatically included, along with any records where 'Update Accounting System Data' is checked. When using the Scheduler, only records with 'Update Accounting System Data' checked are synced. Previously synced records can be updated — checking 'Update Accounting System Data' will re-sync the record, and the checkbox is automatically cleared after a successful sync.
