---
title: "Sage Intacct Connector - Posted Expense Reports Fix - Release Notes - 51.9.6"
type: "Release Notes"
feature: "Sage Intacct Connector"
category: "Accounting Connectors"
published: "2026-08-07"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AztRKAS"
keywords: "Sage Intacct, Posted expense report, Approved expense report, inbound expense sync, Get Expense From Intacct, expense import, STATE filter, 51.9.6"
---

# Sage Intacct Connector - Posted Expense Reports Fix - Release Notes - 51.9.6

> Inbound expense sync now imports Sage Intacct expense reports in Posted status, not just Approved - no more empty results from Get Expense From Intacct.

*Release Notes · [Sage Intacct Connector](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AztRKAS)*

---

Release 51.9.6 — Fix

# Sage Intacct Connector: Posted Expense Reports Now Sync

**Fixed:** Inbound expense sync now imports Sage Intacct expense reports in **Posted** status as well as **Approved**, so organizations whose expense reports finish in Posted state no longer get an empty result from **Get Expense From Intacct**.

#### 🚨 Upgrade Considerations 🚨

- **No admin action required.** The fix takes effect as soon as you upgrade — no new setting, field, or permission.
- **Expect a larger first run.** The next inbound sync also imports Posted expense reports that earlier runs skipped, including reports already inside the sync window.

*Release 51.9.6*
