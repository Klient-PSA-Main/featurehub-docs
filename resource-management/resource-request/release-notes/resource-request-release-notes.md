---
title: "Resource Request - Release Notes"
type: "Release Notes"
feature: "Resource Request"
category: "Resource Management"
published: "2026-03-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JhlKAE"
keywords: "resource request, staffing request, resource planning, resource allocation, resource booking, Salesforce PSA, resource availability"
---

# Resource Request - Release Notes

> Release notes for Resource Request in Klient PSA. Create staffing requests, search available resources, compare candidates, and book the best fit.

*Release Notes · [Resource Request](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JhlKAE)*

---

Release Notes

# Resource Request

Formally request, search, compare, and book resources for your projects -- all within Salesforce.

#### What's New

Resource Request enables project managers to create formal staffing requests specifying role, dates, and hours needed. From a single record, managers can search for available resources using the Resource Request Planner, compare candidates side-by-side, and book the best fit directly into the project.

24

Sub-Features

3

Status Stages

12+

Filter Options

## Resource Request: Streamlined Staffing for Every Project

### Resource Request: Formal Staffing Requests with Built-In Planning

**Description:** Resource Request provides a structured workflow for requesting and assigning project staffing. Project managers create a request specifying the role, date range, and hours needed, then use built-in tools to search availability, compare candidates, and book the right resource. The status workflow tracks each request from Submitted through Proposed to Booked, with full integration into Project Assignments.

![Screenshot of Resource Request record showing key fields and action buttons for searching and comparing resources](https://klient.com/wp-content/uploads/2026/07/resource-request-record-page-action-buttons-scaled.png)

#### Key Capabilities

#### Structured Staffing Requests

Create formal resource requests with role, dates, hours, and project linkage to standardize how staffing needs are communicated.

#### Resource Request Planner

Visual availability view with filtering by Project role, Skills and more to quickly identify who is available.

#### Compare Resources

Side-by-side candidate comparison to evaluate availability and fit before making a staffing decision.

#### One-Click Booking

Book resources directly from the planner, updating the request status from Submitted to Booked.

#### Access

App Launcher → Klient PSA → Resource Requests

#### Upgrade Considerations

- Resource Request works out of the box with no critical upgrade steps required.
- Existing orgs should verify the Resource Request page layout is configured and the Resource Requests related list is added to the Project layout.

## Features by Category

### Creating and Managing

| Feature | Description |
| --- | --- |
| **Resource Request Record** | Create staffing requests with auto-numbered IDs (RR{00000000}) linked to a project and project role. |
| **Date and Hours Fields** | Specify start date, end date, and total hours needed for the requested resource. |
| **Status Tracking** | Track each request through three stages: Submitted, Proposed, and Booked. |
| **Auto-Population** | Resource Manager and Project Owner fields are automatically populated from the linked project. |

### Searching and Planning

| Feature | Description |
| --- | --- |
| **Resource Request Planner** | Launch the planner from the **Search Resources** button to view resource availability with hour breakdowns by project. |
| **Filters** | Filter resources by Project Role, Skills, picklist values, and more with 12+ filter options available. |
| **Presets** | Save and share filter presets for quick access to commonly used views. |
| **Time-Off Display** | View time-off rows alongside availability to avoid scheduling conflicts. |

### Comparing and Selecting

| Feature | Description |
| --- | --- |
| **Compare Resources** | Use the **Compare Resources** button to view candidates side-by-side and evaluate their availability and fit. |

### Booking and Assignment

| Feature | Description |
| --- | --- |
| **Resource Booking** | Book a selected resource directly from the planner, updating the request status to Booked. |
| **Project Assignment Integration** | Booking a resource automatically creates or updates the corresponding Project Assignment record. |

## Documentation

The following documentation is available for Resource Request:

- **Quick Start Guide** -- Get started in 5 minutes
- **Feature Reference Guide** -- Comprehensive documentation
- **Admin Guide** -- Setup, permissions, and troubleshooting
