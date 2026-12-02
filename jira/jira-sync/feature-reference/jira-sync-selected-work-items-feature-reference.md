---
title: "Jira Sync - Selected Work Items - Feature Reference"
type: "Feature Reference"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiTl0AI"
keywords: "Jira Sync, selected work items, pick Jira work items, Add Jira work items, Create parent tasks, Refresh synced tasks, Project auto-sync, work items from several Jira spaces, sync some Jira issues only, Klient PSA Jira"
---

# Jira Sync - Selected Work Items - Feature Reference

> Reference for Selected Work Items in Klient Jira Sync: a Klient project that holds only the Jira work items picked by hand, from any Jira space.

*Feature Reference · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eiTl0AI)*

---

Feature Reference

# Jira Sync - Selected Work Items

Selected Work Items lets a Klient project sync only the Jira work items you pick by hand, from any Jira space, instead of every work item of a Jira space or of one work item such as an Epic. It is part of [Jira Sync - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA).

1. Setting Up a Project

[1.1 Selected Work Items Projects](#feature-1-1)[1.2 Use Selected Work Items](#feature-1-2)[1.3 Selected Work Items Tab](#feature-1-3)

2. Picking Work Items

[2.1 Add Jira Work Items](#feature-2-1)[2.2 Create Parent Tasks](#feature-2-2)[2.3 List of Picked Work Items](#feature-2-3)

3. Keeping Tasks Updated

[3.1 Refresh Synced Tasks](#feature-3-1)[3.2 Project Auto-Sync](#feature-3-2)

4. Rules and Limits

[4.1 Jira Is the Source](#feature-4-1)[4.2 No Space or Work-Item Link](#feature-4-2)[4.3 One Work Item in Several Projects](#feature-4-3)

---

## 1. Setting Up a Project

### 1.1 Selected work items projects

A Klient project that holds only the Jira work items picked by hand.

#### What it does

The project is not linked to a Jira space (project) or to a work item. Each of its tasks is linked to its own Jira work item. The work items can come from any Jira space, and the same work item can have a task in several Klient projects. A refresh updates the picked tasks from Jira and never imports anything else.

#### Who it's for

Project Managers and Project Owners.

#### Why use it

Linking a whole space or epic would import work that does not belong to the Klient project. Picking lets one project take work items from several epics, and lets one work item, such as a bug that affects several customers, appear in each of their projects.

#### Full Sync Compared with Selected Work Items

|  | Full sync | Selected work items |
| --- | --- | --- |
| What the project is linked to | One Jira space, or one work item such as an Epic | Nothing. Each task is linked to its own Jira work item |
| Which work items become tasks | Every work item of the space, or everything under the linked work item | Only the work items you pick, from any space |
| Bringing tasks up to date | **Sync Tasks**: imports the work items not yet in Klient and updates existing tasks | **Refresh synced tasks**: updates the picked ones, imports nothing |
| Scheduled auto-sync | Same as **Sync All Tasks** | Same as **Refresh synced tasks** |

#### Tips

- The choice is stored in the project's **Jira Sync Scope** field (**Jira_Sync_Scope__c**), with the values *All work items* and *Selected work items*. The buttons set it, so it does not need to be on a page layout.
- On the **Full Sync** tab, a Jira space that already has work items synced one by one shows **Selected work items: N**. Click it to open the **Selected Work Items** tab.

### 1.2 Use selected work items (from the project record)

On a project with no Jira link, the **Jira Sync** action offers two choices. **Sync a whole space or work item** points to the **Link Jira Project** button. **Pick the work items yourself** has the **Use selected work items** button, which switches the project to selected work items and turns its **Project auto-sync** on.

#### How to Use It

1. Open a Klient Project that is not linked to Jira and click the **Jira Sync** action.
2. Under **Pick the work items yourself**, click **Use selected work items**.
3. Click **Add Jira work items** to pick the first work items (see 2.1).

#### Tips

- Once the project uses selected work items, the **Jira Sync** action opens the list of picked work items (see 2.3).
- The **Jira Sync** action must be on the Project page layout for project managers to pick from the project record.

### 1.3 Selected Work Items tab

**Projects using selected work items** lists the Klient projects with their auto-sync state and last sync; **Work items** opens the list of picked work items of a project. **Set up another project** searches Klient projects and switches the one you choose to selected work items.

#### How to Use It

1. Open the App Launcher, search for **Klient Jira Sync**, open it and click the **Selected Work Items** tab.
2. To open a project already set up, click **Work items** on its row.
3. To set up another project, type at least 2 letters of its name under **Set up another project**, click the project, then click **Use selected work items**.

## 2. Picking Work Items

### 2.1 Add Jira work items (the picker)

Window that adds the Jira work items you tick to the project as Klient tasks.

You choose a **Jira space**. Its work items are listed oldest first, each under its parent. A search by key or by words from the summary narrows the list. **Add work items** creates one Klient task for each ticked work item, linked to that work item.

#### How to Use It

1. Open the list of picked work items of the project (see 1.2 or 1.3) and click **Add Jira work items**.
2. Choose a **Jira space**.
3. To narrow the list, type a key (`TLE-9`) or words from the summary and click **Search**.
4. Tick the work items.
5. Leave **Create parent tasks for the epic and anything above it** ticked, or untick it (see 2.2).
6. Click **Add work items**. The result says what was done, for example *3 work items added, 1 parent task created.*

#### Tips

- Ticking a parent does not tick its children. Each work item is picked on its own, and sub-tasks can be picked.
- **In this project** marks a work item the project already has, and *under TLE-1* names a parent that is not in the results.
- The picker reads the first 500 work items of a search. Up to 100 work items can be added at a time.

### 2.2 Create parent tasks for the epic and anything above it

Checkbox in the picker that files each picked task under its Jira parents.

When it is ticked, the parents of each picked work item are created as parent tasks, so the Klient tasks nest as they do in Jira. When it is unticked, the work items are added alone.

- Parent tasks are created only because one of their children was picked. Their other children are not imported.
- Untick the checkbox when a work item should be added without its epic, for example a bug that belongs to another customer's epic.
- A work item added later in Jira to the same epic appears in the project only when someone picks it.

### 2.3 List of picked work items

Opens from the **Jira Sync** action on the project and from **Work items** on the **Selected Work Items** tab.

- **Task**: the Jira key, which opens the work item in Jira, and the Klient task name, which opens the task. Tasks are indented under their parent task. **Also in another project** marks a work item that also has a task in another Klient project.
- **Jira type** and **Status**: the work type in Jira and the status of the Klient task.
- **Auto-sync**: whether a refresh, manual or scheduled, updates this task from Jira. Turn it off to keep one work item out of the refreshes.
- **Last synced**: when a sync last checked the task against Jira. Tasks with auto-sync off are not checked.

To remove a work item from the project, delete its Klient task (see 4.3). There is no button to remove a picked work item or to switch a project back to a full sync.

## 3. Keeping Tasks Updated

### 3.1 Refresh synced tasks

Button that reads the project's picked work items from Jira and updates their Klient tasks.

It updates the tasks that have **Auto-sync** on, never imports a work item that was not picked, and works while **Project auto-sync** is off.

#### How to Use It

1. Open the list of picked work items (see 2.3).
2. Click **Refresh synced tasks**.
3. Read the result, for example *4 tasks updated, 12 unchanged, 1 skipped, 1 no longer found in Jira.*

#### Tips

- *no longer found in Jira* means the work item was deleted in Jira, or the integration user can't see it. Its task stays in Klient.
- On a project that is linked to a Jira space or work item, or was never switched, the message is *This project does not sync selected work items.*

### 3.2 Project auto-sync and the scheduled auto-sync

When **Project auto-sync** is on, each scheduled run does the same as **Refresh synced tasks**: it updates the picked tasks and never imports another work item. When it is off, the scheduled job skips the project, the task toggles are disabled and show **Paused**, and **Refresh synced tasks** still works.

- Switching a project to selected work items turns **Project auto-sync** on.
- The same scheduled job serves both kinds of project (see the **Scheduled Job** tab of the Klient Jira Sync page).

## 4. Rules and Limits

### 4.1 Jira is the source (inbound only)

Changes made in Klient to these tasks are not pushed to Jira.

- A task created by a pick has **Update Task In Jira** off.
- The Jira status reaches the Klient task only when an Account Code Mapping maps the Jira `status` field, as for every other sync.

### 4.2 No space or work-item link

A project that uses selected work items never carries a link to a Jira space or to a work item.

- The link buttons refuse such a project with *This Klient project syncs selected Jira work items only, so it can't be linked to a whole Jira space or work item.*
- It is not offered when linking a Jira project to an existing Klient project.
- A project that is linked to a Jira space or work item cannot be switched to selected work items.

### 4.3 One work item in several Klient projects

The same Jira work item can have a task in several Klient projects; **Also in another project** marks it in the list.

- Deleting a Klient task removes the work item from that project. If **Enable Jira Issue Delete** is on, this also deletes the work item in Jira, unless another Klient task is still linked to it.

### 4.4 Field mappings follow each work item's space

Field mappings apply as for every sync, and a mapping limited with **Jira Space Keys** is chosen for each work item from its own space.

The space is read from the work item key (`TLE-9` is in `TLE`), not from the Klient project, so one project can hold tasks from spaces with different statuses and each task uses the mapping of its space. See Field Mappings per Jira Space in the Jira Sync Feature Reference.

### 4.5 Assignees that could not be set

When a task is created from a picked work item, Klient can refuse its Task Assignment, for example when the assignee's Project Resource has no Project Role.

- The task is still created, and the other assignments of the same import are saved.
- The result of **Add work items** shows a warning with the number of assignees not set and Klient's reason, for example *1 assignee not set (A Role is required when assigning a resource to a task.)*
- An assignee with no matching Project Resource gets no Task Assignment and is not reported.

### 4.6 Limits and access

- A refresh reads and saves all the picked work items in one go. It is meant for projects with up to a few hundred picked work items; the list shows up to 2,000 tasks.
- Picking needs the **Klient Jira Sync** permission set and edit access to the project. No admin permission is involved.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Selected work items projects | Setting Up | Sync only the work items picked by hand |
| 1.2 | Use selected work items (from the project record) | Setting Up | Switch a project from its Jira Sync action |
| 1.3 | Selected Work Items tab | Setting Up | List the projects and set up another one |
| 2.1 | Add Jira work items (the picker) | Picking | Search, tick and add work items |
| 2.2 | Create parent tasks for the epic and anything above it | Picking | File picked tasks under their Jira parents |
| 2.3 | List of picked work items | Picking | See the picked tasks and their sync controls |
| 3.1 | Refresh synced tasks | Updating | Update the picked tasks from Jira on demand |
| 3.2 | Project auto-sync and the scheduled auto-sync | Updating | Let the scheduled job refresh the project |
| 4.1 | Jira is the source (inbound only) | Rules | Know which way values flow |
| 4.2 | No space or work-item link | Rules | Why the link buttons refuse the project |
| 4.3 | One work item in several Klient projects | Rules | Sharing and deleting a work item |
| 4.4 | Field mappings follow each work item's space | Rules | Use the right mapping for each task |
| 4.5 | Assignees that could not be set | Rules | Read the warning and its reason |
| 4.6 | Limits and access | Rules | Sizes supported and permission needed |

**Total Features: 14**
