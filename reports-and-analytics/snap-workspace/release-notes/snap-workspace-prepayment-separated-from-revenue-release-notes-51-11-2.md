---
title: "Snap Workspace - Prepayment Separated from Revenue - Release Notes - 51.11.2"
type: "Release Notes"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-08-18"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B60TKAS"
keywords: "snap workspace, prepayment, prepayment balance, project revenue, cash received, project billing, Salesforce PSA, revenue forecasting, Klient PSA, daily snap"
---

# Snap Workspace - Prepayment Separated from Revenue - Release Notes - 51.11.2

> Prepayments now have their own line in Snap Workspace. Cash received is separated from earned revenue, with a balance that falls as invoices consume it.

*Release Notes · [Snap Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B60TKAS)*

---

Release 51.11.2 — Update

# Snap Workspace: Prepayment Separated from Project Billing Revenue

**What changed:** When a prepayment was recorded on a project, Snap treated it like any other billing line, so the cash counted as project revenue the moment it was received — before any work had been delivered. Prepayments are now tracked as cash rather than revenue, and a new line shows how much of the prepayment is left.

![Snap Workspace Revenue controls with the +Prepay toggle switched on, drawing a Prepayment Balance line that starts at $30,000 and steps down to $14,500 as invoices draw it down, with a dashed Prepayment Projected (not yet billed) line rising past the Today marker](https://klient.com/wp-content/uploads/2026/08/prepay-chart-crop.png)

- **Revenue now means delivered work.Logged Revenue**, **Scheduled Revenue**, **+Miles.** and **+Billing** no longer include prepayment amounts, and neither do the revenue totals on the Snap record.
- **A new +Prepay line.** A dedicated toggle sits alongside **+Miles.** and **+Billing** in its own colour, labelled as cash received rather than recognised revenue. It is off by default and appears only on projects that actually have prepayments, so every other project's chart is unchanged.
- **The balance runs down over time.** Rather than a one-off spike on the day the money lands, the line rises when a prepayment is received and falls as invoices draw it down. If your period starts part-way through the project, the line opens at the balance carried in rather than at zero.
- **Money in and money out are reported separately.** Hovering a point shows three figures — the balance remaining, the amount received in that period, and the amount applied in that period — and they stay separate even when a receipt and an application land on the same day.
- **Prepayments requested but not yet billed appear as a projection.** A dashed line shows where the balance is heading, with **Expected (not yet billed)** and **Projected balance** in the tooltip. It appears only when something is still outstanding.
- **The chart keeps itself current.** When a prepayment is received, applied to an invoice, amended or reversed, Snap picks the change up on its next run — no rebuild needed. Reversing an application returns the credit to the balance.
- **Snap and the Prepayment record always agree.** The balance is built from the same figures and the same rules as **Balance Amount** on the Prepayment record, so the two match to the cent. If an update cannot be written in full it is rolled back and retried rather than left half-applied, so the balance can never quietly double up or come out short.
- Snap builds now record their **Last Snapped** date on every completed run rather than only on a scheduled refresh, so a snapshot created from the workspace no longer reads as never snapped. *(Unrelated to prepayment — included here so it does not ship unannounced.)*

Nothing changes in how prepayments are created, applied or invoiced — your billing process stays exactly as it is. This is a correction to how Snap reads and reports the data.

#### 🚨 Upgrade Considerations 🚨

- **Check that the new Prepayment option arrived with the upgrade.** Prepayment tracking depends on a new **Prepayment** option being available on the **Snap Type** field of Daily Snap. It normally arrives with the upgrade, but it is worth confirming before you rebuild anything. In Setup, open **Object Manager > Daily Snap > Fields & Relationships > Snap Type** and check that **Prepayment** is in the list of values, spelled exactly that way. If it is missing, add it. Until it is there, no prepayment activity can be recorded and the **+Prepay** line will not appear on your charts.
- **Revenue will read lower on projects that have prepayments.** That is the correction taking effect — the earlier figure was overstated because it counted cash received as revenue earned. Comparisons against an older baseline will show the same drop, for the same reason. Expect it rather than reporting it as a defect.
-  **Delete and rebuild the snapshots on every project that has prepayments.** Snapshots taken before this release still hold prepayments inside their revenue history, and nothing on the running daily job corrects them — so until they are rebuilt the prepayment is counted twice: once inflating the **+Billing** revenue line, and again on the new balance line.

  1. Open **Snap Workspace** on a project that has prepayments.
  2. Delete the existing snapshots for that project. Any snapshot flagged **Don't Delete** must have that cleared first, and if a snapshot is serving as a baseline, note its baseline name before it goes.
  3. Create the snapshots again. They will be built with prepayment separated correctly. A rebuilt snapshot does not inherit baseline status, so if you noted a baseline name, tick **Set as Baseline** and enter it again.

Repeat for each project that has prepayments. Snapshots created from this release onward need no action.
- **If you run the daily Snap refresh, point it at the rebuilt snapshot.** Each project has one snapshot that the scheduled daily refresh keeps current. Deleting it leaves the project without one, and rebuilding from the Snap Workspace does not appoint a replacement — that is by design — so the refresh has nothing to keep up to date and later prepayment activity stops reaching the chart. After rebuilding, run your scheduled **Create Daily Snaps** job once with **Set as Sync Delta (Primary)** switched on to appoint the rebuilt snapshot. If you do not use the daily refresh, nothing is needed here.
- **Snap Type on Daily Snap has a new value, Prepayment.** Review any reports or list views that filter on Snap Type so prepayment rows are included or excluded deliberately.

**Learn more:** [Snap Workspace Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WXNKA2)

*Release 51.11.2*
