---
title: "51.11.2 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-08-18"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B625KAC"
keywords: "release summary, 51.11.2, what's new, upgrade, snap workspace, prepayment, revenue, billing"
---

# 51.11.2 — Release Summary

> Prepayments now tracked as cash with their own balance line in Snap Workspace, separate from earned revenue — see what's new in Klient PSA 51.11.2.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B625KAC)*

---

## Klient PSA 51.11.2

Prepayments are tracked as cash in Snap Workspace, separate from the revenue you have earned.

## What's New

## About this release

Klient PSA 51.11.2 is a focused patch: Snap Workspace no longer counts prepayment cash as project revenue, and a new line tracks the prepayment balance as invoices draw it down. One step is needed after upgrading — rebuild the snapshots on any project that has prepayments, so their history is recalculated with the correction applied.

### More new this release

#### [Snap Workspace: Prepayment Separated from Project Billing Revenue](https://krowsoftware.my.site.com/featurehub/article?urlName=snap-workspace-prepayment-separated-from-revenue-release-notes-51-11-2)

Prepayment cash no longer inflates Logged Revenue, Scheduled Revenue or the Billing line. A new **+Prepay** line shows the balance remaining — rising when a prepayment is received, falling as invoices consume it — with money in and money out reported separately, and a dashed projection for prepayments requested but not yet billed.

## Upgrade Cheat Sheet

| Reports & Analytics |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Snap Workspace: Prepayment Separated from Project Billing Revenue** — Prepayments are reported as cash rather than revenue, with a new **+Prepay** balance line that falls as invoices draw it down. | First confirm the new **Prepayment** value is on the Daily Snap **Snap Type** picklist (Setup > Object Manager > Daily Snap > Fields & Relationships) — without it no prepayment data can be captured and **+Prepay** never appears. Then delete and rebuild the snapshots on every project that has prepayments — snapshots taken before this release still hold prepayments inside their revenue history, so until they are rebuilt the prepayment is counted twice. Clear **Don't Delete** first on any snapshot flagged that way, and note any baseline name before deleting — a rebuilt snapshot does not inherit baseline status. If you run the scheduled daily refresh, run **Create Daily Snaps** once afterwards with **Set as Sync Delta (Primary)** switched on so it points at the rebuilt snapshot. Revenue will read lower on those projects afterwards; that is the correction taking effect, not a defect. ⚠️ Snap Type on Daily Snap has a new value, **Prepayment** — review any reports or list views that filter on Snap Type. |
