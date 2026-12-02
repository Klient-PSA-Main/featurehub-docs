---
title: "Jira Sync - Feature Reference"
type: "Feature Reference"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA"
keywords: "Jira Sync, Salesforce Jira integration, Klient Jira Sync, Jira Cloud integration, Bidirectional Jira sync, Salesforce Jira REST API, Project sync Jira Salesforce, Jira issue sync to Salesforce, Auto-Sync Jira Klient, Account Code Mapping Jira, Jira custom field mapping Salesforce, Klient PSA Jira, Jira Epic link, Jira work item sync, Klient Jira Sync Admin"
---

# Jira Sync - Feature Reference

> Comprehensive reference for Klient Jira Sync: bidirectional Salesforce-Jira project, work item, task, field, comment, and user synchronization for Klient PSA.

*Feature Reference · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA)*

---

Feature Reference

# Jira Sync

Comprehensive documentation for every Klient Jira Sync capability, organized by workflow area. Klient Jira Sync connects Klient PSA in Salesforce with Jira Cloud so projects, tasks, comments and assignees stay aligned in both systems. Use this reference to understand what each control does, who it is for, and how to use it.

1. Inbound Sync (Jira to Klient)

[1.1 Project Sync UI](#feature-1-1)[1.2 Search Jira Projects](#feature-1-2)[1.6 Sync Now](#feature-1-6)[1.7 Sync Tasks](#feature-1-7)[1.9 Link to Existing Project](#feature-1-9)[1.11 Task Summary](#feature-1-11)[1.16 Link to One Work Item](#feature-1-16)[1.17 Work-Item Sync Rules](#feature-1-17)[1.18 Jira Sync Page Tabs](#feature-1-18)[1.19 Selected Work Items](#feature-1-19)

2. Outbound Sync (Klient to Jira)

[2.1 Project Outbound Sync](#feature-2-1)[2.2 Task Outbound Sync](#feature-2-2)[2.3 Create Project in JIRA](#feature-2-3)[2.4 Create Task In Jira](#feature-2-4)[2.5 Update Task In Jira](#feature-2-5)[2.6 Cascading Delete](#feature-2-6)[2.8 Push from Task Summary](#feature-2-8)

3. Auto-Sync Scheduler

[3.1 Auto-Sync Scheduler](#feature-3-1)[3.2 One Project per Job](#feature-3-2)[3.3 Scheduled Job Status](#feature-3-3)[3.8 Per-Project Auto-Sync](#feature-3-8)[3.12 Project Auto-Sync in Task Summary](#feature-3-12)[3.13 One Task Sync per Project](#feature-3-13)

4. Field Mapping

[4.1 Account Code Mapping](#feature-4-1)[4.2 Sync Direction](#feature-4-2)[4.3 Picklist Value Mapping](#feature-4-3)[4.8 Standard Field Shapes](#feature-4-8)[4.12 Field Mappings per Jira Space](#feature-4-12)

5. Chatter to Jira Comments

[5.1 Chatter Post Sync](#feature-5-1)[5.3 Update Chatter to Jira](#feature-5-3)

6. User Matching & Assignment

[6.1 Jira User Matching](#feature-6-1)[6.2 Match with Jira User](#feature-6-2)[6.5 Task Assignment and Jira Assignee](#feature-6-5)

7. Quick Actions on Records

[7.1 Jira Sync Quick Action](#feature-7-1)[7.2 Sync From Jira](#feature-7-2)[7.4 Link Jira Project Button](#feature-7-4)

8. URL Backfill & Reference Fields

[8.1 Jira URL Backfill](#feature-8-1)[8.5 Jira Issue URL](#feature-8-5)[8.8 Work Item Link Fields](#feature-8-8)

9. Administration & Configuration

[9.1 Named Credential JIRA_API](#feature-9-1)[9.3 Enable Jira Integration](#feature-9-3)[9.4 Enable Jira Issue Delete](#feature-9-4)[9.7 Klient Jira Sync Admin](#feature-9-7)[9.8 Enable Jira Project Delete](#feature-9-8)[9.9 Trusted URL for Icons](#feature-9-9)

---

## 1. Inbound Sync (Jira to Klient)

Pull Jira projects and work items into Klient PSA on demand from the **Klient Jira Sync** tab, or let the auto-sync scheduler do it on a recurring cadence. A Klient project is linked either to a whole Jira project or to one work item in it (typically an Epic), never both. A project can instead hold only the work items picked by hand (see 1.19).

### 1.1 Project Sync UI (Klient Jira Sync tab)

The main Klient Jira Sync page for browsing Jira projects, viewing sync status, and starting imports.

#### What it does

Shows the card **Sync Jira Projects to Klient** with two tables, **Projects Not Yet Synced** and **Projects Already Synced**, and summary counts. The page has three tabs, **Full Sync**, **Selected Work Items** and **Scheduled Job** (see 1.18). The card is on **Full Sync**, and its header holds **Search Jira Projects** and **Search Since Date**. Each project row has its own actions: **Summary**, **Sync Now**, **Link to Existing**, **Sync Tasks**, **View** and the **Auto-Sync** toggle.

#### Who it's for

Project Managers and Administrators who decide which Jira projects and work items belong in Klient PSA.

#### Why use it

One screen in Salesforce to see what is in Jira, what is already in Klient, and what still needs to be brought in, without needing direct Jira access.

#### How to Use It

1. Open the App Launcher, search for **Klient Jira Sync** and open the tab (or click the tab in your app's navigation bar).
2. The card **Sync Jira Projects to Klient** loads. **Projects Already Synced** is filled from Klient right away.
3. Click **Search Jira Projects** to load Jira projects, or pick a date and click **Search Since Date** for a filtered view.
4. Narrow the list with the **Search Jira Projects** box (name or key) or the **Minimum Jira ID** filter. Turn on **Enable Link to Existing Project** to show the **Link to Existing** button.
5. Use the per-row actions to sync new projects, sync tasks, view records, or toggle auto-sync.

#### Tips

- The **Klient Jira Sync** permission set makes the tab visible. An administrator adds the tab to an app in Setup → App Manager → edit the app → **Navigation Items**.
- The same page also opens from the **Sync From Jira** action and list button on Projects (see 7.2).
- When **Enable Jira Integration** is off, the page shows *Jira Integration is Not Enabled* with the steps to turn it on (see 9.3). If the setting can't be checked, the page says *Could not check the Jira integration setting*.
- While a search or a page loads, the rows already shown stay on screen, dimmed, and a status appears beside the search buttons.
- If the Jira projects can't be loaded, the page shows *Jira projects were not loaded.* with the reason and a **Try Again** button, and the counts are hidden. The synced projects list does the same.
- Dates and times on the page, in the Task Summary and on the **Scheduled Job** tab are shown in the time zone of your Salesforce user, like record pages.

### 1.2 Search Jira Projects button

Header button that loads the Jira projects not yet linked to Klient.

#### What it does

Loads Jira projects from the connected Jira site into **Projects Not Yet Synced**, 50 per page with **Previous** and **Next**. **Projects Already Synced** comes from Klient and is not reloaded from Jira.

#### Who it's for

Anyone who needs a complete view of Jira projects available for sync.

#### Why use it

Provides a no-filter inventory of Jira projects, useful when you do not know exactly which projects need attention.

#### How to Use It

1. Open the **Klient Jira Sync** tab.
2. Click **Search Jira Projects**.
3. Type in the **Search Jira Projects** box to filter by project name or key, and use **Previous** / **Next** to page through the results.
4. If nothing is left to sync, the message *No unsynced Jira projects found* appears.

#### Tips

- A Jira project with one of its work items linked to a Klient project stays in **Projects Not Yet Synced**, because its other work items can still be linked to other Klient projects (see 1.16).

### 1.3 Search Since Date button and date picker

Date-filtered project loader for Jira sites with many archived or inactive projects.

Use the date picker next to the **Search Since Date** button to pick a cutoff. Only Jira projects with at least one issue created on or after that date appear. The search looks for the oldest matching issue of each Jira project in turn and returns up to 45 projects, sorted by that date. If you expect more, pick a later date. A message such as *Found 5 Jira project(s) with issues since 2026-01-01 (sorted by oldest issue date)* confirms the result.

- If no date is selected, the warning *Please select a date first* prompts you to pick one.
- Combine with the **Minimum Jira ID** filter for very large Jira sites; it keeps only projects whose Jira ID is at least the value you enter.

### 1.4 Projects Not Yet Synced table

The upper table listing every Jira project that has no corresponding Klient project.

Columns: Jira ID, Key, Type, Project Name, Description, Lead and Actions. Each row offers **Summary** (see 1.12), **Sync Now** and, when **Enable Link to Existing Project** is on, **Link to Existing**. Once a project is synced or linked as a whole, it moves to the **Projects Already Synced** table.

### 1.5 Projects Already Synced table

The lower table listing Klient projects linked to Jira.

Columns: Jira ID, Key, Project Name, Description, Lead, Auto-Sync and Actions. Per-row actions are **Summary**, **Sync Tasks** and **View**, plus the per-project **Auto-Sync** toggle (see 3.8). A project linked to the whole Jira project shows its key in a green badge. A project linked to one work item shows the work item key in a purple badge with a work type pill, for example **EPIC**. The **Last Auto-Sync** column shows the date and time each project last auto-synced, or *Never*. When no schedule exists, a notice above the table says *No sync schedule is set up, so Auto-Sync does not run for any project.* and has a **Scheduled Job** button that opens the Scheduled Job tab.

### 1.6 Sync Now button (per project)

Creates a new Klient project from the selected Jira project, or from one work item in it.

#### What it does

Opens the **Sync Jira Project to Klient** window, which asks *What should the new Klient project be created from?* **The whole Jira project** creates a Klient project with the Jira project's ID, key, name, description and URL. **One top-level work item in it (e.g. an Epic)** creates a Klient project linked to that work item, named after it (see 1.16).

#### Who it's for

Project Managers performing one-off project imports.

#### Why use it

Faster than creating projects manually and guarantees the Jira link fields are populated for future sync.

#### How to Use It

1. Locate the Jira project in **Projects Not Yet Synced**.
2. Click **Sync Now** in the Actions column.
3. To import the whole project, choose **The whole Jira project** and click **Import Project**.
4. To start from one work item, choose **One top-level work item in it (e.g. an Epic)**, click **Next: Choose Work Item**, select the work item and click **Create Klient Project**.
5. A success message confirms the new project, and it appears in **Projects Already Synced**.

#### Tips

- The Klient project owner is the Klient user whose Project Resource holds the Jira lead's account ID (for a work item, its assignee, else its reporter). If there is no match, you own the project.
- For a whole-project import, **Jira Project URL** is set to the project's Jira page automatically.
- **Import Project** is refused when a work item in that Jira project is already linked to a Klient project. Link another work item instead.
- When a link is refused because another Klient project already has it, the message names that project only if you can see it; otherwise it says *another Klient project*.

### 1.7 Sync Tasks button (per project)

Imports the Jira issues of a linked project as Klient tasks, in full or one at a time.

#### What it does

Opens the **Sync Tasks** window with two choices. **Sync All Tasks** runs in the background: it creates a Klient task for every new Jira issue, updates existing tasks whose **Auto-Sync** is on, links parent and child tasks, and writes the totals to the project's **Sync Message**. **Sync Specific Task** opens the Task Summary (see 1.11) to import one issue at a time.

#### Who it's for

Project Managers populating Klient task lists from Jira backlogs.

#### Why use it

Enables timesheets, resource allocation, and billing in Klient for work tracked in Jira, in a single click.

#### How to Use It

1. Find the project in the **Projects Already Synced** table.
2. Click **Sync Tasks**, then **Sync All Tasks**.
3. A *Task Sync Started* message confirms the sync is running in the background.
4. Open the Klient project and check **Sync Message**. It shows progress, then the final totals, for example *Task sync completed. Created: 12, Updated: 3, Unchanged: 40, Skipped: 5*. A *Failed* count is added when some issues could not be saved.

#### Tips

- **Created** counts new Jira issues imported as tasks. **Updated** counts existing tasks changed from Jira. **Unchanged** counts tasks whose Jira values already matched; they are not saved again. **Skipped** counts existing tasks whose Auto-Sync is off.
- Which issues are imported depends on the link stored on the Klient project: every issue of a whole Jira project, or everything under a linked work item (see 1.17). A project with no link shows *This Klient project is not linked to Jira.*
- Only one task sync can run per project at a time (see 3.13).
- When Klient refuses the Task Assignment of an imported task, the totals end with a note such as *1 assignee not set (A Role is required when assigning a resource to a task.)* (see 1.15).
- Descriptions are converted from Atlassian Document Format to plain text and truncated to 32,000 characters.
- Parent and child relationships are preserved (see 1.13). Issues are fetched in batches of 100, and large projects continue automatically across background jobs.

### 1.8 View button (opens Klient project)

Opens the matching Klient project record in a new tab.

Available only on rows in the **Projects Already Synced** table. Useful for jumping directly into the Klient project after a sync to confirm field values and read the **Sync Message**.

### 1.9 Link to Existing Project toggle and modal

Connects a Jira project, or one work item in it, to an existing Klient project instead of creating a new one.

#### What it does

Opens the **Link Jira Project to Existing Klient Project** window. You pick the Klient project, click **Next**, then link it to the whole Jira project or to one work item in it. The Jira link fields are filled on the Klient project.

#### Who it's for

Project Managers whose Klient projects already exist and need to be paired with their Jira counterparts.

#### Why use it

Avoids creating duplicate Klient projects when both systems already have the project on file.

#### How to Use It

1. Load projects with **Search Jira Projects**.
2. Turn on the **Enable Link to Existing Project** toggle in the filter section.
3. Click **Link to Existing** next to a Jira project row.
4. Search with **Search Klient Projects**, select the Klient project and click **Next**.
5. Choose **Link to the whole Jira project** and click **Link Project**, or choose **Link to one top-level work item in it (e.g. an Epic)**, click **Next: Choose Work Item**, select the item and click **Link Work Item**.
6. Use **Change Klient project** to go back and pick a different Klient project.

#### Tips

- The list shows Klient projects linked to neither a Jira project nor a work item. The first 200 are listed; the search box covers all of them.
- A link is refused if the Jira project or work item is already linked to another Klient project. The message names that project only if you can see it.
- After linking, the project appears in **Projects Already Synced** and is ready for **Sync Tasks**.

### 1.10 Summary cards (Total / Not Synced / Already Synced)

Three visual cards at the top of the results area showing project counts.

**Total Projects** (gray) shows the Jira project count, **Not Yet Synced** (orange) the projects not linked as a whole, and **Already Synced** (green) the linked Klient projects. Provides a quick visual indicator of overall sync progress. When the Jira projects can't be loaded, the cards are hidden instead of showing zeros.

### 1.11 Task Summary window (three task lists)

Per-project drill-down listing Jira issues and Klient tasks with per-task controls.

#### What it does

Shows three counts, **Already Synced**, **New in Jira** and **New Tasks in Klient**, and a list for each. **New Issues in Jira** has a **Sync** button that imports one issue. **New Tasks in Klient** has **View** and a **Sync** button that creates the task in Jira (see 2.8). **Already Synced Issues** has **Status** (the status of the Klient task), **Last Synced** (when a sync last checked the task against Jira), a per-task **Auto-Sync** toggle and **View**. A further list, **Linked Tasks Missing in Jira**, appears only when at least one Klient task has a broken link to Jira. The header holds **Project Auto-Sync**, **Auto-Sync All** and **Refresh**.

#### Who it's for

Project Managers triaging individual tasks.

#### Why use it

Lets you sync one task at a time when a full sync is more than you need, and decide which tasks keep receiving updates from Jira.

#### How to Use It

1. In **Projects Already Synced**, click **Sync Tasks**, then **Sync Specific Task**. (On a project record, use **Jira Sync** → **Sync Tasks** → **Sync Specific Task**.)
2. Use **Filter by Assignee** to narrow the lists.
3. Click **Sync** next to an issue in **New Issues in Jira** to import it, or next to a task in **New Tasks in Klient** to create it in Jira.
4. Use the per-task **Auto-Sync** toggle, or **Auto-Sync All**, to choose which existing tasks are updated from Jira (see 3.9).
5. Click **Refresh** to reload the lists.

#### Tips

- The **Auto-Sync All** and per-task toggles are disabled while **Project Auto-Sync** is off (see 3.12).
- Jira field discovery for mapping lives in the Project Summary (see 1.12).
- The Task Summary reads the whole Jira project, including projects of more than 10,000 issues, and shows how many issues it has read while it loads.
- If Jira can't be read to the end, it says *Jira could not be read to the end, so these lists are partial and linked tasks were not all checked against Jira.* Click **Refresh** to try again.
- **Linked Tasks Missing in Jira** shows each task with its problem and a **View** button. The problems are: *Not found in Jira (deleted, or hidden from the integration user)*; *Moved in Jira to KEY-123, outside the linked space*; *Still in Jira as KEY-123, but no longer under the linked work item*; *Another Klient task is linked to the same Jira issue*; *The Jira id on this task is not valid*.
- While a background task sync is still writing tasks, a banner says *A task sync is running for this project. These lists are not final until it finishes.* with the sync's progress. When the sync ends, it says *The task sync has finished. Use Refresh to load the final lists.*
- A task with auto-sync off is not checked by syncs; its **Last Synced** shows the time it was last synced itself. The work type is shown as a coloured badge.
- Each list draws its first 200 rows and adds 200 more each time you scroll to the end of the list. A line above the list says, for example, *Showing the first 200 of 3,412. Scroll down the list to show more.*
- The Task Summary in the project record's **Jira Sync** action behaves the same way.

### 1.12 Project Summary modal

Read-only view of a Jira project's details and the Jira fields available for mapping, opened with the **Summary** button on a project row.

**Project Details** shows Project Name, Project Key, Project Type Key, Project Category, Style, Lead Display Name and Lead Account ID. Below it, **Standard Fields** and **Custom Fields** tables list each Jira field with Field Name, Field ID, Type, Required and Mapped Field (the Klient field it is mapped to through an Account Code Mapping, if any).

- The field lists combine three Jira sources (the create screens, the field catalog, and a sample of real issues), so custom fields created inline in Jira appear too.
- Each field's data type helps you choose the matching Klient field type for an Account Code Mapping (see 4.1).
- For a project linked to one work item, Summary shows the details of the Jira project the work item belongs to.
- When several mappings exist for a Jira field, **Mapped Field** shows the Klient field of the mapping that applies to that Jira space (see 4.12).

### 1.13 Parent/child hierarchy preservation (two-pass sync)

Preserves Jira's hierarchical work-item structure inside Klient.

The sync runs in two passes: pass one creates every task with basic fields; pass two updates each child task's **Parent Task** lookup. Re-running **Sync Tasks** repairs any missing parent links for previously imported tasks.

- Sub-task under parent issue: Klient task with Parent Task field populated.
- Story under Epic: Klient task with Parent Task pointing to the Epic task.
- If a parent issue does not exist in Klient, the child is created without a parent reference.
- For a project linked to one work item, the sync walks the tree one level at a time, so parents are always created before their children.

### 1.14 Issue Type auto-detection (Task / Epic / Sub-task)

Inbound issue type is read from Jira; outbound type is auto-detected from the Klient task's shape.

Auto-detection priority order, used when the task's **Jira Issue Type** is blank when its Jira issue is created:

1. Explicit value in **Jira Issue Type** wins.
2. If **Krow__Parent_Track__c** contains a comma, Sub-task.
3. If **Krow__Project_Phase__c** = true with no parent task, Epic.
4. Otherwise, Task (default).

Supported types: Task, Epic, Story, Bug, Sub-task, Improvement, New Feature.

### 1.15 Automatic Task Assignment creation when assignee matched

Creates Task Assignment records during inbound sync when the Jira issue has an assignee.

For each imported issue with an assignee, the connector looks up a Project Resource whose **Jira Username** holds the assignee's Jira account ID. If found, it creates a Task Assignment linking the new task to that Project Resource. If no match exists, the task is created without an assignment. The Jira reporter becomes the task owner when matched the same way (see 6.4).

- Task Assignments are created by **Sync All Tasks**, by the single-issue **Sync** in the Task Summary, and by scheduled auto-sync runs.
- Outbound sync does not create Task Assignments; it reads the existing one to set the Jira assignee when the issue is created (see 6.5).
- If Klient refuses a Task Assignment, for example when the assignee's Project Resource has no Project Role, the task is still created and only that assignment is skipped. The other assignments of the same sync are saved, and the result says so with Klient's reason: *Task sync completed. Created: 10, Updated: 0, Unchanged: 0, Skipped: 0. 1 assignee not set (A Role is required when assigning a resource to a task.)*
- **Sync All Tasks** shows this in the project's **Sync Message**; syncing one task and adding selected work items show it as a warning.
- An assignee with no matching Project Resource gets no Task Assignment and is not reported.

### 1.16 Link a project to one Jira work item

Links a Klient project to a single Jira work item, typically an Epic, instead of a whole Jira project.

#### What it does

Pairs a Klient project with one work item of any type except a sub-task. Several Klient projects can each be linked to a different work item of the same Jira project. Task sync then brings in only the work items under the linked one. The link is stored in the project's **JIRA Issue ID**, **JIRA Issue Key**, **JIRA Issue Type** and **JIRA Issue URL** fields (see 8.8).

#### Who it's for

Project Managers whose Jira project holds work for several clients or engagements, each tracked under its own Epic.

#### Why use it

Matches Klient's one-project-per-engagement model to Jira setups where one Jira project holds many engagements, without changing anything in Jira.

#### How to Use It

1. To create a new Klient project from a work item: on the **Klient Jira Sync** tab click **Sync Now**, choose **One top-level work item in it (e.g. an Epic)**, click **Next: Choose Work Item**, select the item and click **Create Klient Project**. The new project takes the item's summary as its name and its description.
2. To link an existing Klient project: use **Link to Existing** (see 1.9) or the **Link Jira Project** button on the project record (see 7.4), choose **Link to one top-level work item in it (e.g. an Epic)**, click **Next: Choose Work Item**, select the item and click **Link Work Item**.
3. In the work item list, use **Search Work Items** (summary, or a key such as ABC-12), the **Work Types** buttons, and the **Show sub-level work items** toggle to find the item.
4. Click **Sync Tasks** → **Sync All Tasks** to import the work items under it.

#### Tips

- Top-level work items (ones with no parent) are listed by default. Turn on **Show sub-level work items (items under another item, such as under an Epic)** to pick an item that sits under another one; a **Parent** column then appears.
- The **Linked Klient Project** column shows items already linked to a Klient project.
- A link is refused when the work item is already linked, when it sits under (or above) a work item linked to another Klient project, or when its Jira project is linked as a whole to a Klient project. Sub-tasks can't be linked.
- Work type icons come from Jira. On the Klient Jira Sync tab they appear only after an administrator adds a Trusted URL (see 9.9).

### 1.17 Sync rules for work-item-linked projects

What syncs, and what never changes in Jira, when a Klient project is linked to one work item.

- **Sync scope:Sync All Tasks**, the Task Summary and scheduled auto-sync import everything under the linked item: its children, their children and sub-tasks. The linked item itself is not imported as a task.
- **Scope source:** the scope always comes from the link stored on the Klient project, so a sync can never reach issues outside the linked item.
- **No project changes in Jira:** Klient never creates, renames or deletes the Jira project for this Klient project. Project changes are not sent; the Sync Message reads *Project is linked to a Jira work item - project changes are not sent to Jira*. **Enable Jira Project Delete** never applies to it.
- **Klient-created tasks:** tasks created in Klient are not created in Jira. The task's Sync Message reads *Project is linked to a Jira work item - create the issue in Jira*. Create the work item in Jira under the linked item, then sync.
- **Imported tasks:** tasks imported from under the item behave like any other synced task: **Update Task In Jira**, Chatter sync and per-task Auto-Sync apply to them.
- **Auto-sync:** the project field refresh (see 3.10) is skipped, because the Jira project's description and URL describe the whole Jira project, not this Klient project.

### 1.18 Jira Sync Page Tabs

The three tabs of the Klient Jira Sync page: **Full Sync**, **Selected Work Items** and **Scheduled Job**.

#### What it does

Splits the page by the way a Klient project syncs. **Full Sync** serves projects linked to a whole Jira space (project) or to one work item. **Selected Work Items** serves projects that sync only the work items picked by hand. **Scheduled Job** shows and manages the auto-sync schedule.

#### Who it's for

Project Managers and Administrators.

#### Why use it

There are two ways to sync a Klient project, a whole Jira space or work item, or only the picked work items, and one schedule that serves both.

#### How to Use It

1. Open the App Launcher, search for **Klient Jira Sync** and open it.
2. **Full Sync**: search Jira projects, sync or link them, and work in the **Projects Already Synced** table (see 1.1).
3. **Selected Work Items**: see the Klient projects that use selected work items, and search for another project to set up (see 1.19).
4. **Scheduled Job**: see the schedule status, with **Every 15 Minutes**, **Hourly**, **Unschedule All** and **Run Now** (see 3.3).

#### Tips

- On the **Full Sync** tab, a Jira space that already has work items synced one by one shows **Selected work items: N**. Click it to open the **Selected Work Items** tab.
- Auto-Sync runs on the one schedule for every project that has it turned on, on both tabs.

### 1.19 Selected Work Items

A Klient project that holds only the Jira work items picked by hand.

#### What it does

Each task is linked to its own Jira work item, from any Jira space; the project itself is not linked to a Jira space or work item. The same work item can have a task in several Klient projects. A refresh, manual or scheduled, updates the picked tasks and never imports anything else.

#### Who it's for

Project Managers and Project Owners.

#### Why use it

Linking a whole space or epic would import work that does not belong to the Klient project.

Start from the **Selected Work Items** tab (see 1.18) or from the **Jira Sync** action on a project with no Jira link (see 7.1). Full details: [Jira Sync - Selected Work Items - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiTl0AI).

## 2. Outbound Sync (Klient to Jira)

Push Klient project and task changes to Jira automatically when records are saved, controlled by per-record checkboxes.

### 2.1 Project outbound sync (on Project create, update and delete)

The automation that sends Klient project changes to Jira.

#### What it does

Runs after a **Project** is created, updated or deleted. When **Create Project in JIRA** is checked, it creates the Jira project in the background. Later changes to the project name or description are sent to the linked Jira project. Deleting the Klient project deletes the Jira project only when **Enable Jira Project Delete** is on (see 9.8).

#### Who it's for

Project Managers; Administrators who configure the integration.

#### Why use it

No manual action is needed after the checkbox is set. Project edits in Klient reach Jira automatically.

#### How to Use It

1. Confirm **Enable Jira Integration** is on in **Krow User Configuration** (see 9.3).
2. Open or create a Klient **Project** record.
3. Check **Create Project in JIRA** and save.
4. Review the project's **Sync Message** for the result.

#### Tips

- The Jira project key is auto-generated as *K + last 9 characters of the Salesforce ID*.
- The project owner needs a Project Resource with a Jira account ID in **Jira Username**; it becomes the Jira project lead.
- A project linked to one Jira work item is never sent: no Jira project is created for it, and renaming or deleting it never changes Jira (see 1.17).
- Changes that came from Jira through a sync are not sent back to Jira.
- While **Enable Jira Integration** is off, checking **Create Project in JIRA** is blocked with the error *Jira Integration is not enabled.*

### 2.2 Task outbound sync (on Task create, update and delete)

The automation that sends Klient task changes to Jira.

#### What it does

Runs after a **Task** is created, updated or deleted. It creates the Jira issue when **Create Task In Jira** is checked. On a task with a Jira issue and **Update Task In Jira** on, it watches Name, Description, Due Date and Status, plus any Klient field used in an Account Code Mapping with direction **Klient to Jira** or **Both**, and sends only the watched fields that changed. Deleting a task deletes its Jira issue only when **Enable Jira Issue Delete** is on (see 9.4), and not while another Klient task is still linked to the same issue.

#### Who it's for

Project Managers and Team Leads who maintain task records in Klient.

#### Why use it

Keeps Jira current as task fields evolve, without users opening Jira.

#### How to Use It

1. Open a task already linked to Jira (its **Jira Task Id** is populated).
2. Check **Update Task In Jira**.
3. Edit a watched field and save.
4. The change is sent in the background; review the task's **Sync Message** for status.

#### Tips

- Status and Priority are sent only through an Account Code Mapping with picklist value translation (see 4.3).
- Assignee and reporter are set only when the Jira issue is created; saving a task never sends them (see 6.5).
- A mapped field that the person saving the task can't read is left out of what is sent.

### 2.3 Create Project in JIRA checkbox

Per-project opt-in for outbound sync.

Field: **Krow__Create_Project_in_JIRA__c**. When checked and the project is saved, a Jira project is created, and its key, ID and URL are written back to the Klient record. Later changes to the project name or description are sent to Jira. It has no effect on a project linked to one Jira work item, and it can't be checked while **Enable Jira Integration** is off.

### 2.4 Create Task In Jira checkbox

Per-task opt-in for outbound issue creation.

Field: **Krow__Create_Task_In_Jira__c**. The parent project must already be linked to a Jira project. On save, a Jira issue is created with the auto-detected issue type (see 1.14), and **Jira Task Id**, **Jira Issue Key** and **Jira Issue URL** are written back to the task. The assignee and reporter are set at this point (see 6.5).

- In a project linked to one Jira work item, no issue is created. The task's Sync Message reads *Project is linked to a Jira work item - create the issue in Jira*.
- The checkbox can't be checked while **Enable Jira Integration** is off.

### 2.5 Update Task In Jira checkbox (Klient to Jira updates)

Per-task opt-in for ongoing outbound updates after the issue exists in Jira.

#### What it does

Field: **Update_Task_In_Jira__c**. When checked on a task with a Jira issue, a save that changes Name, Description, Due Date, Status or a Klient-to-Jira mapped field sends only those changed fields to Jira. Fields you did not change are not sent, so Jira-side edits to them are not overwritten.

#### Who it's for

Project Managers who maintain Klient as the primary workspace and need Jira kept in step.

#### Why use it

Avoids the duplicate-data-entry overhead of updating two systems by hand.

#### How to Use It

1. Confirm the task has **Jira Task Id** populated.
2. Check **Update Task In Jira** and save.
3. Edit the fields you want to change and save.
4. Each save sends the changed fields to Jira; check the task's **Sync Message**.

#### Tips

- Changing the task's Task Assignment does not change the Jira assignee.
- If the status can't move to the mapped Jira status, the other fields are still updated and a *Status transition skipped* note is written; a workflow mismatch never blocks a save.

### 2.6 Cascading delete opt-ins (Enable Jira Issue Delete and Enable Jira Project Delete)

Off-by-default cascade from Klient delete to Jira delete.

Two settings in the **Krow User Configuration** custom setting control it. **Enable Jira Issue Delete** (**Enable_Jira_Issue_Delete__c**) covers tasks: when on, deleting a Klient task also deletes its linked Jira issue. A Jira issue is not deleted while another Klient task is still linked to it, which happens with selected work items (see 1.19); it is deleted only with its last linked task. **Enable Jira Project Delete** (**Enable_Jira_Project_Delete__c**) covers projects: when on, deleting a Klient project also deletes its linked Jira project and every issue in it. Both are off by default, and Klient deletions then leave Jira untouched. Deleting a project linked to one Jira work item never deletes anything in Jira. Enable Jira Issue Delete still applies to the tasks of such a project.

### 2.7 Two-call assignee/reporter pattern

Ensures assignee and reporter are set reliably even when Jira's create screen omits them.

When a Jira issue is created from Klient, the connector creates the issue with summary, description and core fields, then sends a follow-up update that sets *assignee* and *reporter* by account ID. This happens only when the issue is created (by **Create Task In Jira** or the Task Summary **Sync** push); later task saves never send the assignee or reporter.

### 2.8 Push a Klient task to Jira from the Task Summary

Creates one Klient task in Jira on demand, from the **New Tasks in Klient** list.

The Task Summary (see 1.11) lists the project's Klient tasks that have no Jira issue yet, with Task Name, Task Owner and Task Assignee. Clicking **Sync** on a row creates the Jira issue the same way **Create Task In Jira** does, including the assignee and reporter, and confirms with *Task "<name>" synced to Jira successfully*.

- A task that already has a Jira issue is refused (*Task already has a Jira ID*), so this push only ever creates issues.
- You need edit access to the task. Mapped fields you can't read are left out.
- In a project linked to one Jira work item, no issue is created (see 1.17).

## 3. Auto-Sync Scheduler

Run inbound sync on a schedule so Klient picks up new and updated Jira issues without manual clicks.

### 3.1 Auto-sync scheduler

The scheduled job that drives recurring auto-sync.

#### What it does

Each run finds up to 200 Klient projects with **Jira Auto Sync Enabled** on that are linked to a Jira project or to one work item, refreshes each project, and syncs its tasks the same way as **Sync All Tasks**. For a project that uses selected work items, the run updates the picked tasks and never imports another work item (see 1.19). Runs do nothing while **Enable Jira Integration** is off.

#### Who it's for

Administrators with the **Klient Jira Sync Admin** permission set (or Modify All Data) who set up recurring synchronization.

#### Why use it

Keeps Klient task lists current without anyone clicking **Sync Tasks**.

#### How to Use It

1. On the **Klient Jira Sync** page, open the **Scheduled Job** tab.
2. Click **Every 15 Minutes** or **Hourly**.
3. Alternatively, an administrator can run one of these lines in Anonymous Apex (Developer Console → Debug → Open Execute Anonymous Window):

`Klient_JiraSync.JiraSyncScheduler.scheduleEvery15Minutes();`

`Klient_JiraSync.JiraSyncScheduler.scheduleHourly();`

`Klient_JiraSync.JiraSyncScheduler.unscheduleAll();`

Verify the jobs in Setup → **Scheduled Jobs**; they are named *Jira Auto Sync :00*, *:15*, *:30* and *:45*, or *Jira Auto Sync Hourly*.

#### Tips

- New Jira issues are always imported; existing tasks are updated from Jira only when their Auto-Sync is on (see 3.9).
- A project whose user-started task sync is still running is skipped for that run (see 3.13).
- Running Anonymous Apex requires the Author Apex permission.

### 3.2 One project per background job (chained)

Each auto-synced project is processed in its own background job, and each job starts the next one when it finishes.

#### What it does

Processes one project at a time: first it reads the project's details from Jira, then it saves them and starts the project's task sync. When that job finishes, the next project's job starts in a fresh transaction, so a long list of projects is not cut short by Salesforce per-job limits.

#### Who it's for

Administrators (transparent to end users).

#### Why use it

Orgs with many auto-synced projects get every project processed in each scheduled run, not just the first few.

#### How to Use It

1. No setup beyond enabling per-project auto-sync (see 3.8).
2. Monitor progress through each project's **Jira Last Auto Sync** and **Sync Message**, or in Setup → **Apex Jobs**.

### 3.3 Scheduled Job Status

The **Scheduled Job** tab of the Klient Jira Sync page (see 1.18). It shows the current scheduled jobs and, for administrators, the scheduling controls.

A table lists each scheduled job with Job Name, State, Last Run and Next Run. Users with the **Klient Jira Sync Admin** permission set (or Modify All Data) see **Every 15 Minutes** and **Hourly** when no jobs exist, **Unschedule All** when jobs exist, and **Run Now**. Other users see the status only, with the message *Ask an administrator with the Klient Jira Sync Admin permission set to set up the schedule.*

- If a user without the permission tries to change the schedule, the error reads *You need the Manage Jira Sync Schedule permission (Klient Jira Sync Admin permission set) to change the sync schedule.*
- Viewing and unscheduling still work while **Enable Jira Integration** is off.

### 3.4 Every 15 Minutes button

One-click setup that creates four scheduled jobs (at :00, :15, :30 and :45 past the hour) so auto-sync runs every quarter-hour. It replaces any existing auto-sync jobs. Shown only to users with **Klient Jira Sync Admin** or Modify All Data.

### 3.5 Hourly button

One-click setup that creates a single scheduled job running at the top of every hour, replacing any existing auto-sync jobs. Use this in lower-volume orgs where a 15-minute cadence is unnecessary. Shown only to users with **Klient Jira Sync Admin** or Modify All Data.

### 3.6 Unschedule All button

Removes every scheduled auto-sync job, after a confirmation. The tab asks, for example, *Remove all 4 scheduled sync jobs?* and says that auto-sync stops for every project until a schedule is set up again. Click **Unschedule** to confirm, or **Keep Schedule** to cancel. Shown to users with **Klient Jira Sync Admin** or Modify All Data when at least one job is active.

### 3.7 Run Now button

Starts an auto-sync run immediately without waiting for the schedule, useful for testing. Shown only to users with **Klient Jira Sync Admin** or Modify All Data.

The Anonymous Apex equivalent is:

`Klient_JiraSync.JiraSyncScheduler.runNow();`

### 3.8 Per-project Auto-Sync toggle

Project-level opt-in for the auto-sync scheduler.

#### What it does

Sets **Jira_Auto_Sync_Enabled__c** on the Klient project. The scheduler only processes projects where this is on.

#### Who it's for

Project Managers who choose which projects participate in recurring sync.

#### Why use it

Limits auto-sync scope to active projects, leaving archived or one-off projects untouched.

#### How to Use It

1. On the Klient Jira Sync tab, find the project in **Projects Already Synced**.
2. Flip the **Auto-Sync** toggle in the row.
3. The message *Auto-sync enabled for this project* (or disabled) confirms the setting was saved.

#### Tips

- The same setting is available as **Project Auto-Sync** in the Task Summary header (see 3.12) and as the **Auto-Sync** toggle in the project record's **Jira Sync** action (see 7.1).
- The **Last Auto-Sync** column of the table shows when the project last auto-synced, and a notice appears above the table when no schedule is set up (see 1.5).

### 3.9 Per-task Auto-Sync toggle

Task-level setting inside the Task Summary that decides whether an existing task is updated from Jira.

Each row in **Already Synced Issues** has an **Auto-Sync** toggle, and the header **Auto-Sync All** toggle sets it for every synced task at once. When a task's toggle is on, **Sync All Tasks** and scheduled auto-sync update it from Jira; when it is off, the task is counted as Skipped. New Jira issues are always imported, whatever the toggles say. The task toggles are disabled while **Project Auto-Sync** is off.

### 3.10 Project field auto-refresh during auto-sync

Each scheduled run refreshes the Klient project's Description, Jira project key and Jira Project URL from Jira, and saves them only when they differ. The project owner is not changed by auto-sync. The refresh is skipped for projects linked to one work item (see 1.17).

### 3.11 Last Auto Sync timestamp tracking

Every scheduled run stamps **Jira_Last_Auto_Sync__c** on each project it processes. A task's stamp changes only when the run creates the task or actually changes it, so the task stamp shows when Jira last changed something in Klient.

### 3.12 Project Auto-Sync toggle in Task Summary

Header toggle in the Task Summary that turns auto-sync on or off for the whole project.

#### What it does

**Project Auto-Sync** sets the same project setting as the row toggle in **Projects Already Synced** (see 3.8). While it is off, **Auto-Sync All** and the per-task **Auto-Sync** toggles are disabled.

#### Who it's for

Project Managers reviewing a project's tasks.

#### Why use it

Turn on auto-sync and choose the tasks it updates in one place, without going back to the project list.

#### How to Use It

1. Open the Task Summary (**Sync Tasks** → **Sync Specific Task**, or **Jira Sync** on the project record).
2. Turn on **Project Auto-Sync** in the header.
3. Turn on **Auto-Sync All**, or the toggles of individual tasks, to have those tasks updated from Jira.

### 3.13 One task sync per project

Only one task sync can run for a project at a time, so the same Jira issues are never imported twice.

- Starting **Sync All Tasks** while another task sync is running for that project shows *A task sync is already running for this project. Try again once it finishes.*
- A scheduled run skips the project's task sync while a user-started task sync is still running on it.
- A sync that stops reporting progress for 15 minutes no longer blocks the project, so a new sync can start.

## 4. Field Mapping

Configure how Klient and Jira task fields translate to each other for both standard and custom fields.

### 4.1 Account Code Mapping records for custom field mapping

The single configuration object that drives custom and standard field mapping in both directions.

#### What it does

Each **Krow__Account_Code_Mapping__c** row binds a Jira field (by ID, e.g. `customfield_10042`) to a Klient task field (by API name). Only mappings whose **Klient Object** is **Krow__Task__c** are used. The **Jira Sync Direction** picklist decides which way values flow.

#### Who it's for

Administrators configuring how data moves between Klient and Jira.

#### Why use it

A single declarative record extends the connector to any custom field combination without code changes.

#### How to Use It

1. Open App Launcher and select **Account Code Mappings**.
2. Click **New**.
3. Set **Klient Object** to **Krow__Task__c**.
4. Set **Accounting System Field API Name** to the Jira field ID, for example `customfield_10042`, `priority` or `status`. The Project Summary lists every Jira field ID (see 1.12).
5. Set **Klient Field API Name** to the target Klient field's API name.
6. Pick a **Jira Sync Direction**.
7. (Optional) Populate **Jira Picklist Value Mapping** for value translation, and **Region** / **Practice** to scope the mapping. Fill **Jira Space Keys** to limit it to specific Jira spaces (see 4.12).
8. Save; new mappings apply to the next task save or sync.

#### Tips

- The Jira fields of Account Code Mappings (Jira Sync Direction, Region, Practice, Jira Picklist Value Mapping, Jira Space Keys) are read-only with the **Klient Jira Sync** permission set. Editing them needs **Klient Jira Sync Admin** (see 9.7) or a System Administrator.
- Use **Region** and **Practice** for scoped mappings (see 4.5 and 4.6).

### 4.2 Jira Sync Direction picklist

Direction flag that decides how an Account Code Mapping flows.

Field: **Jira_Sync_Direction__c**. Values:

- **Both**: bidirectional sync (default).
- **Klient to Jira**: outbound only.
- **Jira to Klient**: inbound only.

A Klient field in a **Both** or **Klient to Jira** mapping is also watched on task save, so changing it sends the new value to Jira when **Update Task In Jira** is on (see 2.5).

### 4.3 Jira Picklist Value Mapping long-text field

Free-form picklist value translation table on Account Code Mapping records.

#### What it does

The **Jira_Picklist_Value_Mapping__c** long-text field accepts one translation per line in three forms (see 4.4). The first matching line wins. Lines starting with `#` are comments; blank lines are ignored. Applies only when the Klient field is a Picklist or Multipicklist; text, number and date fields pass through unchanged.

#### Who it's for

Administrators reconciling differing picklist value sets between Klient and Jira (Status, Priority, custom picklists).

#### Why use it

Lets each customer express their own picklist mapping without renaming values on either side, and supports many-to-one collapses for orgs with finer-grained values than Jira.

#### How to Use It

1. Open or create the relevant Account Code Mapping.
2. In **Jira Picklist Value Mapping**, enter one line per value pair, for example:

`Not Started => To Do`

1. To set the value Jira receives when the Klient field is blank, add a line with no Klient value:

`=> To Do`

1. To absorb a Jira value inbound only, use the arrow form:

`On Hold <- Blocked`

1. Save; the new mapping applies to the next task save or sync.

#### Tips

- Line order expresses the preferred inbound winner when multiple lines share a Jira value; reorder to change which Klient value wins.
- For Status sync, create an Account Code Mapping on the Jira `status` field with a picklist value mapping; without it, status is not synced (see 4.10).

### 4.4 Three line forms for translation

The three accepted shapes inside **Jira_Picklist_Value_Mapping__c**:

`Klient Value => Jira Value`

Bidirectional pair.

`=> Jira Value`

Outbound default when the Klient field is blank.

`Klient Value <- Jira Value`

Inbound-only absorption.

Match logic is line-order-aware on each side; first match wins.

### 4.5 Region scoping

Optional region filter on Account Code Mapping (**Jira_Region__c**) restricts the mapping to tasks of projects whose region matches.

### 4.6 Practice scoping

Optional practice filter on Account Code Mapping (**Jira_Practice__c**) restricts the mapping to tasks of projects whose practice matches.

### 4.7 Most-specific-wins resolution

When multiple Account Code Mappings for the same Jira field could apply (some scoped, some not), the most specific one wins.

Resolution order: a mapping scoped by both Region and Practice wins over one scoped by Region only or Practice only, which win over an unscoped default. Region-only and Practice-only mappings rank equal; when both match, the first-declared mapping wins. This lets one global default coexist with region- or practice-specific overrides. **Jira Space Keys** comes before Region and Practice, which decide only between mappings at the same space level (see 4.12).

### 4.8 Standard field outbound shapes

Built-in field handling that does not require Account Code Mappings.

The connector knows how to shape these Jira fields on outbound payloads:

- **summary**: plain string.
- **description**: Atlassian Document Format paragraph.
- **duedate**: ISO 8601 date (YYYY-MM-DD).
- **priority**: object with `name`.
- **labels**: array of strings.
- **assignee**, **reporter**: object with `accountId`, set only when the issue is created (see 2.7).
- **issuetype**: object with `name`.
- **parent**: object with `key`.

### 4.9 Custom field handling (customfield_*)

Any Jira custom field ID (`customfield_10001`, etc.) can be mapped through Account Code Mapping. The connector reads the Jira field's data type and formats the value to match (string, number, date, option, array of options).

### 4.10 Many-to-one / one-to-many picklist translation

Multiple Klient values can collapse to a single Jira value, and a single Klient value can fan out to multiple Jira options on multipicklist fields.

For example, three Klient statuses can map to one Jira status, and one Klient label field can populate a Jira labels array containing several entries.

### 4.11 Empty-Klient default outbound

The `=> Jira Value` line form lets you choose what Jira receives when the Klient field is blank.

Without this default, blank Klient picklist values produce no Jira payload entry for that field; with it, Jira always receives a fallback option.

### 4.12 Field Mappings per Jira Space

Limits an Account Code Mapping to the work items of specific Jira spaces (projects).

#### What it does

The **Jira Space Keys** field (**Jira_Project_Keys__c**) on an Account Code Mapping holds the keys of the Jira spaces the mapping applies to. When several mappings exist for the same Jira field, one is chosen for each work item, from the space of that work item.

#### Who it's for

Administrators who maintain field mappings.

#### Why use it

Jira spaces often have different statuses or picklist values for the same field. One mapping per space, each with its own **Jira Picklist Value Mapping**, translates every space correctly.

#### What to Enter

- `TLE, REVQ`: the mapping applies to the work items of those spaces only. Separate keys with commas.
- `:TLE`: a colon before a key excludes that space, so the mapping applies to every space except TLE.
- Blank: the mapping applies to every space.

#### How to Use It

1. Once: Setup → Object Manager → **Account Code Mapping** → **Page Layouts** → add **Jira Space Keys** to the layout.
2. Open App Launcher, select **Account Code Mappings**, and open or create the mapping for the Jira field (see 4.1).
3. Fill **Jira Space Keys** with the space keys, and **Jira Picklist Value Mapping** with that space's values (see 4.3).
4. Save; the mapping applies from the next sync.

#### Tips

- **Which mapping wins:** one that names the work item's space, then one that only excludes other spaces, then one with **Jira Space Keys** blank. Region and Practice decide only between mappings of the same kind (see 4.7), and a remaining tie goes to the mapping created first.
- The space is decided per work item, read from its key (`TLE-9` is in `TLE`), not per Klient project. A project that holds work items of several spaces uses the right mapping for each task. If the space is not known, only mappings with the field blank apply.
- A mapping that lists other spaces is never used for a work item. Keep one mapping with the field blank if the other spaces should still sync that Jira field.
- The **Summary** of a Jira project shows, beside each Jira field, the Klient field of the mapping that applies to that space (see 1.12).
- The field is read-only with the **Klient Jira Sync** permission set. Editing it needs **Klient Jira Sync Admin** (see 9.7) or a System Administrator.

## 5. Chatter to Jira Comments

Push Salesforce Chatter discussion onto Jira issues so development teams see the same conversation.

### 5.1 Chatter post sync (task posts to Jira comments)

Syncs top-level Chatter posts on a task to its Jira issue.

#### What it does

When a Chatter post is added to a Klient task whose **Update Chatter to Jira** is checked, the post body is added to the task's Jira issue as a comment in Atlassian Document Format. HTML tags are stripped, entities decoded, and line breaks kept.

#### Who it's for

Project Managers, Team Members, and Consultants who collaborate in Klient.

#### Why use it

Keeps development teams informed of Klient-side discussions and maintains a complete audit trail in Jira.

#### How to Use It

1. Open a task already synced to Jira.
2. Check **Update Chatter to Jira** and save.
3. Post a Chatter message via the **Share** button on the task's Chatter tab.
4. The comment appears on the Jira issue shortly after.

#### Tips

- Comments are posted by the Jira service account of the **JIRA_API** Named Credential, not the original Chatter poster. Each comment starts with *Comment from Salesforce Chatter by* followed by the poster's name.
- If the poster has a Project Resource with a Jira account ID, the comment @mentions their Jira account instead of showing their name.

### 5.2 Chatter reply sync

Companion sync for replies to existing Chatter posts.

When a reply (comment) is added to a Chatter post on a task, the reply is added as a separate Jira comment with the same attribution rules.

### 5.3 Update Chatter to Jira per-task toggle

The per-task opt-in checkbox that gates Chatter sync.

Field: **Update_Chatter_to_Jira__c**. Chatter sync does nothing on tasks where this is unchecked.

### 5.4 @mention via Project Resource lookup

When the Chatter author's Salesforce user is linked to a Project Resource that has **Krow__Jira_Username__c** populated, the Jira comment includes a real @mention that pings the Jira user. Otherwise, the comment uses plain-text attribution.

### 5.5 HTML stripping and ADF formatting

Salesforce stores rich-text Chatter content as HTML; Jira expects Atlassian Document Format.

The sync strips HTML tags, converts `<br>` to newlines, decodes HTML entities (`&nbsp;`, `&amp;`, etc.), and wraps the result in an ADF paragraph before posting.

### 5.6 One-way only (Jira to Chatter not supported)

Chatter sync is one-directional. Comments added in Jira do not flow back into Salesforce Chatter; if you need to discuss in Jira, do so in Jira.

## 6. User Matching and Assignment

Resolve Project Resources to Jira account IDs so assignee, reporter, and Task Assignment sync work end-to-end.

### 6.1 Jira user matching (Match Project Resource with Jira User)

The matching action that finds a Project Resource's Jira account.

#### What it does

For a Project Resource, searches Jira users by the resource's name, prefers an exact display-name match, otherwise takes Jira's best result, and stores the Jira account ID in **Krow__Jira_Username__c**. It runs with the user's sharing, so the user needs access to the Project Resource.

#### Who it's for

Administrators preparing the org for assignment sync.

#### Why use it

Assignee, reporter and owner matching need a Jira account ID; this action finds it for you.

#### How to Use It

1. Open a Project Resource record.
2. Click **Match with Jira User** in the action bar (see 6.2).
3. Verify the populated **Jira Username** field.

#### Tips

- Run user matching for all active Project Resources before kicking off bulk task sync.
- The matching is also available in Flow Builder as the action **Match Project Resource with Jira User**, so you can build a flow for bulk runs.

### 6.2 Match with Jira User Quick Action on Project Resources

Per-record Quick Action that runs Jira user matching for a single Project Resource.

Available on Project Resource record pages once added to the page layout. It shows the matched Jira user, or the reason no match was found. Useful for ad-hoc onboarding of a new resource.

### 6.3 Jira Username field on Project Resource

The Jira account ID stored on each Project Resource.

Field: **Krow__Jira_Username__c**. Despite the name, the field stores the opaque Jira *account ID* (e.g. `557058:abc-123`), not a human-readable username. Required for assignee, reporter, owner, Task Assignment auto-create, and @mention behaviors.

### 6.4 Reporter mapping (Task Owner to Jira Reporter)

When a Jira issue is created from Klient, the Klient task owner is resolved through the owner's Project Resource to a Jira account ID and used as the issue's reporter. Inbound, the Jira reporter becomes the owner of the imported task when a Project Resource holds the reporter's account ID; otherwise the user running the sync owns it.

### 6.5 Task Assignment and Jira assignee

How Task Assignment records (**Krow__Task_Assignment__c**) and the Jira assignee relate in each direction.

#### What it does

Outbound: when a Jira issue is created from a Klient task, the connector reads the task's Task Assignment, resolves the linked Project Resource's Jira account ID, and sets it as the issue's **assignee**. Changing the Task Assignment later does not change the Jira assignee. Inbound: when an imported Jira issue has an assignee, the connector creates a Task Assignment linking the new task to the matched Project Resource (see 1.15).

#### Who it's for

Project Managers and Resource Managers tracking capacity in Klient.

#### Why use it

New Jira issues start with the right assignee, and imported work arrives in Klient already assigned for resource planning.

#### How to Use It

1. Populate **Jira Username** on every active Project Resource (see 6.1 and 6.2).
2. Sync tasks from Jira: Task Assignments are created automatically where assignees match.
3. For outbound: assign the Klient task before its Jira issue is created, then check **Create Task In Jira** (or click **Sync** in the Task Summary).

#### Tips

- If a task has several Task Assignments, one of them is used.
- To change the assignee of an existing Jira issue, change it in Jira.
- Give every Project Resource a **Project Role**: Klient PSA requires a role on a Task Assignment and takes it from the resource. An assignee that could not be set on import is reported in the sync result (see 1.15).

### 6.6 Owner fallback when no Task Assignment

If a task has no Task Assignment when its Jira issue is created, the task owner's Jira account is used as both assignee and reporter.

## 7. Quick Actions on Records

Surface Jira Sync from where the work happens: directly on Klient Project and Project Resource record pages.

### 7.1 Jira Sync Quick Action on Project

Per-project Quick Action that opens an in-record version of the Klient Jira Sync controls.

#### What it does

Adds a **Jira Sync** button to the Project record page action bar. Clicking it opens a window showing the linked Jira project or work item (with an **Open in Jira** link), the project's **Auto-Sync** toggle, **Summary** and **Sync Tasks**. On a project with no Jira link it offers two choices: **Sync a whole space or work item**, which points to the **Link Jira Project** button (see 7.4), and **Pick the work items yourself**, where **Use selected work items** switches the project to selected work items (see 1.19). On a project that uses selected work items, it opens the list of picked work items with **Project auto-sync**, **Add Jira work items** and **Refresh synced tasks**.

#### Who it's for

Project Managers and Administrators who want to stay on the project record.

#### Why use it

Avoids the round trip to the Klient Jira Sync tab for routine per-project operations.

#### How to Use It

1. Setup → Object Manager → **Project** (**Krow__Project__c**) → **Page Layouts**.
2. Edit the layout your team uses.
3. In **Mobile & Lightning Actions**, drag **Jira Sync** into **Salesforce Mobile and Lightning Experience Actions**.
4. Save the layout.
5. Open any Klient Project record and click **Jira Sync** in the action bar.
6. Toggle Auto-Sync, view the Summary, or click **Sync Tasks** → **Sync All Tasks** / **Sync Specific Task**.

### 7.2 Sync From Jira Quick Action on Project

Opens the full Klient Jira Sync page (see 1.1) from Projects, without going to the tab.

**Sync From Jira** is available as a Project action and as a list view button on Projects. Both open the complete project-sync page in a window, where you can search Jira, import or link projects, and sync tasks. Use it when a Project Manager has just made changes in Jira and wants to bring them into Klient right away. For per-project controls on a record, use **Jira Sync** (see 7.1).

### 7.3 Match with Jira User Quick Action on Project Resource

The Project Resource Quick Action that runs Jira user matching for that single record (see 6.1 and 6.2).

### 7.4 Link Jira Project button on Project

Record-page button that links the current Klient project to a whole Jira project or to one work item in it.

#### What it does

Opens a window to search Jira projects by name or key, pick one, and choose **Link to the whole Jira project** (**Link Project**) or **Link to one top-level work item in it (e.g. an Epic)** (**Next: Choose Work Item**, then **Link Work Item**). The work item list has a search box, **Work Types** filter buttons, the **Show sub-level work items** toggle, and a **Linked Klient Project** column.

#### Who it's for

Project Managers linking an existing Klient project to Jira from the project itself.

#### Why use it

Links a project in one step from its own record, before any sync operations.

#### How to Use It

1. Add the **Link Jira Project** button to the Project page layout (see 9.6).
2. Open the Klient project and click **Link Jira Project**.
3. Search with **Search Jira Projects** and select the Jira project.
4. Choose how to link, then click **Link Project**, or click **Next: Choose Work Item**, select the item and click **Link Work Item**. **Back** returns to the project list.
5. Use **Jira Sync** → **Sync Tasks** to import the tasks.

#### Tips

- If the project is already linked, the window shows *Already Linked* with the Jira project or work item key.
- Refusals and errors appear inside the window, for example when the work item is already linked to another Klient project.
- A Jira project linked as a whole to another Klient project is not offered, so its work items can't be linked separately.
- The button shows Jira work type icons without any Trusted URL setup.

## 8. URL Backfill and Reference Fields

Make Jira records discoverable from Klient with clickable URLs, issue keys, and one-shot backfill for historical data.

### 8.1 Jira URL backfill batch

One-shot batch job that fills or corrects Jira URL fields on existing Klient records.

#### What it does

Goes through Klient projects that have a Jira project key and tasks that have a Jira issue key, and rebuilds **Jira Project URL** and **Jira Issue URL** from the **Jira Base URL** setting when the stored URL is missing or wrong. It does not call Jira. It runs with the sharing and field access of the administrator who starts it.

#### Who it's for

Administrators upgrading an org that synced records before the URL fields existed, or after changing the Jira Base URL.

#### Why use it

Backfills historical records in one job so users can click straight to Jira from any project or task page.

#### How to Use It

1. Set **Jira Base URL** first (see 9.5); the batch refuses to run without it.
2. As a System Administrator, open Developer Console → Debug → **Open Execute Anonymous Window**.
3. Run one of these lines (projects and tasks, projects only, or tasks only):

`Database.executeBatch(new Klient_JiraSync.JiraUrlBackfillBatch(), 200);`

`Database.executeBatch(new Klient_JiraSync.JiraUrlBackfillBatch('project'), 200);`

`Database.executeBatch(new Klient_JiraSync.JiraUrlBackfillBatch('task'), 200);`

Monitor the job in Setup → **Apex Jobs**.

#### Tips

- Records the starting user can't see are left out, and fields they can't edit make that update fail. Run it as a System Administrator to cover every record.

### 8.2 URL transformation (API URL to browse URL)

Jira's REST API returns API addresses for projects and issues; users want the page they open in Jira.

The connector builds clickable links from the **Jira Base URL** setting before storing them, so every link opens the Jira page rather than a JSON document:

`https://yourcompany.atlassian.net/jira/core/projects/ABC`

`https://yourcompany.atlassian.net/browse/ABC-123`

The first form is used for **Jira Project URL**, the second for **Jira Issue URL** and **JIRA Issue URL**. Links open only http and https addresses.

### 8.3 Jira Project URL on Project

URL field on the Klient project linking directly to the Jira project's page.

Field: **Jira_Project_URL__c**. Populated automatically when a whole Jira project is imported with Sync Now or linked, and refreshed by auto-sync. Projects linked to one work item use **JIRA Issue URL** instead (see 8.8).

### 8.4 Jira Issue Key on Task (e.g., ABC-123)

Text field on **Krow__Task__c** storing the Jira issue key.

Field: **Jira_Issue_Key__c**. Useful for cross-referencing in reports, list views, and global search.

### 8.5 Jira Issue URL on Task

URL field on **Krow__Task__c** linking to the Jira issue's page.

Field: **Jira_Issue_URL__c**. Populated automatically during task sync (inbound and outbound).

### 8.6 Krow Sync Message on Project and Task

Long-text field on both Project and Task that captures the result of the most recent sync attempt.

Field: **Krow__Sync_Message__c**. Includes task sync totals, status transitions skipped, callout errors, and success confirmations. Add this field to page layouts so users can self-diagnose without opening debug logs.

### 8.7 Jira Last Auto Sync timestamp on Project and Task

DateTime field on Project and Task recording when auto-sync last processed the project, or last created or changed the task.

Field: **Jira_Last_Auto_Sync__c**. Use it in reports to monitor freshness across the portfolio (see 3.11).

### 8.8 JIRA Issue ID, Key, Type and URL on Project

The fields that hold a project's link to one Jira work item.

Fields: **JIRA Issue ID** (**JIRA_Issue_ID__c**), **JIRA Issue Key** (**JIRA_Issue_Key__c**), **JIRA Issue Type** (**JIRA_Issue_Type__c**) and **JIRA Issue URL** (**JIRA_Issue_URL__c**). They are filled when a project is created from, or linked to, one work item (see 1.16), for example key *ABC-42*, type *Epic*. A project linked to a whole Jira project uses **JIRA Project ID**, **JIRA Project Key** and **Jira Project URL** instead; a project never has both.

- Add JIRA Issue Key, JIRA Issue Type and JIRA Issue URL to the Project page layout so users can see the link (see 9.6).

## 9. Administration and Configuration

Connect the org to Jira, gate the integration with settings, and grant access through permission sets.

### 9.1 Named Credential JIRA_API setup

The Salesforce Named Credential that holds the Jira endpoint and credentials.

#### What it does

Every call to Jira goes through the **JIRA_API** Named Credential, which reaches Jira Cloud REST API v3 through the Atlassian API gateway using a Jira service account and its API token.

#### Who it's for

Administrators performing initial setup.

#### Why use it

Keeps the Jira credentials in one secure place in Salesforce, out of code and user records.

#### How to Use It

1. In Jira, create a service account (Atlassian Administration → Directory → Service accounts) and an API token with scopes for it.
2. Find your Jira Cloud ID: while logged in to Jira, open the address below (with your site name) and copy the `cloudId` value.

`https://yourcompany.atlassian.net/_edge/tenant_info`

1. Setup → **Named Credentials** → open the dropdown next to **New** and choose **New Legacy**.
2. Label and Name: **JIRA_API** (the name must be exactly this).
3. URL: the address below, with your Cloud ID in place of `<cloud_id>`:

`https://api.atlassian.com/ex/jira/<cloud_id>/`

1. Identity Type: **Named Principal**. Authentication Protocol: **Password Authentication**.
2. Username: the service account's email address. Password: the service account's API token with scopes.
3. Check **Generate Authorization Header** and save.
4. Test with **Search Jira Projects** on the Klient Jira Sync tab.

#### Tips

- The Cloud ID goes in the Named Credential URL, not in a custom setting. The Jira site address goes in **Jira Base URL** (see 9.5).

### 9.2 Klient Jira Sync permission set

The permission set that grants access to Jira Sync objects, fields, and pages.

Assign the **Klient Jira Sync** permission set to every user who should use the Klient Jira Sync tab, see the record actions and buttons, or trigger outbound sync from records. It grants the tab, the Jira fields on Projects and Tasks, the package's pages, and read-only access to the Jira settings and to the Jira fields of Account Code Mappings. Assign it through Setup → Permission Sets → **Klient Jira Sync** → Manage Assignments.

- Users also need the Klient PSA permission sets for Projects, Tasks, Task Assignments and Project Resources, and edit access to the projects and tasks they sync.
- People who manage the sync schedule or edit Jira settings also need **Klient Jira Sync Admin** (see 9.7).

### 9.3 Enable Jira Integration master kill switch

The integration-wide on/off toggle.

Custom setting: **Krow__Krow_User_Configuration__c.Krow__Enable_Jira_Integration__c** (Setup → Custom Settings → **Krow User Configuration** → Manage). When it is off, everything stops:

- Project, task and Chatter changes are not sent to Jira.
- The Klient Jira Sync tab and the Jira Sync action show *Jira Integration is Not Enabled*, and every sync action is refused.
- Scheduled runs do nothing. Viewing and unscheduling jobs still work.
- **Create Project in JIRA** and **Create Task In Jira** can't be checked.

### 9.4 Enable Jira Issue Delete cascading delete opt-in

Opt-in toggle for cascading Klient task deletes to Jira.

Custom setting: **Krow__Krow_User_Configuration__c.Enable_Jira_Issue_Delete__c**. Covers tasks only: when on, deleting a Klient task also deletes its linked Jira issue, unless another Klient task is still linked to that issue (see 2.6). Defaults to off so accidental task deletions in Klient cannot wipe out Jira issues. Turn on only when Klient is the unambiguous system of record. For projects, see 9.8. Editing it needs **Klient Jira Sync Admin** or a System Administrator.

### 9.5 Jira Base URL on Krow Configuration

Your Jira site address, used to build the clickable Jira links (see 8.2).

Set **Jira Base URL** (**Jira_Base_URL__c**) in Setup → Custom Settings → **Krow Configuration** → Manage → Organization Defaults to the address you open Jira at, with no path, for example:

`https://yourcompany.atlassian.net`

- Use the Jira site address, not the `api.atlassian.com` address of the Named Credential.
- If it is blank, project links are not built, issue links may not open, and the URL backfill refuses to run.
- It is read-only with **Klient Jira Sync**; editing it needs **Klient Jira Sync Admin** or a System Administrator.

### 9.6 Page layout customization for Quick Actions

To make the Jira Sync, Sync From Jira, Link Jira Project and Match with Jira User actions visible, add them to the appropriate page layouts.

Setup → Object Manager → **Project** or **Project Resource** → **Page Layouts** → edit each layout → **Mobile & Lightning Actions** → drag the action into the Salesforce Mobile and Lightning Experience Actions section → Save.

- On the Project layout, add **Jira Sync** and **Link Jira Project**, and the fields JIRA Issue Key, JIRA Issue Type and JIRA Issue URL alongside Jira Project URL.
- To show **Sync From Jira** on the Projects list, add it in Object Manager → **Project** → **List View Button Layout**.
- Add the **Klient Jira Sync** tab to your app's navigation: Setup → App Manager → edit the app → **Navigation Items**.

### 9.7 Klient Jira Sync Admin permission set

Second permission set for the people who run the integration org-wide.

#### What it does

Grants the **Manage Jira Sync Schedule** custom permission, which shows and allows **Every 15 Minutes**, **Hourly**, **Unschedule All** and **Run Now** on the Scheduled Job tab. It also grants edit access to Jira Base URL, Enable Jira Issue Delete, Enable Jira Project Delete and the Jira fields of Account Code Mappings, which **Klient Jira Sync** grants read-only.

#### Who it's for

Administrators who set up the schedule, the Jira settings or field mappings.

#### Why use it

Keeps org-wide actions, such as starting the schedule or allowing deletes in Jira, with a small group of administrators.

#### How to Use It

1. Setup → Permission Sets → **Klient Jira Sync Admin** → **Manage Assignments** → **Add Assignments**.
2. Select the administrators and click **Assign**. Assign it in addition to **Klient Jira Sync**.

#### Tips

- Users with Modify All Data (System Administrators) can manage the schedule without it.
- Users without it see the schedule status only, with *Ask an administrator with the Klient Jira Sync Admin permission set to set up the schedule.*

### 9.8 Enable Jira Project Delete cascading delete opt-in

Opt-in toggle for cascading Klient project deletes to Jira.

Custom setting: **Krow__Krow_User_Configuration__c.Enable_Jira_Project_Delete__c**. When on, deleting a Klient project also deletes its linked Jira project and every issue in it. Defaults to off, so deleting a Klient project leaves Jira untouched. It never applies to a project linked to one Jira work item. Editing it needs **Klient Jira Sync Admin** or a System Administrator.

### 9.9 Trusted URL for Jira work type icons

Optional setup that lets the Klient Jira Sync tab show Jira's work type icons.

When you link a Klient project to one work item, the work item list and the **Work Types** buttons show each work type's Jira icon. Inside Lightning Experience, Salesforce blocks images from Jira until you trust Jira's image address. Without this step everything still works; the icons are just not shown. The **Link Jira Project** button shows the icons either way.

1. Setup → **Trusted URLs** (called **CSP Trusted Sites** in older orgs) → **New Trusted URL**.
2. API Name: **Jira_Atlassian_API**. URL:

`https://api.atlassian.com`

1. CSP Context: **Lightning Experience Pages**. Under CSP Directives, select only **img-src (images)**. Save.

If the icons still don't show, add a second Trusted URL the same way for your Jira site address, again with only img-src selected:

`https://yourcompany.atlassian.net`

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Project Sync UI (Klient Jira Sync tab) | Inbound Sync | Browse Jira projects and trigger imports |
| 1.2 | Search Jira Projects button | Inbound Sync | Load unsynced Jira projects, 50 per page |
| 1.3 | Search Since Date button + date picker | Inbound Sync | Date-filter the project list |
| 1.4 | Projects Not Yet Synced table | Inbound Sync | List Jira projects with no Klient counterpart |
| 1.5 | Projects Already Synced table | Inbound Sync | List linked projects and their actions |
| 1.6 | Sync Now button (per-project) | Inbound Sync | Create a Klient project from a Jira project or one work item |
| 1.7 | Sync Tasks button (per-project) | Inbound Sync | Sync all tasks in the background, or one at a time |
| 1.8 | View button | Inbound Sync | Open the paired Klient project record |
| 1.9 | Link to Existing Project toggle + modal | Inbound Sync | Pair a Jira project or work item with an existing Klient project |
| 1.10 | Summary cards | Inbound Sync | Show Total / Not Synced / Already Synced counts |
| 1.11 | Task Summary window (three task lists) | Inbound Sync | Sync single tasks and set task Auto-Sync |
| 1.12 | Project Summary modal | Inbound Sync | View Jira project details and discover Jira fields |
| 1.13 | Parent/child hierarchy preservation | Inbound Sync | Preserve Jira hierarchy via two-pass sync |
| 1.14 | Issue Type auto-detection | Inbound Sync | Choose Task/Epic/Sub-task automatically |
| 1.15 | Automatic Task Assignment creation | Inbound Sync | Create assignments when assignees match |
| 1.16 | Link a project to one Jira work item | Inbound Sync | Pair a Klient project with one Epic or other work item |
| 1.17 | Sync rules for work-item-linked projects | Inbound Sync | What syncs and what never changes in Jira |
| 1.18 | Jira Sync Page Tabs | Inbound Sync | Full Sync, Selected Work Items and Scheduled Job tabs |
| 1.19 | Selected Work Items | Inbound Sync | Sync only the Jira work items picked by hand |
| 2.1 | Project outbound sync | Outbound Sync | Send project changes to Jira |
| 2.2 | Task outbound sync | Outbound Sync | Send changed task fields to Jira |
| 2.3 | Create Project in JIRA checkbox | Outbound Sync | Per-project outbound opt-in |
| 2.4 | Create Task In Jira checkbox | Outbound Sync | Per-task outbound creation opt-in |
| 2.5 | Update Task In Jira checkbox | Outbound Sync | Per-task ongoing outbound updates |
| 2.6 | Cascading delete opt-ins | Outbound Sync | Cascade Klient task or project delete to Jira |
| 2.7 | Two-call assignee/reporter pattern | Outbound Sync | Reliable assignee/reporter on issue creation |
| 2.8 | Push a Klient task from the Task Summary | Outbound Sync | Create one Klient task in Jira on demand |
| 3.1 | Auto-sync scheduler | Auto-Sync Scheduler | Scheduled job that drives recurring sync |
| 3.2 | One project per background job | Auto-Sync Scheduler | Process every project, one job each |
| 3.3 | Scheduled Job Status | Auto-Sync Scheduler | View the schedule; admins control it |
| 3.4 | Every 15 Minutes button | Auto-Sync Scheduler | Schedule 4 jobs at 15-min intervals |
| 3.5 | Hourly button | Auto-Sync Scheduler | Schedule one job per hour |
| 3.6 | Unschedule All button | Auto-Sync Scheduler | Remove all auto-sync jobs |
| 3.7 | Run Now button | Auto-Sync Scheduler | Trigger an immediate sync |
| 3.8 | Per-project Auto-Sync toggle | Auto-Sync Scheduler | Opt a project into scheduled sync |
| 3.9 | Per-task Auto-Sync toggle | Auto-Sync Scheduler | Choose which existing tasks Jira updates |
| 3.10 | Project field auto-refresh | Auto-Sync Scheduler | Refresh project Description/Key/URL when changed |
| 3.11 | Last Auto Sync timestamp | Auto-Sync Scheduler | Audit when records were last synced |
| 3.12 | Project Auto-Sync toggle in Task Summary | Auto-Sync Scheduler | Turn project auto-sync on from the Task Summary |
| 3.13 | One task sync per project | Auto-Sync Scheduler | Prevent duplicate imports from parallel syncs |
| 4.1 | Account Code Mapping records | Field Mapping | Declarative task field mapping configuration |
| 4.2 | Jira Sync Direction picklist | Field Mapping | Pick Both / Klient to Jira / Jira to Klient |
| 4.3 | Jira Picklist Value Mapping textarea | Field Mapping | Per-mapping picklist value translation |
| 4.4 | Three line forms for translation | Field Mapping | `=>`, `=>blank`, `<-` shapes |
| 4.5 | Region scoping | Field Mapping | Restrict a mapping to a region |
| 4.6 | Practice scoping | Field Mapping | Restrict a mapping to a practice |
| 4.7 | Most-specific-wins resolution | Field Mapping | Override defaults with scoped mappings |
| 4.8 | Standard field outbound shapes | Field Mapping | Built-in shapes for summary, priority, etc. |
| 4.9 | Custom field handling | Field Mapping | Map `customfield_*` by data type |
| 4.10 | Many-to-one / one-to-many translation | Field Mapping | Collapse or fan out picklist values |
| 4.11 | Empty-Klient default outbound | Field Mapping | Send a fallback Jira value when blank |
| 4.12 | Field Mappings per Jira Space | Field Mapping | Limit a mapping to specific Jira spaces |
| 5.1 | Chatter post sync | Chatter to Jira | Sync Chatter posts to Jira comments |
| 5.2 | Chatter reply sync | Chatter to Jira | Sync Chatter replies to Jira comments |
| 5.3 | Update Chatter to Jira toggle | Chatter to Jira | Per-task Chatter sync opt-in |
| 5.4 | @mention via Project Resource | Chatter to Jira | Real Jira @mentions when matched |
| 5.5 | HTML stripping + ADF formatting | Chatter to Jira | Clean rich-text and format for Jira |
| 5.6 | One-way only | Chatter to Jira | Klient to Jira direction only |
| 6.1 | Jira user matching | User Matching | Find a Project Resource's Jira account ID |
| 6.2 | Match with Jira User Quick Action | User Matching | Per-record user matching |
| 6.3 | Jira Username field on Project Resource | User Matching | Store the Jira account ID per resource |
| 6.4 | Reporter mapping (Owner to Reporter) | User Matching | Set Jira reporter from task owner, and owner from reporter |
| 6.5 | Task Assignment and Jira assignee | User Matching | Assignee on issue creation; assignments on import |
| 6.6 | Owner fallback when no Task Assignment | User Matching | Use the task owner when no assignment |
| 7.1 | Jira Sync Quick Action on Project | Quick Actions | In-record Jira Sync controls |
| 7.2 | Sync From Jira Quick Action on Project | Quick Actions | Open the full project-sync page from Projects |
| 7.3 | Match with Jira User on Project Resource | Quick Actions | In-record user matching |
| 7.4 | Link Jira Project button on Project | Quick Actions | Link the record to a Jira project or work item |
| 8.1 | Jira URL backfill batch | URL Backfill | One-shot batch to populate URL fields |
| 8.2 | URL transformation | URL Backfill | Build Jira page links from the Jira Base URL |
| 8.3 | Jira_Project_URL on Project | URL Backfill | Clickable Jira project link |
| 8.4 | Jira_Issue_Key on Task | URL Backfill | Store Jira issue key (e.g., ABC-123) |
| 8.5 | Jira_Issue_URL on Task | URL Backfill | Clickable Jira issue link |
| 8.6 | Krow Sync Message field | URL Backfill | Per-record sync result message |
| 8.7 | Jira Last Auto Sync timestamp | URL Backfill | Audit last auto-sync time per record |
| 8.8 | JIRA Issue ID, Key, Type and URL on Project | URL Backfill | Store a project's work item link |
| 9.1 | Named Credential JIRA_API | Administration | Jira endpoint and service-account credentials |
| 9.2 | Klient Jira Sync permission set | Administration | Grant access to Jira Sync features |
| 9.3 | Enable Jira Integration kill switch | Administration | Master on/off for all integration |
| 9.4 | Enable Jira Issue Delete opt-in | Administration | Cascading task delete opt-in |
| 9.5 | Jira Base URL on Krow Configuration | Administration | Jira site address for links |
| 9.6 | Page layout customization for Quick Actions | Administration | Expose actions, buttons and fields on layouts |
| 9.7 | Klient Jira Sync Admin permission set | Administration | Manage the schedule and edit Jira settings |
| 9.8 | Enable Jira Project Delete opt-in | Administration | Cascading project delete opt-in |
| 9.9 | Trusted URL for Jira work type icons | Administration | Show Jira icons on the Klient Jira Sync tab |

**Total Features: 85**
