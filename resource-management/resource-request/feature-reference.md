---
title: "Resource Request - Feature Reference"
type: "Feature Reference"
feature: "Resource Request"
category: "Resource Management"
published: "2026-03-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JppKAE"
keywords: "resource request reference, resource request planner, compare resources, resource booking, staffing request, resource availability, Klient PSA, Salesforce PSA resource management"
---

# Resource Request - Feature Reference

> Complete reference for Resource Request in Klient PSA. Covers creating requests, searching resources, comparing candidates, and booking.

*Feature Reference · [Resource Request](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JppKAE)*

---

Feature Reference

# Resource Request

Comprehensive documentation for all Resource Request capabilities organized by category. Covers creating and managing requests, searching and planning resources, comparing candidates, and booking assignments.

Creating & Managing Resource Requests

[1.1 Resource Request Record Creation](#feature-1-1) [1.2 Klient Project Lookup](#feature-1-2) [1.3 Project Role Lookup](#feature-1-3) [1.4 Date Range and Hours](#feature-1-4) [1.5 Status Workflow](#feature-1-5) [1.6 Auto-Population of Resource Manager and Project Owner](#feature-1-6) [1.7 Resource Request Record Page](#feature-1-7)

Searching & Planning Resources

[2.1 Search Resources Button and Resource Request Planner](#feature-2-1) [2.2 Availability View with Project Hour Breakdown](#feature-2-2) [2.5 Time-Off Row Display](#feature-2-5) [2.6 Filters](#feature-2-6) [2.7 Expand/Collapse Resources](#feature-2-7) [2.8 Color Coding of Hours Display](#feature-2-8) [2.9 Resource Planner Presets](#feature-2-9)

Comparing & Selecting Resources

[3.1 Compare Resources Interface](#feature-3-1)

Booking & Assignment

[4.1 Resource Booking Workflow](#feature-4-1) [4.2 Project Assignment Integration](#feature-4-2)

---

## 1. Creating & Managing Resource Requests

### 1.1 Resource Request Record Creation

Create resource request records to formally request staffing for a project role and time period.

#### What it does

Creates a new `Krow__Resource_Request__c` record with an auto-generated number in the format RR{00000000}. Each record represents a staffing need for a specific project, role, and time frame.

#### Who it's for

Project Managers, Resource Managers, and team leads who need to request staffing for their projects.

#### Why use it

Formalizes the staffing request process so resource managers can review, compare candidates, and book the right people for each project role.

![Screenshot of Resource Request Planner showing sort by role, filter controls, expand/collapse, and color-coded availability](https://klient.com/wp-content/uploads/2026/07/resource-request-planner-filters-sorting-scaled.png)

#### How to Use It

1. Navigate to a **Project** record and scroll to the **Resource Requests** related list.
2. Click **New** to create a new Resource Request.
3. Fill in the required fields: **Klient Project**, **Project Role**, **Start Date**, **End Date**, and **Hours**.
4. Click **Save**. The record is created with a status of **Submitted**.

#### Tips

- You can also create Resource Requests directly from the **Resource Requests** tab in the app navigation.
- The sharing model for Resource Requests is Read, meaning users with access can view but not edit records they do not own.

### 1.2 Klient Project Lookup

Links the resource request to a specific Klient project, enabling the Resource Request Planner to function.

#### What it does

The `Krow__Krow_Project__c` field is a lookup to the `Krow__Project__c` object. It establishes the relationship between the request and the project that needs staffing. The relationship name is Resource_Requests.

#### Who it's for

Project Managers creating resource requests for their projects.

#### Why use it

The project lookup is required for the Resource Request Planner to work. Without it, you cannot search for or compare candidate resources.

#### How to Use It

1. When creating or editing a Resource Request, click the **Klient Project** lookup field.
2. Search for and select the project that needs staffing.
3. Save the record. The Resource Manager and Project Owner fields auto-populate from the selected project.

#### Tips

- Always set the project lookup before attempting to use the Search Resources or Compare Resources buttons.
- Changing the project on an existing request updates the auto-populated fields accordingly.

### 1.3 Project Role Lookup

Specifies which role is being requested for the project, enabling the planner to match candidates by role.

#### What it does

The `Krow__Project_Role__c` field is a lookup to the `Krow__Krow_Role__c` object. It defines the specific role (such as Developer, Consultant, or Architect) needed for the project.

#### Who it's for

Project Managers and Resource Managers who need to specify what type of resource is required.

#### Why use it

Defining the role allows the Resource Request Planner to filter and sort candidates by matching roles, making it easier to find the right person.

#### How to Use It

1. On the Resource Request record, click the **Project Role** lookup field.
2. Search for and select the role that matches the staffing need.
3. Save the record.

#### Tips

- Roles must already exist in the `Krow__Krow_Role__c` object before they can be selected on a resource request.
- The planner uses this role to match candidate resources to the requested role.

### 1.4 Date Range and Hours

Defines the time period and effort required for the resource request.

#### What it does

Three fields define the staffing need: `Krow__Start_Date__c` (Date), `Krow__End_Date__c` (Date), and `Krow__Hours__c` (Number, 18,2 precision). Together they specify when the resource is needed and for how many hours.

#### Who it's for

Project Managers defining the scope of the staffing request.

#### Why use it

The date range and hours give resource managers the information they need to evaluate candidate availability and make informed booking decisions.

#### How to Use It

1. On the Resource Request record, set the **Start Date** to the first day the resource is needed.
2. Set the **End Date** to the last day of the engagement.
3. Enter the total **Hours** required for the engagement.

#### Tips

- The hours field supports decimal values (e.g., 37.50) for precise effort estimates.
- The Resource Request Planner uses these dates to show availability for the relevant time period.

### 1.5 Status Workflow

Tracks the resource request through its lifecycle from submission to booking.

#### What it does

Resource Requests follow a three-stage workflow: **Submitted** (initial state on creation), **Proposed** (candidates have been identified), and **Booked** (resource confirmed and assigned to the project).

#### Who it's for

Resource Managers tracking request progress, and Project Managers monitoring their staffing needs.

#### Why use it

The status workflow provides visibility into where each request stands, enabling teams to prioritize unfilled requests and track booking completion rates.

#### How to Use It

1. Create a Resource Request. The status is automatically set to **Submitted**.
2. After identifying potential candidates through the Resource Request Planner, update the status to **Proposed**.
3. Once a resource is confirmed, the status changes to **Booked** when you accept a resource through the booking workflow.

#### Tips

- Use list views or reports filtered by status to monitor the pipeline of open resource requests.
- The Booked status is typically set automatically when a resource is booked through the planner.

### 1.6 Auto-Population of Resource Manager and Project Owner

Automatically fills in the Resource Manager and Project Owner fields when a Resource Request is created.

#### What it does

When a Resource Request is inserted, the `Krow__Resource_Manager__c` field is populated from the associated project's Resource Manager, and the `Krow__Project_Owner__c` field is populated from the project's Owner. If the project owner is a queue, the Project Owner field is skipped.

#### Who it's for

All users creating resource requests. The auto-population saves time and ensures consistency.

#### Why use it

Eliminates manual data entry and ensures the correct resource manager and project owner are always associated with the request for routing and notification purposes.

#### How to Use It

1. Ensure the project record has a **Resource Manager** assigned before creating the resource request.
2. Create the Resource Request and link it to the project.
3. The **Resource Manager** and **Project Owner** fields populate automatically on save.

#### Tips

- If the Resource Manager field is blank after creation, verify that the associated project has a Resource Manager assigned.
- When the project owner is a Salesforce queue, the Project Owner field on the request is intentionally left blank.

### 1.7 Resource Request Record Page

The Lightning Record Page layout for viewing and managing individual Resource Request records.

#### What it does

The Resource_Request_Record_Page Lightning page provides the standard record view with highlights panel, detail panel, and related lists. It also includes web link buttons for **Search Resources** and **Compare Resources** actions.

#### Who it's for

All users who view or manage Resource Request records.

#### Why use it

Provides a single view of all resource request details with quick access to the Resource Request Planner and Compare Resources tools.

#### How to Use It

1. Open any **Resource Request** record to view the record page.
2. The **highlights panel** at the top shows key fields at a glance.
3. The **detail panel** displays all field values for the record.
4. Use the **Search Resources** button to open the Resource Request Planner.
5. Use the **Compare Resources** button to compare candidate schedules side by side.

#### Tips

- The record page also includes a **Create Job Order** web link, though the Job Order workflow is managed separately.
- Related lists show connected records such as project assignments linked to this request.

## 2. Searching & Planning Resources

### 2.1 Search Resources Button and Resource Request Planner

Opens the Resource Request Planner to find and evaluate candidate resources for the request.

#### What it does

The **Search Resources** button on the Resource Request record page opens the Resource Request Planner (Visualforce page). The planner displays available resources with their schedules, allowing you to filter and compare candidates.

#### Who it's for

Resource Managers and Project Managers searching for available resources to fill a staffing need.

#### Why use it

The planner provides a centralized view of resource availability, enabling informed staffing decisions based on real-time schedule data.

#### How to Use It

1. Open the **Resource Request** record.
2. Verify that both the **Klient Project** and a **Project Assignment** are linked to the request.
3. Click the **Search Resources** button.
4. The Resource Request Planner opens, showing candidate resources with their availability.

#### Tips

- Both a project and project assignment must be linked for the planner to function. If either is missing, the button may not work as expected.
- The planner opens as a Visualforce page and may take a moment to load depending on the number of resources.

### 2.2 Availability View with Project Hour Breakdown

Displays each resource's availability per period with a breakdown of hours by project.

#### What it does

The availability view shows hours per time period for each resource. You can expand a resource to see a project-level breakdown of where their hours are allocated, giving full visibility into their current workload.

#### Who it's for

Resource Managers evaluating whether a candidate has enough available capacity for the request.

#### Why use it

Seeing exactly where a resource's time is committed helps avoid overbooking and supports balanced workload distribution across projects.

#### How to Use It

1. In the Resource Request Planner, review the **hours grid** for each resource.
2. Click on a resource row to **expand** it and see the project-level hour breakdown.
3. Compare available hours against the request's required hours to determine fit.

#### Tips

- Hours are displayed per period (weekly or monthly depending on the planner configuration).
- Color coding helps distinguish between different hour types at a glance (see sub-feature 2.8).

### 2.5 Time-Off Row Display

Shows each resource's approved time-off directly in the planner view.

#### What it does

A dedicated time-off row appears for each resource in the planner, displaying approved time-off periods. This gives immediate visibility into when a resource is unavailable.

#### Who it's for

Resource Managers who need to account for planned absences when evaluating candidate availability.

#### Why use it

Prevents booking resources during their planned time-off, avoiding scheduling conflicts and ensuring realistic project staffing.

#### How to Use It

1. In the Resource Request Planner, expand a resource's row.
2. Review the **time-off row** to see any approved absences during the request period.
3. Factor time-off into your availability assessment before booking.

#### Tips

- Only approved time-off is displayed in the planner.
- Time-off data comes from the resource's time-off records in Klient PSA.

### 2.6 Filters

Narrows the resource list using filter criteria such as project role, skills, and custom picklist values.

#### What it does

The Resource Request Planner includes filter controls that let you narrow the displayed resources by Project Role, Skills, Team, Region, Practice, Location, and resource status. Multiple filters can be combined for precise results.

#### Who it's for

Resource Managers who need to find resources matching specific criteria beyond just role.

#### Why use it

Filters reduce the candidate list to only the most relevant resources, saving time and improving the accuracy of staffing decisions.

#### How to Use It

1. In the Resource Request Planner, locate the **filter controls**.
2. Select filter criteria such as **Project Role**, **Skills**, or available **picklist values**.
3. Apply the filters. The resource list updates to show only matching candidates.
4. Clear filters to return to the full resource list.

#### Tips

- Combine multiple filters for highly targeted searches.
- Save frequently used filter combinations as presets (see sub-feature 2.9).

### 2.7 Expand/Collapse Resources

Toggle the expanded or collapsed state of resource rows to control the level of detail displayed.

#### What it does

The Resource Request Planner uses a tree view where each resource row can be expanded to show detailed project-level hour breakdowns, or collapsed to show just summary availability. You can expand or collapse individual resources by clicking their row headers.

#### Who it's for

All users of the Resource Request Planner who want to control the amount of detail shown.

#### Why use it

Collapsing resources provides a high-level overview for quick scanning, while expanding reveals the full detail needed for in-depth evaluation.

#### How to Use It

1. Click on an individual resource row to **expand** or **collapse** it.
2. Use the **expand/collapse all** toggle to change the state for all resources at once.

#### Tips

- Start collapsed for a quick scan, then expand specific candidates for deeper evaluation.
- The expand/collapse state resets when you refresh the planner or change filters.

### 2.8 Color Coding of Hours Display

Uses different colors to distinguish between hour types in the planner grid.

#### What it does

The Resource Request Planner uses color coding to visually indicate each resource's availability status: green for available capacity, yellow for fully booked, and red for over-allocated. Time-off periods and holidays are also color-coded, making it easy to assess a resource's workload at a glance.

#### Who it's for

Resource Managers and Project Managers evaluating resource utilization and availability.

#### Why use it

Color coding provides instant visual insight into how a resource's time is distributed, helping identify resources with flexible schedules or those who are overcommitted.

#### How to Use It

1. In the Resource Request Planner, observe the **color-coded hours** in the availability grid.
2. Refer to the planner legend to understand what each color represents.
3. Use the color information to distinguish between confirmed and tentative commitments.

#### Tips

- Different colors represent different hour types (actual, planned, scheduled) to help distinguish between confirmed work and forecasted allocations.
- Pay attention to color patterns when comparing multiple candidates for the same request.

### 2.9 Resource Planner Presets (Save and Share)

Save filter and sort configurations as named presets that can be reused and shared with team members.

#### What it does

The preset feature allows you to save your current planner configuration (filters, sort order, and other settings) as a named preset. Presets can be loaded later for quick access and shared with other team members.

#### Who it's for

Resource Managers who frequently use the same filter configurations and want to share standardized views with their team.

#### Why use it

Eliminates repetitive setup of filter and sort criteria, and ensures team members can use consistent planner configurations for standardized resource planning.

#### How to Use It

1. Configure the planner with your desired filters, sort order, and display settings.
2. Click the **Save Preset** option and give your preset a name.
3. To load a saved preset, select it from the **Presets** dropdown.
4. To share a preset with team members, use the **Share** option on the preset.

#### Tips

- Create presets for common scenarios such as "Available Developers This Month" or "All Senior Consultants."
- Shared presets appear in the presets dropdown for all team members they are shared with.

## 3. Comparing & Selecting Resources

### 3.1 Compare Resources Interface

Opens a side-by-side comparison view of candidate resource schedules and availability.

#### What it does

The **Compare Resources** button on the Resource Request record page opens a dedicated comparison interface. It displays candidate resources side by side so you can evaluate their availability and schedules together.

#### Who it's for

Resource Managers who need to choose between multiple candidates for a staffing request.

#### Why use it

Side-by-side comparison removes guesswork from the selection process, enabling data-driven decisions about which resource best fits the project's needs.

#### How to Use It

1. Open the **Resource Request** record.
2. Click the **Compare Resources** button.
3. The comparison interface opens showing candidate resources side by side.
4. Review each candidate's schedule, availability, and current commitments.
5. Select the best candidate and proceed to booking.

#### Tips

- Use the Compare Resources interface after narrowing candidates in the Resource Request Planner.
- The comparison view highlights scheduling conflicts and availability gaps.

## 4. Booking & Assignment

### 4.1 Resource Booking Workflow

Confirms a selected resource and updates the request status to Booked.

#### What it does

The Book action confirms a candidate for the resource request and updates the status to **Booked**. This triggers the creation or update of the associated Project Assignment record.

#### Who it's for

Resource Managers who have identified and selected the best candidate for a staffing request.

#### Why use it

Formalizes the staffing decision, updates the request status for tracking, and automatically creates the project assignment to connect the resource to the project.

#### How to Use It

1. After evaluating candidates in the Resource Request Planner or Compare Resources interface, select the best candidate.
2. Click **Book** (or the equivalent booking action) to confirm the selection.
3. The request status automatically updates to **Booked**.
4. A Project Assignment record is created or updated to reflect the booking.

#### Tips

- Once a resource is booked, the request status changes to Booked and the resource's availability updates across all other requests.
- Review the associated Project Assignment to confirm the booking details are correct.

### 4.2 Project Assignment Integration

Links the booked resource to the project through a Project Assignment record.

#### What it does

The `Krow__Project_Assignment__c` lookup field on the Resource Request connects it to a Project Assignment record. When a resource is booked, the system creates or updates the Project Assignment to formally assign the resource to the project.

#### Who it's for

Resource Managers and Project Managers who need confirmed project staffing reflected in project assignments.

#### Why use it

Ensures that booking a resource through the request workflow automatically updates project assignments, maintaining a single source of truth for project staffing.

#### How to Use It

1. Book a resource through the Resource Request workflow (see sub-feature 4.1).
2. The system automatically creates or updates the **Project Assignment** record.
3. Navigate to the project's **Project Assignments** related list to verify the assignment.

#### Tips

- The Project Assignment lookup on the Resource Request provides a direct link to the assignment record.
- Project Assignments created through booking inherit the role and date information from the resource request.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Resource Request Record Creation | Creating & Managing | Create staffing requests with auto-number tracking |
| 1.2 | Klient Project Lookup | Creating & Managing | Link request to project for planner functionality |
| 1.3 | Project Role Lookup | Creating & Managing | Define the role being requested |
| 1.4 | Date Range and Hours | Creating & Managing | Specify engagement period and effort |
| 1.5 | Status Workflow | Creating & Managing | Track request through Submitted/Proposed/Booked |
| 1.6 | Auto-Population of Resource Manager and Project Owner | Creating & Managing | Auto-fill manager and owner from project |
| 1.7 | Resource Request Record Page | Creating & Managing | View record details and access planner tools |
| 2.1 | Search Resources Button and Resource Request Planner | Searching & Planning | Open planner to find candidate resources |
| 2.2 | Availability View with Project Hour Breakdown | Searching & Planning | See hours per period with project-level detail |
| 2.5 | Time-Off Row Display | Searching & Planning | View approved time-off in planner |
| 2.6 | Filters | Searching & Planning | Narrow resources by Project Role, Skills, picklist values |
| 2.7 | Expand/Collapse Resources | Searching & Planning | Control detail level in planner view |
| 2.8 | Color Coding of Hours Display | Searching & Planning | Visually distinguish hour types |
| 2.9 | Resource Planner Presets | Searching & Planning | Save and share filter configurations |
| 3.1 | Compare Resources Interface | Comparing & Selecting | Side-by-side candidate comparison |
| 4.1 | Resource Booking Workflow | Booking & Assignment | Confirm resource and update status to Booked |
| 4.2 | Project Assignment Integration | Booking & Assignment | Auto-create project assignment on booking |

**Total Features: 17**
