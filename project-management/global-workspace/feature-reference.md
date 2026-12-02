---
title: "Global Workspace - Feature Reference"
type: "Feature Reference"
feature: "Global Workspace"
category: "Project Management"
published: "2026-11-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LYHKA2"
keywords: "Global Workspace, feature reference, Klient PSA, project portfolio, Gantt chart, filters, presets, columns"
---

# Global Workspace - Feature Reference

> Comprehensive documentation for all Global Workspace capabilities in Klient PSA. Covers navigation, display modes, filtering, presets, column management, editing, and toggle options.

*Feature Reference · [Global Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LYHKA2)*

---

Feature Reference

# Global Workspace

Comprehensive documentation for all Global Workspace capabilities organized by category.

Overview & Navigation

[1.1 Global Workspace Tab](#feature-1-1) [1.2 Display Modes](#feature-1-2) [1.3 Drill-down Navigation](#feature-1-3) [1.4 Read-Only Portfolio View](#feature-1-4) [1.5 Expand/Collapse Projects](#feature-1-5) [1.6 Load More / Pagination](#feature-1-6)

Filtering & Presets

[2.1 Project Visibility](#feature-2-1) [2.2 Project Filters](#feature-2-2) [2.3 Task Filters](#feature-2-3) [2.4 Presets](#feature-2-4) [2.5 Cross-Workspace Filter Sharing](#feature-2-5)

Column Management & Grid

[3.1 Configurable Columns](#feature-3-1) [3.2 Right-Click Column Customization](#feature-3-2) [3.3 Column Ordering & Persistence](#feature-3-3) [3.4 Column Resize](#feature-3-4)

Editing

[4.1 Editable View](#feature-4-1)

Toggle Options

[5.1 Toggle Options](#feature-5-1)

Performance & Reliability

[6.1 Automatic Task Chunking for Large Projects](#feature-6-1)

---

## 1. Overview & Navigation

### 1.1 Global Workspace Tab

The centralized multi-project view accessible from the App Launcher that displays all projects in a single workspace.

#### What it does

Provides a unified portfolio-level view of all projects in your Salesforce org. Displays project rows with their associated task data in a combined grid-and-timeline layout.

#### Who it's for

Project managers, portfolio managers, resource managers, and team leads who need visibility across multiple projects simultaneously.

#### Why use it

Eliminates the need to open projects individually. Gives leadership and managers a single pane of glass for monitoring project health, timelines, and progress across the entire portfolio.

#### How to Use It

1. Open the **App Launcher** in Salesforce.
2. Search for and select **Global Workspace**.
3. The workspace loads showing your projects based on the active project visibility filter (defaults to My Projects).

#### Tips

- Bookmark the Global Workspace tab in your Salesforce navigation bar for quick access.
- "My Projects" visibility requires you to be the project owner OR have an active Krow__Project_Assignment__c record on the project.

![Screenshot of the global Workspace Gantt view with expanded project showing task rows](https://klient.com/wp-content/uploads/2026/08/global-workspace-gantt-expanded-project-tasks-scaled.png)

Global Workspace Gantt view with an expanded project row displaying task bars on the timeline.

### 1.2 Display Modes: Gantt, Grid, Timeline

Switch between three layout modes to focus on the data view most relevant to your current task.

#### What it does

Offers three display modes: **Gantt** (combined grid + timeline), **Grid** (tabular data without the timeline), and **Timeline** (visual timeline without the grid columns). Each mode rearranges the workspace layout accordingly.

#### Who it's for

All workspace users who want to tailor the view to their workflow — data-focused users prefer Grid, schedule-focused users prefer Timeline, and Gantt provides the full picture.

#### Why use it

Reduces visual clutter by showing only the information you need. Grid is ideal for data entry and reporting, Timeline for schedule reviews, and Gantt for comprehensive planning.

#### How to Use It

1. Open the Global Workspace.
2. Locate the **display mode** selector on the toolbar.
3. Click **Gantt**, **Grid**, or **Timeline** to switch views.
4. The workspace immediately re-renders in the selected mode.

#### Tips

- The selected display mode can be saved as part of a Preset for quick recall.
- Grid mode is best for bulk reviewing project field values across your portfolio.

### 1.3 Drill-down Navigation

Click the pencil icon on a project row to drill into that project's tasks. To return to the multi-project portfolio view, click Back to Workspace at the top of the page.

#### What it does

Clicking the pencil icon on a project row drills down into that project, showing only its tasks in the workspace. A back arrow appears in the toolbar to navigate back to the full multi-project view. The drill-down state is remembered until you explicitly navigate back.

#### Who it's for

Project managers and team members who need to quickly inspect a specific project's task details without leaving the Global Workspace context.

#### Why use it

Provides a seamless way to dive into project details and return to the portfolio view without losing your place or needing to open a separate tab.

#### How to Use It

1. In the multi-project view, click the **pencil icon** on a project row to drill down.
2. The workspace now shows only that project's tasks.
3. Click the **back arrow** in the toolbar to return to the multi-project portfolio view.

#### Tips

- The drill-down state persists — refreshing the page may keep you in single-project view. Always use the back arrow to return.
- Use drill-down for quick task reviews before returning to the portfolio view for cross-project analysis.

### 1.4 Read-Only Portfolio View

The Global Workspace displays project and task data in read-only mode by default, with a green pencil icon to jump to the editable Project Workspace.

#### What it does

Presents project and task data as a read-only portfolio view. Each project row includes a **green pencil icon** that opens the corresponding Project Workspace where full editing is available.

#### Who it's for

Portfolio managers and stakeholders who primarily review data, and project managers who need a quick link to the editable workspace for a specific project.

#### Why use it

Prevents accidental edits while browsing the portfolio. The green pencil provides a one-click path to the Project Workspace when editing is needed, maintaining a clear separation between viewing and editing contexts.

#### How to Use It

1. Browse projects and tasks in the Global Workspace (data is read-only by default).
2. To edit a specific project, click the **green pencil icon** on the project row.
3. The Project Workspace opens for that project, where you can make changes.

#### Tips

- Fields cannot be edited in the multi-project view. Editing happens once a project is open — see [4.1 Editable View](#feature-4-1).

### 1.5 Expand/Collapse Projects

Show or hide the task rows under each project to control the level of detail visible in the portfolio view.

#### What it does

Each project row has an expand/collapse arrow. Expanding a project reveals its child task rows beneath it. Collapsing hides the tasks, showing only the project summary row.

#### Who it's for

All users who want to control how much detail is visible — expand projects you are actively reviewing and collapse others to reduce noise.

#### Why use it

Keeps the workspace manageable when working with many projects. Focus on task-level detail only where needed while maintaining the high-level portfolio view for everything else.

#### How to Use It

1. Locate the **expand arrow** on a project row.
2. Click it to **expand** and reveal the project's tasks.
3. Click again to **collapse** and hide the tasks.

#### Tips

- When a task filter is applied, expanding a project shows only tasks matching the filter — but the project row itself remains visible even if no tasks match.
- Use expand/collapse in combination with the Timeline display mode for a clean schedule overview.

### 1.6 Load More / Pagination

The workspace loads a default number of projects initially, with a Load More button to fetch additional projects.

#### What it does

To maintain performance, the Global Workspace loads a limited number of projects on initial render. A **Load More** button at the bottom of the project list fetches the next batch of projects.

#### Who it's for

Users working in orgs with large project portfolios who need to access projects beyond the initial load.

#### Why use it

Balances performance with completeness — the workspace loads quickly with a manageable set of projects, and you can incrementally load more as needed.

#### How to Use It

1. Scroll to the bottom of the project list in the Global Workspace.
2. If more projects are available, a **Load More** button appears.
3. Click **Load More** to fetch the next batch of projects.
4. Repeat as needed until all desired projects are loaded.

#### Tips

- Use project filters to narrow results before loading more — this is more efficient than loading all projects and scanning manually.
- The default project limit helps maintain workspace performance, especially in orgs with hundreds of projects.

---

## 2. Filtering & Presets

### 2.1 Project Visibility

Control which set of projects is displayed: My Projects, All Projects, Archived, or Templates.

#### What it does

A top-level visibility selector determines the base set of projects shown in the workspace. Options include **My Projects** (projects you own or are assigned to), **All Projects**, **Archived** projects, and **Templates**.

#### Who it's for

All workspace users. Managers typically use All Projects for portfolio oversight; individual contributors use My Projects to focus on their assignments.

#### Why use it

Quickly scopes the workspace to the relevant project set without building complex filters. Essential for separating active work from archived projects and templates.

#### How to Use It

1. Open the Global Workspace.
2. Locate the **project visibility** selector (typically near the top of the filter area).
3. Select **My Projects**, **All Projects**, **Archived**, or **Templates**.
4. The workspace reloads to show only projects matching the selected visibility.

#### Tips

- "My Projects" includes projects where you are the owner OR where you have an active Krow__Project_Assignment__c record.
- Archived and Template views are useful for referencing past work or reviewing reusable project templates.

### 2.2 Project Filters (OOTB)

Out-of-the-box project filters to narrow visible projects by common criteria.

#### What it does

Provides built-in project filters including: **My Projects**, **Archived**, **Template**, **By Project**, **Status**, **Type**, **Account**, and **All**. These filters reduce the project list to a specific subset based on the selected criteria.

#### Who it's for

All users who need to quickly find or scope to specific projects based on standard project attributes like status, type, or associated account.

#### Why use it

Saves time by eliminating manual scanning. Instantly isolate projects by status (e.g., In Progress), type (e.g., Fixed Fee), or account for focused portfolio review.

#### How to Use It

1. Open the **project filter** panel in the Global Workspace.
2. Select a filter category (e.g., Status, Type, Account).
3. Choose the desired filter value(s).
4. The project list updates to show only matching projects.

#### Tips

- Refer to the dedicated filter articles for instructions on creating custom filters, deleting filters, and sharing filters with other users.
- The "By Project" filter lets you select specific projects by name for a focused view.

### 2.3 Task Filters (OOTB)

Out-of-the-box task filters to control which tasks are displayed within expanded projects.

#### What it does

Provides built-in task filters including: **All**, **Completed**, **Milestone**, **Active**, **Status**, **Sprints**, **My Tasks**, **My Work**, and **Owner**. These filters control which task rows appear when a project is expanded.

#### Who it's for

Project managers reviewing task status, team members checking their assignments, and anyone who needs to focus on a specific subset of tasks across projects.

#### Why use it

Reduces information overload by showing only relevant tasks. "My Tasks" quickly surfaces your assignments across all projects; "Milestone" highlights key deliverables; "Active" hides completed work.

#### How to Use It

1. Open the **task filter** panel in the Global Workspace.
2. Select a filter (e.g., My Tasks, Active, Milestone).
3. Expand project rows to see only tasks matching the filter.

#### Tips

- **Important:** Task filters do NOT hide projects that have no matching tasks. Projects always remain visible as rows — only their child task rows are filtered.
- Refer to the dedicated filter articles for instructions on creating custom task filters, deleting filters, and sharing filters.

### 2.4 Presets

Save and load named view configurations that bundle display mode, options, filters, columns, and timeline scale.

#### What it does

Presets capture the current workspace state — including display mode, toggle options, active filters, column configuration, and timeline scale — into a named configuration that can be loaded later. This allows instant switching between different workspace setups.

#### Who it's for

Power users and managers who regularly switch between different workspace views (e.g., a "Sprint Review" preset vs. a "Portfolio Overview" preset).

#### Why use it

Eliminates repetitive configuration. Instead of manually setting filters, columns, and display mode every time, load a preset with one click to restore your preferred view.

#### How to Use It

1. Configure the workspace to your desired state (display mode, filters, columns, etc.).
2. Click the **Presets** option on the toolbar.
3. Select **Save Preset** and provide a name.
4. To load a preset, open the Presets menu and select a saved preset.

#### Tips

- **Important:** Presets are NOT sticky across sessions. When you navigate away and return to the Global Workspace, it resets to the default view. You must manually re-load your preset.
- Refer to the full Presets articles for detailed documentation on managing and sharing presets.

### 2.5 Cross-Workspace Filter Sharing

Filters created in one workspace are available in both the Global Workspace and the Project Workspace.

#### What it does

Custom filters you create are shared across both the Global Workspace and the Project Workspace. A filter built in one context is automatically accessible in the other, ensuring consistency across views.

#### Who it's for

Users who work in both the Global Workspace (portfolio view) and the Project Workspace (single-project view) and want a consistent filtering experience.

#### Why use it

Avoid duplicating filter setup across workspaces. Build your filter once and use it everywhere, ensuring consistent criteria whether viewing one project or the entire portfolio.

#### How to Use It

1. Create a custom filter in either the Global Workspace or the Project Workspace.
2. Navigate to the other workspace.
3. Open the filter panel — the same custom filter is available for selection.

#### Tips

- This applies to both project filters and task filters.
- Shared filters are user-specific unless explicitly shared with other users via filter sharing settings.

---

## 3. Column Management & Grid

### 3.1 Configurable Columns via Fieldset

The columns displayed in the Global Workspace grid are driven by the Krow__GWorkspace_Project_Columns fieldset, supporting 100+ fields.

#### What it does

The grid columns in the Global Workspace are configured through the **Krow__GWorkspace_Project_Columns** fieldset on the Krow__Project__c object. Administrators can add or remove fields from this fieldset to control which columns are available in the workspace. Over 100 fields are supported.

#### Who it's for

Salesforce administrators who need to customize which project data fields appear as columns in the Global Workspace grid.

#### Why use it

Tailors the workspace to your organization's specific data needs. Show only the project fields that matter to your team, from standard fields like status and dates to custom fields unique to your implementation.

#### How to Use It

1. Navigate to **Setup** in Salesforce.
2. Go to **Object Manager > Krow__Project__c > Field Sets**.
3. Open the **Krow__GWorkspace_Project_Columns** fieldset.
4. Drag fields into or out of the fieldset to configure available columns.
5. Save the fieldset — changes are reflected in the Global Workspace for all users.

#### Tips

- Adding too many fields to the fieldset can impact workspace load performance. Include only fields that users actually need.
- Custom fields on Krow__Project__c can be added to the fieldset just like standard fields.

### 3.2 Right-Click Column Customization

Right-click on any column header to access options for adding, removing, or rearranging columns directly in the workspace.

#### What it does

Right-clicking a column header in the grid opens a context menu with options to show/hide columns, reorder them, and customize the grid layout — all without leaving the workspace or accessing Salesforce Setup.

#### Who it's for

All workspace users who want to personalize their column view on the fly without requiring admin access to the fieldset.

#### Why use it

Provides instant, user-level column customization. Each user can tailor which columns are visible and in what order without affecting other users or requiring admin intervention.

#### How to Use It

1. In the Global Workspace grid, **right-click** on any column header.
2. A context menu appears with column management options.
3. Select columns to show or hide, or rearrange their order.
4. Changes apply immediately to your view.

#### Tips

- Only columns included in the Krow__GWorkspace_Project_Columns fieldset are available for selection via right-click.
- Your column selections can be saved as part of a Preset.

### 3.3 Column Ordering & Persistence

Drag columns to reorder them, with the arrangement persisting during your session.

#### What it does

Columns in the grid can be reordered by dragging column headers to new positions. The column arrangement persists for the duration of your session and can be saved as part of a Preset for long-term recall.

#### Who it's for

Users who want to organize columns in a specific order that matches their workflow or reporting needs.

#### Why use it

Puts the most important data front and center. Arrange columns to match your review process so you can scan project data efficiently without horizontal scrolling.

#### How to Use It

1. Click and hold a **column header** in the grid.
2. **Drag** the column to the desired position.
3. Release to drop the column in its new location.
4. Optionally, save a **Preset** to preserve the column order for future sessions.

#### Tips

- Column order resets when you leave the workspace unless saved in a Preset.
- Combine column ordering with column visibility (right-click) for a fully customized grid layout.

### 3.4 Column Resize

Resize column widths by dragging the column border to accommodate longer field values.

#### What it does

Each column in the grid can be resized by dragging the right edge of the column header. This allows you to widen columns for fields with long values or narrow columns to fit more data on screen.

#### Who it's for

All workspace users who need to adjust column widths for better readability or to maximize visible data.

#### Why use it

Ensures all data is fully visible without truncation. Particularly useful for columns containing long text fields like project names or descriptions.

#### How to Use It

1. Hover over the **right edge** of a column header until the resize cursor appears.
2. Click and **drag** left or right to resize the column.
3. Release to set the new width.

#### Tips

- Double-clicking the column edge may auto-fit the column width to its content.
- Column widths persist during your session but reset when you navigate away unless saved in a Preset.

---

## 4. Editing

### 4.1 Editable View

Open one project from the portfolio to edit its fields and tasks inline in the grid.

#### What it does

The multi-project view is read-only for everyone. Clicking the green pencil on a project row opens that project in the Editable view, where users can change supported project and task fields directly in the grid cells without opening individual record pages.

#### Who it's for

Project managers who spot something in the portfolio and want to fix it straight away — such as adjusting a status, a date or an assignment.

#### Why use it

Goes from reviewing the portfolio to editing a project in one click, and back again with the back arrow.

#### How to Use It

1. Open the Global Workspace.
2. Click the **green pencil icon** on the project row you want to edit.
3. Click on editable grid cells to modify values directly.
4. Changes are saved as you edit.
5. Click the back arrow to return to the multi-project view.

#### Tips

- Not all fields are editable — editability depends on field-level security and the field set configuration.
- Users switched to Read-Only Mode by an admin (Enable Read Only Mode Gantt setting) cannot edit in this view either.

---

## 5. Toggle Options

### 5.1 Toggle Options

Toolbar toggles that control the visibility of specific visual elements on the workspace timeline and grid.

#### What it does

The toolbar provides toggle switches for the following visual options: **Timeline Status** (color-code timeline bars by status), **Milestone View** (highlight milestones on the timeline), **Tasks View** (show/hide task bars), **Parent View** (show/hide parent task groupings), **Task Indicators** (show/hide indicator icons on task bars), and **Hide Dependencies** (show/hide dependency lines between tasks).

#### Who it's for

All workspace users who want to customize the visual density and focus of the timeline and grid display.

#### Why use it

Fine-tunes what information is visually emphasized. Turn on Timeline Status for health-check reviews, enable Milestone View for executive presentations, or hide dependencies to reduce visual clutter during task-focused work.

#### How to Use It

1. Open the Global Workspace.
2. Locate the **toggle options** on the toolbar.
3. Click individual toggles to enable or disable them:

  - **Timeline Status** — Color-codes task bars based on their status.
  - **Milestone View** — Highlights milestone tasks on the timeline.
  - **Tasks View** — Shows or hides task bars on the timeline.
  - **Parent View** — Shows or hides parent task grouping bars.
  - **Task Indicators** — Shows or hides indicator icons on task bars.
  - **Hide Dependencies** — Shows or hides dependency lines between tasks.

4. The workspace updates immediately to reflect the toggle state.

#### Tips

- Toggle states can be saved as part of a Preset for consistent view settings.
- For a clean presentation view, consider disabling Task Indicators and Hide Dependencies while enabling Timeline Status and Milestone View.

---

## 6. Performance & Reliability

### 6.1 Automatic Task Chunking for Large Projects

Large projects load their tasks in automatically sized batches instead of all at once, adapting on the fly if a batch is too large to process.

#### What it does

Workspace automatically splits task loading into batches sized to the project. If a batch still hits a size limit while loading, Workspace retries with a smaller batch and continues from where it left off, rather than failing the whole load.

#### Who it's for

Anyone opening a project with a large number of tasks and/or many visible columns, where loading everything at once would otherwise be slow or fail.

#### Why use it

Removes the need to pre-filter a large project just to get it to open. Loading adapts automatically to the project's size, so most large projects now load successfully without any manual workaround.

#### How to Use It

1. Open any project as usual in the Global Workspace or Project Workspace.
2. Workspace determines the loading strategy automatically — no setup or configuration is required.

#### Tips

- If a project is still too large to load, you'll see: **"This project is too large to load. Contact your administrator for help."** Reducing the number of visible columns or narrowing your task filter before opening the project can help.

---

## Quick Reference Index

| # | Sub-Feature | Category | Description |
| --- | --- | --- | --- |
| 1.1 | [Global Workspace Tab](#feature-1-1) | Overview & Navigation | Centralized multi-project portfolio view from the App Launcher |
| 1.2 | [Display Modes](#feature-1-2) | Overview & Navigation | Gantt, Grid, and Timeline layout options |
| 1.3 | [Drill-down Navigation](#feature-1-3) | Overview & Navigation | Click a project's pencil icon, back arrow to return to portfolio view |
| 1.4 | [Read-Only Portfolio View](#feature-1-4) | Overview & Navigation | Default read-only mode with green pencil link to Project Workspace |
| 1.5 | [Expand/Collapse Projects](#feature-1-5) | Overview & Navigation | Show or hide task rows under each project |
| 1.6 | [Load More / Pagination](#feature-1-6) | Overview & Navigation | Default project limit with Load More button for additional projects |
| 2.1 | [Project Visibility](#feature-2-1) | Filtering & Presets | My Projects, All Projects, Archived, Templates visibility toggle |
| 2.2 | [Project Filters](#feature-2-2) | Filtering & Presets | OOTB filters: My Projects, Archived, Template, By Project, Status, Type, Account, All |
| 2.3 | [Task Filters](#feature-2-3) | Filtering & Presets | OOTB filters: All, Completed, Milestone, Active, Status, Sprints, My Tasks, My Work, Owner |
| 2.4 | [Presets](#feature-2-4) | Filtering & Presets | Save/load named view configurations for display, filters, and columns |
| 2.5 | [Cross-Workspace Filter Sharing](#feature-2-5) | Filtering & Presets | Filters available in both Global and Project Workspace |
| 3.1 | [Configurable Columns](#feature-3-1) | Column Management & Grid | Driven by Krow__GWorkspace_Project_Columns fieldset (100+ fields) |
| 3.2 | [Right-Click Column Customization](#feature-3-2) | Column Management & Grid | Context menu for column show/hide and reordering |
| 3.3 | [Column Ordering & Persistence](#feature-3-3) | Column Management & Grid | Drag-to-reorder with session persistence and Preset saving |
| 3.4 | [Column Resize](#feature-3-4) | Column Management & Grid | Drag column edges to adjust width |
| 4.1 | [Editable View](#feature-4-1) | Editing | Open a project with the green pencil to edit its data inline |
| 5.1 | [Toggle Options](#feature-5-1) | Toggle Options | Timeline Status, Milestone View, Tasks View, Parent View, Task Indicators, Hide Dependencies |
| 6.1 | [Automatic Task Chunking for Large Projects](#feature-6-1) | Performance & Reliability | Large projects load in automatically sized batches, with retry on size-limit failures |

**Total Features: 18**
