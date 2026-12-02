---
title: "Klient Insights - Feature Reference"
type: "Feature Reference"
feature: "Klient Insights"
category: "Reports & Analytics"
published: "2026-10-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caTt0AI"
keywords: "Salesforce dashboards, PSA dashboards, Klient PSA reporting, project portfolio dashboard, resource utilization dashboard, professional services analytics, Salesforce SOQL dashboard builder"
---

# Klient Insights - Feature Reference

> Complete reference for Klient Insights: 19 PSA dashboard templates, filters, drill-down, visual and SOQL builder, player, sharing, record pages, limits and permissions.

*Feature Reference · [Klient Insights](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caTt0AI)*

---

Feature Reference

# Klient Insights

Klient Insights is the Salesforce dashboard builder and viewer in Klient PSA for project managers, resource managers, finance, HR and leadership teams that need live PSA dashboards on their Salesforce data. This reference covers every capability, organized by category: the 19 Klient templates, filters, the drill-down pane, the visual and SOQL dashboard builder, the player, sharing, record pages, limits and administration.

Find your dashboards

[1.1 Klient Insights Home](#feature-1-1) [1.2 Klient Templates Gallery](#feature-1-2) [1.3 Favorites and Recommended](#feature-1-3) [1.4 Search and Show More](#feature-1-4) [1.5 Templates and Your Dashboards](#feature-1-5)

Read a dashboard

[2.1 The Dashboard Toolbar](#feature-2-1) [2.2 Dashboard Filters](#feature-2-2) [2.3 Component Types](#feature-2-3) [2.4 The Drill-Down Pane](#feature-2-4) [2.5 Links That Open a Dashboard](#feature-2-5)

Build and edit

[3.1 New Dashboard Wizard](#feature-3-1) [3.2 Edit Mode](#feature-3-2) [3.3 Data Tab](#feature-3-3) [3.4 Visualize Tab](#feature-3-4) [3.5 Format Tab](#feature-3-5) [3.6 Autosave and Dashboard Size](#feature-3-6)

Present and share

[4.1 The Player (TV Mode)](#feature-4-1) [4.2 Share with People](#feature-4-2) [4.3 Copy Image and Download PNG](#feature-4-3)

Klient Insights on record pages

[5.1 A Dashboard on Any Record Page](#feature-5-1) [5.2 A Saved Dashboard’s Own Page](#feature-5-2)

Data, security and limits

[6.1 Runs as the Viewer](#feature-6-1) [6.2 Large Data and Limits](#feature-6-2) [6.3 Multi-Currency](#feature-6-3) [6.4 Error Messages](#feature-6-4)

Administration

[7.1 Permission Sets](#feature-7-1) [7.2 Record Pages in App Builder](#feature-7-2)

---

## 1. Find Your Dashboards

### 1.1 Klient Insights Home

The **Klient Insights** tab is where you find, open, create and present dashboards.

#### What it does

Lists your dashboards and the Klient templates in one place, with search, favorites and a player for meetings.

#### Who it’s for

Everyone with a Klient PSA - Dashboards permission set: project managers, resource managers, finance, HR, team leads and leadership.

#### Why use it

Live Salesforce dashboards on your Klient PSA data, ready to read, without building reports first or exporting to spreadsheets.

![Klient Insights home page on the My dashboards tab, with three Favorites cards and the start of the My dashboards list](https://klient.com/wp-content/uploads/2026/10/klient-insights-home-my-dashboards-favorites-recommended-scaled.png)

#### How to Use It

1. Open the **Klient Insights** tab. It is in the **Klient PSA** and **Klient Tab** apps, or search for it in the App Launcher.
2. The page opens on the **My dashboards** tab. Switch to **Templates** to see the 19 Klient templates.
3. Click **Open** on a card to read that dashboard.

#### What’s on the Page

- **Dashboards** heading with the line “Start from a Klient template or build your own with SOQL. Select several and press Play to present them.”
- **Search dashboards** box (see 1.4).
- **Play** button. It stays disabled until you pick cards, then reads **Play N dashboards**. **Clear selection** appears once a card is picked (see 4.1).
- **New dashboard** button, shown only to users who can create dashboards (see 3.1).
- A sun or moon button that switches between light and dark mode. It starts from your Salesforce theme, and your choice is remembered in this browser.
- Two tabs, each with a count: **My dashboards** (the real total of dashboards you can see) and **Templates** (19).

#### Card Anatomy

- **Eyebrow**: A template’s audience (for example “Project managers”), “From {Template name}” for a copy of a template, “Wizard · {Role}” for a wizard dashboard, or “Built from scratch”.
- **Name and description**: The dashboard name and its description.
- **Layout thumbnail**: A miniature of the layout. Hover over or focus the card’s picture (its top part) for about 300 ms to see the full layout with component titles. The preview doesn’t appear on touch screens.
- **Meta line**: “{n} components” and “Edited {just now / 5 min ago / 2 days ago / a date}”.
- **Shared line**: “Shared by {Owner}” or “Shared by {Owner} · view only” on dashboards someone shared with you.
- **Play chip**: Adds the card to the player. A picked card shows its position number (1, 2, …).
- **Star**: Adds the card to Favorites, or removes it.
- **Open**: Opens the dashboard, ready to read.
- **Delete**: Shown only on saved dashboards you own (or on any dashboard for Dashboards Admin users). Click it, then **Click again to delete** within 4 seconds. Templates can’t be deleted.

#### Tips

- A saved dashboard opens on its own Klient Dashboard record page, in a console subtab when you work in a console app. Templates open on the Klient Insights tab.
- With a dashboard open, click the dimmed **Klient Insights** name at the top left to go back to Dashboards.

### 1.2 Klient Templates Gallery

The **Templates** tab lists 19 ready-made Klient templates in six sections, with jump chips at the top.

#### What it does

Gives every role a dashboard built on verified queries of Klient PSA data, with filters already set up.

#### Who it’s for

Delivery, resourcing, finance, leadership, customer success, HR and PSA administrators.

#### Why use it

Open a professional services analytics dashboard in one click: project portfolio, resource utilization, budget, billing and HR.

![Templates tab listing the 19 Klient templates in sections such as Delivery & projects and Finance, with jump chips at the top](https://klient.com/wp-content/uploads/2026/10/klient-insights-templates-gallery-sections-scaled.png) ![Searching the Templates tab narrows the gallery, and a section chip jumps to the Finance templates](https://klient.com/wp-content/uploads/2026/10/klient-insights-template-search-and-sections.webp)

#### How to Use It

1. On the Klient Insights home, click the **Templates** tab.
2. Click a jump chip (**Delivery**, **Resources**, **Finance**, **Leadership**, **People**, **Admin**) to scroll to its section. Each chip shows the section’s count.
3. Click **Open** on a template to read it with your own data.

#### The 19 Klient Templates

| Template | For | Section | What it shows |
| --- | --- | --- | --- |
| **Project Budget & Burn** | Project managers | Delivery & projects | Budgeted cost against the cost of time logged, expenses and margin, weekly cost by role, tasks over estimate, scheduled against logged by person at bill rate, and the hours burndown. Filters: Practice, Project (one, several or all), Period (Last 8 full weeks). |
| **Delivery & Attention** | Delivery leads | Delivery & projects | Overdue and blocked work by project and by owner, what’s due and done this week, and every project’s next milestones. Filters: Practice, Project. |
| **Portfolio Health** | Practice leads | Delivery & projects | Active projects by health and status, what’s at risk or ending soon, margins, budgeted cost against cost logged, and estimates against hours logged. Filter: Practice. |
| **My Work** | Everyone | Delivery & projects | Your hours this week, open and overdue tasks, what you’re booked on next, hours by project, milestones and time off. No filters. |
| **Account & Project Scorecard** | Account and practice leads | Delivery & projects | A sortable scorecard of accounts first, then the chosen accounts side by side with a verdict, signals and 12-month trends, and active projects. Filters: Accounts, Practice. |
| **Onboarding & Time to Value** | SaaS onboarding teams | Delivery & projects | Live onboardings with progress against time gone, go-lives ahead, slipped milestones, customers waiting to start, and time to go-live. Filter: Practice. |
| **Resource Utilization** | Resource managers | Resources & time | Logged hours against capacity, who is under-used or over 40 hours, bookings for the next 8 weeks, unfilled demand and time off. Filters: Practice, Logged in (Last 7 days). |
| **Capacity & Demand** | Resource and delivery managers | Resources & time | Weekly capacity against booked, soft-booked and unfilled demand for the next 12 weeks, load by role and person, who rolls off soon, and whether the pipeline can be staffed. Filters: Team, Role. |
| **Timesheet Compliance** | Timesheet admins | Resources & time | Hours logged this week, who logged a short week or nothing at all, what isn’t approved yet, and billable hours by week. Filters: Practice, Week (Last week). |
| **My Team** | Team leads | Resources & time | Your team’s hours against their standard weeks, timesheets waiting for you, who logged nothing, bookings for the next 8 weeks, overdue work and time off, for the teams you lead. Filters: Week (Last week), Team. |
| **Revenue & Billing** | Finance | Finance | Issued invoices (before tax) by month and status against the period before, what’s in draft or unpaid, and billable time and expenses not invoiced yet. Filters: Practice, Invoices from (This year). |
| **Profitability** | Finance and owners | Finance | The value of billable time against the cost of every hour by month, billing type, practice, project and role, non-billable time, realization, and sold against delivered rate. Filters: Period (This year), Practice. |
| **Expenses** | Finance and HR | Finance | Approved spend against the period before and by month, type, project, account, practice and department, per employee, reports waiting for approval, reimbursable, billable, not invoiced and mileage. Filters: Practice, Spent in (This year). |
| **Leadership Overview** | Owners and leadership | Leadership & customers | Pipeline, what’s invoiced, unbilled and overdue, revenue booked ahead, utilization and productive hours by team, each against the period before. Filters: Period (This year), Team. |
| **Customer Feedback** | Delivery leads and account managers | Leadership & customers | NPS and CSAT from your Klient surveys against the period before, response rate, scores by month, results by survey, account and project, low scores to follow up and the latest comments. Filters: Survey, Sent (This year), Account, Project. |
| **Vacation & Time Off** | HR and people teams | People & HR | Who is off today, this week and in the next 30 days, requests waiting for approval, absence days by month, type, team, practice and location, and company holidays ahead. Filters: Practice, Team, Location, Absences in (This year). |
| **HR / People** | HR and people teams | People & HR | Headcount by practice, team, location, region and role against a year ago, years of service, work anniversaries in the next 90 days, starters and leavers by month, and the skills mix. Filters: Practice, Team, Location. |
| **Employee view** | HR and people managers | People & HR | One person at a time: role, team, start date, years of service and next anniversary, logged hours against their standard week, bookings ahead, utilization, time off and expenses. Filters: Employee (must be chosen), Period (This year). |
| **Data Health** | PSA admins and operations | Admin | What makes the other dashboards wrong and where to fix it: projects without a budget, stale plans, time never invoiced, hours at no rate, projects past their end, assignments with no bill rate, people without a standard week. Filter: Practice. |

#### How the Templates Count

- **Project budget** is the project’s budgeted cost, burned at cost rate (the cost of time logged), not at bill rate.
- **Issued invoices** are those in Sent, Posted or Paid status. Draft and Error invoices count as drafts. Invoiced amounts are before tax.
- **Unbilled time** counts only billable time on projects billed on time (Time & Expense or a blank billing type).
- **Time off** never counts as hours logged.
- “Next N weeks, incl. this one” means this week plus the weeks after it. “Last 8 full weeks” means 8 whole weeks.
- Weeks follow the **Week Start Day** in Klient Configuration, and fiscal ranges follow your org’s fiscal year.

#### Data Some Templates Need

- **Customer Feedback** reads Klient Surveys data: surveys, responses and NPS or CSAT questions.
- **Vacation & Time Off**, **HR / People** and **Employee view** read time off, holidays, locations and Project Resource skills.
- **Expenses** reads expense reports and expense lines.
- The **Billable utilization by month** heatmap on Resource Utilization reads Resource Utilization snapshots.
- Realization and sold-against-delivered rate on Profitability need Expected Revenue on projects and invoice lines linked to time.

#### Tips

- Searching filters the sections too. A section with no match is left out.
- A template opens read-only. See 1.5 to make one your own.

### 1.3 Favorites and Recommended

The **My dashboards** tab shows three sections from top to bottom: **Favorites**, **My dashboards** and **Recommended**.

#### What it does

Keeps your starred dashboards at the top and suggests Klient templates that fit your role.

#### Who it’s for

Every Klient Insights user, including users who can only view.

#### Why use it

Your daily dashboards are one click away, and new users land on dashboards that match their job.

#### How to Use It

1. Click the star on any template or dashboard card to add it to **Favorites**. Click it again to remove it.
2. Read the **My dashboards** section for your own dashboards and the ones shared with you.
3. Scroll to **Recommended** for templates picked for your role.

#### How Each Section Works

- **Favorites** lists starred templates and dashboards in the order you starred them, up to 100. Favorites follow you to every browser and device.
- **My dashboards** lists your dashboards and the ones shared with you, minus the starred ones. Its note reads: “Your dashboards and the ones shared with you. Sharing a dashboard shares its layout and queries, never data: each person sees only the records they can already open.”
- **Recommended** lists up to 6 templates. It leaves out your favorites and any template you, or someone sharing with you, already has a copy of.

  - Your role comes from the Project Role of the active Project Resource linked to you. For example, a project manager gets Project Budget & Burn and Delivery & Attention, and an HR role gets the People & HR templates.
  - A team lead (the Team Lead of any team) gets **My Team**.
  - A Klient admin gets **Data Health** and **Timesheet Compliance**.
  - When fewer than 3 fit, the list is topped up with Leadership Overview, Project Budget & Burn and Resource Utilization. **My Work** is always last.

- An empty section is left out, so a new user lands on Recommended. Its sub-label then reads “No dashboards of your own yet: open one of these, then Save as copy to make it yours”.

### 1.4 Search and Show More

Search finds any dashboard you can see by name, description or owner, and the list loads 24 cards at a time.

#### What it does

Searches every dashboard you have access to, not only the cards already loaded.

#### Who it’s for

Teams with many saved and shared dashboards.

#### Why use it

Find a colleague’s dashboard by their name, with no limit on how many dashboards an org keeps.

#### How to Use It

1. Type at least 2 characters in **Search dashboards**. Results appear after a short pause.
2. Read the match count under My dashboards (“{n} matches”).
3. Scroll down and click **Show more** to load the next 24. The note says how many are shown, for example “24 of 145 shown”.
4. If nothing matches, click **Clear search**.

#### Tips

- Saved dashboards match on name, description or the owner’s name. Templates match on name and description.
- Dashboards are listed most recently changed first. The list refreshes when you come back to the home page after 20 seconds or more.

### 1.5 Templates and Your Dashboards

Klient templates are read-only. **Save as copy** or **Edit** makes a copy that is yours.

#### What it does

Turns a template into your own dashboard that you can change, share or delete.

#### Who it’s for

Users with the Klient PSA - Dashboards Creator or Admin permission set.

#### Why use it

Templates stay a reliable starting point for everyone, while each team tailors its own copy.

#### How to Use It

1. Open a template. Its header shows the **Klient template** badge.
2. Click **Save as copy** to save it to your dashboards as it is. The copy is named “{name} (copy)”, keeps the current filter values, and is private: “Only you can see it until you share it.”
3. Or click **Edit**. Klient Insights copies the template first and opens the copy in edit mode, with the message “Templates are read-only, so you’re editing a copy, saved to your dashboards.”

#### Tips

- A copy’s card shows “From {Template name}”. Recommended stops suggesting a template once you have a copy of it.
- On a dashboard shared with you to view, **Edit** shows “This dashboard is shared with you to view. Save a copy to change it.”
- Users with only the Dashboards Viewer permission set don’t see Save as copy, Edit or New dashboard.

## 2. Read a Dashboard

### 2.1 The Dashboard Toolbar

The header of an open dashboard holds its name, badges and the buttons for reading, sharing and editing it.

#### What it does

Refreshes data, copies a link, goes full screen, saves a copy, shares and switches to edit mode.

#### Who it’s for

Anyone reading a dashboard. Save as copy and Edit need permission to create dashboards.

#### Why use it

Everything you need to read, present and pass on a dashboard is in one row.

#### Toolbar Buttons

- **Refresh data** (icon): Reloads every component and filter list from Salesforce, skipping the 5-minute cache.
- **Copy link** (icon): Copies a link that opens this dashboard, with these filters, ready to read (see 2.5).
- **Full screen** (icon): Fills the screen with the dashboard. Press F to switch it on or off. While full screen is on, data refreshes every 5 minutes. View mode only.
- **Save as copy**: Saves a private copy to your dashboards (see 1.5). Shown when you can create dashboards.
- **Share**: Opens the menu with **Share with people…**, **Copy image** and **Download PNG** (see 4.2 and 4.3).
- **Edit**: Opens edit mode. On a template it edits a copy (shown when you can create dashboards). On a saved dashboard it is shown when you can edit it.
- **Dark mode (sun or moon)**: Switches between light and dark mode. Switching back to your Salesforce theme returns to following Salesforce.

#### Badges

- **Klient template**: a read-only template is open.
- **Shared by {Owner}** or **Shared by {Owner} · view only**: someone shared this dashboard with you.

#### Tips

- On narrow screens, components stack in reading order. On a phone, each component takes the full width.
- A dashboard whose saved definition can’t be read opens empty and read-only with “This dashboard can’t be read”. Nothing is saved over it.

### 2.2 Dashboard Filters

Filters are components on the dashboard. Changing one reloads only the components that use it.

#### What it does

Narrows the dashboard by records (lookup), by values (picklist) or by a date range.

#### Who it’s for

Anyone reading a dashboard, including view-only users and players.

#### Why use it

One dashboard serves every project, practice, team or period, and filters narrow each other.

![Project Budget & Burn template open read-only with Practice, Project and Period filters, budget KPIs and cost charts](https://klient.com/wp-content/uploads/2026/10/klient-insights-project-budget-burn-dashboard-scaled.png)

#### How to Use It

1. Click a lookup or picklist filter to open its list. Type in **Search** to narrow it.
2. Pick a value. A filter that allows several values has a **Done** button.
3. For a date range, click a chip (or pick from the dropdown on a narrow card).

#### Filter Types

- **Lookup (records)**: A searchable list of records, such as projects, practices, teams or accounts. When the list reaches 200 options it says “Showing the first 200. Type to search them all.”, and typing searches all records.
- **Picklist**: A list of fixed values.
- **Date range**: Chips while they fit, a dropdown on a narrow card.

#### All, Several Values and Dependent Lists

- **All** (for example “All practices”) leaves that condition out, so components show every record you can see.
- A filter without All and without a value shows **Waiting for a filter** on the components that need it, for example “Choose a project to see this.”
- Filters narrow each other. For example, the Project list follows the chosen Practice. When a narrower list no longer holds your value, the filter resets to All or to the first option.
- A component that doesn’t use a filter you changed shows a pill such as **All practices** or **Own dates**, with the tooltip “This component doesn’t use the {name} filter”.
- Changing a filter closes an open drill-down pane.

#### The 18 Standard Date Ranges

- **Days and weeks**: This week, Last week, Last 7 days, Last 4 weeks, Last 8 weeks, Last 90 days
- **Months**: This month, Last month, Last 3 full months, Last 12 full months
- **Quarters**: This quarter, Last quarter, This fiscal quarter, Last fiscal quarter
- **Years**: This year, Last year, This fiscal year, Last fiscal year

- Project Budget & Burn also offers **Last 4 full weeks** and **Last 8 full weeks**.
- Fiscal ranges are hidden when your org’s fiscal year starts in January.
- Weeks start on the **Week Start Day** set in Klient Configuration, even when your browser’s locale starts weeks on another day.

### 2.3 Component Types

A dashboard is a grid of components. Klient Insights offers 15 component types.

#### What it does

Shows data as KPIs, charts, tables, stat lines, comparisons, notes and filters.

#### Who it’s for

Readers learning what each card shows, and builders choosing how to show their data.

#### Why use it

The right visualization for each metric: budget burndown, utilization heatmaps, margin by project.

![Leadership Overview template showing KPI tiles with comparisons, bar, donut and line charts, and a pipeline table](https://klient.com/wp-content/uploads/2026/10/klient-insights-component-types-leadership-overview-scaled.png)

| Type | What it shows | Click for records |
| --- | --- | --- |
| **KPI** | One number, with up to two lines under it, an optional icon, a color rule and a change against the period before (for example “▲ 12% vs the month before”, or “New” when there was nothing before). | Yes (“View records ›”) |
| **Bar** | Values by category, stacked or side by side, vertical or horizontal. More than 40 categories roll into “Other”. | Yes |
| **Line** | Values over time, optionally as a running total. | Yes |
| **Area** | A line with the area under it filled. | Yes |
| **Combo** | Bars and lines on one chart, for example value and margin by month. | Yes |
| **Donut** | Shares of a total, up to 8 slices. Slices under 2% fold into a grey “Other”. | Yes (not “Other”) |
| **Gauge** | One value against a target (80 by default). | No |
| **Heatmap** | A grid of rows by category, such as booked hours per person per week. | Yes |
| **Burndown** | Hours remaining against an ideal line, with optional scheduled and forecast lines and a status (Ahead, Behind, On track, Done, No scope). | Yes |
| **Table** | Rows and columns, sortable by clicking a header, 200 rows shown at a time with “Show {n} more of {hidden}”. Can be a scorecard with bars in cells and trend columns. | Yes (a row) |
| **Details** | Label and value lines from one record, such as an employee’s role, team and start date. | Yes |
| **Stat line** | A strip of up to 2 big and 4 small stats, with an optional trend. | No |
| **Compare** | Up to 4 records side by side, each with a verdict (Thriving, Healthy, Coasting, Slipping, At risk), colored signal tiles and a ticker. | No |
| **Text** | A note for viewers. Use double asterisks for bold. | No |
| **Filter** | A dashboard filter control (see 2.2). | No |

A component can also show **Nothing to show**, **All clear** (nothing needs attention), **Waiting for a filter**, **Hidden** (see 6.1) or **This component couldn’t load** (see 6.4). A **Top N** or **First N** pill means more rows exist than it shows.

The current period’s bar is lighter with a dashed edge, and its tooltip says “· so far”.

### 2.4 The Drill-Down Pane

Click a bar, a slice, a point, a table row or a KPI card to see the records behind it.

#### What it does

Lists the records behind a number, with the same filters, and links to each record.

#### Who it’s for

Anyone who needs to act on a number: overdue tasks, unbilled time, low survey scores.

#### Why use it

Go from a number to the records you need to fix, without building a report.

![Drill-down pane opened from a bar on Delivery & Attention, listing the overdue tasks behind it with record links](https://klient.com/wp-content/uploads/2026/10/klient-insights-drill-down-records-behind-a-bar-scaled.png)

#### How to Use It

1. In view mode, click a data point, a table row, or a KPI card that shows **View records ›**.
2. Read the pane header: the component title, what you clicked (dates read as dates, a blank as “Not set”), and the count, for example “12 records” or “First 200 records”.
3. Click a record name in the first column to open it. It opens as a console subtab in console apps, otherwise on its record page. Ctrl+click, Cmd+click or a middle click opens a browser tab.
4. Press Esc or click **Close** to close the pane.

#### Details

- The pane shows the first 200 records.
- Column headers use each field’s own name, with the full path in the tooltip.
- **Copy the query** copies the query behind the pane.
- The pane opens on the right by default. A dashboard builder can set it to the left, top or bottom, against the edge of the dashboard or of the component.
- Drill-down isn’t available on Gauge, Stat line, Compare, Text and Filter components, on “Other”, on calculated categories, or on rows with a related list.
- Messages: “No records” (nothing matches this point with the current filters), “These records couldn’t load”, and “There are too many records behind this point. Narrow the filters.”

### 2.5 Links That Open a Dashboard Ready to Read

**Copy link** creates a link that opens the dashboard with your current filters. Links can also set the theme or start the player.

#### What it does

Opens a dashboard, ready to read, with chosen filters, theme or player settings.

#### Who it’s for

Anyone sending a dashboard by email or chat, and admins setting up meeting-room screens.

#### Why use it

Colleagues land on exactly the view you mean, filtered to the project or period you’re discussing.

#### How to Use It

1. Set the filters you want.
2. Click **Copy link**. The message reads “Link copied. It opens this dashboard, with these filters, for anyone it is shared with.”
3. Paste the link in an email, a chat or a calendar invite.

#### Link Parameters

- `c__dashboard`: A template key (for example `budget`) or a saved dashboard’s Id opens that dashboard. A comma-separated list opens the player with one slide per dashboard.
- `c__mode=play`: Starts the player, even for one dashboard.
- `c__auto=15`, `30` or `60`: Player auto-advance in seconds.
- `c__theme=dark` or `light`: Theme for this visit only.
- `c__` plus a filter key: Sets that filter, for example `c__period=THIS_YEAR` or `c__practiceId=all`. Several values take a comma list. Values only apply to filters the dashboard has.

#### Tips

- A saved dashboard’s link opens its record page. A template’s link and a player link open the Klient Insights tab.
- A link always opens the dashboard ready to read, never in edit mode.
- The person opening the link needs access to the dashboard. Otherwise they see “This link points to a dashboard that was deleted, or that is not shared with you.”

## 3. Build and Edit

### 3.1 New Dashboard Wizard

**New dashboard** builds a dashboard from your role, the topics you follow, a scope and a period, in four steps.

#### What it does

Creates a ready dashboard from rules matched to your role, which you can then change.

#### Who it’s for

Users with the Dashboards Creator or Admin permission set who want a start that isn’t a template.

#### Why use it

A personal PSA dashboard in under a minute, showing record counts before you commit.

![New dashboard wizard on step 2, What matters to you, with topic cards showing live record counts](https://klient.com/wp-content/uploads/2026/10/klient-insights-new-dashboard-wizard.png)

#### How to Use It

1. On the Klient Insights home, click **New dashboard**.
2. **Your role**: pick the role closest to yours. It chooses what the dashboard starts with.
3. **What matters to you**: tick the topics to follow. Each card counts the records you can see today.
4. **Scope**: choose which records it shows, and pick a period in **Start with this period**.
5. **Review**: enter a **Name** (up to 80 characters) and untick any component you don’t want.
6. Click **Create dashboard**. The dashboard opens with “{name} is ready, with {n} components. Press Edit to change anything.”

#### Roles

- **Owner or leader**: Pipeline, invoicing, bookings ahead and project health. Default: Everything I can see, This quarter.
- **Project manager**: Budgets, tasks and time on the projects you run. Default: One project at a time, Last 8 full weeks.
- **Resource manager**: Who is booked, who has room, and the demand to staff. Default: By practice, Last 8 full weeks.
- **Delivery lead**: What’s late, blocked or due across your projects. Default: By practice, Last 8 full weeks.
- **Practice lead**: The health, margins and revenue of a practice. Default: By practice, This quarter.
- **Finance**: Invoicing, what’s unbilled, and expenses. Default: Everything I can see, This quarter.
- **Team lead**: Your people’s hours, bookings and overdue work. Default: By practice, Last 8 full weeks.
- **Onboarding lead**: Customer onboardings: milestones, health and what’s late. Default: By practice, Last 8 full weeks.
- **Timesheet admin**: Who logged time, who didn’t, and approvals. Default: By practice, Last 8 full weeks.
- **Team member**: Your own hours, tasks and schedule. Default: Just my own work, Last 8 full weeks.

#### Topics, Scopes and Periods

- **Topics**: Time & timesheets, Scheduling & capacity, Budget & cost, Tasks & milestones, Invoicing & revenue, Expenses, Pipeline, Project health. Pipeline and Project health need the By practice or Everything I can see scope. Budget & cost and Invoicing & revenue aren’t offered for Just my own work.
- **Scopes**: One project at a time (a project picker), By practice (a practice picker, starting with all practices), Projects I own, Just my own work (uses your Project Resource), Everything I can see (no picker).
- **Periods**: Last 4 full weeks, Last 8 full weeks, This quarter, This year.

#### Tips

- Click **Start from a blank dashboard instead** to create an “Untitled dashboard” in edit mode.
- A wizard dashboard is private until you share it. Its card shows “Wizard · {Role}”.

### 3.2 Edit Mode

In edit mode you add components from the palette, then move, resize, duplicate and delete them on a 12-column grid.

#### What it does

Lays out a dashboard by drag and drop or keyboard, with undo and redo.

#### Who it’s for

Dashboard owners and Editors with permission to create dashboards.

#### Why use it

Build a dashboard from verified Klient components or your own, without code.

![Dashboard in edit mode with the Components palette, a selected bar chart and the Data tab showing its query steps, the later ones folded to one-line summaries](https://klient.com/wp-content/uploads/2026/10/klient-insights-edit-mode-palette-inspector-scaled.png)

#### How to Use It

1. Open a dashboard and click **Edit**. The name becomes editable, and the palette opens on the left.
2. On the **Components** tab, drag a type onto the canvas, or select it and press Enter to add it in the first free spot.
3. On the **Templates** tab, drag any template component in, or click **Insert all** to add a whole template below your layout. Filters the components need are added for you, with a filter control just above them.
4. Click a component to open its settings: **Data**, **Visualize** and **Format** (a Filter component has **Filter** and **Format**; a Text component has **Content**).
5. Drag a component by its header to move it. Drag its right edge, bottom edge or corner to resize it. Edges snap to nearby components; hold Alt to turn snapping off.
6. Click **Done** to return to view mode.

#### Keyboard Shortcuts (Selected Component)

- Enter: Open its settings
- Arrow keys: Move it
- Shift + arrow keys: Resize it
- Ctrl/⌘ + D: Duplicate it
- Delete or Backspace: Remove it
- Esc: Deselect it, or close its settings
- Ctrl/⌘ + Z: Undo (up to 50 steps)
- Ctrl/⌘ + Shift + Z, or Ctrl + Y: Redo

#### Tips

- The **Burndown** and **Compare** types add ready starters: a Burndown with a Project filter, and “Accounts side by side” with Accounts and Practice filters.
- Deleting the last control of a filter removes that filter too: “Components that used it now show everything. Press Ctrl+Z to undo.”
- A new Filter component starts as a “Period” date range set to This quarter.

### 3.3 Data Tab

The **Data** tab sets what a component queries, in the visual builder or in SOQL mode.

#### What it does

Picks an object, columns, summaries, filters, related lists and sort, and runs the query to preview results.

#### Who it’s for

Dashboard builders, from business users in the builder to Salesforce admins writing SOQL.

#### Why use it

A Salesforce SOQL dashboard builder that joins related records and reads big summaries without hitting limits.

![Component editor Data tab in the visual builder with Object and Columns open and Filters, Sort & limit and SOQL folded to one-line summaries](https://klient.com/wp-content/uploads/2026/10/klient-insights-data-tab-visual-builder-steps.png) ![In the component editor's Data tab, query steps open and fold, each folded step showing a one-line summary](https://klient.com/wp-content/uploads/2026/10/klient-insights-data-tab-query-steps.webp)

#### Datasets

- A component can read several datasets: up to 3 (a table 6, a stat line 8, a compare 12). Click **+ Add dataset**, and give each a **Legend label** and a **Style**.
- Chart styles: Solid, Dashed (forecast), Outline (planned), Reference line (one value). KPI styles: Value, Compare to (reference), Only for lines 2 and 3. Table styles: Add columns (matched on a key), Monthly values for a trend column. Burndown styles: Burn (hours by date), Scheduled (hours by date), Scope or dates (1 row).

#### Visual Builder Steps

Choose **Builder** in the **Builder | SOQL** switch. Each step folds to a one-line summary. Object and Columns start open, and a step that needs attention stays open.

| Step | What you set |
| --- | --- |
| **1 Object** | The object to read, grouped as Most used (Project, Task, Timesheet Split, Project Assignment, Project Assignment Schedule, Invoice, Expense Line, Project Resources, Time Off, Account), Klient objects, Other objects, and Setup and integrations. |
| **2 Columns** | Each column has a Field, a Summarize choice and a Column name (letters, digits and _ only). A field with ▸ opens the related record’s fields, up to five lookups up. |
| **3 Filters** | Field, operator (=, !=, >, >=, <, <=, IN, NOT IN, LIKE) and either a **Fixed value** or a **Dashboard filter**. With 2 or more filters, choose **All (AND)** or **Any (OR)**. |
| **4 Related lists** | One row per related record, like a left join. Up to 3 related lists, each with its columns and **Rows per record (at most 200)**. Related lists can’t be combined with summaries. |
| **5 Sort & limit** | **Sort by**, Ascending or Descending, and a row limit from 1 to 2,000. |
| **Generated SOQL** | The query the builder writes, with a **Copy** button. |

- **Summarize** choices: Show (or Group by), Sum, Average, Min, Max, Count, Count distinct, and for dates Month, Quarter, Year, Fiscal month, Fiscal quarter, Fiscal year, plus Day for date/time fields.
- **Dashboard filter** choices: every filter on the dashboard, plus **Current user** and **My project resource**.
- The builder checks the query as you go, for example “Two columns are named “{alias}”. Give each one its own name.” A blocking issue disables Run query.

#### SOQL Mode

Choose **SOQL** to write the query yourself. Switching copies the builder’s query into the text box. A query written in SOQL mode doesn’t switch back to the builder.

- SELECT only. Queries always run as the viewer, so ALL ROWS, SYSTEM_MODE, TYPEOF and FOR UPDATE are refused. A query can be up to 20,000 characters.
- Use `:filterKey` for a dashboard filter (for example `:period` or `:projectId`), or `:currentUserId` and `:currentResourceId` for the viewer and their Project Resource. On a record page, `:recordId` is the record.
- Give every summary column a name, for example `SUM(Krow__Hours__c) hrs`.
- For a filter that offers All, wrap its condition in `[[ ]]` so it is left out when All is picked, for example `WHERE Krow__Date__c = :period [[AND Krow__Krow_Project__c = :projectId]]`.
- A filter with several values turns `=` into IN and `!=` into NOT IN.
- Date literals such as THIS_QUARTER or LAST_N_WEEKS:6 are allowed. Others show “{literal} isn’t an allowed date range. Use values like THIS_QUARTER or LAST_N_WEEKS:6.”
- SOQL-mode summaries can’t be read in parts (see 6.2).

#### Run Query

1. Click **Run query**.
2. Read the preview (first 8 rows, “Showing 8 of {n} rows”). Columns are mapped to the chart for you.
3. Read the limits panel: **Rows scanned for summary (COUNT preflight)**, **Rows returned (dashboard cap)**, **SOQL queries in this call** and **Server time**.

### 3.4 Visualize Tab

The **Visualize** tab sets the chart type, maps columns to the chart, and adds calculated columns, options, color rules and drill-down.

#### What it does

Turns query results into a chart, KPI, table, stat line or comparison.

#### Who it’s for

Dashboard builders.

#### Why use it

Margins, ratios, day counts and anniversaries worked out on the dashboard, with no formula fields.

![Component editor Visualize tab with chart type tiles, column wells and the calculated columns list](https://klient.com/wp-content/uploads/2026/10/klient-insights-visualize-tab-chart-type-calculated-columns.png)

#### How to Use It

1. Pick a **Chart type**: KPI, Bar, Line, Area, Combo, Donut, Gauge, Heatmap, Burndown, Table, Details or Stat line. (Compare, Text and Filter come from the palette only.)
2. Under **Columns**, drag a column onto a well, or click it. Columns are tagged #, Date or Abc.
3. Set the options for the type, then the drill-down.

#### Wells by Type

- **Bar, Line, Area, Combo**: Category (X axis), Values, Color by
- **Heatmap**: Category (X axis), Values, Rows
- **Donut**: Slices, Value
- **KPI, Gauge**: Value
- **Burndown**: Date, Hours (or Scope, Ideal line starts, Ideal line ends for the reference dataset)
- **Table**: Columns (in order), plus Match rows on for added datasets
- **Details**: Lines (in order; the first row only)

#### Calculated Columns

Click **+ Add** and set a Column name, Label, Calculation and the columns A and B. Calculations run after dates are grouped, so a month’s ratio is the ratio of the month’s totals. The 16 calculations: A ÷ B, as a percent; A ÷ B (a rate); Margin: (A − B) ÷ A; Change from B to A, percent; A − B; A + B; A × a number; A rounded to a whole number; A × B (hours × a rate); Days from date A to date B; Days since date A; Days until date A; Share of A → B gone by today; Whole years from date A (to date B, or today); Days to the next anniversary of date A; Years at the next anniversary of date A.

#### Options by Type

- **Bar**: Stack series, Horizontal bars, Group dates into
- **Line, Area**: Running total, Fill under the line, Group dates into
- **Donut**: Status colors (green / amber / red)
- **Heatmap**: Group dates into; Show values in cells: Auto (when the cells are big enough), Always, Off (tooltip only)
- **Gauge**: Target (80 by default)
- **Burndown**: Show as percent of scope, Scheduled line, Forecast from today (last 28 days’ pace), Fill under the remaining line, On track within (± hours of the ideal line; 10 by default)
- **KPI**: Value (First dataset, First minus second, Sum of all); Compare (No comparison, Percent of reference, Difference from reference) with a Label; Compare with the period before, with Higher is better or Lower is better

**Group dates into** choices: As returned, Weeks (org week start), Months, Quarters, Years, Fiscal quarters, Fiscal years. Combo charts have no Group dates into option.

#### Tables, Stat Lines and Compare

- **Scorecard** (table): **Click a row to** add it to a multi-value filter, **Bars in cells** per column, and **Trend columns** from a dataset grouped by month.
- **Stats** (stat line): up to 2 big and 4 small stats, each with Value from, Label, Show (Sum, Share of another column, Margin after a cost column, Time since the newest date), Number format, Months, Size and Color, plus an optional **Trend** over 6, 12 or 24 months.
- **Compare**: **Records to compare** (the chosen values of a multi-value lookup filter, up to 4), **Signals** whose colors give the verdict and feed the ticker, a facts line and sections.

#### Drill-Down Settings

Under **Click a data point** (KPI: **Click the card**), tick **Open the records behind it in a pane**. Set **Pane opens on the** (Right, Left, Top, Bottom), **Of the** (Edge of the dashboard, Edge of this component) and **Columns in the pane** (field API names, comma-separated; the record’s name always comes first).

### 3.5 Format Tab

The **Format** tab sets titles, number formats, icons, colors and color rules.

#### What it does

Controls how a component reads: wording, formats, icons, palettes and status colors.

#### Who it’s for

Dashboard builders.

#### Why use it

Readers see at a glance what is on track, on watch or at risk.

- **Title**, **Subtitle** (All but Filter): Free text
- **When there’s nothing to show, say** (All but Filter): A hint, for example “Set Expected Revenue on Pipeline projects”
- **Number format** (Charts, KPI, Gauge, Details): Automatic (from the data), Currency, Number, Hours, Percent
- **Lines under the value** (KPI, Line 2 and Line 3): Nothing, Text, or A value (from any dataset of the card)
- **Icon** (KPI): No icon, or one of 19: People, Person, Calendar, Clock, Hourglass, Percent, Money, Invoice, Project, Tasks, Milestone, Target, Trend up, Trend down, Done, Warning, Happy, Unhappy, Feedback
- **Icon color** (KPI with an icon): Automatic (follows the color rule), Blue, Violet, Teal, Green, Amber, Red, Gray
- **Conditional formatting** (KPI, Gauge, Heatmap, Bar, Table): Color by Number ranges (First threshold, Second, Low is good or High is good, band labels such as On track, Watch, At risk) or Text values (for example a status). Tables take up to 6 rules and can Fill the cell or Color the text.
- **Colors** (Bar, Line, Area, Combo, Donut, Heatmap): Klient, Cool, Warm, Mono
- **Show legend** (Bar, Line, Area, Combo, Donut): On or off

#### Filter and Content Tabs

- **Filter** tab (Filter components): **Label**, **Type** (Lookup (records), Picklist, Date range (SOQL date literal)), the options (an **Options query (Id, Name)** for a lookup, or one option per line as value | label), **Offer “All” (leaves the condition out)** and **Allow several values (conditions become IN)**. Use `:{key}` in any component’s Data tab, or pick it under Dashboard filter.
- **Content** tab (Text components): the text. Use double asterisks for bold. No HTML.

### 3.6 Autosave and Dashboard Size

Every change saves itself, a size meter shows how close the dashboard is to 128 KB, and a banner tells you when someone else saved first.

#### What it does

Saves edits automatically and protects your changes and other people’s.

#### Who it’s for

Anyone editing a dashboard, especially dashboards several Editors share.

#### Why use it

No lost work and no silent overwrites.

#### How It Works

- Every edit saves about a second later, and quick edits save as one. The dashboard also saves when you leave it.
- The save state reads **Unsaved changes**, **Saving…**, **Saved** or **Not saved**.
- The size meter reads “{n} KB of 128 KB”. It turns amber above 70% and red above 90%. Above 128 KB the save is refused: “The dashboard is larger than the 128 KB a dashboard can hold. Remove a few components, or split it into two dashboards.”
- If the last save failed, **Done** keeps you in edit mode: “Your latest changes aren’t saved. Save as copy to keep them, or reload to drop them.”

#### When Someone Else Saved

If someone saved the dashboard after you opened it, a banner reads “{Name} saved this dashboard at {date time}, after you opened it.” Choose:

- **Reload theirs**: drop your changes and load their version.
- **Keep mine**: save your version over theirs.
- **Save mine as a copy**: keep both. Your version is saved as a private copy.

## 4. Present and Share

### 4.1 The Player (TV Mode)

The player shows several dashboards one after another, for meetings and office screens.

#### What it does

Presents a mix of templates and saved dashboards, by hand or on a timer.

#### Who it’s for

Leaders running weekly reviews, delivery stand-ups and TV screens in the office.

#### Why use it

Run a portfolio or utilization review straight from live data, with no slides to update.

![Klient Insights player showing dashboard 1 of 2 with progress dots, Auto-advance, Refresh, Copy link, Full screen and Exit player](https://klient.com/wp-content/uploads/2026/10/klient-insights-player-tv-mode-scaled.png)

#### How to Use It

1. On the Klient Insights home, click the **Play** chip on each card you want, in the order you want them. Each picked card shows its number.
2. Click **Play N dashboards**.
3. Move with the on-screen arrows, the ← and → keys, the dots, or a swipe on touch screens. The player wraps around.
4. Pick **Every 15 s**, **Every 30 s** or **Every 60 s** in **Auto-advance**. Press Space to pause or resume.
5. Click **Exit player** or press Esc to leave.

#### Tips

- The header shows the dashboard name and its position (“1 of 3”), plus Refresh, Copy link, Full screen and dark mode. Press F for full screen.
- Data refreshes every 5 minutes while the player runs. Auto-advance pauses while the browser tab is hidden or the drill-down pane is open.
- Slides are read-only, but filters and drill-down still work on each slide.
- **Copy link** in the player copies a link that opens this player. Use it on an office screen.

### 4.2 Share with People

Share a saved dashboard with users, public groups, roles or everyone, as Viewer or Editor.

#### What it does

Gives others access to the dashboard’s layout and queries. Each person still sees only the records they can open.

#### Who it’s for

Dashboard owners and Dashboards Admin users.

#### Why use it

One dashboard for the whole team, with no risk of exposing data people can’t already see.

![Share dialog for a saved dashboard with a people search, Viewer and Editor buttons and the Shared with list](https://klient.com/wp-content/uploads/2026/10/klient-insights-share-with-people-viewer-editor.png)

#### How to Use It

1. Open a saved dashboard you own, then click **Share** > **Share with people…**.
2. In **Add people, groups or roles**, type a name.
3. Click **+ Viewer** or **+ Editor** next to a result.
4. Under **Shared with**, change someone’s **Access** or click **Remove**.

#### Who You Can Share With

- Active users, public groups, roles (as **Role** or **Role and subordinates**), and **Everyone** (all internal users).
- The dialog footer reads: “Viewers can open and filter it. Editors can also change it. Saving a copy, or a change, needs permission to create dashboards.”

#### Tips

- Templates can’t be shared: save a copy first. On a dashboard you don’t own, Share with people is disabled (“Only the owner can share this dashboard”).
- Editors can change the dashboard but can’t share it on. Only the owner, or a Dashboards Admin user, can share or delete it.
- An Editor with only the Dashboards Viewer permission set can’t save changes.

### 4.3 Copy Image and Download PNG

Turn the dashboard, as you see it, into a picture for an email, a chat or a slide.

#### What it does

Makes a picture with the dashboard name, the date and time, the filters and every component.

#### Who it’s for

Anyone reporting to people who don’t open Salesforce, including view-only users.

#### Why use it

Status updates and client reviews in seconds, with the filters written on the picture.

#### How to Use It

1. Set the filters, then click **Share**.
2. Click **Copy image** to copy the picture to the clipboard, then paste it. Or click **Download PNG** to save a file named “{Dashboard name} YYYY-MM-DD.png”.

#### Tips

- “Pictures show what you see. Anyone you send one to sees these numbers.”
- The picture waits up to 15 seconds for components to finish loading.
- If your browser refuses the copy, the message says “Your browser didn’t allow copying a picture here. Use Download PNG instead.”

## 5. Klient Insights on Record Pages

### 5.1 A Dashboard on Any Record Page, Filtered by the Record

An admin can place the **Klient Insights** component on any record page, showing one dashboard filtered by that record.

#### What it does

Shows a template or saved dashboard on a Project, Account, Project Resource or other record page, with the record’s filter locked.

#### Who it’s for

Project managers, account managers and HR managers who work from record pages, and the admins who set them up.

#### Why use it

Budget and burn on every project, a scorecard on every account, an employee view on every resource.

![Project Budget & Burn shown on a Klient Project record page, with the Project filter locked to that project](https://klient.com/wp-content/uploads/2026/10/klient-insights-dashboard-on-project-record-page-scaled.png)

#### How It Works

- The dashboard is read-only on the record page: no edit, player or theme button.
- The record goes into the filter set in **Record filter**, or else into the dashboard’s first lookup filter on the record’s object. That filter shows a lock with “Set by this record page”. Other filters stay usable.
- When the toolbar is on, a compact bar shows the name, **Refresh data** and **Open in Klient Insights**, which opens this dashboard, with these filters, in Klient Insights.
- Queries wait until the component scrolls into view. If the page moves to another record (Split View, a reused console tab), the dashboard reloads for it.

#### Good Fits

- **Project**: Project Budget & Burn, Delivery & Attention, Customer Feedback
- **Account**: Account & Project Scorecard, Customer Feedback
- **Project Resource**: Employee view
- **Practice**: Most templates with a Practice filter
- **Team**: Leadership Overview, Capacity & Demand, My Team, Vacation & Time Off, HR / People
- **Location**: Vacation & Time Off, HR / People

#### Messages

- **No dashboard chosen**: set Dashboard in App Builder.
- **This dashboard can’t be found**: “There’s no Klient template called “{key}”. Check Dashboard in App Builder.”
- **This dashboard has no filter for this record**: set Record filter in App Builder, or pick another dashboard.
- **You can’t open Klient Insights dashboards**: “Ask your Salesforce admin for the Klient PSA - Dashboards Viewer permission set.”
- **This dashboard can’t be opened**: ask its owner to share it with you, or pick another in App Builder.

See 7.2 for the App Builder steps.

### 5.2 A Saved Dashboard’s Own Record Page

Every saved dashboard opens on its own Klient Dashboard record page, with its own address and every Klient Insights tool.

#### What it does

Gives each saved dashboard a page you can bookmark, and shows changes saved elsewhere without a reload.

#### Who it’s for

Anyone reading a saved dashboard while it is being changed by a colleague, in another tab or by an integration.

#### Why use it

The dashboard on screen is always the latest version.

#### Live Refresh of Saves Made Elsewhere

- In view mode, while the page is visible, the page checks for a newer save every few seconds while you are active, and every 30 seconds otherwise.
- A newer save loads in place and keeps your filters. The page scrolls to what changed and highlights it for about 4 seconds, with a message such as “Added: {names}.”, “Updated: {names}.” or “This dashboard was just updated.”
- Edit mode is left alone. If you are editing, the someone-else-saved banner handles it (see 3.6).
- Live refresh works only on a saved dashboard’s own record page. It doesn’t run on dashboards placed on other record pages (5.1), nor on templates opened on the Klient Insights tab.

#### Tips

- The Klient Insights name at the top of this page goes back to the Klient Insights tab.
- Klient Dashboards have no object tab or list view. Find them through the Klient Insights tab.

## 6. Data, Security and Limits

### 6.1 Runs as the Viewer: Layout Shared, Never Data

Every query runs with the viewer’s own access: object and field permissions, and record sharing.

#### What it does

Applies each viewer’s Salesforce security to every number, list and drill-down.

#### Who it’s for

Everyone, and especially admins answering “why do I see different numbers?”

#### Why use it

Share dashboards freely: sharing never widens anyone’s access to data.

#### What This Means

- Sharing a dashboard shares its layout and queries, never data. Two people can see different totals on the same dashboard.
- A component that needs a field you can’t read shows “Hidden: you don’t have access to {field}.” Only that component is affected.
- **HR / People** and **Employee view**: start and end dates, years of service and work anniversaries show to the Klient Admin group only. Other users see “Hidden: you don’t have access to Utilization Start Date”.
- **My Work** and **My Team** use the Project Resource linked to your Salesforce user. Without an active linked Project Resource, they have nothing to show. My Team shows the teams whose Team Lead is your Project Resource.
- Klient Customer (community) users have no access to Klient Insights.

### 6.2 Large Data and Limits

Klient Insights reads large data within Salesforce limits and says plainly when a query is too broad.

#### What it does

Reads big summaries in parts and caps lists so dashboards stay fast.

#### Who it’s for

Builders and admins in orgs with large timesheet, task or assignment volumes.

#### Why use it

Totals stay exact on years of timesheet data.

#### Limits

| Limit | Value | What happens |
| --- | --- | --- |
| Rows a query returns | 2,000 | A list stops at 2,000 rows. A higher LIMIT is refused: “Dashboards return at most 2000 rows. Set LIMIT to 2000 or less.” |
| Rows with long text fields | 200 | “With long text fields, a dashboard returns at most 200 rows. Set LIMIT to 200 or less.” |
| Table rows shown at once | 200 | “Show {n} more of {hidden}”. Totals and sorting use every row. |
| Drill-down pane | First 200 records | The pane header says “First 200 records”. |
| Summaries in the visual builder | Above 45,000 rows | Read in parts by date range and combined exactly. A distinct count can’t be split, so it shows Incomplete instead of a partial number. |
| Summaries in SOQL mode | Above 45,000 rows | Refused: “This query would summarize about {n} rows. Salesforce stops at 50,000 and that error can’t be caught, so it didn’t run. Add a filter such as Project or Period.” Viewers see “There’s too much data for these filters. Narrow the filters.” |
| SOQL-mode summary over 2,000 groups | 2,000 groups | “Incomplete: the query has more rows than a dashboard reads at once (2,000), so these figures leave some out. Narrow the filters, or build the query in the visual builder, which reads big summaries in parts.” |
| Dashboard definition | 128 KB | The size meter shows “{n} KB of 128 KB”. Larger saves are refused (see 3.6). |
| Query length | 20,000 characters | “This query is longer than 20,000 characters. Split it into datasets.” |
| Related lists | 3 per dataset, 200 rows per record | “A related list returns at most 200 rows per record.” |
| Datasets per component | 3 (table 6, stat line 8, compare 12) | + Add dataset stops at the limit. |
| Lookup filter options | First 200 | “Showing the first 200. Type to search them all.” |

#### Tips

- For very large data, build summaries in the visual builder rather than SOQL mode, so they can be read in parts.
- Add a Project or Period filter to narrow a query that’s too broad.

### 6.3 Multi-Currency: Amounts in the Viewer’s Currency

In a multi-currency org, every amount is shown in the viewer’s own currency.

#### What it does

Converts record amounts, totals and summaries to the currency of the person viewing.

#### Who it’s for

Firms working across countries and currencies.

#### Why use it

A CAD user and a USD user each read the same dashboard in their own currency.

- Summaries (Sum, Average, Min, Max) are converted with the viewer’s rate and rounded to the currency’s decimals.
- Tables, totals and the drill-down pane keep cents.
- No template needs special setup for multi-currency.

### 6.4 Error Messages in Plain Words

Klient Insights explains every problem in plain words and says what to do next.

#### What it does

Shows readers a short reason and builders the full cause on the component and in its settings.

#### Who it’s for

Readers, builders and admins troubleshooting a dashboard.

#### Why use it

Fix a query in the Data tab without reading Salesforce error codes.

- “This component couldn’t load” with “Its query failed: choose Edit to see why and fix it.” You can edit the dashboard. Click **Edit** and open the component’s Data tab to read the full message.
- “Ask the dashboard owner to check its query.” You can’t edit this dashboard. Its owner can fix the query.
- “{Field} is in the columns twice. Remove one in the Data tab.” Remove the duplicate column.
- “{Field} can’t be grouped. Summarize it (Sum, Min, Max…) or remove it in the Data tab.” Change the column’s Summarize choice.
- “{Field} can’t be used in a filter. Remove that filter in the Data tab.” Filter on another field.
- “{Field} can’t be sorted on. Pick another column under Sort.” Change Sort by.
- “{path} isn’t a field you can see on {Object}. Check its spelling, or pick the field in the visual builder.” The field is misspelled, deleted or hidden from you.
- “:{name} isn’t a dashboard filter. Add a filter with that name, or remove it from the query.” SOQL mode uses a filter key the dashboard doesn’t have.
- “{keys} is set to All. In SOQL mode, wrap that condition in [[ ]] so it can be left out, or pick a value.” Wrap the condition in `[[ ]]`.
- “Only SELECT queries can run on a dashboard.” Write a SELECT query.
- “Dashboard queries always run as the viewer. Remove SYSTEM_MODE.” Remove SYSTEM_MODE from the query.
- “A summary without GROUP BY returns a single row, and SOQL doesn’t allow LIMIT on it. Remove LIMIT.” Remove LIMIT, or add a grouping column.
- “You don’t have access to Klient Insights dashboards. Ask your Salesforce admin for a Klient Insights permission set.” Ask an admin for one of the permission sets in 7.1.
- “This dashboard was deleted, or it is not shared with you.” Ask the owner to share it with you.
- “This dashboard is shared with you to view. Save a copy to change it.” Click **Save as copy** and change your copy.
- “Someone is saving this dashboard right now. Try again in a moment.” Wait a moment; autosave tries again.
- “The chart library couldn’t load. Refresh the page.” Refresh the browser page.

## 7. Administration

### 7.1 The Three Permission Sets and the Klient Groups That Include Them

Access to Klient Insights comes from three Klient permission sets, already included in the Klient permission set groups.

#### What it does

Decides who can view, build and share, or administer dashboards.

#### Who it’s for

Salesforce admins.

#### Why use it

Users on the standard Klient groups have the right access with nothing to set up.

| Permission set | What it allows | Included in |
| --- | --- | --- |
| **Klient PSA - Dashboards Viewer** (`Krow__Klient_Dashboard_Viewer`) | View only: opens the Klient templates and the dashboards shared with the user. Can filter, drill down, star favorites, play, and copy or download pictures. Cannot create, save or share dashboards. | Klient User Read Only (`Klient_User_Read_Only`) |
| **Klient PSA - Dashboards Creator** (`Krow__Klient_Dashboard_Creator`) | Build and share: everything in Viewer, plus creating, editing, deleting and sharing the user’s own dashboards, and editing any shared with them as Editor. | Klient User (`Klient_User`), Klient User No Currency (`Klient_User_No_Currency`) |
| **Klient PSA - Dashboards Admin** (`Krow__Klient_Dashboard_Admin`) | Administer: everything in Creator, plus View All and Modify All on Klient Dashboards, to manage, share or clean up anyone’s dashboards. | Klient Admin (`Klient_Admin`) |

#### How to Use It

1. Users on the Klient permission set groups already have access. Nothing to do.
2. If your org grants access through its own permission sets, assign one of the three Klient PSA - Dashboards permission sets: Setup > Permission Sets > the permission set > **Manage Assignments** > **Add Assignment**.

#### Tips

- Because Dashboards Admin includes View All, every dashboard in the org appears in My dashboards for these users.
- Saved dashboards are Klient Dashboard (`Krow__Klient_Dashboard__c`) records, private by default. Fields: Dashboard Name (`Name`), Definition (`Krow__Definition__c`, the layout, filters and queries, never record data), Description (`Krow__Description__c`, shown on the card and in search) and Source Template (`Krow__Source_Template__c`, the key of the template it was copied from).
- The years of service and start dates on the HR templates need read access to Utilization Start Date and Utilization End Date, which the Klient Admin permission sets grant.

### 7.2 Record Pages in App Builder

Place the **Klient Insights** component on a record page in Lightning App Builder.

#### What it does

Adds a dashboard, filtered by the record, to any record page (see 5.1).

#### Who it’s for

Salesforce admins.

#### Why use it

Put each team’s numbers where they already work, with no code.

#### How to Use It

1. Open a record page, for example a Project, and click the gear icon > **Edit Page**.
2. Drag the **Klient Insights** component onto the page.
3. Set its properties (listed below).
4. Click **Save**, and activate the page if needed.

- **Dashboard** (required): A Klient template key (for example `budget`) or a saved Klient Insights dashboard’s Id.
- **Record filter**: The dashboard filter that takes this record’s Id (for example `projectId`). Leave blank to use the dashboard’s filter on this record’s object.
- **Height (px)**: 600 by default, from 320 to 2,000.
- **Show the toolbar (name, Refresh, Open in Klient Insights)**: On by default.

#### Template Keys

`budget` Project Budget & Burn · `delivery` Delivery & Attention · `portfolio` Portfolio Health · `mywork` My Work · `scorecard` Account & Project Scorecard · `onboarding` Onboarding & Time to Value · `util` Resource Utilization · `capacity` Capacity & Demand · `timesheets` Timesheet Compliance · `myteam` My Team · `revenue` Revenue & Billing · `profit` Profitability · `expenses` Expenses · `leadership` Leadership Overview · `feedback` Customer Feedback · `timeoff` Vacation & Time Off · `people` HR / People · `employee` Employee view · `health` Data Health

#### Other Settings

- The **Klient Insights** tab is already in the Klient PSA and Klient Tab apps. Add it to other apps in App Manager.
- On App and Home pages, the component shows the full Klient Insights tab, with no properties to set.
- Weeks follow **Week Start Day** in Klient Configuration, and fiscal ranges follow the org’s fiscal year settings.
- Employee view is built for Project Resource record pages. Place it there with the Dashboard key `employee`.

## Related Features

- [Klient Reports and Dashboards](https://krowsoftware.my.site.com/featurehub/feature-reference?id=Klient-Reports-and-Dashboards): the standard Salesforce reports and dashboards that ship with Klient PSA.
- [Project Status Report](https://krowsoftware.my.site.com/featurehub/feature-reference?id=project-status-report-feature-reference): a formatted status report for one project.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Klient Insights Home | Find your dashboards | Open, create and pick dashboards to present |
| 1.2 | Klient Templates Gallery | Find your dashboards | 19 ready dashboards in six sections |
| 1.3 | Favorites and Recommended | Find your dashboards | Starred dashboards and templates for your role |
| 1.4 | Search and Show More | Find your dashboards | Find any dashboard by name, description or owner |
| 1.5 | Templates and Your Dashboards | Find your dashboards | Save as copy or Edit to make a template yours |
| 2.1 | The Dashboard Toolbar | Read a dashboard | Refresh, copy link, full screen, share, edit |
| 2.2 | Dashboard Filters | Read a dashboard | Narrow by project, practice, team or period |
| 2.3 | Component Types | Read a dashboard | 15 ways to show data |
| 2.4 | The Drill-Down Pane | Read a dashboard | See the records behind a number |
| 2.5 | Links That Open a Dashboard Ready to Read | Read a dashboard | Send a filtered dashboard or player link |
| 3.1 | New Dashboard Wizard | Build and edit | Build a dashboard from your role in four steps |
| 3.2 | Edit Mode | Build and edit | Add, move and resize components |
| 3.3 | Data Tab | Build and edit | Query with the visual builder or SOQL |
| 3.4 | Visualize Tab | Build and edit | Chart type, wells, calculated columns, drill-down |
| 3.5 | Format Tab | Build and edit | Titles, formats, icons, colors and color rules |
| 3.6 | Autosave and Dashboard Size | Build and edit | Automatic saves, 128 KB meter, save conflicts |
| 4.1 | The Player (TV Mode) | Present and share | Present several dashboards in a meeting |
| 4.2 | Share with People | Present and share | Share as Viewer or Editor |
| 4.3 | Copy Image and Download PNG | Present and share | Send a picture of the dashboard |
| 5.1 | A Dashboard on Any Record Page | Record pages | A dashboard filtered by the record |
| 5.2 | A Saved Dashboard’s Own Record Page | Record pages | Bookmarkable page with live refresh |
| 6.1 | Runs as the Viewer | Data, security and limits | Each person sees only their own records |
| 6.2 | Large Data and Limits | Data, security and limits | Row caps and summaries read in parts |
| 6.3 | Multi-Currency | Data, security and limits | Amounts in the viewer’s currency |
| 6.4 | Error Messages in Plain Words | Data, security and limits | Understand and fix component errors |
| 7.1 | The Three Permission Sets | Administration | Viewer, Creator and Admin access |
| 7.2 | Record Pages in App Builder | Administration | Place dashboards on record pages |

**Total Features: 28**
