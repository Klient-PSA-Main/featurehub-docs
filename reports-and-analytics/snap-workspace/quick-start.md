---
title: "Snap Workspace - Quick Start Guide"
type: "Quick Start Guide"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008X21KAE"
keywords: "snap, workspace, quick start, getting started, create snap, project snap, resource snap, baseline, chart views"
---

# Snap Workspace - Quick Start Guide

> Get started with project analytics in 5 minutes. Create your first snapshot and view project performance data in Snap Workspace.

*Quick Start Guide · [Snap Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008X21KAE)*

---

Quick Start Guide

# Snap Workspace

Get started with visual project tracking in 5 minutes. Learn how to create snapshots, set baselines, and view KPI dashboards.

## Start Here

Snap ships with your Klient PSA package, so there is nothing to install. If your org has not used Snap before, there is no historical data yet — your snapshot history begins with the first Snap you create. The sooner you take that first snapshot, the sooner you have a trend to compare against.

### Before you begin (one-time, about 5 minutes)

1. Ask your Salesforce Administrator to assign the **Klient PSA Snap** permission set to everyone who will create or view snapshots
2. Confirm **Snap Workspace** appears in the App Launcher for those users

### Two ways to use Snap

Most teams start with Option 1 to get familiar, then add Option 2 once Snap becomes part of their routine. You can run both together.

#### Option 1 — Create Snaps on demand

No configuration required. Best for evaluating Snap and for ad-hoc "where did this project stand?" checkpoints. Sections 1–3 below walk you through your first snapshot.

#### Option 2 — Automate a daily snapshot

Recommended once you go live. One scheduled Flow captures a snapshot every day, so you build continuous history and day-over-day variance without anyone having to remember to click. See section 8.

Each Snap is a point-in-time picture of a project's plan, schedule and financials — hours, revenue, cost, milestones and invoicing. That is what makes two snapshots meaningful to compare.

## 1. Know Your Interface

Snap Workspace is divided into three panels. Understanding each panel is the key to using the feature confidently.

![Snap Workspace full interface showing three panels: snap list on the left with project and resource tabs, chart visualization in the center, and KPI dashboard on the right with Health Score ring](https://klient.com/wp-content/uploads/2026/03/snap-workspace-main-interface-wrapped-scaled.png)

#### Left Panel — Snap List

Browse and select your project or resource snapshots. Use radio buttons to load a primary snap, or checkboxes to overlay comparisons.

#### Center — Chart Area

The main visualization area. Switch between six chart types using the icons in the header toolbar above the chart.

#### Right Panel — KPI Dashboard

Project health metrics: Health Score, SPI, CPI, Progress %, EAC, and ETC. Updates automatically when you select a snap.

Most controls in the workspace are icons rather than labelled buttons. Hover any icon to see a short description of what it does — in the header above the Snap list, in the toolbar above the chart, and on the chart itself. Use this whenever you are not sure which icon you want.

## 2. Open Snap Workspace

1. Click the **App Launcher** (grid icon in top left)
2. Search for **Snap Workspace**
3. Click to open

If Snap Workspace does not appear, ask your Salesforce Administrator to assign you the **Klient PSA Snap** permission set.

### Take the guided tour

On your first visit a seven-step tour opens automatically and walks you through the workspace, spotlighting one area at a time. It is the fastest way to get oriented, and it covers the same ground as the sections below.

1. Read the welcome step, then click **Next**
2. The tour pauses on *Start with a Snap* and waits until you pick a Snap from the left panel or create one — **Next** stays disabled until you do
3. Continue with **Back** and **Next** through the KPI Dashboard, the chart views, the personalize and share controls, the data layers and the in-graph controls
4. Click **Finish** on the last step to close the tour

If you would rather not see the tour again, tick **Don't show this tour again** before closing it. To replay it at any point, click the **?** help button in the group of icons above the chart.

## 3. Create Your First Snapshot

### Create a Project Snapshot

1. Click the **New Snap** button (top of the left panel)
2. Select **Project Snap** radio button
3. Choose a project from the **Project Selection** picker
4. Set **Start Date** (suggested: project start date)
5. Set **End Date** (suggested: today's date)
6. Leave **Resources** blank to include all project resources
7. Check **Set as Baseline** to designate this as your reference point
8. Enter a **Baseline Name** (example: "Project Kickoff Baseline")
9. Click **Create**

The system processes the snapshot in the background. Refresh after 10–30 seconds. Your snapshot appears in the left panel when ready.

![Snap creation modal showing Project Snap radio button selected, project picker, start and end date fields, and Set as Baseline checkbox with baseline name input](https://klient.com/wp-content/uploads/2026/03/S8.png)

## 4. Read the KPI Dashboard

Once a snapshot is selected using the radio button in the left panel, the KPI Dashboard appears on the right. These metrics update in real time based on your snapshot data.

![Snap Workspace KPI panel showing Health Score ring gauge at 78, SPI value of 0.92, CPI value of 1.05, Progress at 64%, EAC and ETC cost forecasts, with Graph / As of Today / All Time toggle buttons at top](https://klient.com/wp-content/uploads/2026/03/S2-2.png)

#### Health Score

A single 0–100 composite score. **80–100** = On Track, **60–79** = At Risk, **40–59** = Off Track, **0–39** = Critical. Hover to see the formula breakdown.

#### SPI — Schedule Performance Index

Logged Hours ÷ Scheduled Hours. **1.0** = on schedule. Above 1.0 = ahead. Below 1.0 = behind.

#### CPI — Cost Performance Index

Scheduled Cost ÷ Logged Cost. **1.0** = on budget. Above 1.0 = under budget. Below 1.0 = over budget.

#### EAC / ETC

**EAC** (Estimate at Completion) forecasts total project cost. **ETC** (Estimate to Complete) shows what remains. Both update based on current CPI trend.

Toggle between **Graph** (KPIs from the visible chart window), **As of Today** (through current date), and **All Time** (full snap period) using the buttons at the top of the KPI panel.

## 5. Explore the Six Chart Views

Six chart types are available via the icon toolbar above the center panel. Each answers a different question about your project.

![Snap Workspace chart header toolbar showing six view toggle icons: Multi-Layer (graph), Heatmap (grid), Scheduled vs Logged (bars), Utilization (percent, greyed out and not available), Variance (star), and Burndown (trend), with Multi-Layer currently active](https://klient.com/wp-content/uploads/2026/08/snap-workspace-chart-view-toggles.png)

| Icon | View | Best for |
| --- | --- | --- |
| Graph | Multi-Layer | Overlaying hours, revenue, and cost trends on one chart |
| Grid | Resource Heatmap | Spotting over-allocation and gaps across time periods |
| Bars | Scheduled vs Logged | Comparing what was planned vs what actually happened |
| Star | Variance Analysis | Highlighting deviations from baseline |
| Trend | Burndown | Monitoring remaining work with health-based color coding |

### Show the Prepayment Balance

On projects where the customer has paid in advance, you can plot how much of that cash is still available. Prepayment is tracked separately from revenue, so it never inflates your Logged or Scheduled Revenue lines.

1. Open the **Multi-Layer** view and find the Revenue toggle group
2. Click **+Prepay**, next to **+Miles.** and **+Billing**
3. Hover any point to see the balance remaining, plus how much was received and how much was applied in that period

The button is off by default and appears only on projects that actually have prepayments. The line rises when a prepayment is received and falls as invoices draw it down. If prepayments have been requested but not yet invoiced, a dashed **Prepayment Projected (not yet billed)** line shows where the balance is heading. Right-click **+Prepay** to show the line on its own.

## 6. Filter Your Snapshot Data

Use filters to focus on a subset of the snapshot — specific tasks, resources, roles, practices, or regions — without creating a new snap.

![Snap Workspace filter panel open showing Task, Resource, and Role dual listbox filters with some items moved to the Selected column, and Practices and Regions dual listboxes below](https://klient.com/wp-content/uploads/2026/08/snap-workspace-filter-panel-active.png)

1. Click the **Filters** button to open the filter panel
2. Use the **Task**, **Resource**, and **Role** dual listboxes to narrow the data
3. Use **Practices** and **Regions** to filter by project-level organizational units
4. Use **Resource Practices** and **Resource Regions** to filter by resource-level assignments
5. Click **Apply** to update the dashboard

Combine multiple filters for precise analysis — for example, filter by a practice and a role to see performance for developers in a specific practice area.

### Save your view as a preset

Once the workspace looks the way you want — chart view, date range, filters, layers and KPI settings — save the whole arrangement as a preset and reopen it in one click.

1. Click the preset control, the eye icon in the panel header between **Full View** and **Refresh**
2. Choose **Save As** and give the preset a name
3. Leave **Remember Project/Resource** clear to save the view options only, or tick it to pin the project or resource you have selected
4. To reopen the view later, click the preset control and pick the preset from the list

![Snap Workspace panel header with the preset control shown green and its menu open, listing Save, Save As, Rename, Share and Delete above the saved presets Weekly Delivery Review and Monthly Cost Check, with the Logged Hours resource heatmap for Jenny Red, Kanta Jade and Roxanne Green behind](https://klient.com/wp-content/uploads/2026/10/snap-workspace-f6-preset-menu-open.png)

The preset control is blue when no preset is applied, green when one is applied and matches what is on screen, and red when there are unsaved changes. Applying a preset also makes it your default, so it loads automatically the next time you open Snap Workspace.

To let your team work from the same view, choose **Share** from the preset menu and add the people you want to share it with. A preset shared with you is read-only — apply it, then use **Save As** to keep your own copy if you want to change it.

## 7. Compare Snapshots

### Create a Second Snapshot

1. Click **New Snap** again
2. Select the same project
3. Use a more recent or different date range
4. Do NOT check "Set as Baseline" (keep your first snap as the reference)
5. Click **Create**

### Two Ways to Compare

**Method A — Comparison Overlay** (see what changed)

1. Select a primary snap with its **radio button**
2. Check the **checkbox** on a second snap
3. Both appear on the chart with different colors — variance is immediately visible

**Method B — Project Aggregation** (combine across projects)

1. Check the **project checkbox** for multiple projects
2. The chart shows cumulative data across all selected projects

![Snap Workspace showing two snapshots overlaid on the multi-layer chart, with the baseline snap in blue and a current snap in orange, the left panel showing one radio button selected and one checkbox checked](https://klient.com/wp-content/uploads/2026/03/snap-workspace-comparison-view-wrapped-scaled.png)

You can overlay up to **6 comparison snaps** at once. Each gets a unique color. Toggle individual layers on and off in the Graph Controls panel.

## 8. Automate Snapshot Creation

For ongoing projects, use a Salesforce Flow to create snapshots automatically on a schedule — daily, weekly, or monthly — so you always have a current data point without manual effort.

![Salesforce Flow Builder canvas showing the Create Daily Snaps action element selected, with Project IDs input field configured and Individual Snaps Per Project set to true](https://klient.com/wp-content/uploads/2026/08/snap-workspace-flow-create-daily-snaps-scaled.png)

1. In **Setup → Flows**, create a **Scheduled-Triggered Flow**
2. Set it to run **once per day** at a quiet hour (for example 2:00 AM org time)
3. Add an **Action** element and search for **Create Daily Snaps**
4. Set the inputs described below
5. Save and activate the Flow

| Input | Set to | Why |
| --- | --- | --- |
| **Project IDs** | The projects to snapshot — typically all active projects | Use **Resource IDs** instead when you want resource snaps. |
| **Set as Sync Delta (Primary)** | True | Makes the daily run a delta sync: each run updates the project's primary snapshot with only what changed since the previous run, which keeps the job fast and the history continuous. |
| **Individual Snaps Per Project** | True | Produces one Snap per project. Optional to set explicitly — it is applied automatically when Sync Delta is on. |
| **Set as Baseline** / **Baseline Name** | Leave off | Best used on a separate one-time run to lock a reference plan, not on the recurring daily job. |

From then on, every project gets a refreshed snapshot each morning and Klient tracks the day-over-day delta automatically.

See the **Admin Guide** for full parameter details and tips on structuring automation for large project portfolios.

## 9. Quick Reference

| Action | How |
| --- | --- |
| Create Snapshot | **New Snap** → Project or Resource Snap → Date range → Create |
| Set Baseline | Check **Set as Baseline** when creating the first snapshot |
| Protect Snapshot | Check **Don't Delete** to prevent accidental deletion |
| Switch Chart View | Click any icon in the toolbar above the chart |
| Show Prepayment Balance | **+Prepay** in the Revenue toggle group (projects with prepayments only) |
| Compare Snapshots | **Radio button** = primary \| **Checkbox** = comparison overlay |
| Filter Data | **Filters** button → select Tasks / Resources / Roles / Practices / Regions |
| Save Your View | Preset control (eye icon) → **Save As** → name it |
| Share a Preset | Preset control → select your preset → **Share** |
| Export Chart | **Export as PNG** button (top right of chart area) |
| Automate Snaps | Flow Builder → **Create Daily Snaps** action |

## 10. Troubleshooting

#### Snap Workspace not in App Launcher

Ask your admin to assign the **Klient PSA Snap** permission set to your user.

#### Snapshot creation takes longer than expected

Large projects process asynchronously. Wait 2–5 minutes, then click **Refresh**. Check Setup → Apex Jobs to monitor progress.

#### KPI Dashboard shows "Baseline required"

Create a snapshot with **Set as Baseline** checked. Variance metrics (SPI, CPI, Health Score) require a baseline reference point.

#### Dashboard shows empty state

You must select a snap using its **radio button**, not just the comparison checkbox.

#### The +Prepay button is not visible

The button appears only when the selected snapshot contains prepayment data. Confirm the project has a prepayment recorded against it. If the prepayment was raised after the snapshot was taken, delete the snapshot and create it again.

### Next Steps

- **Feature Reference** — Complete documentation for all 33 sub-features with step-by-step instructions
- **Admin Guide** — Permission setup, automation configuration, and storage management
- **Feature Spotlight** — Overview of what Snap Workspace can do and how teams use it
