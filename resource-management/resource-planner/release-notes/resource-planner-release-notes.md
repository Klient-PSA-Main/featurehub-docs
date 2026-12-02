---
title: "Resource Planner - Release Notes"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-03-20"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000008xpJKAQ"
keywords: "resource planner, resource planning, resource allocation, capacity planning, utilization tracking, project staffing, PAS, TAS, time-based scheduling, distribute evenly, swap resource, compare resources, color coding"
---

# Resource Planner - Release Notes

> The Resource Planner provides a comprehensive visual planning interface for allocating resources to projects, scheduling task assignments, and tracking utilization — all within the Salesforce platform.

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000008xpJKAQ)*

---

Baseline Release

# Resource Planner

Plan, schedule, and optimize resource allocation across your entire project portfolio — directly in Salesforce.

#### What's New

The Resource Planner provides a comprehensive visual planning interface for allocating resources to projects, scheduling task assignments, and tracking utilization — all within the Salesforce platform. Designed for Project Managers, Resource Managers, and PMOs who need real-time visibility into team capacity and project staffing.

51

Sub-features

4

Planner Views

5

Scheduling Modes

## Resource Planner: Visual Resource Allocation for Salesforce PSA

### Resource Planner: Plan, Schedule, and Optimize Your Project Teams

**Description:** The Resource Planner is an interactive visual planning grid that lets you allocate resources to projects, manage task assignments, and monitor utilization in real time. It supports multiple views (Planned, Scheduled, Utilization, Availability), configurable timelines (Day, Week, Month, Quarter), and powerful filtering to help resource managers make informed staffing decisions.

![Screenshot of the Resource Planner grid view displaying resource rows, project assignments, and color-coded schedule blocks across weeks](https://klient.com/wp-content/uploads/2026/06/resource-planner-r1-main-interface-planning-grid-scaled.png)

#### Key Capabilities

#### Multiple Planner Modes

Access the Global Resource Planner for organization-wide visibility, Project Resource Planner for project-scoped views, My Resource Planner for personal schedules, and Resource Request Planner for filling staffing requests.

#### Four Data Views

Switch between Planned (PAS hours), Scheduled (TAS hours), Utilization (percentage metrics), and Availability (remaining capacity) views to analyze resource data from different angles.

#### Smart Assignment Management

Create, edit, and reassign project and task assignments directly on the grid. Drag-and-drop schedule blocks, use right-click context menus for bulk operations, and swap resources between assignments.

#### Configurable Visual Feedback

Color-code assignments by Project Status, PA Status, or TAS Status. Configure threshold colors for utilization and availability (red/yellow/green) to instantly identify over- or under-allocated resources.

![Screenshot of the Utilization view showing percentage-based metrics with green, yellow, and red color coding indicating resource load](https://klient.com/wp-content/uploads/2026/07/resource-planner-r2-utilization-view-color-coded-scaled.png) ![Screenshot of the right-click context menu on an assignment block with options to reassign, move to date, delete, and bulk operations](https://klient.com/wp-content/uploads/2026/07/resource-planner-r3-right-click-context-menu.png)

#### Access

App Launcher → Resource Planner
Also accessible from individual Klient Project records via the Project Resource Planner button.

#### Upgrade Considerations

- After upgrading Klient PSA, verify field-level security on new fields. All OOTB Klient Permission Sets (Klient Admin, Klient User) include Resource Planner access, but custom permission sets may need manual updates — particularly Read access on `Krow__Project_Resources__c.Krow__Placeholder__c` and `Krow__Time_Off__c.Krow__Project_Resource__c`.
- Holiday Dates records are created per year under a Holiday Schedule. Create new Holiday Date records annually to ensure holidays continue displaying on the planner.
- If using shared Presets, verify they load correctly after upgrading.

## Features by Category

### Planner Views and Navigation

| Feature | Description |
| --- | --- |
| **Planned View** | Displays Project Assignment Schedule (PAS) hours — high-level resource allocation at the project level |
| **Scheduled View** | Displays Task Assignment Schedule (TAS) hours — task-level work assignments |
| **Utilization View** | Shows utilization percentage metrics with configurable color-coded thresholds |
| **Availability View** | Shows remaining capacity with Plan Availability and Actual Availability sub-views |
| **Timeline Controls** | Switch between Day, Week, Month, and Quarter views with calendar navigation |
| **Group By Options** | Organize the grid by Resource, Project, or Project Role |
| **Sort By Role** | Sort resources by their project role for role-based planning |

### Filtering and Search

| Feature | Description |
| --- | --- |
| **Multi-Criteria Filters** | Filter by Resource, Project, Account, Team, Queue, Role, Skill, Region, Practice, and Location |
| **Project Filters** | Filter by Project Owner, Project Type, and Project Status |
| **Visibility Toggles** | Hide Empty Rows, Billable Only, Show Placeholders, Show Archived, Hide Blank Project |
| **Filter Labels** | Active filter names display above the planner grid for quick reference |

### Assignment Management

| Feature | Description |
| --- | --- |
| **Create Assignments** | Create Project Assignments and Task Assignments via dialog or drag-and-drop on the grid |
| **Edit and Reschedule** | Inline schedule editing, drag-and-drop blocks to reschedule, bulk move assignment groups |
| **Re-assign PAS/TAS** | Reassign project and task assignment schedules to a different resource |
| **Swap Resource** | Replace one resource with another while preserving the existing schedule |
| **Right-Click Menu** | Context menu for move, reassign, delete, and bulk operations on assignments |
| **Compare Resources** | Side-by-side resource comparison with skills, availability, and work schedules |

### Scheduling and Time-Based Planning

| Feature | Description |
| --- | --- |
| **Time-Based Scheduling** | Schedule a specific number of hours per week or month, auto-calculated from the resource's Work Schedule |
| **Distribute Evenly** | Auto-spread hours across the assignment date range based on resource availability |
| **Assignment Split** | Split a single assignment across multiple resources |
| **Inline Schedule Editing** | Click directly on grid cells to edit daily scheduled hours |

### Display and Configuration

| Feature | Description |
| --- | --- |
| **Color Coding** | Configurable colors for above-range (red), below-range (yellow), and on-target (green) thresholds |
| **Status Colors** | Customizable colors for Project Status, PA Status, and TAS Status via Colour Mapping |
| **Summary Row** | Aggregated total and net available hours per column |
| **Hours/Percentage Toggle** | Switch between absolute hours and percentage display |
| **Display Actual Hours** | Toggle to overlay actual logged hours on the schedule grid |
| **Export** | Export the planner view to PDF or PNG |

## Documentation

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation of all 51 sub-features
- **Admin Guide** — Setup, permissions, color mapping, and troubleshooting
- **Feature Spotlight** — Marketing overview for prospects
