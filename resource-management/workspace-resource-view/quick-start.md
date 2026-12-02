---
title: "Workspace — Resource View - Quick Start Guide"
type: "Quick Start Guide"
feature: "Workspace — Resource View"
category: "Resource Management"
published: "2026-08-04"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A7EjKAK"
keywords: "Workspace Resource View, Group By Role, Resource Workload, resource histogram, resource allocation Salesforce, resource capacity planning, Klient PSA resource management, Workspace Gantt resource view, overallocation indicator"
---

# Workspace — Resource View - Quick Start Guide

> Get started with Workspace Resource View in Klient PSA. Enable Group By Role and Resource Workload from Toggle Options to visualize resource allocation in the project Gantt.

*Quick Start Guide · [Workspace — Resource View](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A7EjKAK)*

---

Quick Start Guide

# Workspace — Resource View

Resource View adds two powerful panels to the Workspace Gantt: **Group By Role** reorganizes tasks by role and resource, and **Resource Workload** displays a histogram of allocated hours versus capacity. This guide walks you through enabling both panels, reading the data, and saving your view.

### In This Guide

- [1. Enable Resource View in Workspace](#enable-resource-view)
- [2. Read the Group By Role View](#group-by-role)
- [3. Identify Allocation Levels in the Resource Workload Panel](#resource-workload)
- [4. Customize and Save Your View](#customize-view)
- [5. Quick Reference](#quick-reference)
- [6. Troubleshooting](#troubleshooting)

## 1. Enable Resource View in Workspace

1. Navigate to **Workspace** and open a single project. Resource View is only available in single-project view — it is not available in the Global multi-project view.
2. In the toolbar, click the **Toggle Options** button.
3. Select **Group By Role** to reorganize tasks by role and resource in the Gantt.
4. Select **Resource Workload** to add the histogram panel below the Gantt.
5. You can enable one or both options independently.

![Workspace Gantt toolbar showing the Toggle Options button that opens a dropdown with Group By Role and Resource Workload toggles](https://klient.com/wp-content/uploads/2026/08/toggle-options-button-workspace-toolbar-scaled.png)

## 2. Read the Group By Role View

1. When **Group By Role** is on, the Gantt grid displays role names as blue-tinted header rows, with individual resources listed below each role.
2. Task bars appear on the timeline beside each resource, giving you a per-person view of the project schedule.
3. If the project has no tasks assigned, a **No Tasks to Group** message appears — turn off **Group By Role** to return to the standard Gantt view.
4. Drag and drop, adding tasks, and indenting are not available while **Group By Role** is active. Disable the toggle to resume editing.

![Workspace Gantt with Group By Role active showing role header rows, indented resource sub-rows beneath each role, and task bars organized by role on the timeline](https://klient.com/wp-content/uploads/2026/08/group-by-role-workspace-gantt-view-scaled.png)

## 3. Identify Allocation Levels in the Resource Workload Panel

1. When **Resource Workload** is on, a histogram panel appears below the Gantt.
2. The resource grid on the left shows the following columns:

  - **Resource** — the resource's name
  - **Workload** — total assigned hours across the project
  - **Capacity** — available hours based on the resource's weekly schedule
  - **% Scheduled** — workload divided by capacity, expressed as a percentage

3. The histogram bars to the right show allocated hours by time period:

  - **Blue bars** — hours are within the resource's capacity
  - **Red bars** — the resource is overallocated (more hours assigned than available)

4. Resource rows with **green text** are scheduled at exactly 100%; rows with **red text** are overallocated.

![Resource Workload panel below the Gantt showing the resource grid with Resource, Workload, Capacity and % Scheduled columns alongside time-period histogram bars](https://klient.com/wp-content/uploads/2026/08/resource-workload-histogram-capacity-klient-psa-scaled.png)

## 4. Customize and Save Your View

1. Drag column edges in the resource grid to resize columns to your preference.
2. Drag column headers to reorder them.
3. Drag the horizontal divider between the Gantt and the histogram panel to adjust the panel height.
4. All layout changes save automatically to your **Workspace Preset** — your view will be restored the next time you open the same project.

## 5. Quick Reference

| Action | How |
| --- | --- |
| Enable Group By Role or Resource Workload | **Toolbar → Toggle Options → select Group By Role or Resource Workload** |
| Return to standard Gantt editing | **Toggle Options → deselect Group By Role** |
| Identify an overallocated resource | Look for **red text** in the resource grid or **red bars** in the histogram |
| Resize a resource grid column | **Drag the column edge** in the resource grid header |
| Reorder resource grid columns | **Drag the column header** to the desired position |
| Adjust histogram panel height | **Drag the horizontal divider** between the Gantt and the histogram |

## 6. Troubleshooting

#### Toggle Options button does not show Group By Role or Resource Workload

**Cause:** Resource View is only available in single-project view. The options do not appear when the Global multi-project view is active.

**Solution:** Open a specific project in Workspace rather than the Global view, then click **Toggle Options** again.

#### "No Tasks to Group" message appears after enabling Group By Role

**Cause:** The project has no tasks with role or resource assignments that can be grouped.

**Solution:** Disable **Group By Role** via **Toggle Options** to return to the standard Gantt view, ensure tasks have resources assigned, then re-enable.

#### Drag and drop or task indenting is not working

**Cause:** Task editing actions are disabled while **Group By Role** is active.

**Solution:** Open **Toggle Options** and deselect **Group By Role** to return to the standard editable Gantt view.
