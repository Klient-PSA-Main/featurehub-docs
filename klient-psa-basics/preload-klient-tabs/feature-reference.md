---
title: "Preload Klient Tabs - Feature Reference"
type: "Feature Reference"
feature: "Preload Klient Tabs"
category: "Klient PSA Basics"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MHRKA2"
keywords: "preload, klient tabs, feature reference, browser cache, global action, performance, 24 tabs"
---

# Preload Klient Tabs - Feature Reference

> Complete reference for Preload Klient Tabs. Documents all 24 preloaded interfaces, the confirmation dialog, browser pop-up requirements, and caching behavior.

*Feature Reference · [Preload Klient Tabs](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MHRKA2)*

---

Feature Reference

# Preload Klient Tabs

Comprehensive documentation for all Preload Klient Tabs capabilities organized by category. This feature opens 24 Klient PSA interfaces in your browser to cache them for faster subsequent access.

Launching the Preload

[1.1 Global Action Button](#feature-1-1) [1.2 Confirmation Dialog](#feature-1-2) [1.3 Pop-up Help Image](#feature-1-3) [1.4 Cancel / Confirm Buttons](#feature-1-4)

Tab Preloading Behavior

[2.1 Bulk Tab Opening](#feature-2-1) [2.2 Dynamic URL Generation](#feature-2-2) [2.3 Browser Pop-up Requirement](#feature-2-3) [2.4 Session Caching Effect](#feature-2-4)

Preloaded Interfaces (24 Tabs)

[3.1 Account List View](#feature-3-1) [3.2 New Project + Task Templates](#feature-3-2) [3.3 Recent Project Record](#feature-3-3) [3.4 Project Resource Planner](#feature-3-4) [3.5 Global Resource Planner](#feature-3-5) [3.6 Resource Request Page](#feature-3-6) [3.7 Project Workspace (Gantt)](#feature-3-7) [3.8 Recent Task Record](#feature-3-8) [3.9 My Timesheets](#feature-3-9) [3.10 Mass Timesheet Approval](#feature-3-10) [3.11 Proposals List + Recent Proposal](#feature-3-11) [3.12 Import Proposal from Project](#feature-3-12) [3.13 Mass Invoice Generation](#feature-3-13) [3.14 Invoice List + PDF Preview](#feature-3-14) [3.15 Invoice Workspace](#feature-3-15) [3.16 Project Resources List](#feature-3-16) [3.17 Global Kanban Board](#feature-3-17) [3.18 My Work (My Tasks)](#feature-3-18) [3.19 Project Kanban + Side Task Panel](#feature-3-19) [3.20 Survey Configuration](#feature-3-20)

Configuration (Admin)

[4.1 Publisher Layout Setup](#feature-4-1) [4.2 Permission Requirements](#feature-4-2)

---

## 1. Launching the Preload

### 1.1 Klient Preload Global Action Button

A global action button available from the Salesforce publisher menu that initiates the Klient tab preloading process.

#### What it does

Provides a one-click entry point to preload all 24 Klient PSA interfaces. The button appears in the global actions menu across Salesforce and launches the preload confirmation dialog.

#### Who it's for

All Klient PSA users who want faster page load times when navigating between different Klient modules throughout the day.

#### Why use it

Eliminates the initial loading delay when accessing Klient interfaces for the first time in a session, resulting in a smoother and more responsive user experience.

![Screenshot of the Preload Klient Tabs dialog showing description text, pop-up help image, and Cancel/Confirm buttons](https://klient.com/wp-content/uploads/2026/07/preload-klient-tabs-s1-preload-dialog.png)

#### How to Use It

1. Click the **Global Actions** menu (+ icon) in the Salesforce header.
2. Select **Klient Preload** from the list of available actions.
3. The preload confirmation dialog appears, ready for you to proceed.

#### Tips

- If you do not see the Klient Preload action, ask your administrator to add it to the Publisher Layout.
- Run the preload once at the start of your workday for the best performance throughout the session.

### 1.2 Confirmation Dialog with Description Text

A dialog window that explains the preload process and what to expect before you confirm.

#### What it does

Displays an informational message describing the preload process, including how many tabs will be opened and the browser pop-up requirement. Prevents accidental preloading by requiring explicit confirmation.

#### Who it's for

All users launching the preload. Especially helpful for first-time users who need to understand the process.

#### Why use it

Sets clear expectations about what the preload does, so users are not surprised when 24 browser tabs open simultaneously.

#### How to Use It

1. After clicking **Klient Preload**, read the description text in the confirmation dialog.
2. Review the information about browser pop-up permissions if this is your first time.
3. Click **Confirm** to proceed or **Cancel** to abort.

### 1.3 Pop-up Browser Help Image

An inline help image within the confirmation dialog that shows users how to allow browser pop-ups.

#### What it does

Displays a visual guide showing the browser pop-up permission prompt. Helps users quickly identify and allow pop-ups for the Salesforce domain so tabs can open successfully.

#### Who it's for

Users who have not yet allowed pop-ups for Salesforce, particularly first-time users of the Preload feature.

#### Why use it

Reduces support requests by proactively guiding users through the most common blocker: the browser blocking pop-up windows.

#### How to Use It

1. Look at the help image in the confirmation dialog to see where your browser displays the pop-up blocked notification.
2. If your browser blocks the tabs, click the pop-up blocked icon in your browser address bar.
3. Select **Always allow pop-ups from this site** and try the preload again.

#### Tips

- Chrome, Firefox, and Edge each display the pop-up blocked notification differently. The help image provides guidance for the most common browsers.
- You only need to allow pop-ups once per browser; the setting persists across sessions.

### 1.4 Cancel / Confirm Buttons

Action buttons in the confirmation dialog that let users proceed with or abort the preload.

#### What it does

**Confirm** triggers the opening of all 24 Klient PSA tabs via `window.open()`. **Cancel** closes the dialog without taking any action.

#### Who it's for

All users interacting with the preload dialog.

#### Why use it

Provides a safe way to abort if the user opened the dialog accidentally, and a clear call to action when ready to proceed.

#### How to Use It

1. Click **Confirm** to begin the preload process. All 24 tabs will start opening.
2. Click **Cancel** if you do not wish to preload at this time.

## 2. Tab Preloading Behavior

### 2.1 Bulk Tab Opening (24 Tabs via window.open())

The core mechanism that opens all 24 Klient PSA interfaces simultaneously in separate browser tabs.

#### What it does

Executes `window.open()` calls for each of the 24 Klient PSA URLs. Each call opens a new browser tab that loads and caches the corresponding interface, including all required JavaScript, CSS, and metadata.

#### Who it's for

All Klient PSA users who want to pre-cache the application interfaces for faster navigation.

#### Why use it

Loading all interfaces at once means the browser caches static resources (scripts, styles, component definitions) so that subsequent visits to those pages are significantly faster.

#### How to Use It

1. Click **Confirm** in the preload dialog.
2. Wait for all 24 tabs to finish loading (this may take 30 to 60 seconds depending on your connection).
3. Once loaded, you may close the tabs. The cached resources remain in the browser session.

#### Tips

- Ensure your browser allows pop-ups for your Salesforce domain before confirming.
- If fewer than 24 tabs open, your browser may still be blocking some pop-ups. Check the address bar for a blocked pop-up indicator.

### 2.2 Dynamic URL Generation Using Sample Record IDs

The preload uses actual record IDs from your org to generate realistic URLs for record-based pages.

#### What it does

Queries your Salesforce org for sample records (e.g., a recent `Krow__Project__c`, a recent `Krow__Task__c`) and constructs URLs using those record IDs. This ensures that record detail pages and related components are fully rendered and cached.

#### Who it's for

All users. The process is automatic and requires no user input beyond clicking Confirm.

#### Why use it

Using real record IDs ensures the browser caches the actual Lightning components, layouts, and metadata that will be used during normal work, rather than generic placeholders.

#### How to Use It

1. No action required. The system automatically selects appropriate sample records from your org.
2. The URLs are generated behind the scenes when you click **Confirm**.

#### Tips

- The feature requires at least one existing `Krow__Project__c` and `Krow__Task__c` record in your org to generate URLs for record-based pages.
- If your org has no data, some tabs may show a generic page, but the core interface caching still occurs.

### 2.3 Browser Pop-up Permission Requirement

Browsers block pop-ups by default, and users must explicitly allow them for the Salesforce domain.

#### What it does

The preload relies on `window.open()` to open each tab. Modern browsers treat these as pop-ups and block them unless the user has granted permission for the originating domain.

#### Who it's for

All users, especially those running the preload for the first time on a given browser or device.

#### Why use it

Understanding this requirement prevents confusion when tabs fail to open and reduces support tickets related to the preload feature.

#### How to Use It

1. When you click **Confirm** and no tabs appear, look for a pop-up blocked icon in your browser address bar.
2. Click the icon and select **Always allow pop-ups and redirects from [your Salesforce domain]**.
3. Close the dialog and run the preload again.

#### Tips

- In Chrome, the pop-up blocked icon appears at the right end of the address bar.
- In Firefox, a yellow bar may appear at the top of the page with an option to allow pop-ups.
- The permission only needs to be granted once per browser.

### 2.4 Session Caching Effect (Tabs Can Be Closed After Loading)

Once tabs finish loading, the browser session retains the cached resources even after the tabs are closed.

#### What it does

After each tab fully loads, the browser stores the JavaScript bundles, CSS files, Lightning component definitions, and metadata in its session cache. Closing the tabs does not remove these cached resources, so navigating to those pages later in the same session is significantly faster.

#### Who it's for

All users who have completed the preload process.

#### Why use it

Users can close all 24 preloaded tabs immediately after they finish loading, freeing up browser resources while retaining the performance benefit for the rest of the session.

#### How to Use It

1. Wait for all 24 tabs to finish loading (watch for the browser tab spinner to stop).
2. Close all the preloaded tabs. You can use Ctrl+W repeatedly or right-click a tab and select **Close other tabs**.
3. Continue working in Salesforce. Klient PSA pages will load faster for the remainder of your browser session.

#### Tips

- The caching effect lasts for the current browser session. If you close and reopen the browser entirely, you will need to run the preload again.
- Clearing your browser cache will also remove the preloaded data.

## 3. Preloaded Interfaces (24 Tabs)

### 3.1 Account List View

The standard Salesforce Account list view, preloaded to cache the list interface and related components.

#### What it does

Opens the Account object list view, caching the list view framework, column renderers, and filter components used across multiple Klient PSA modules.

#### Who it's for

All users who work with Accounts, Projects, or any record linked to an Account.

#### Why use it

The Account list view shares many underlying components with other Klient list views, so caching it improves performance across the application.

### 3.2 New Project Page + Task Templates Tab

The new `Krow__Project__c` record creation page with the Task Templates related tab preloaded.

#### What it does

Caches the project creation form, field layouts, validation rules, and the Task Templates tab interface. This ensures that creating new projects and selecting task templates is fast.

#### Who it's for

Project Managers and anyone who creates new projects in Klient PSA.

#### Why use it

Project creation is a common workflow entry point. Pre-caching this page reduces the wait time when starting new projects.

### 3.3 Recent Project Record

A recent `Krow__Project__c` record detail page.

#### What it does

Opens the detail page of a recently accessed project record, caching the record layout, related lists, and all Lightning components on the page.

#### Who it's for

Project Managers, team leads, and anyone who regularly views project details.

#### Why use it

Project detail pages contain many custom components. Pre-caching ensures they load instantly when accessed during normal work.

### 3.4 Project Resource Planner

The resource planner scoped to a specific project.

#### What it does

Preloads the project-level Resource Planner interface, caching the scheduling grid, resource assignment components, and capacity visualization elements.

#### Who it's for

Project Managers and Resource Managers who assign and schedule resources at the project level.

#### Why use it

The Resource Planner is a data-intensive interface. Pre-caching its components significantly reduces initial load time.

### 3.5 Global Resource Planner

The organization-wide Resource Planner showing all resources across all projects.

#### What it does

Caches the global Resource Planner view, including cross-project scheduling, availability heatmaps, and resource filtering controls.

#### Who it's for

Resource Managers and PMO leads who manage staffing across the entire organization.

#### Why use it

The global planner loads additional components beyond the project-level planner. Pre-caching both ensures seamless switching between views.

### 3.6 Resource Request Page

The interface for creating and managing resource requests.

#### What it does

Preloads the resource request form and list view, caching the request creation workflow and approval-related components.

#### Who it's for

Project Managers who request resources and Resource Managers who fulfill those requests.

#### Why use it

Ensures the resource request workflow is responsive when staffing needs arise during project planning.

### 3.7 Project Workspace (Gantt)

The Project Workspace with Gantt chart visualization for task scheduling and dependencies.

#### What it does

Caches the Gantt chart rendering engine, timeline controls, task dependency visualization, and drag-and-drop scheduling components.

#### Who it's for

Project Managers who use the Gantt view for project planning and tracking.

#### Why use it

The Gantt chart is one of the most component-heavy interfaces in Klient PSA. Pre-caching eliminates the significant initial load time.

### 3.8 Recent Task Record

A recent `Krow__Task__c` record detail page.

#### What it does

Opens a recently accessed task record, caching the task detail layout, time entry components, and related lists specific to tasks.

#### Who it's for

All team members who view or update task records.

#### Why use it

Task records are accessed frequently throughout the day. Caching the layout ensures instant rendering when switching between tasks.

### 3.9 My Timesheets

The personal timesheet interface for logging time against project tasks.

#### What it does

Preloads the My Timesheets view, caching the weekly time grid, task selectors, and submission workflow components.

#### Who it's for

All team members who log time in Klient PSA.

#### Why use it

Time entry is a daily activity. Pre-caching this interface ensures it is ready instantly when users need to log their hours.

### 3.10 Mass Timesheet Approval

The bulk approval interface for reviewing and approving submitted timesheets.

#### What it does

Caches the mass approval grid, filtering controls, and batch action components used to approve or reject multiple timesheets at once.

#### Who it's for

Project Managers, team leads, and approvers responsible for timesheet approval workflows.

#### Why use it

The mass approval page loads many records and custom components. Pre-caching ensures approvers can start reviewing timesheets without delay.

### 3.11 Proposals List + Recent Proposal

The `Krow__Proposal__c` list view and a recent proposal record.

#### What it does

Preloads both the proposal list view and a recent proposal detail page, caching proposal-specific layouts, line item grids, and PDF generation components.

#### Who it's for

Sales teams and Project Managers who create and manage project proposals.

#### Why use it

Proposals involve complex layouts with line items and pricing. Pre-caching avoids loading delays when preparing or reviewing proposals.

### 3.12 Import Proposal from Project

The interface for importing project data into a proposal.

#### What it does

Caches the proposal import wizard, including project selection, task mapping, and budget import components.

#### Who it's for

Sales and delivery teams who generate proposals based on existing project plans.

#### Why use it

The import process involves multiple steps and data transformations. Pre-caching reduces the wait time at each step of the wizard.

### 3.13 Mass Invoice Generation

The bulk invoice creation interface for generating invoices across multiple projects.

#### What it does

Preloads the mass invoice generation page, caching the project selection grid, billing rule components, and batch processing interface.

#### Who it's for

Finance teams and billing administrators who process invoices in bulk.

#### Why use it

Mass invoice generation is typically run on a schedule (e.g., end of month). Pre-caching ensures the interface is immediately available when billing deadlines approach.

### 3.14 Invoice List + Invoice PDF Preview

The `Krow__Invoice__c` list view and the invoice PDF preview functionality.

#### What it does

Caches the invoice list view, invoice detail layout, and the PDF rendering engine used to preview and generate invoice documents.

#### Who it's for

Finance teams, billing administrators, and project managers who review invoices.

#### Why use it

PDF preview involves heavy rendering. Pre-caching the components ensures invoices display quickly when reviewing or sending to clients.

### 3.15 Invoice Workspace

The dedicated invoice management workspace for detailed invoice operations.

#### What it does

Preloads the Invoice Workspace interface, caching line item editing grids, payment tracking components, and invoice status management tools.

#### Who it's for

Finance teams who manage the full invoice lifecycle from creation to payment.

#### Why use it

The Invoice Workspace combines multiple components into a single view. Pre-caching ensures a seamless experience when working through invoice details.

### 3.16 Project Resources List

The list view of `Krow__Project_Resource__c` records across all projects.

#### What it does

Caches the project resources list view, including resource allocation columns, utilization indicators, and filtering controls.

#### Who it's for

Resource Managers and Project Managers who monitor resource assignments.

#### Why use it

Provides quick access to resource allocation data without the initial page load delay.

### 3.17 Global Kanban Board

The organization-wide Kanban board for visualizing work items across all projects.

#### What it does

Preloads the Global Kanban interface, caching the board layout, card rendering components, drag-and-drop handlers, and status column configurations.

#### Who it's for

Team leads, Project Managers, and team members who use Kanban-style task management.

#### Why use it

The Kanban board renders many interactive cards simultaneously. Pre-caching ensures smooth board loading and interaction.

### 3.18 My Work (My Tasks)

The personal task dashboard showing all tasks assigned to the current user.

#### What it does

Caches the My Work interface, including task cards, priority indicators, due date sorting, and quick-action buttons for common task operations.

#### Who it's for

All team members who manage their assigned tasks through Klient PSA.

#### Why use it

My Work is often the first page users visit each day. Pre-caching it ensures an instant view of assignments when starting work.

### 3.19 Project Kanban + Side Task Panel

The project-scoped Kanban board with an expandable side panel for task details.

#### What it does

Preloads the project-level Kanban board and the side task panel component, caching the split-view layout, task detail form, and inline editing controls.

#### Who it's for

Project Managers and team members who use Kanban within a specific project context.

#### Why use it

The side panel adds additional components on top of the standard Kanban. Pre-caching both ensures seamless interaction when clicking tasks on the board.

### 3.20 Survey Configuration

The Survey Builder page (`/apex/Krow__SurveyBuilder`) where you configure Klient Surveys (`Krow__Survey__c`) and their questions (`Krow__Survey_Question__c`).

#### What it does

Caches the survey configuration page, including question editors, rating scale components, and survey distribution settings.

#### Who it's for

Project Managers and administrators who set up customer satisfaction surveys.

#### Why use it

Survey configuration is an infrequently accessed page that loads unique components. Pre-caching prevents a slow first load when survey setup is needed.

## 4. Configuration (Admin)

### 4.1 Publisher Layout Setup (Add Global Action)

Administrator configuration to add the Klient Preload global action to the Salesforce Publisher Layout.

#### What it does

Makes the Klient Preload action available to users by adding it to the global Publisher Layout. Without this configuration, users will not see the preload option in their Global Actions menu.

#### Who it's for

Salesforce Administrators responsible for configuring the Klient PSA environment.

#### Why use it

This is a required setup step. The preload feature cannot be accessed by end users until the global action is added to the Publisher Layout.

#### How to Use It

1. Navigate to **Setup** > **Global Actions** > **Publisher Layouts**.
2. Edit the active Publisher Layout assigned to your users.
3. Drag the **Klient Preload** action from the available actions palette into the layout.
4. Save the Publisher Layout.
5. Verify the action appears in the Global Actions menu for target users.

#### Tips

- If your organization uses multiple Publisher Layouts for different profiles, add the action to each layout where the preload should be available.
- The action may take a few minutes to appear for users after saving the layout.

### 4.2 Permission Requirements

The permissions users need to access and use the Preload Klient Tabs feature.

#### What it does

Defines the minimum permission set and object access required for the preload to function correctly. Users must have read access to the objects referenced in the 24 preloaded URLs.

#### Who it's for

Salesforce Administrators configuring user access and troubleshooting permission-related issues.

#### Why use it

Ensures users have the correct access level so all 24 tabs load successfully. Missing permissions may cause individual tabs to show access errors instead of caching the interface.

#### How to Use It

1. Ensure users have the **Klient PSA User** permission set assigned.
2. Verify read access to key objects: `Krow__Project__c`, `Krow__Task__c`, `Krow__Timesheet__c`, `Krow__Invoice__c`, `Krow__Proposal__c`, `Krow__Project_Resources__c`, and `Krow__Survey__c`.
3. If certain tabs show access errors after preloading, check the user's profile and permission sets for the corresponding objects.

#### Tips

- Users do not need write access for the preload to cache the interface. Read access is sufficient.
- Tabs for objects the user cannot access will still attempt to load but may display an insufficient privileges message. This does not affect caching for the other tabs.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Global Action Button | Launching the Preload | Access the preload from the Global Actions menu |
| 1.2 | Confirmation Dialog | Launching the Preload | Review preload details before confirming |
| 1.3 | Pop-up Help Image | Launching the Preload | Visual guide for allowing browser pop-ups |
| 1.4 | Cancel / Confirm Buttons | Launching the Preload | Proceed with or abort the preload |
| 2.1 | Bulk Tab Opening | Tab Preloading Behavior | Open all 24 tabs via window.open() |
| 2.2 | Dynamic URL Generation | Tab Preloading Behavior | Generate URLs using real record IDs |
| 2.3 | Browser Pop-up Requirement | Tab Preloading Behavior | Allow pop-ups for Salesforce domain |
| 2.4 | Session Caching Effect | Tab Preloading Behavior | Close tabs after loading; cache persists |
| 3.1 | Account List View | Preloaded Interfaces | Cache Account list components |
| 3.2 | New Project + Task Templates | Preloaded Interfaces | Cache project creation form |
| 3.3 | Recent Project Record | Preloaded Interfaces | Cache project detail layout |
| 3.4 | Project Resource Planner | Preloaded Interfaces | Cache project-level resource planner |
| 3.5 | Global Resource Planner | Preloaded Interfaces | Cache org-wide resource planner |
| 3.6 | Resource Request Page | Preloaded Interfaces | Cache resource request workflow |
| 3.7 | Project Workspace (Gantt) | Preloaded Interfaces | Cache Gantt chart components |
| 3.8 | Recent Task Record | Preloaded Interfaces | Cache task detail layout |
| 3.9 | My Timesheets | Preloaded Interfaces | Cache time entry interface |
| 3.10 | Mass Timesheet Approval | Preloaded Interfaces | Cache bulk approval grid |
| 3.11 | Proposals List + Recent Proposal | Preloaded Interfaces | Cache proposal list and detail |
| 3.12 | Import Proposal from Project | Preloaded Interfaces | Cache proposal import wizard |
| 3.13 | Mass Invoice Generation | Preloaded Interfaces | Cache bulk invoice creation |
| 3.14 | Invoice List + PDF Preview | Preloaded Interfaces | Cache invoice list and PDF renderer |
| 3.15 | Invoice Workspace | Preloaded Interfaces | Cache invoice management workspace |
| 3.16 | Project Resources List | Preloaded Interfaces | Cache resource allocation list |
| 3.17 | Global Kanban Board | Preloaded Interfaces | Cache org-wide Kanban interface |
| 3.18 | My Work (My Tasks) | Preloaded Interfaces | Cache personal task dashboard |
| 3.19 | Project Kanban + Side Panel | Preloaded Interfaces | Cache project Kanban with task panel |
| 3.20 | Survey Configuration | Preloaded Interfaces | Cache survey setup interface |
| 4.1 | Publisher Layout Setup | Configuration (Admin) | Add Global Action to Publisher Layout |
| 4.2 | Permission Requirements | Configuration (Admin) | Ensure user access for all 24 tabs |

**Total Features: 30**
