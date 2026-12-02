---
title: "Snap Workspace - Billing Type Gating - Release Notes - 51.7"
type: "Release Notes"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-07-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AD41KAG"
keywords: "Snap Workspace, billing type, revenue forecasting, T&E projects, Time and Expense, project analysis, forecasting"
---

# Snap Workspace - Billing Type Gating - Release Notes - 51.7

> Snap Workspace now supports optional billing type filtering to control which project types contribute to revenue forecasting. Enable this feature to isolate T&E project revenue metrics and exclude other billing methods f

*Release Notes · [Snap Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AD41KAG)*

---

Release 51.7 — Update

# Snap Workspace: Billing Type Gating

**What changed:** Snap now includes an optional billing type filter that lets you control which project types populate revenue forecasting fields in your Snap analysis.

- New optional setting: Enable "Consider Billing Type" in the Snap Creation Modal to filter revenue calculations by project billing method
- Backward compatible: Default behavior unchanged — all projects include revenue data unless you explicitly enable billing type filtering
- New field: Daily_Snap__c.Billing_Method__c records the billing method reference for each Snap entry
- When enabled: Only Time & Expense (T&E) projects populate Logged Revenue, Scheduled Revenue, Logged Rate, and Scheduled Rate fields; other billing types show $0

#### Upgrade Considerations

- **New field added:** Daily_Snap__c.Billing_Method__c — No action required, automatically populated when Snap records are created
- **New parameter:** Flow-based Snap creation now accepts optional `considerBillingType` parameter (Boolean, default=false) — existing flows continue to work without modification
- Enable billing type filtering in Snap settings when you want revenue metrics to reflect T&E projects only

**Learn more:** [Snap Workspace Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WXNKA2)

*Release 51.7 — June 2, 2026*
