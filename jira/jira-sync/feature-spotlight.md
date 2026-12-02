---
title: "Jira Sync - Feature Spotlight"
type: "Feature Spotlight"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008pzpKAA"
keywords: "Jira Sync, Salesforce Jira integration, Klient Jira Sync, Jira Cloud integration, Bidirectional Jira sync, Salesforce Jira REST API, Project sync Jira Salesforce, Jira issue sync to Salesforce, Auto-Sync Jira Klient, Account Code Mapping Jira, Jira custom field mapping Salesforce, Klient PSA Jira"
---

# Jira Sync - Feature Spotlight

> Klient Jira Sync delivers bidirectional integration between Salesforce-native Klient PSA and Atlassian Jira Cloud via REST API. No double entry.

*Feature Spotlight · [Jira Sync](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008pzpKAA)*

---

Klient Feature Spotlight

# Klient PSA - Jira Sync: Bidirectional integration with Jira Cloud

Bidirectional integration between Klient PSA and Atlassian Jira Cloud via REST API. Sync projects, tasks, assignees, and custom fields automatically.

Klient Jira Sync is a bidirectional integration in Klient PSA designed for Salesforce-native professional services organizations, consulting firms, and product teams that need unified resource utilization across project management and software development without double entry between systems.

Project managers run their delivery plans, budgets, and resourcing in Klient PSA on Salesforce. Development teams live in Atlassian Jira to track issues, sprints, and engineering work. Without an integration, both sides spend hours every week reconciling project names, issue keys, assignees, statuses, and due dates between two systems that were never built to talk to each other. Information drifts, utilization numbers go stale, and customer-facing project status reflects whichever spreadsheet was updated most recently.

Klient Jira Sync closes that gap with a true bidirectional integration built on the Jira Cloud REST API v3, routed through a single Salesforce Named Credential. Projects, tasks, custom fields, due dates, and Chatter comments synchronize on demand from a Lightning interface, automatically on a Salesforce schedule, or instantly through Apex triggers when Klient records change. Jira assignees come into Klient as Task Assignments, and a task's assignee goes to Jira when Klient creates the Jira issue. Because the connector is a managed Salesforce package, all configuration lives in Salesforce, all data stays governed by the Salesforce sharing model, and no middleware is required.

## How Klient Jira Sync Connects Salesforce PSA to Atlassian Jira Cloud

The integration is anchored by a Salesforce Named Credential pointed at Jira Cloud. Every Klient-to-Jira and Jira-to-Klient request flows through this single, governed callout path. Admins control which direction each field syncs and how Klient and Jira picklist values translate to each other, and admins with the Klient Jira Sync Admin permission set own the auto-sync schedule. Project managers choose which of their projects auto-sync. End users work from the Jira Sync action on the Klient Project record or from the Klient Jira Sync tab, a centralized workspace for all synced projects.

### Bidirectional Project and Task Synchronization Between Klient and Jira

The inbound path uses the Klient Jira Sync tab, which lists Jira projects with sync status, date filters, and one-click **Sync Now**, **Link to Existing**, and **Sync Tasks** actions. Tasks are imported with summary, description, priority, type, assignee, and parent or child hierarchy preserved through a two-pass sync. The outbound path is trigger-driven: enabling **Create Project in JIRA** on a Klient project, **Create Task In Jira** on a Klient task, or **Update Task In Jira** for ongoing changes pushes those edits to the corresponding Jira issue automatically. Chatter posts and replies on linked tasks flow to the Jira issue as comments, preserving the author through Jira @mentions.

### Configurable Field Mapping with Picklist Value Translation

Field-by-field behavior is admin-configurable through **Account Code Mapping** records (`Krow__Account_Code_Mapping__c`). Each record pins a Jira field id (for example `customfield_10042` or a standard field like `priority` or `assignee`) to a Klient field, plus a direction picklist (**Both**, **Klient to Jira**, or **Jira to Klient**) and optional Region and Practice scoping. A long-text **Jira Picklist Value Mapping** field on the same record translates picklist values across the two systems, one pair per line. Three line forms are supported: `Klient => Jira` for bidirectional translation, `=> Jira` to define what gets pushed to Jira when the Klient picklist is blank, and `Klient <- Jira` to absorb extra Jira values into a single Klient value on inbound only. Many-to-one and one-to-many mappings are allowed, so Klient statuses like Not Started, Pending Review, and Blocked can all collapse to a Jira To Do without forcing customers to rename anything on either side. A mapping can also apply to specific Jira spaces (projects) only, so each space can have its own status or picklist value mapping.

### Automatic User Matching and Task Assignments

Jira users are matched to Salesforce users on the Project Resource record by name, with the resolved Jira accountId stored on the resource for reuse. When an inbound Jira issue carries an assignee, the connector creates a Klient **Task Assignment** automatically, so resource utilization, capacity planning, and timesheet linkage in Klient include developer work without manual setup. When a Klient task creates its Jira issue, the task's assignee is sent with it, so the issue is assigned to the right person in Jira from the start.

### Link a Klient Project to One Jira Work Item, Such as an Epic

A Klient project can link to a whole Jira project or to one work item in it, such as an Epic. Many engineering teams keep one Jira project per product or per client and track each engagement or phase as an Epic underneath it. With **Work Item Linking**, each Epic becomes its own Klient project with its own budget, team, and timeline, and **Sync Tasks** imports only the work under that item, with the parent and child hierarchy preserved. You can create a new Klient project directly from an Epic on the Klient Jira Sync tab, or connect an existing project from the **Link Jira Project** button on the project record. The Jira project stays available so its other Epics can become other Klient projects, and each work item links to only one Klient project, so hours and assignments are never counted twice. For these projects, Klient PSA never creates, renames, or deletes anything in Jira: new work starts in Jira, and the next sync brings it into Klient.

### Sync Only the Jira Work Items You Pick into a Klient Project

Not every Klient project matches one Jira project or one Epic. With **Selected Work Items**, a project manager picks by hand the Jira work items that belong to a Klient project, from any Jira space, on the Klient Jira Sync tab or from the Jira Sync action on the project record. Only those work items become tasks. Unlike a linked Epic, the same work item can sit in several Klient projects, for example a bug that affects several customers. Their Epics and higher-level parents can be created as parent tasks, so the Klient tasks nest as they do in Jira. A refresh and the scheduled auto-sync update the picked tasks from Jira and never import anything else.

## Key Benefits of Bidirectional Jira Sync for Salesforce-Native PSA Teams

#### Eliminate Double Entry Across Klient and Jira

Project names, descriptions, task details, assignees, and due dates flow between systems automatically through scheduled Auto-Sync and trigger-driven outbound updates. Project managers and developers stop maintaining two parallel records of the same work, which removes a recurring source of stale data and weekly reconciliation overhead.

#### Maintain Unified Resource Utilization in Klient PSA

Because Jira assignees create real Task Assignment records in Klient, developer effort rolls up into the same utilization, capacity, and project costing reports that govern the rest of the services portfolio. Finance and PMO leaders see a single, consolidated view of where billable and non-billable time is going.

#### Admin-Driven Customization Through Account Code Mapping

Field direction, picklist value translation, and Region or Practice scoping are configured declaratively on Account Code Mapping records, with no code changes required. Customers whose Jira workflow does not match the original built-in defaults can configure status sync, priority sync, and custom field sync to match their own picklist values and business rules.

#### Track Budget and Utilization per Engagement, Not per Jira Project

When engagements or phases live as Epics inside one Jira project, Work Item Linking turns each Epic into its own Klient project. Finance and PMO leaders see the cost and progress of each engagement instead of one combined total, and engineering teams keep their Jira structure without creating extra Jira projects for the integration.

#### Native Salesforce Architecture with Governed Callouts

Every Jira callout routes through a Named Credential, every async job is a standard Salesforce queueable or schedulable, and all configuration data lives in Salesforce custom objects and custom settings. There is no middleware to license, no separate environment to operate, and no data leaves the Salesforce trust boundary except through the configured Jira endpoint.

## How Project Managers and Development Teams Use Klient Jira Sync

Consider a consulting firm running professional services delivery in Klient PSA while the engineering team works almost exclusively in Jira. Without an integration, the project manager and the engineering lead end up acting as a human integration layer between two systems.

#### The Traditional Workflow

Reconciling project and task data by hand:

1. Project manager creates the project plan in Klient with budget, milestones, and resourcing.
2. Engineering lead recreates the same project in Jira, manually copying names, descriptions, and target dates.
3. Each week, the engineering lead exports issues to a spreadsheet and emails it to the project manager for status reporting.
4. The project manager retypes assignee changes and due-date slips into Klient so utilization and forecasts stay current.
5. Status reports for the customer are stitched together from two systems that have already drifted apart.

The result: stale data, missed updates, and several hours of reconciliation effort per project per week.

#### With Klient Jira Sync

One source of truth, two interfaces:

1. The project manager creates or imports the project in Klient and links it to the corresponding Jira project from the Project record.
2. One click on **Sync Tasks** imports every Jira issue as a Klient task with parent and child hierarchy, assignee, and custom fields preserved.
3. Auto-Sync runs on a Salesforce schedule and chains across every project with Auto-Sync on, pulling new issues from Jira automatically and bringing field changes into the tasks whose Auto-Sync is on.
4. Changes made in Klient flow back to Jira through triggers, so both systems stay aligned without anyone retyping a field.

The reconciliation work disappears, status reports reflect live data, and the engineering team keeps the Jira-native experience they prefer.

### What Changes for Your Workflow

Adoption is incremental. Customers typically start with one or two pilot projects on inbound sync only, prove the field mapping behaves as expected, then enable outbound triggers and Auto-Sync across the rest of the portfolio. Account Code Mapping records can be added at any time, so the set of synced fields grows with the engagement instead of requiring a big up-front configuration project.

Day-to-day, project managers work in Klient and developers work in Jira. The connector closes the gap silently in the background. The only new artifact most users notice is the Jira Sync Quick Action on the Klient Project record, which gives delivery leads a per-project view of sync status, the Auto-Sync toggle, and the option to re-run Sync Tasks on demand without leaving the project page.

Over time, the bigger payoff is structural. Because Jira assignees create real Klient Task Assignments, developer time enters the same utilization, capacity, and revenue models that already govern services delivery. Finance leaders, delivery leaders, and customer-facing project sponsors all look at one Salesforce-native source of truth, and the cost of integrating engineering work into the PSA picture drops from ongoing manual effort to a one-time configuration exercise.

Jira Sync Feature Spotlight — Klient PSA
