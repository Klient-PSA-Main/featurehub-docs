---
title: "Jira Sync - Quick Start Guide"
type: "Quick Start Guide"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q1RKAQ"
keywords: "Jira Sync, Salesforce Jira integration, Klient Jira Sync, Jira Cloud integration, Bidirectional Jira sync, Salesforce Jira REST API, Project sync Jira Salesforce, Jira issue sync to Salesforce, Auto-Sync Jira Klient, Account Code Mapping Jira, Jira custom field mapping Salesforce, Klient PSA Jira, Klient Jira Sync tab, Jira Epic to Klient project, Jira work item sync"
---

# Jira Sync - Quick Start Guide

> Get started with Klient Jira Sync in six tasks: open the Klient Jira Sync tab, import a Jira project or one of its Epics into Klient PSA, sync its tasks, and turn on Auto-Sync.

*Quick Start Guide · [Jira Sync](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q1RKAQ)*

---

Quick Start Guide

# Jira Sync

Get up and running with Klient Jira Sync in seven tasks. You'll load your Jira projects, bring a whole Jira project or one of its work items (such as an Epic) into Klient PSA, import the Jira issues as tasks, turn on hands-free Auto-Sync, and pick work items by hand when a Klient project needs only some of them.

### In This Guide

- [1. Getting Started](#getting-started)
- [2. Basic Usage](#basic-usage)
- [3. Key Features](#key-features)
- [4. Quick Reference](#quick-reference)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Getting Started

### Task 1: Open the Klient Jira Sync Tab

Your admin will have already installed Jira Sync, connected your org to Jira, and given you the Klient Jira Sync permission set. To open the workspace:

1. Click the **App Launcher** (grid icon) in the top-left corner of Salesforce.
2. Search for **Klient Jira Sync**.
3. Click the result to open the **Klient Jira Sync** tab. If your admin has added the tab to your app's navigation bar, you can click it there instead.

The page has three tabs: **Full Sync**, **Selected Work Items**, and **Scheduled Job**. On the **Full Sync** tab, you'll see the **Search Jira Projects** and **Search Since Date** buttons at the top and a **Projects Not Yet Synced** section that fills when you search. Klient projects already linked to Jira are listed under **Projects Already Synced**.

If the tab shows **Jira Integration is Not Enabled**, ask your admin to turn on Enable Jira Integration for you. To sync a project or its tasks, you also need edit access to that Klient project and its tasks.

## 2. Basic Usage

### Task 2: Load Your Jira Projects

Pull projects from Jira into the workspace using one of two search options:

1. Choose how you want to load projects:

  - **Search Jira Projects** — loads your Jira projects 50 per page and lists the ones not yet synced. Use **Previous** and **Next** to page through them. Use this the first time.
  - **Search Since Date** — pick a date, then click the button to load only the Jira projects with issues created on or after that date, up to 45 projects. Use this to focus on recent activity.

2. To narrow the list, type a project name or key in the **Search Jira Projects** box that appears after your first search.
3. The summary cards at the top show **Total Projects**, **Not Yet Synced**, and **Already Synced** counts so you can see where each project stands.

### Task 3: Import a Jira Project to Klient

Bring a whole Jira project, or one work item in it such as an Epic, into Klient PSA as a Klient project:

1. Review the **Projects Not Yet Synced** table and find the Jira project you want to import.
2. Click **Sync Now** in that project's row. The **Sync Jira Project to Klient** window opens.
3. Choose what the new Klient project is created from:

  - **The whole Jira project**, then click **Import Project**.
  - **One top-level work item in it (e.g. an Epic)**, then click **Next: Choose Work Item**, select the work item, and click **Create Klient Project**. To also see items that sit under another item, such as under an Epic, turn on **Show sub-level work items**.

4. A success toast confirms the Klient project was created, and it appears in the **Projects Already Synced** table. A project created from a work item shows the item's key with its work type (for example, EPIC), and the Jira project stays in **Projects Not Yet Synced** so its other work items can go to other Klient projects.
5. Click **View** to open the new Klient project record any time.

For a whole Jira project, the project's ID, key, name, description, and lead are mapped to Klient fields automatically. A Klient project created from a work item takes the work item's name and description. Any work type except a sub-task can be chosen.

Already have the Klient project? Turn on **Enable Link to Existing Project**, click **Link to Existing** in the Jira project's row, select the Klient project, and click **Next**. Then choose **Link to the whole Jira project** and click **Link Project**, or choose **Link to one top-level work item in it (e.g. an Epic)**, click **Next: Choose Work Item**, select the work item, and click **Link Work Item**.

## 3. Key Features

#### Task 4: Import the Project's Issues as Klient Tasks

In the **Projects Already Synced** table, click **Sync Tasks** on a project's row, then click **Sync All Tasks**. The sync runs in the background: a **Task Sync Started** toast appears, and when it finishes the totals (Created, Updated, Unchanged, Skipped) appear in the project's **Sync Message** field. Parent/child relationships are preserved, Jira assignees become Task Assignments when they are matched to one of the project's resources, and the task owner comes from the Jira reporter. A project linked to one work item imports only the work items under that item. To pick issues one at a time, click **Sync Specific Task** instead. The Task Summary that opens lists the tasks **Already Synced** with their **Status** and **Last Synced** time, and shows a **Linked Tasks Missing in Jira** list when a task's link to Jira is broken.

#### Task 5: Enable Auto-Sync (Optional)

In the **Projects Already Synced** table, toggle **Auto-Sync** ON for any project. New Jira issues on that project are then imported automatically on the schedule your admin has set, so you don't have to come back and click **Sync Tasks**. Existing tasks are updated from Jira only when their own Auto-Sync is on: open the Task Summary (**Sync Tasks** → **Sync Specific Task**) and turn on **Auto-Sync All**, or each task's Auto-Sync. The **Project Auto-Sync** toggle in the same header turns auto-sync on or off for the whole project.

#### Task 6: Push a Klient Project or Task to Jira (Optional)

Working from Klient instead? On the Klient Project record, check **Create Project in JIRA**. On a Klient Task record, check **Create Task In Jira** to push it as a Jira issue; the task's assignee is sent when the issue is created. Check **Update Task In Jira** to keep edits to Name, Description, Due Date, and any other mapped fields flowing to Jira automatically (Status too, when your admin has set up a status mapping). A Klient project linked to one Jira work item doesn't create Jira issues for new Klient tasks: create new issues for it in Jira, then sync them into Klient.

#### Task 7: Pick the Work Items Yourself (Optional)

A Klient project can hold only the Jira work items you pick by hand, from any Jira space (project), instead of a whole Jira project or everything under one work item. Open the **Selected Work Items** tab to set up a Klient project this way, or click the **Jira Sync** action on a Klient project with no Jira link and, under **Pick the work items yourself**, click **Use selected work items**. Click **Add Jira work items**, choose a Jira space, search by key or summary, tick the work items, and add them. Tick **Create parent tasks for the epic and anything above it** to nest the tasks as they are in Jira. Click **Refresh synced tasks** to update the picked tasks from Jira; work items you did not pick are never imported.

## 4. Quick Reference

| Action | How |
| --- | --- |
| Open the workspace | **App Launcher** → **Klient Jira Sync** |
| Load all Jira projects | Click **Search Jira Projects** |
| Filter by recent activity | Pick a date, then click **Search Since Date** |
| Import one Jira project | Click **Sync Now** in the **Projects Not Yet Synced** table, choose **The whole Jira project**, then click **Import Project** |
| Create a Klient project from one work item (such as an Epic) | Click **Sync Now**, choose **One top-level work item in it (e.g. an Epic)**, click **Next: Choose Work Item**, select the item, then click **Create Klient Project** |
| Import all issues for a project | Click **Sync Tasks** in the **Projects Already Synced** table, then **Sync All Tasks** |
| Enable hands-free sync | Toggle **Auto-Sync** ON for the project |
| Sync only the work items you pick | Open the **Selected Work Items** tab (or click **Jira Sync** on a Klient project with no Jira link, then **Pick the work items yourself**), click **Add Jira work items**, choose a Jira space, tick the work items, and add them |
| Update the picked work items from Jira | Click **Refresh synced tasks** |

## 5. Troubleshooting

### Common Issues

#### Issue: My Jira project is not showing in the search results

**Cause:** The date filter is too restrictive, so projects with no recent activity are excluded.

**Solution:**

1. Clear the date field.
2. Click **Search Jira Projects** to load every project you have access to in Jira.
3. If the project still doesn't appear, confirm with your Jira admin that your Jira user can see that project.

#### Issue: Sync Tasks completed but my Jira issue did not import

**Cause:** The issue most likely already exists in Klient, or it is not part of what the Klient project is linked to.

**Solution:**

1. Open the Klient project and check its **Sync Message** field. It lists how many tasks were *Created*, *Updated*, *Unchanged*, and *Skipped* (and *Failed*, if any). Skipped tasks already exist and have Auto-Sync off, so they were not updated from Jira. If it still reads *Task sync started...*, the sync is still running.
2. Open the Klient project's **Tasks** related list and look for the Jira issue key. If it's already there, no new task is needed.
3. If the project is linked to one work item, only the issues under that item are imported.
4. If the issue is genuinely missing, click **Sync Tasks** again. Existing tasks are never duplicated. If you see "A task sync is already running for this project. Try again once it finishes.", wait for the current sync to finish first.

#### Issue: Auto-Sync is on but new Jira issues are not appearing

**Cause:** Auto-Sync runs only when the background job has been scheduled, and only an admin with the Klient Jira Sync Admin permission set can schedule it.

**Solution:**

1. Open the **Scheduled Job** tab of the Klient Jira Sync page to see whether a job is scheduled. If none is, you'll see "Ask an administrator with the Klient Jira Sync Admin permission set to set up the schedule."
2. Ask that admin to click **Every 15 Minutes** or **Hourly** on the same tab to start the scheduled job.
3. Once scheduled, new Jira issues on Auto-Sync projects will flow into Klient on the next run.

#### Issue: The tab shows "Jira Integration is Not Enabled"

**Cause:** The Enable Jira Integration setting is off for your user.

**Solution:**

1. Ask your admin to turn on Enable Jira Integration for you.
2. Reload the Klient Jira Sync tab once it's on. Until then, every Jira Sync action is refused.

#### Issue: Sync Tasks says "This Klient project is not linked to Jira."

**Cause:** The Klient project has no Jira project or Jira work item linked to it.

**Solution:**

1. Open the Klient project record and click **Link Jira Project**, or use **Link to Existing** on the Klient Jira Sync tab.
2. Link the whole Jira project or one work item in it, then click **Sync Tasks** again.

#### Issue: Linking or importing says the Jira project or work item is already linked

**Cause:** A Jira project or work item can be linked to only one Klient project. A Jira project linked as a whole can't also have its work items linked separately, and a Jira project with a linked work item can't be linked as a whole.

**Solution:**

1. Read the message: it names the other Klient project if you have access to it, or says "another Klient project" if you don't.
2. Work from that Klient project, or choose a different work item.
3. If the message says "Link a work item instead of the whole project", click **Sync Now** or **Link to Existing** again and choose one work item.
