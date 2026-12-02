---
title: "Workspace — Resource View - Feature Reference"
type: "Feature Reference"
feature: "Workspace — Resource View"
category: "Resource Management"
published: "2026-08-04"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A7HxKAK"
keywords: "Workspace Resource View, Group By Role, Resource Workload, resource histogram, resource allocation Salesforce, resource capacity planning, Klient PSA resource management, Workspace Gantt resource view, overallocation indicator"
---

# Workspace — Resource View - Feature Reference

> Complete reference for Workspace Resource View: Group By Role, Resource Workload histogram, overallocation indicators, column resize/reorder, and preset persistence. 22 sub-features.

*Feature Reference · [Workspace — Resource View](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A7HxKAK)*

---

Feature Reference

# Workspace — Resource View

Comprehensive reference for all Resource View capabilities in the Workspace, including Group By Role task organization, the Resource Workload histogram panel, combined view usage, preset persistence, and availability constraints.

Group By Role

[1.1 Toggle Options Button](#feature-1-1) [1.2 Group By Role Toggle](#feature-1-2) [1.3 Role and Resource Hierarchy](#feature-1-3) [1.4 Role Header Row Styling](#feature-1-4) [1.5 No Tasks to Group Coachmark](#feature-1-5)

Resource Workload

[2.1 Resource Workload Toggle](#feature-2-1) [2.2 Histogram Panel](#feature-2-2) [2.3 Overallocation Indicator](#feature-2-3) [2.4 Fully Booked Indicator](#feature-2-4) [2.5 Resource Column](#feature-2-5) [2.6 Workload Column](#feature-2-6) [2.7 Capacity Column](#feature-2-7) [2.8 % Scheduled Column](#feature-2-8) [2.9 Column Resize](#feature-2-9) [2.10 Column Reorder](#feature-2-10)

Combined View

[3.1 Full Resource View](#feature-3-1) [3.2 Workload-Only Mode](#feature-3-2)

Preset Persistence

[4.1 Toggle State Persistence](#feature-4-1) [4.2 Histogram Height Persistence](#feature-4-2) [4.3 Column Widths and Order Persistence](#feature-4-3)

Availability

[5.1 Single-Project Only](#feature-5-1) [5.2 Auto-Reset on Layout Switch](#feature-5-2)

---

## 1. Group By Role

### 1.1 Toggle Options Button

The **Toggle Options** button in the Workspace toolbar opens a dropdown menu containing view toggles for **Group By Role** and **Resource Workload**.

#### What it does

Opens a dropdown in the single-project Workspace toolbar that surfaces view toggles, including **Group By Role** and **Resource Workload**, allowing users to switch between different visualization modes without leaving the project.

#### Who it's for

Project managers, resource managers, and team leads who need to switch between task-focused and resource-focused views of the same project timeline.

#### Why use it

Provides a single, consistent entry point for all view toggles, keeping the toolbar uncluttered while making resource view modes immediately accessible.

![Workspace Gantt toolbar with the Toggle Options dropdown open, showing the Group By Role and Resource Workload toggles](https://klient.com/wp-content/uploads/2026/08/toggle-options-button-workspace-toolbar-scaled.png)

#### How to Use It

1. Open a project in the single-project **Workspace** view.
2. Locate the **Toggle Options** button in the toolbar.
3. Click **Toggle Options** to open the dropdown.
4. Select **Group By Role** or **Resource Workload** (or both) to activate the desired view.

#### Tips

- The **Toggle Options** dropdown is only available in the single-project Workspace view — it does not appear in the Global or Editable views.
- Both toggles can be activated independently or together for a combined resource view.

### 1.2 Group By Role Toggle

Selecting **Group By Role** from the **Toggle Options** dropdown reorganizes the Gantt grid so tasks are displayed hierarchically by role, then resource, then task.

#### What it does

Reorganizes the Gantt grid into a three-level hierarchy: Role at the top level, Resource beneath each role, and Tasks beneath each resource. Task bars appear on the timeline beside the resource they are assigned to.

#### Who it's for

Resource managers and project leads who want to understand task distribution across roles and individuals within a project at a glance.

#### Why use it

Makes it easy to see which tasks are assigned to each role and individual, identify workload concentration within a role, and review scheduling across the team.

![Workspace Gantt with Group By Role active showing blue-tinted role header rows, indented resource sub-rows, and task bars organized by role on the timeline](https://klient.com/wp-content/uploads/2026/08/group-by-role-workspace-gantt-view-scaled.png)

#### How to Use It

1. Open a project in the single-project **Workspace** view.
2. Click **Toggle Options** in the toolbar.
3. Click **Group By Role** to activate the toggle.
4. The Gantt grid reorganizes immediately — role header rows appear at the top level, with resource rows and their assigned tasks nested beneath.
5. To return to the standard task view, open **Toggle Options** and deselect **Group By Role**.

#### Tips

- Tasks without an assigned resource appear under an **Unassigned** role group at the bottom.
- Drag and drop, task creation, and indent/outdent operations are unavailable while **Group By Role** is active.

### 1.3 Role and Resource Hierarchy

The Group By Role view organizes the Gantt into a three-level tree: roles at the top, resources nested beneath each role, and assigned tasks beneath each resource.

#### What it does

Renders each role with assigned tasks as a top-level header row. Resources assigned to that role appear as sub-rows beneath it, and each resource's assigned task bars display on the timeline beside that resource's row.

#### Who it's for

Project managers and resource managers reviewing how work is distributed across roles and individuals on a project.

#### Why use it

Provides an instant picture of the role-based staffing structure of a project, making it straightforward to see gaps, concentrations, or misalignments in assignment coverage.

#### Tips

- If a resource belongs to multiple roles, they may appear as a sub-row under each relevant role.
- Tasks with no assignment appear under the **Unassigned** group at the bottom of the hierarchy.

### 1.4 Role Header Row Styling

Role rows in the Group By Role view are visually distinct from resource and task rows, using a blue-tinted background and bold text.

#### What it does

Applies a blue-tinted background and bold text to role header rows, clearly differentiating them from resource sub-rows and task rows beneath them. Collapsing a role row hides all its child rows.

#### Who it's for

All Workspace users working in Group By Role mode who need to quickly distinguish role groupings from individual resources and tasks.

#### Why use it

The visual differentiation makes the hierarchy immediately legible at a glance, reducing cognitive load when scanning a project with many roles and resources.

#### Tips

- Click the collapse arrow on a role row to hide all resource and task rows beneath it.
- Unassigned tasks appear under a dedicated **Unassigned** role group styled the same way as other role rows.

### 1.5 "No Tasks to Group" Coachmark

When **Group By Role** is active on a project with no tasks, a coachmark message appears guiding the user to turn off the toggle to return to the standard view.

#### What it does

Displays a coachmark with the message "No Tasks to Group" when Group By Role is enabled but the project contains no tasks to organize. The coachmark instructs the user to disable the toggle to exit this state.

#### Who it's for

Users who activate Group By Role on a project that has not yet had tasks assigned.

#### Why use it

Prevents confusion when the Gantt grid appears empty, providing clear in-context guidance on how to return to a usable view.

#### How to Use It

1. If the "No Tasks to Group" coachmark appears, open **Toggle Options** in the toolbar.
2. Deselect **Group By Role** to return to the standard Workspace task view.
3. Add tasks to the project, then re-enable **Group By Role** if desired.

---

## 2. Resource Workload

### 2.1 Resource Workload Toggle

Selecting **Resource Workload** from the **Toggle Options** dropdown adds the workload histogram panel below the Gantt timeline.

#### What it does

Activates the histogram panel below the Gantt, which displays each resource's allocated hours per time period alongside their workload metrics. Can be enabled independently or together with **Group By Role**.

#### Who it's for

Project managers and resource managers who need to monitor resource utilization and identify overallocation or underutilization within a project.

#### Why use it

Brings resource capacity visibility directly into the project timeline view, eliminating the need to cross-reference separate reports to identify scheduling conflicts.

![Resource Workload panel below the Gantt with the resource grid showing Resource, Workload, Capacity and % Scheduled columns on the left and time-period histogram bars on the right](https://klient.com/wp-content/uploads/2026/08/resource-workload-histogram-capacity-klient-psa-scaled.png)

#### How to Use It

1. Open a project in the single-project **Workspace** view.
2. Click **Toggle Options** in the toolbar and click **Resource Workload**.
3. The histogram panel appears below the Gantt timeline.
4. To close the panel, open **Toggle Options** and deselect **Resource Workload**.

### 2.2 Histogram Panel

The histogram panel displays time-period bars representing each resource's allocated hours, synchronized with the Gantt timeline above.

#### What it does

Renders a bar chart below the main Gantt where each bar represents the total hours allocated to a resource in a given time period. The panel scrolls and zooms in sync with the Gantt timeline.

#### Who it's for

Project managers and resource managers who need to visually assess allocation load across the project's timeline for each resource.

#### Why use it

Enables instant visual identification of periods where resources are heavily loaded, lightly loaded, or overallocated, all within the context of the project schedule.

#### Tips

- Red bars indicate overallocation for that resource in that period — see **2.3 Overallocation Indicator** for details.
- Drag the horizontal divider between the Gantt and histogram to adjust panel height; the height is saved to Preset automatically.

### 2.3 Overallocation Indicator (Red Bars)

When a resource's allocated hours in a time period exceed their available capacity, the histogram bar for that period turns red, and the resource's row text in the resource grid also turns red.

#### What it does

Highlights overallocated periods in red both in the histogram bars and in the resource grid row text, making it immediately clear which resources are scheduled beyond their capacity and in which periods.

#### Who it's for

Project managers and resource managers who need to identify and resolve scheduling conflicts before they become delivery risks.

#### Why use it

Provides an at-a-glance overallocation signal without requiring manual calculation, enabling faster and more confident resource balancing decisions.

![Resource Workload panel showing red histogram bars where a resource exceeds daily capacity, such as 12.7 hours against an 8 hour capacity, alongside blue bars for resources within capacity](https://klient.com/wp-content/uploads/2026/08/workspace-resource-overallocation-red-bars-scaled.png)

#### Tips

- Overallocation is calculated per time period relative to each resource's configured available hours.
- A resource showing red row text has at least one overallocated period across the project timeline.

### 2.4 Fully Booked Indicator (Green Text)

When a resource is scheduled at exactly 100% of their available capacity, their row text in the resource grid turns green, indicating full utilization without overallocation.

#### What it does

Displays the resource's row text in green when their workload equals exactly 100% of their capacity — distinguishing fully utilized resources from those who are underutilized or overallocated.

#### Who it's for

Resource managers seeking to maximize utilization across the team without creating overallocation issues.

#### Why use it

Makes it easy to see which resources are optimally scheduled, helping managers focus rebalancing efforts on under- or over-utilized individuals.

### 2.5 Resource Column

The **Resource** column is the first column in the resource grid and lists all resources assigned to the project.

#### What it does

Displays the list of project resources. Shows a hierarchical role → resource tree when **Group By Role** is also active; shows a flat alphabetical list (A–Z) when only **Resource Workload** is active. Unassigned tasks appear under an **Unassigned** entry at the end.

#### Who it's for

All users of the Resource Workload panel who need to identify which resource each workload row corresponds to.

#### Why use it

Provides the primary identification column for each workload row.

#### Tips

- The default column width is 200px; it can be resized by dragging the column edge.

### 2.6 Workload Column

The **Workload** column shows the total hours assigned to each resource on the current project (e.g., **30h**). Default width: 125px.

#### What it does

Displays the total allocated hours for each resource on this project, expressed in hours.

#### Who it's for

Project managers and resource managers comparing the total workload assigned to each resource.

#### Why use it

Gives an immediate sense of how work is distributed across the team.

### 2.7 Capacity Column

The **Capacity** column shows the total available hours for each resource over the project period, based on their configured work schedule (e.g., **40h**). Default width: 125px.

#### What it does

Displays each resource's total available hours for the duration of the project. Capacity is derived from the resource's weekly available hours configured in their Project Assignment; their daily work schedule hours are used as a fallback if no weekly value is set.

#### Who it's for

Resource managers who need to understand the absolute ceiling of available hours for each resource.

#### Why use it

Establishes the baseline against which workload is measured, making overallocation and underutilization calculations meaningful.

### 2.8 % Scheduled Column

The **% Scheduled** column shows each resource's workload as a percentage of their total capacity (e.g., **75%**). Default width: 125px.

#### What it does

Calculates and displays the ratio of **Workload** to **Capacity** as a percentage, giving a normalized utilization score for each resource.

#### Who it's for

Resource managers and project leads who need a quick, comparable utilization metric across resources with different capacity levels.

#### Why use it

A single percentage is easier to compare across resources than raw hours, enabling faster identification of who has available bandwidth and who is near or over capacity.

#### Tips

- Values under 100% indicate available capacity; exactly 100% indicates fully booked (green text); values over 100% indicate overallocation (red text).

### 2.9 Column Resize

Any column in the resource grid can be resized by dragging its header edge, with the new width saved to the Workspace Preset automatically.

#### What it does

Allows users to drag the right edge of any resource grid column header to increase or decrease the column's width. The width is captured automatically when the mouse is released and saved to the Workspace Preset.

#### Who it's for

All users of the Resource Workload panel who want to customize the column layout to match their preferred display density.

#### Why use it

Enables a personalized, optimized view of resource data that persists across sessions.

#### Tips

- Default widths: **Resource** 200px, **Workload** / **Capacity** / **% Scheduled** 125px each.

### 2.10 Column Reorder

Resource grid columns can be reordered by dragging a column header to a new position, with the new order saved to the Workspace Preset automatically.

#### What it does

Allows users to drag any resource grid column header to a different position in the column order. The reordered layout is saved to the Workspace Preset immediately after the drag completes.

#### Who it's for

All users of the Resource Workload panel who prefer a different column sequence.

#### Why use it

Lets each user arrange the resource grid to match their workflow, improving scanning efficiency.

---

## 3. Combined View and Constraints

### 3.1 Full Resource View (Both Toggles Active)

Enabling both **Group By Role** and **Resource Workload** simultaneously presents the complete resource view: role/resource grouping in the Gantt above and the workload histogram panel below.

#### What it does

Combines the role/resource hierarchy in the Gantt grid with the workload histogram panel below. The resource grid in the histogram reflects the same role → resource hierarchy as the Gantt grouping, providing a consistent structure across both panels.

#### Who it's for

Resource managers and PMO teams performing a comprehensive review of project staffing.

#### Why use it

Eliminates the need to switch between separate views to understand both task organization by role and quantitative workload metrics — the full picture is visible at once.

### 3.2 Workload-Only Mode

When only **Resource Workload** is active (without **Group By Role**), the resource grid shows a flat alphabetical list of all project resources (A–Z), with an **Unassigned** entry at the end.

#### What it does

Displays all project resources in a flat list sorted alphabetically in the resource grid, without role-based grouping.

#### Who it's for

Users who want workload and capacity data without the role-based hierarchy.

#### Why use it

Provides a simpler, flatter layout for workload monitoring when role-based grouping adds unnecessary complexity.

---

## 4. Preset Persistence

### 4.1 Toggle State Persistence

The active state of both **Group By Role** and **Resource Workload** is saved to the Workspace Preset automatically and restored when the project is reopened.

#### What it does

Captures the on/off state of both toggles in the Workspace Preset whenever they are changed. When the same project is reopened, the Workspace restores the saved toggle configuration automatically.

#### Who it's for

All Workspace users who want their preferred view configuration to persist across sessions.

#### Why use it

Eliminates repetitive reconfiguration — once a user sets up their preferred Resource View, it remains in place across sessions.

### 4.2 Histogram Height Persistence

The height of the Resource Workload histogram panel can be adjusted by dragging the horizontal divider, and the adjusted height is saved to the Workspace Preset automatically.

#### What it does

Allows users to resize the histogram panel by dragging the horizontal divider between the Gantt and the histogram. The height is saved to the Workspace Preset automatically after each adjustment.

#### Who it's for

Users who want more or less vertical space allocated to the histogram panel based on how many resources are on the project.

#### Why use it

Lets users balance screen space between the task timeline and resource workload panel according to their current focus.

### 4.3 Column Widths and Order Persistence

Resource grid column widths and column order are saved to the Workspace Preset automatically after each adjustment and persist across sessions.

#### What it does

Saves both the width and the order of all resource grid columns to the Workspace Preset whenever either is changed. On next load, the Workspace restores the saved column layout automatically.

#### Who it's for

All users of the Resource Workload panel who customize their column layout and want those customizations retained.

#### Why use it

Provides a stable, personalized column layout without requiring repeated manual adjustments.

---

## 5. Availability and Constraints

### 5.1 Single-Project Only

Both **Group By Role** and **Resource Workload** are available exclusively in the single-project Workspace view and do not appear in the Global or Editable views.

#### What it does

Limits the **Toggle Options** entries for **Group By Role** and **Resource Workload** to the single-project Workspace view. These options do not appear in the Global Workspace (multi-project) view or the Editable view.

#### Who it's for

All Workspace users — this constraint defines where the Resource View features are accessible.

#### Why use it

Resource View features are designed around a single-project context where role and resource data is scoped to one project's assignments.

#### Tips

- If **Toggle Options** does not show the Resource View toggles, confirm you are in the single-project Workspace view, not the Global or Editable view.

### 5.2 Auto-Reset on Layout Switch

Switching the Workspace layout to Assignment, Grid-only, or Timeline-only resets the **Resource Workload** toggle; **Group By Role** also requires both the grid and timeline panels to be visible.

#### What it does

Automatically deactivates **Resource Workload** when the Workspace layout is switched to a mode that does not support the histogram panel. **Group By Role** similarly requires a layout that shows both the grid and timeline panels to remain active.

#### Who it's for

All Workspace users who switch between layout modes and need to understand how Resource View toggles behave across those transitions.

#### Why use it

Prevents the Workspace from entering an inconsistent state when a layout change removes the panel required by a Resource View toggle.

#### Tips

- The standard Workspace layout (grid + timeline) supports both Resource View toggles.
- If a toggle resets unexpectedly, check whether a layout change occurred.

---

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Toggle Options Button | Group By Role | Access Group By Role and Resource Workload toggles from the toolbar |
| 1.2 | Group By Role Toggle | Group By Role | Reorganize Gantt into Role → Resource → Task hierarchy |
| 1.3 | Role and Resource Hierarchy | Group By Role | Navigate the three-level tree of roles, resources, and tasks |
| 1.4 | Role Header Row Styling | Group By Role | Visually distinguish role rows; collapse/expand role groups |
| 1.5 | No Tasks to Group Coachmark | Group By Role | Guided recovery when Group By Role is active with no tasks |
| 2.1 | Resource Workload Toggle | Resource Workload | Enable the workload histogram panel below the Gantt |
| 2.2 | Histogram Panel | Resource Workload | Visualize allocated hours per resource per time period |
| 2.3 | Overallocation Indicator | Resource Workload | Identify periods and resources where allocation exceeds capacity |
| 2.4 | Fully Booked Indicator | Resource Workload | Identify resources at exactly 100% utilization |
| 2.5 | Resource Column | Resource Workload | Identify resources; flat or hierarchical based on active toggles |
| 2.6 | Workload Column | Resource Workload | View total hours assigned to each resource |
| 2.7 | Capacity Column | Resource Workload | View total available hours for each resource |
| 2.8 | % Scheduled Column | Resource Workload | View each resource's workload as a percentage of capacity |
| 2.9 | Column Resize | Resource Workload | Adjust resource grid column widths; saved to Preset automatically |
| 2.10 | Column Reorder | Resource Workload | Rearrange resource grid columns; saved to Preset automatically |
| 3.1 | Full Resource View | Combined View | Use both toggles together for a complete resource overview |
| 3.2 | Workload-Only Mode | Combined View | Use Resource Workload without role grouping for a flat resource list |
| 4.1 | Toggle State Persistence | Preset Persistence | Save and restore toggle states via Workspace Preset |
| 4.2 | Histogram Height Persistence | Preset Persistence | Save and restore histogram panel height via Workspace Preset |
| 4.3 | Column Widths and Order Persistence | Preset Persistence | Save and restore resource grid column layout via Workspace Preset |
| 5.1 | Single-Project Only | Availability | Confirms Resource View is scoped to single-project Workspace view |
| 5.2 | Auto-Reset on Layout Switch | Availability | Understand how toggles behave when switching Workspace layouts |

**Total Features: 22**
