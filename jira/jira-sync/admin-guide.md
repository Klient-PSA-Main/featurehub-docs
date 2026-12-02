---
title: "Jira Sync - Admin Guide"
type: "Admin Guide"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q4fKAA"
keywords: "Jira Sync, Salesforce Jira integration, Klient Jira Sync, Jira Cloud integration, Bidirectional Jira sync, Salesforce Jira REST API, Project sync Jira Salesforce, Jira issue sync to Salesforce, Auto-Sync Jira Klient, Account Code Mapping Jira, Jira custom field mapping Salesforce, Klient PSA Jira, Klient Jira Sync Admin, Manage Jira Sync Schedule, Jira work item link"
---

# Jira Sync - Admin Guide

> Step-by-step admin setup for Klient Jira Sync: JIRA_API Named Credential, the Klient Jira Sync and Klient Jira Sync Admin permission sets, custom settings, the Klient Jira Sync tab, work item links, Auto-Sync scheduling,

*Admin Guide · [Jira Sync](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q4fKAA)*

---

Admin Guide

# Jira Sync

Setup, configuration, and troubleshooting guide for Salesforce administrators deploying the Klient Jira Sync managed package (REST API integration with Jira Cloud).

### In This Guide

- [1. Setup Steps](#setup)
- [2. Upgrading from 1.5](#upgrading)
- [3. Permission Configuration](#permissions)
- [4. Troubleshooting](#troubleshooting)
- [5. Security and Scope](#security)

---

## 1. Setup Steps

Complete these steps in order. Steps 1 through 5 are required to bring the integration online. Steps 6 through 13 are optional enhancements you can enable per project, per org, or per workflow as needed. Upgrading an org that ran version 1.5? Do the actions in **2. Upgrading from 1.5** instead of repeating Steps 1 through 5.

### Step 1: Configure the JIRA_API Named Credential

▼

**Why:** The Named Credential stores the Jira connection details that every sync between Klient and Jira uses.

**Where:** Atlassian Administration, signed in as an Atlassian organization admin; then Salesforce, signed in as a **System Administrator**.

Before configuring the Named Credential you need three pieces of information from your Atlassian tenant:

- A dedicated **Jira service account** (create one in Atlassian Administration → Directory → Service accounts). Add it to the `jira-admin-*yourapp*`, `jira-user-access-admins-*yourapp*`, and `jira-user-*yourapp*` groups.
- An **API token with scopes** created against that service account. Required scopes: `read:jira-user`, `read:jira-work`, `write:jira-work`, `read:field:jira`, `read:issue-meta:jira`, `read:project:jira`, `write:project:jira`, `read:issue:jira`, `write:issue:jira`, `read:issue-details:jira`, `write:issue-details:jira`.
- Your **Cloud ID**. While logged in to your Atlassian site, open this address (replace `<your-site>` with your site name) and copy the `cloudId` value from the response:

`https://<your-site>.atlassian.net/_edge/tenant_info`

Then create the Named Credential in Salesforce:

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Named Credentials** and open it.
2. Click the dropdown next to **New** and choose **New Legacy** (the connector uses a legacy Named Credential, not a Named Credential + External Credential pair).
3. Set **Label** to `JIRA_API`.
4. Set **Name** to `JIRA_API`. It must match exactly.
5. Set **URL** to the Atlassian gateway address below, replacing `<your_cloud_id>` with the Cloud ID you retrieved above:

`https://api.atlassian.com/ex/jira/<your_cloud_id>/`

Use this gateway address, not your site's `.atlassian.net` address.
6. Set **Identity Type** to **Named Principal**.
7. Set **Authentication Protocol** to **Password Authentication**.
8. Set **Username** to the email address of the Jira service account.
9. Set **Password** to the service account's API token with scopes (not a personal password, and not a personal API token).
10. Check **Generate Authorization Header**.
11. Click **Save**.

#### Set the Jira Base URL

Klient builds the Jira links it writes to **Jira Project URL** (`Jira_Project_URL__c`), **JIRA Issue URL** (`JIRA_Issue_URL__c`) and **Jira Issue URL** (`Jira_Issue_URL__c`) from **Jira Base URL** (`Jira_Base_URL__c`) on the **Krow Configuration** (`Krow__Krow_Configuration__c`) custom setting.

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Custom Settings** and open it.
2. Click **Manage** next to **Krow Configuration**.
3. Click **Edit** on the Organization Defaults row (or **New** if none exists; this setting is org-wide only).
4. Set **Jira Base URL** to the address you open Jira at, for example:

`https://yourcompany.atlassian.net`

5. Click **Save**.

Include `https://` and only the host: no `/rest/api/3`, `/jira` or other path, and not the `api.atlassian.com` address of the Named Credential. Project links then read `…/jira/core/projects/KEY` and issue links `…/browse/KEY-1`. If the value is blank, links are built from the address in Jira's responses, which is the Atlassian gateway rather than your Jira site, so they may not open. Editing Jira Base URL needs the **Klient Jira Sync Admin** permission set (Step 3) or a System Administrator; **Klient Jira Sync** grants it read-only.

### Step 2: Assign the Klient Jira Sync Permission Set

▼

**Why:** Gives users the Klient Jira Sync tab, the project record actions, and access to every Jira field the sync uses.

**Where:** Salesforce, signed in as a **System Administrator**.

The **Klient Jira Sync** (`Klient_Jira_Sync`) permission set ships with the managed package. It already includes:

- The **Klient Jira Sync** tab.
- Access to the pages behind the **Link Jira Project** button and the **Sync From Jira** list button, and to the Apex classes the sync runs.
- Read and edit on the Jira fields of **Klient Project** (`Krow__Project__c`) and **Klient Task** (`Krow__Task__c`): Jira keys, ids and URLs, the work item link fields, **Jira Sync Scope**, sync messages and the sync and auto-sync checkboxes.
- Read-only access to **Jira Base URL**, **Enable Jira Issue Delete**, **Enable Jira Project Delete**, and the five Jira fields of **Account Code Mapping** (`Krow__Account_Code_Mapping__c`): **Jira Sync Direction**, **Jira Region**, **Jira Practice**, **Jira Picklist Value Mapping** and **Jira Space Keys**. Editing them needs **Klient Jira Sync Admin** (Step 3).

Assign the permission set to every user who will run sync from the Klient Jira Sync tab or a project record, edit synced tasks, or post Chatter messages that should land in Jira:

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Permission Sets** and open it.
2. Click **Klient Jira Sync**.
3. Click **Manage Assignments**.
4. Click **Add Assignments**.
5. Select the users who need access and click **Assign**.

The Jira Sync screens run with each user's own object, field and record access. Users who sync also need:

- The Klient (Krow) permission sets that grant access to Projects, Tasks, Task Assignments and Project Resources.
- Edit access (sharing) to the Klient projects and tasks they link, import or push.
- Read access to every Klient field used in an Account Code Mapping. Fields a user can't read are left out when that user pushes or saves a task.

If your org uses custom profiles instead of permission sets for field-level security, open the packaged permission sets in Setup → Permission Sets and replicate their access on those profiles.

### Step 3: Assign the Klient Jira Sync Admin Permission Set

▼

**Why:** Lets named people manage the org-wide sync schedule, the Jira settings and the Jira mapping fields.

**Where:** Salesforce, signed in as a **System Administrator**.

The **Klient Jira Sync Admin** (`Klient_Jira_Sync_Admin`) permission set grants:

- The **Manage Jira Sync Schedule** (`Manage_Jira_Sync_Schedule`) custom permission. The **Every 15 Minutes**, **Hourly**, **Unschedule All** and **Run Now** buttons on the **Scheduled Job** tab of the Klient Jira Sync page need it, or the Modify All Data permission that System Administrators have. Other users see the schedule status only.
- Edit access to **Jira Base URL**, **Enable Jira Issue Delete**, **Enable Jira Project Delete**, and the Account Code Mapping fields **Jira Sync Direction**, **Jira Region**, **Jira Practice**, **Jira Picklist Value Mapping** and **Jira Space Keys**.

Assign it, in addition to **Klient Jira Sync**, to people who are not System Administrators and who manage the scheduled auto-sync, the Jira settings or the Jira fields of Account Code Mappings:

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Permission Sets** and open it.
2. Click **Klient Jira Sync Admin**.
3. Click **Manage Assignments**.
4. Click **Add Assignments**.
5. Select the users and click **Assign**.

### Step 4: Enable Jira Integration on Krow User Configuration

▼

**Why:** This is the master switch: with it off, nothing is sent to or brought in from Jira.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Custom Settings** and open it.
2. Click **Manage** next to **Krow User Configuration** (`Krow__Krow_User_Configuration__c`).
3. Click **New** on the Default Organization Level Value row (or **Edit** if it already exists).
4. Check **Enable Jira Integration** (`Krow__Enable_Jira_Integration__c`).
5. Leave **Enable Jira Issue Delete** and **Enable Jira Project Delete** unchecked (see Step 10).
6. Click **Save**.

When Enable Jira Integration is unchecked for a user, saving projects, tasks and Chatter posts sends nothing to Jira, and the Klient Jira Sync tab and the record actions show "Jira Integration is Not Enabled": every action is refused except viewing and unscheduling the auto-sync jobs. Scheduled auto-sync runs do nothing while it is off at the org level; the jobs stay scheduled.

Krow User Configuration is a hierarchy custom setting: values resolve User-level → Profile-level → Organization Defaults, with the most specific match winning. Set the Org Default for broad enablement, then carve out exceptions at the Profile or User level if a subset of users should be excluded.

### Step 5: Add the Klient Jira Sync Tab to Your App

▼

**Why:** Puts the packaged Klient Jira Sync tab, where users search, import, link and sync Jira projects, in your app's navigation.

**Where:** Salesforce, signed in as a **System Administrator**.

The package installs the **Klient Jira Sync** tab; there is no page to build. Users with the Klient Jira Sync permission set can always open it from the **App Launcher** by searching for **Klient Jira Sync**. To add it to the navigation bar of the app your team already uses:

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **App Manager** and open it.
2. Find your Klient app (for example **Klient PSA**), open the dropdown at the end of its row, and click **Edit**.
3. Click **Navigation Items**.
4. Move **Klient Jira Sync** from Available Items to Selected Items.
5. Click **Save**.
6. Open the **Klient Jira Sync** tab and click **Search Jira Projects**.

If your Jira projects are listed, the Named Credential works. If the tab shows "Jira Integration is Not Enabled", complete Step 4.

### Step 6 (Optional): Add the Jira Sync Actions to the Project Page Layout

▼

**Why:** Lets users link a project to Jira and run sync from the project record without leaving the page.

**Where:** Salesforce, signed in as a **System Administrator**.

These ship with the package for the **Klient Project** (`Krow__Project__c`) page layout:

- **Link Jira Project**: a custom button that opens a window to link the current Klient project to an existing Jira project, or to one work item inside it, such as an Epic (Step 7). Use once per project, before any sync.
- **Jira Sync**: a quick action that opens a per-project window with an **Auto-Sync** toggle, a **Summary** button and a **Sync Tasks** button. On a project with no Jira link it shows "This project is not linked to Jira" and offers two choices: **Sync a whole space or work item**, which points users to the **Link Jira Project** button, and **Pick the work items yourself** (Step 13). On a project that uses selected work items it opens the list of picked work items.
- **Sync From Jira** (optional): a quick action that opens the full Klient Jira Sync screen in a window on the record.

To add them:

1. Click the **gear icon** (top right) → **Setup**. Click **Object Manager**, open **Klient Project**, and click **Page Layouts**.
2. Edit the layout your end users see.
3. In the layout palette, select **Mobile & Lightning Actions**.
4. If the Salesforce Mobile and Lightning Experience Actions section shows the default Salesforce set, click **override the predefined actions**.
5. Drag **Link Jira Project** and **Jira Sync** (and **Sync From Jira** if wanted) into the Salesforce Mobile and Lightning Experience Actions section.
6. In the layout palette, select **Fields**.
7. Drag **Jira Project URL**, **JIRA Issue Key**, **JIRA Issue Type** and **JIRA Issue URL** onto the layout.
8. Click **Save**.

Jira Project URL shows the link of a project linked to a whole Jira project; the three JIRA Issue fields show the link of a project linked to one work item. On the **Klient Task** layout, add **Jira Issue Key** and **Jira Issue URL** the same way, so users can open each task's Jira issue in one click.

#### Add Match with Jira User to the Project Resource Page Layout

**Match with Jira User** finds the Jira user for a Project Resource and stores their Jira account ID in **Jira Username** (`Krow__Jira_Username__c`), so assignees can be matched in both directions.

1. Click the **gear icon** (top right) → **Setup**. Click **Object Manager**, open **Project Resource**, and click **Page Layouts**.
2. Edit the layout your end users see.
3. In the layout palette, select **Mobile & Lightning Actions**.
4. Drag **Match with Jira User** into the Salesforce Mobile and Lightning Experience Actions section.
5. Click **Save**.

### Step 7 (Optional): Link a Klient Project to One Jira Work Item

▼

**Why:** Lets several Klient projects share one Jira project, each syncing only the work under its own Epic.

**Where:** Salesforce, on a Klient project record, signed in as a user with Klient Jira Sync and edit access to the project.

A Klient project links either to a whole Jira project or to one work item in it, never both. Any work type can be linked except a sub-task: typically an Epic, or a custom top-level type such as "Project".

1. Open the Klient project and click **Link Jira Project** (Step 6).
2. In **Search Jira Projects**, type a name or key.
3. Click the Jira project's row to select it.
4. Under **How should this Klient project be linked?**, choose **Link to one top-level work item in it (e.g. an Epic)**.
5. Click **Next: Choose Work Item**.
6. In **Search Work Items**, type part of the summary or key.
7. To also list items that sit under another item, turn on **Show sub-level work items (items under another item, such as under an Epic)**.
8. To narrow the list, use the **Work Types** buttons (grouped by Jira hierarchy level, all on at first).
9. Click the work item's row to select it.
10. Click **Link Work Item**.

The work item's id, key, work type and URL are stored in **JIRA Issue ID** (`JIRA_Issue_ID__c`), **JIRA Issue Key** (`JIRA_Issue_Key__c`), **JIRA Issue Type** (`JIRA_Issue_Type__c`) and **JIRA Issue URL** (`JIRA_Issue_URL__c`). The Jira project fields **JIRA Project ID** (`Krow__JIRA_Project_Id__c`), **JIRA Project Key** (`JIRA_Project_Key__c`) and **Jira Project URL** (`Jira_Project_URL__c`) stay blank.

#### Create a Klient Project from a Work Item

1. Open the **Klient Jira Sync** tab and click **Search Jira Projects**.
2. In **Projects Not Yet Synced**, click **Sync Now** next to the Jira project.
3. Choose **One top-level work item in it (e.g. an Epic)**.
4. Click **Next: Choose Work Item**.
5. Click the work item's row to select it.
6. Click **Create Klient Project**.

The new Klient project takes the work item's summary as its name and its description, and is linked to the work item exactly as above. Choosing **The whole Jira project** and then **Import Project** imports the whole Jira project instead.

#### What the Sync Brings In

- **Sync Tasks** (**Sync All Tasks** and **Sync Specific Task**) and the scheduled auto-sync import only the work items under the linked item: its children, their children and their sub-tasks. Work items connected only by issue links are not included.
- The linked work item itself does not become a Klient task.
- Klient never creates, renames or deletes the Jira project or the linked work item for this project, even when Enable Jira Project Delete is on. Deleting one of its tasks still deletes the Jira issue when Enable Jira Issue Delete is on.
- Tasks created in Klient for this project are not created in Jira. Their Sync Message reads "Project is linked to a Jira work item - create the issue in Jira". Create the issue in Jira, then import it with Sync Tasks.

#### Rules That Prevent Double Syncing

- A Jira project linked as a whole to a Klient project doesn't appear in the Link Jira Project list, so its work items can't be linked separately.
- A Jira project that has a work item linked to a Klient project can't be linked or imported as a whole.
- A work item can't be linked if it sits under an item already linked to another Klient project, or if an item under it is already linked.
- A Klient project links to only one Jira project or work item, and a work item to only one Klient project. A work item already linked shows that Klient project's name and can't be selected.

To unlink a project from its work item, edit the project and clear **JIRA Issue ID**, **JIRA Issue Key**, **JIRA Issue Type** and **JIRA Issue URL** (add JIRA Issue ID to the layout first if it isn't there).

### Step 8 (Optional): Schedule Auto-Sync

▼

**Why:** Periodically pulls new and updated Jira issues into Klient without users clicking Sync Tasks on every project.

**Where:** Salesforce, on the Klient Jira Sync tab, signed in as a **System Administrator** or a user with **Klient Jira Sync Admin** (Step 3).

1. Open the **Klient Jira Sync** tab (App Launcher → **Klient Jira Sync**).
2. Click the **Scheduled Job** tab.
3. Under **Scheduled Job Status**, click **Every 15 Minutes** (four jobs that fire at :00, :15, :30 and :45) or **Hourly** (one job, "Jira Auto Sync Hourly").
4. Check that each job is listed with its **State**, **Last Run** and **Next Run**.
5. Click the **Full Sync** tab.
6. In **Projects Already Synced**, turn on the **Auto-Sync** toggle of each project that should auto-sync. The setting is saved immediately.

The cadence buttons appear only while no job is scheduled. To change cadence, click **Unschedule All** first. It asks to confirm, for example "Remove all 4 scheduled sync jobs?", and states that auto-sync stops for every project until a schedule is set up again: click **Unschedule** to confirm or **Keep Schedule** to cancel. **Run Now** runs the sync immediately. Users without Klient Jira Sync Admin or Modify All Data see the status only, with "Ask an administrator with the Klient Jira Sync Admin permission set to set up the schedule."

Each run syncs up to 200 projects whose Auto-Sync is on. It imports new Jira issues and updates existing tasks whose own **Auto-Sync** is on; other existing tasks are counted as Skipped. For a project that uses selected work items, a run updates the picked tasks and imports nothing else (Step 13). The **Last Auto-Sync** column of **Projects Already Synced** shows when each project last auto-synced, or "Never". While no schedule exists, a notice above the table reads "No sync schedule is set up, so Auto-Sync does not run for any project." and its **Scheduled Job** button opens the Scheduled Job tab. Project Auto-Sync is the same setting as the **Project Auto-Sync** toggle in the Task Summary header and the **Auto-Sync** toggle in the record's **Jira Sync** action. While it is off, **Auto-Sync All** and the per-task toggles in the Task Summary are disabled; task values are kept and apply again when it is turned back on.

The jobs also appear in **Setup → Scheduled Jobs** as "Jira Auto Sync :00", "Jira Auto Sync :15" and so on. Remove them with **Unschedule All**, not by deleting rows.

**Apex reference.** The same actions are available as global methods for scripted org setup, run as Anonymous Apex (which needs Author Apex). These methods don't check the Klient Jira Sync Admin permission set.

`Klient_JiraSync.JiraSyncScheduler.scheduleEvery15Minutes();`

`Klient_JiraSync.JiraSyncScheduler.scheduleHourly();`

`Klient_JiraSync.JiraSyncScheduler.runNow();`

`Klient_JiraSync.JiraSyncScheduler.unscheduleAll();`

### Step 9 (Optional): Configure Custom Field Mapping via Account Code Mapping

▼

**Why:** Maps Jira custom fields (and Status, Priority, labels) to Klient task fields so any field can sync bidirectionally.

**Where:** Salesforce, signed in as a **System Administrator** or a user with **Klient Jira Sync Admin** (Step 3).

The built-in bidirectional sync covers Name, Description, Due Date, and Issue Type. Everything else (Status, Priority, labels, components, Jira custom fields, or Klient custom fields) is configured per customer with **Account Code Mapping** (`Krow__Account_Code_Mapping__c`) records. Mappings apply to Klient Task only.

**Status and Priority sync only through a mapping.** Out of the box, editing a Klient task's Name, Description, or Due Date doesn't touch the Jira issue's Priority or Status. To sync either, create an Account Code Mapping for that field with a Jira Picklist Value Mapping.

**To create a mapping:**

1. Open the **Klient Jira Sync** tab and click **Search Jira Projects**.
2. Click **Summary** next to a Jira project that uses the field.
3. Expand **Custom Fields** (or **Standard Fields**) and note the field's **Field ID**, for example `customfield_10042`, `priority` or `status`. Many fields that look standard in Jira (Start date, Story Points, Sprint, Team) are custom fields.
4. Confirm the Klient Task field. For an existing field such as `Krow__Priority__c` or `Krow__Status__c`, no action is needed; otherwise create a custom field on Klient Task with a type compatible with the Jira field.
5. Open the **Account Code Mapping** tab from the App Launcher and click **New**.
6. Set **Klient Object** to `Krow__Task__c`.
7. Set **Accounting System Field API Name** to the Jira Field ID.
8. Set **Klient Field API Name** to the Klient field's API name (for example `Krow__Status__c`).
9. Set **Jira Sync Direction** to `Both` (applied in both directions), `Klient to Jira` (outbound only; changes to this Klient field also trigger an outbound sync), or `Jira to Klient` (inbound only; outbound syncs don't push this field). A blank direction is treated as `Both`.
10. Optionally scope the mapping with the **Jira Region** and **Jira Practice** multipicklists (see below).
11. Optionally set **Jira Space Keys** to limit the mapping to specific Jira spaces (Step 12).
12. For a picklist or multipicklist Klient field, fill in **Jira Picklist Value Mapping**, one pair per line (see below).
13. Click **Save**.

**Region and Practice scope.** Leaving Jira Region and Jira Practice empty (or set to `All`) makes the mapping apply to every project. Selecting names restricts it to projects whose Region or Practice name matches. When several mappings target the same Jira field, the most specific wins: Region and Practice both set beats Region only or Practice only, which rank equal (the mapping created first wins a tie), and an unscoped mapping comes last. A mapping scoped to the work item's Jira space with **Jira Space Keys** is considered before Region and Practice (Step 12). Add the Jira Region and Jira Practice picklist values in Setup → Object Manager → Account Code Mapping → Fields & Relationships, matching the names of your Region and Practice records exactly.

**Jira Picklist Value Mapping.** Three line forms are supported: `Klient => Jira` (both directions), `=> Jira` (the value sent to Jira when the Klient field is blank), and `Klient <- Jira` (Jira to Klient only, for extra Jira values with no 1:1 Klient counterpart). Lines starting with `#` are comments. Value mapping applies only when the Klient field is a picklist or multipicklist; text, number and date fields pass through unchanged.

**Starter status mapping example.** To sync Status against a typical three-state Jira workflow (`To Do` / `In Progress` / `Done`), create a mapping with **Accounting System Field API Name** = `status`, **Klient Field API Name** = `Krow__Status__c`, and these six lines in **Jira Picklist Value Mapping**:

`Not Started => To Do`

`Pending Review => To Do`

`Blocked => To Do`

`In Progress => In Progress`

`Completed => Done`

`Cancelled => Done`

Outbound, three Klient values collapse onto Jira's `To Do` and two onto `Done`. Inbound, the first matching line wins: Jira's `To Do` lands as `Not Started` and `Done` as `Completed`. Reorder the lines to choose a different inbound default. To send a default when `Krow__Status__c` is blank, add a line such as `=> To Do`.

Outbound, the other fields are sent first, then the issue is moved through the Jira workflow transition that leads to the mapped status. If no such transition is available from the issue's current status, the rest of the sync still succeeds and the task's Sync Message notes "Status transition skipped" (see Troubleshooting).

**Who can push mapped fields.** When a user saves a task or pushes it from the Task Summary, mapped Klient fields that user can't read are left out of the push. Give users read access to every mapped Klient field.

**Mapping limitations:** Reference fields (Lookup, Master-Detail) are not supported outbound. Option-type Jira fields (single-select custom fields that expect `{value: "..."}` objects) are not supported outbound, because a plain string is always sent; map these to text-type Jira fields. Blank Klient values are skipped on outbound; clearing a Klient field doesn't clear the Jira side. Project-level mappings are not supported: `Krow__Task__c` only.

### Step 10 (Optional): Enable Cascading Delete to Jira

▼

**Why:** Deleting a Klient task or project can optionally delete its Jira issue or Jira project too.

**Where:** Salesforce, signed in as a **System Administrator** or a user with **Klient Jira Sync Admin** (Step 3).

By default, deleting a Klient task or project leaves Jira untouched. Two settings on the **Krow User Configuration** custom setting opt in, both off by default:

- **Enable Jira Issue Delete** (`Enable_Jira_Issue_Delete__c`): deleting a Klient task deletes its linked Jira issue. A Jira issue is not deleted while another Klient task is still linked to it, which happens with selected work items (Step 13): the issue is deleted only with its last linked task.
- **Enable Jira Project Delete** (`Enable_Jira_Project_Delete__c`): deleting a Klient project deletes its linked Jira project, by its stored project key, and every issue in it. Deleting a Klient project linked to one Jira work item never deletes anything in Jira.

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Custom Settings** and open it.
2. Click **Manage** next to **Krow User Configuration**.
3. Click **Edit** on the Default Organization Level Value row (or on the Profile or User row you want to scope the behavior to).
4. Check **Enable Jira Issue Delete**, **Enable Jira Project Delete**, or both.
5. Click **Save**.

Because Krow User Configuration is a hierarchy custom setting, you can scope cascading deletes narrowly, for example leave them off org-wide but on for a single integration user. Each setting is read on every delete, so unchecking it takes effect immediately.

**Caution:** Cascading deletes are destructive in Jira. A deleted Jira issue can't be restored; Jira Cloud keeps a deleted project in its trash for 60 days. Test in a sandbox first, and consider leaving both settings off in production if your team also works on the Jira side directly.

### Step 11 (Optional): Show Jira Work Type Icons (Trusted URL)

▼

**Why:** Shows each Jira work type's icon in the work item list on the Klient Jira Sync tab.

**Where:** Salesforce, signed in as a **System Administrator**.

When you choose a work item (Step 7), the list and the **Work Types** buttons show Jira's icons. On the Klient Jira Sync tab, Salesforce blocks images from Jira until you trust Jira's image address. Without this step everything still works; the icons just aren't shown. The **Link Jira Project** button on the project record shows them either way.

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Trusted URLs** and open it (called **CSP Trusted Sites** in older orgs).
2. Click **New Trusted URL**.
3. **API Name**:

`Jira_Atlassian_API`

4. **URL**:

`https://api.atlassian.com`

5. **CSP Context**: **Lightning Experience Pages**.
6. Under **CSP Directives**, select only **img-src (images)**.
7. Click **Save**.

If the icons still don't show, add a second Trusted URL the same way for your Jira site (for example `https://yourcompany.atlassian.net`), again with only img-src selected.

### Step 12 (Optional): Scope Field Mappings to Jira Spaces

▼

**Why:** Gives each Jira space its own mapping when spaces use different statuses or picklist values for one field.

**Where:** Salesforce, signed in as a **System Administrator** for the page layout; then as a System Administrator or a user with **Klient Jira Sync Admin** (Step 3) for the mappings.

**Jira Space Keys** (`Jira_Project_Keys__c`) on **Account Code Mapping** (`Krow__Account_Code_Mapping__c`) limits a mapping to the work items of specific Jira spaces (projects). A mapping with the field blank applies to every space. The package does not place the field on the page layout, so add it first.

#### Add Jira Space Keys to the Account Code Mapping Page Layout

1. Click the **gear icon** (top right) → **Setup**. Click **Object Manager**, open **Account Code Mapping**, and click **Page Layouts**.
2. Edit the layout used by the people who maintain mappings.
3. In the layout palette, select **Fields**.
4. Drag **Jira Space Keys** onto the layout.
5. Click **Save**.

#### Create One Mapping per Jira Space

Use this when two spaces have different statuses or picklist values for the same Jira field. A space-scoped mapping can also point to a different Klient field.

1. Open the **Account Code Mapping** tab from the App Launcher.
2. Keep the mapping that has **Jira Space Keys** blank if spaces without their own mapping should still sync the field.
3. Click **New** and create one more mapping for the same Jira field (same **Accounting System Field API Name**, Step 9) for each space that differs.
4. Set **Jira Space Keys** to the key of the space, or to several keys separated by commas, for example:

`TLE, REVQ`

5. Fill in **Jira Picklist Value Mapping** with that space's values (Step 9).
6. Click **Save**.
7. Open the **Klient Jira Sync** tab and click **Search Jira Projects**.
8. Click **Summary** next to a Jira project and check the Klient field shown beside the Jira field: it is the one from the mapping that applies to that space.

#### What to Enter in Jira Space Keys

- **Blank:** the mapping applies to every space.
- **Keys separated by commas:** the mapping applies only to work items of those spaces.

`TLE, REVQ`

- **A colon before a key** excludes that space: the mapping applies to every space except TLE.

`:TLE`

The key is the short code in front of every work item number in a space: work item `TLE-9` belongs to the space with key `TLE`. The Klient Jira Sync tab also shows it in the **Key** column. Upper and lower case are treated the same. A key that is both listed and excluded is excluded.

#### Which Mapping Wins

When several mappings for the same Jira field apply to a work item, the first of these wins:

1. A mapping that names the work item's space.
2. A mapping that only excludes other spaces.
3. A mapping with **Jira Space Keys** blank.

The space comes before Region and Practice, which decide only between mappings on the same line of this list; a remaining tie goes to the mapping created first. A mapping scoped to other spaces never applies: if the only mapping for a field names `TLE`, that field is not synced for work items of other spaces.

The space is taken from the work item's key, so in a project with selected work items (Step 13) each task follows the mapping of its own space. For a task that is being created in Jira, the space is the one the Klient project is linked to. If the space is not known, only mappings with **Jira Space Keys** blank apply.

#### Who Can Edit Jira Space Keys

The field is read-only with **Klient Jira Sync** and editable with **Klient Jira Sync Admin** (Step 3) or as a System Administrator. If your org uses custom profiles for field-level security, add the field permission by hand: read access for everyone who syncs, edit access only for the people who maintain mappings.

### Step 13 (Optional): Set Up Selected Work Items

▼

**Why:** Lets project managers fill a Klient project with only the Jira work items they pick, from any space.

**Where:** Salesforce, signed in as a **System Administrator**.

A Klient project that uses selected work items holds only the Jira work items someone picks by hand, instead of every work item of a Jira space or of one work item such as an Epic. Use it when a Jira space or an Epic holds work for several Klient projects, when one Klient project takes work items from several Epics or spaces, or when one work item must appear in several Klient projects.

The **Klient Jira Sync** permission set (Step 2) already includes what picking needs: the **Jira Sync Scope** (`Jira_Sync_Scope__c`) field of Klient Project and the `JiraSelectedWorkItemsController` Apex class. Picking also needs edit access to the project; it does not need Klient Jira Sync Admin. Jira Sync Scope is set by the buttons, so it does not need to be on a page layout.

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Permission Sets** and open it.
2. Click **Klient Jira Sync**.
3. Click **Manage Assignments**.
4. Confirm the project managers who will pick work items are listed; add the missing ones with **Add Assignments** (Step 2).
5. In Setup, click **Object Manager**, open **Klient Project**, and click **Page Layouts**.
6. Edit the layout your project managers see.
7. Confirm **Jira Sync** is in the Salesforce Mobile and Lightning Experience Actions section; if it is not, add it (Step 6). Project managers need this action to pick work items from the project record.
8. Click **Save**.
9. Schedule the auto-sync if picked tasks should be updated without a click (Step 8). The same scheduled job serves both kinds of project.

If your org uses custom profiles instead of permission sets, add the **Jira Sync Scope** field and the `JiraSelectedWorkItemsController` Apex class to those profiles by hand.

#### Check the Setup on One Project

1. Open a Klient project that has no Jira link and click **Jira Sync**.
2. Under **Pick the work items yourself**, click **Use selected work items**. This turns **Project auto-sync** on for the project.
3. Click **Add Jira work items**.
4. Choose a **Jira space**.
5. In **Search by key or summary**, type part of a key or summary and click **Search**.
6. Tick the work items. Up to 100 work items can be added at a time.
7. To nest the tasks as in Jira, tick **Create parent tasks for the epic and anything above it**.
8. Click **Add work items**.
9. Change one of the work items in Jira, then click **Refresh synced tasks** and check that its task is updated and no other work item is imported.

A project can also be switched from the **Selected Work Items** tab of the Klient Jira Sync page, under **Set up another project**; that tab lists the Klient projects that use selected work items. On the **Full Sync** tab, a Jira space that has work items synced one by one shows **Selected work items: N**; clicking it opens the Selected Work Items tab.

#### Rules and Limits

- **Jira is the source.** These tasks sync from Jira to Klient only, and are created with **Update Task In Jira** off.
- **No space or work item link.** A project that uses selected work items can't be linked to a Jira space or work item ("This Klient project syncs selected Jira work items only, so it can't be linked to a whole Jira space or work item."), and it is not offered when linking a Jira project to an existing Klient project. A linked project can't be switched to selected work items.
- **Any space, several projects.** The picked work items can come from any Jira space, and the same work item can have a task in several Klient projects.
- **Nothing is imported unless picked.Refresh synced tasks**, and the scheduled auto-sync while **Project auto-sync** is on, update the picked tasks whose own **Auto-sync** toggle is on and import nothing else. A work item added later to the same Epic appears only when someone picks it.
- **Project auto-sync off.** The scheduled job skips the project and the task toggles show **Paused**; **Refresh synced tasks** still updates the tasks.
- **Parent tasks.** With **Create parent tasks for the epic and anything above it** ticked, the Jira parents of each picked work item are created as parent tasks. Their other children are not imported.
- **Removing a work item.** There is no button to remove a picked work item or to switch a project back to Full Sync. To remove a work item, delete its Klient task.
- **Deleting a task.** With **Enable Jira Issue Delete** on (Step 10), the Jira work item is not deleted while another Klient task still links to it; it is deleted only with its last linked task.
- **Work items gone from Jira.** A work item that was deleted in Jira, or that the Jira service account can't see, is reported by the refresh as "no longer found in Jira". Its task stays in Klient.
- **Size.** A refresh runs in one go and is meant for projects with up to a few hundred picked work items. The list shows up to 2,000 tasks.
- **Field mappings.** Mappings apply as for every sync. A mapping with **Jira Space Keys** follows the space of each work item, so one project can hold tasks from spaces with different statuses (Step 12).
- **Assignees.** Assignees that Klient refuses when work items are added are shown in the result of **Add work items**. The scheduled auto-sync creates no tasks for these projects, so it reports none.

## 2. Upgrading from 1.5

### Upgrading from 1.5: Post-Upgrade Actions

▼

**Why:** Brings an org set up on version 1.5 in line with the current tab, permissions and delete settings.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Add the **Klient Jira Sync** tab to your Klient app (Step 5).
2. In the same **Navigation Items** list, move the tab of the Jira Sync page you built in Lightning App Builder back to Available Items, then click **Save**.
3. Assign **Klient Jira Sync Admin** to the people who are not System Administrators and who manage the schedule, the Jira settings or the Jira fields of Account Code Mappings (Step 3).
4. Decide whether to check **Enable Jira Project Delete** (Step 10). Deleting a Klient project deletes its Jira project only when it is checked; in 1.5 it always did.
5. Add **JIRA Issue Key**, **JIRA Issue Type** and **JIRA Issue URL** to the Klient Project page layout (Step 6).
6. Confirm everyone who syncs has **Klient Jira Sync**, the Klient (Krow) permission sets for Projects, Tasks, Task Assignments and Project Resources, and edit access to the projects and tasks they sync (Step 2).
7. Give those users read access to every Klient field used in an Account Code Mapping (Step 9).
8. Optionally add the Trusted URL for Jira work type icons (Step 11).
9. Optionally add **Jira Space Keys** to the Account Code Mapping page layout (Step 12).
10. Confirm **Jira Sync** is on the Klient Project page layout if project managers pick work items from the project record (Step 13).

Scheduled auto-sync jobs keep running after the upgrade; they need no action.

## 3. Permission Configuration

### Klient Jira Sync Permission Set Overview

▼

**Why:** Two packaged permission sets bundle the integration's access, so assignment is one click per user.

**Where:** Salesforce, Setup → Permission Sets.

The managed package ships two permission sets: **Klient Jira Sync** for everyone who uses the integration (Step 2) and **Klient Jira Sync Admin** for the people who manage the schedule and the Jira settings (Step 3).

- **Klient Jira Sync:** the Klient Jira Sync tab, the Link Jira Project and Sync From Jira buttons, and read and edit access to the Jira fields of Klient projects and tasks. The Jira settings (Jira Base URL, Enable Jira Issue Delete, Enable Jira Project Delete) and the Jira fields of Account Code Mappings are read-only in this set.
- **Klient Jira Sync Admin:** the **Manage Jira Sync Schedule** custom permission, which shows the schedule buttons on the Scheduled Job tab, and edit access to the Jira settings and the Jira fields of Account Code Mappings. Assign it together with Klient Jira Sync.

Neither set grants access to Klient objects themselves. Users also need the Klient (Krow) permission sets for Projects, Tasks, Task Assignments and Project Resources.

#### Custom Profiles

If your org enforces field-level security through custom profiles rather than permission sets, replicate the same access on the profile. The two packaged permission sets are the canonical source: open them in Setup → Permission Sets as a reference rather than maintaining the list by hand. Make sure the profiles include **Jira Space Keys** (`Jira_Project_Keys__c`) on Account Code Mapping (Step 12), and **Jira Sync Scope** (`Jira_Sync_Scope__c`) on Klient Project with the `JiraSelectedWorkItemsController` Apex class (Step 13).

## 4. Troubleshooting

| Symptom | Fix |
| --- | --- |
| Unable to connect to Jira: **Search Jira Projects** returns an error instead of your Jira projects. | Check the `JIRA_API` Named Credential (Step 1): the Name is exactly `JIRA_API`; the URL is the `https://api.atlassian.com/ex/jira/<your_cloud_id>/` gateway form with your own Cloud ID and nothing after it (no `/rest/api/3`); Identity Type is Named Principal; Authentication Protocol is Password Authentication; the Username is the service account's email address; the Password is a current API token with all the scopes listed in Step 1. If the token has expired, create a new one in Atlassian Administration → Directory → Service accounts and paste it into Password. |
| The tab or a record action shows "Jira Integration is Not Enabled", or an action fails with "Jira integration is disabled. Ask your administrator to enable it in Krow User Configuration." | Check **Enable Jira Integration** on Krow User Configuration at the most specific level that applies to the user: User, then Profile, then Organization Defaults (Step 4). |
| The **Klient Jira Sync** tab is missing from the app or the App Launcher. | Assign the **Klient Jira Sync** permission set (Step 2), then add the tab to the app's Navigation Items (Step 5). |
| "You need the Manage Jira Sync Schedule permission (Klient Jira Sync Admin permission set) to change the sync schedule." | Assign **Klient Jira Sync Admin** to the user (Step 3). System Administrators with Modify All Data don't need it. |
| The **Scheduled Job** tab shows no schedule buttons, or "Ask an administrator with the Klient Jira Sync Admin permission set to set up the schedule." | The user doesn't have Klient Jira Sync Admin or Modify All Data. Assign Klient Jira Sync Admin (Step 3), or have an administrator schedule the sync (Step 8). |
| **Every 15 Minutes** and **Hourly** are not shown, but **Unschedule All** is. | A schedule already exists. Click **Unschedule All**, confirm with **Unschedule**, then choose the new cadence (Step 8). |
| A user can't edit Jira Base URL, Enable Jira Issue Delete, Enable Jira Project Delete, or the Jira Sync Direction, Jira Region, Jira Practice, Jira Picklist Value Mapping or Jira Space Keys of an Account Code Mapping. | These fields are read-only in Klient Jira Sync. Assign **Klient Jira Sync Admin** (Step 3), or have a System Administrator edit them. |
| "You do not have permission to edit this record." or "You do not have access to this record." when linking, importing, toggling auto-sync or pushing a task. | Give the user edit access to the Klient project or task (sharing), and the Klient (Krow) permission sets for Projects, Tasks, Task Assignments and Project Resources (Step 2). |
| Project sync fails with "Project already exists in Klient". | A Klient project is already linked to this Jira project. Find it under **Projects Already Synced** on the Klient Jira Sync tab and sync from there. If it is a duplicate, delete the unwanted Klient project (Step 10 explains when that also deletes the Jira project). |
| "This Jira project is already linked to …", or "A work item in Jira project … is already linked to …. Link a work item instead of the whole project." | The Jira project, or a work item in it, already belongs to another Klient project. Link a different work item instead of the whole Jira project (Step 7). The other Klient project is named only if you can see it; otherwise the message says "another Klient project". |
| "This Klient project is already linked to Jira …" | A linked Klient project can't be linked again. To move a work item link, clear the project's four JIRA Issue fields, then link it again (Step 7). |
| "A work item under … is already linked to another Klient project…", or the work item "sits under a work item that is linked to another Klient project". | Both Klient projects would sync the same work items. Choose a work item that doesn't overlap an existing link (Step 7, Rules That Prevent Double Syncing). |
| "This Klient project is not linked to Jira." on Sync Tasks, or the **Jira Sync** action shows "This project is not linked to Jira". | Link the project with **Link Jira Project** first (Steps 6 and 7), or click **Use selected work items** in the Jira Sync action to pick its work items by hand (Step 13). |
| "The Jira work item id on this Klient project is not valid. Link the project again." | Clear the project's JIRA Issue ID, JIRA Issue Key, JIRA Issue Type and JIRA Issue URL, then link it again with **Link Jira Project** (Step 7). |
| "A task sync is already running for this project. Try again once it finishes." | Only one task sync runs per project at a time, scheduled or user-started. Wait for it to finish; the project's Sync Message shows the totals. A sync that has reported no progress for 15 minutes doesn't block a new one. |
| The project's Sync Message ends with "Failed: n" and an error. | The other tasks were synced. The error shown is the first failure, often a field the user can't edit. Grant the access (Step 2), then run **Sync All Tasks** again. |
| Existing tasks are counted as Skipped and not updated from Jira. | Existing tasks are updated only when their own **Auto-Sync** is on. Turn it on per task, or with **Auto-Sync All** in the Task Summary; if those toggles are disabled, turn on **Project Auto-Sync** first (Step 8). |
| Auto-Sync not running: no project updates arrive from Jira. | Open the **Scheduled Job** tab of the Klient Jira Sync page and confirm a job is listed with a future Next Run; if none, the Full Sync tab shows "No sync schedule is set up, so Auto-Sync does not run for any project." and an administrator schedules one (Step 8). Confirm the project's **Auto-Sync** (Project Auto-Sync) is on (Step 8). Confirm **Enable Jira Integration** is checked at the org level; while it is off, scheduled runs do nothing (Step 4). Click **Run Now** on the Scheduled Job tab to test immediately. |
| A task is not created in Jira. | Confirm the project is linked to a whole Jira project (**JIRA Project Key** populated), **Create Task In Jira** (`Krow__Create_Task_In_Jira__c`) is checked on the task, and the user who saved it has Enable Jira Integration checked (Step 4). Read the task's Sync Message for the error from Jira. |
| The task's Sync Message reads "Project is linked to a Jira work item - create the issue in Jira". | Tasks of a project linked to one work item are not created in Jira. Create the issue in Jira under the linked work item, then import it with **Sync Tasks** (Step 7). |
| A subtask fails to create in Jira. | The parent Klient task (`Krow__Parent_Task__c`) must already have a Jira issue (`Krow__Jira_Task_Id__c` populated): save the parent first, then save the child again. In Jira, confirm the project has a **Sub-task** issue type, or change **Jira Issue Type** on the Klient task to one the project allows. Read the task's Sync Message for the exact error. |
| The Jira assignee is missing or wrong. | The assignee and reporter are sent only when the Jira issue is created, by Create Task In Jira or by the Task Summary **Sync** push of a Klient task. Later Task Assignment changes and task saves never change them, so change the assignee in Jira for an existing issue. For new tasks, add the Task Assignment before checking Create Task In Jira. One Task Assignment is used; with none, the task owner is used. Confirm the assigned Project Resource has **Jira Username** populated with the Jira account ID (Match with Jira User, Step 6), and that the Jira user can be assigned issues in that Jira project. |
| Imported tasks have no Task Assignment. | The Jira assignee is matched by the Jira account ID in a Project Resource's **Jira Username**. Run **Match with Jira User** on the Project Resource (Step 6), or enter the account ID by hand, before importing. If the sync result says "assignee not set", Klient refused the Task Assignment: see the next row. |
| The sync result or the project's Sync Message ends with "1 assignee not set (A Role is required when assigning a resource to a task.)", or another reason in the brackets. | The task was created and a Project Resource matched the Jira assignee, but Klient refused the Task Assignment; the other assignments of the same sync were saved. The message gives the number of assignees and Klient's reason for the first one. For a missing role, create the Project Role if none exists, then set **Project Role** on the Project Resource. Other causes are a validation rule or required field on Task Assignment, or a user who can't create Task Assignments. Then add the Task Assignment on the task by hand: the sync creates assignments only when it creates the task, so syncing again does not add it. A Jira assignee with no matching Project Resource is not counted. |
| The Sync Message reads "Status transition skipped: … not reachable from current Jira state". | The Jira workflow has no transition from the issue's current status to the mapped one. Adjust the Jira workflow, or change the mapping to target a reachable status (Step 9). The rest of the sync still succeeded. |
| The Sync Message reads "Status sync skipped: no Jira value mapped for Klient status …". | Add a `Klient Value => Jira Value` line for that status to the mapping's **Jira Picklist Value Mapping** (Step 9). Leave a status out on purpose if it should never move the Jira issue. |
| A mapped field is not sent to Jira when a task is saved or pushed. | The user can't read the Klient field, so it was left out: grant read access through a permission set (Step 9). Also check the mapping's **Jira Sync Direction** is `Both` or `Klient to Jira`. |
| A mapping with **Jira Space Keys** is not applied to a work item, or a mapped field is not synced for one Jira space. | Check the key is the key of the work item's space, taken from the work item key (`TLE-9` is in `TLE`), not from the Klient project, and that it has no colon in front (`:TLE` excludes the space). Check the mapping's Jira Sync Direction, Jira Region and Jira Practice match the task. A Klient task with no Jira Issue Key uses the space the project is linked to. If no mapping for the field has Jira Space Keys blank, work items of spaces that are not named do not sync that field: add a blank mapping for the other spaces. Open the **Summary** of the Jira project to see which Klient field is shown beside the Jira field, then run the sync again (Step 12). |
| **Jira Space Keys** is not visible on an Account Code Mapping. | Add the field to the Account Code Mapping page layout; the package does not place it there (Step 12). On custom profiles, also add the field permission by hand. |
| Chatter posts don't appear in Jira. | Check **Update Chatter to Jira** on the task (opt-in per task). Confirm the posting user has Enable Jira Integration checked (Step 4) and the task has a Jira issue (`Krow__Jira_Task_Id__c` populated). For an @mention in Jira, the posting user needs a Project Resource on the project with Jira Username populated (Step 6); without it the post still syncs as a plain comment. |
| **Link Jira Project** or **Jira Sync** is not visible on the project record. | Add both to the layout assigned to the user's profile (check Page Layout Assignment), clicking **override the predefined actions** first if needed (Step 6). Confirm the user has Klient Jira Sync (Step 2). |
| A Jira link on a Klient record doesn't open, or isn't a link. | Set **Jira Base URL** to your Jira site address, starting with `https://` (Step 1). Links open only http and https addresses. |
| Work type icons are missing from the work item list on the Klient Jira Sync tab. | Add the `https://api.atlassian.com` Trusted URL with img-src only (Step 11). |
| Deleting a Klient project didn't delete its Jira project, or deleting a task didn't delete its Jira issue. | Check **Enable Jira Project Delete** or **Enable Jira Issue Delete** for the deleting user (Step 10). Deleting a project linked to one work item never deletes anything in Jira; its tasks follow Enable Jira Issue Delete. A Jira issue is also kept while another Klient task is still linked to it (Step 13). |
| The Task Summary shows a **Linked Tasks Missing in Jira** list. | These Klient tasks have a broken link to Jira. Each row has a **View** button and names the problem:"Not found in Jira (deleted, or hidden from the integration user)", "Moved in Jira to KEY-123, outside the linked space", "Still in Jira as KEY-123, but no longer under the linked work item", "Another Klient task is linked to the same Jira issue" or "The Jira id on this task is not valid". The list appears only when there is at least one such task. |
| The Task Summary reads "Jira could not be read to the end, so these lists are partial and linked tasks were not all checked against Jira." | The lists show only the part of the Jira project that was read. Click **Refresh** to try again. |
| The Task Summary reads "A task sync is running for this project. These lists are not final until it finishes." | A background task sync is still writing tasks. Wait for "The task sync has finished. Use Refresh to load the final lists.", then click **Refresh**. |
| In a project that uses selected work items, a Jira work item is missing or its task is not updated. | Open the project's **Jira Sync** action, or the **Selected Work Items** tab, and check the toggles and the **Last synced** column. A work item that was never picked is never imported, even when it is added to an Epic whose other work items were picked: add it with **Add Jira work items**. A task whose own **Auto-sync** toggle is off is skipped by refreshes. With **Project auto-sync** off, or with no sync schedule (Step 8), the scheduled job does not update the project; **Refresh synced tasks** still does. If the Jira status did not change the Klient status, no Account Code Mapping maps the Jira `status` field for that work item's space (Steps 9 and 12). |
| **Refresh synced tasks** reports work items "no longer found in Jira". | The work item was deleted in Jira, or the Jira service account can't see it. Its task stays in Klient (Step 13). |
| "This project does not sync selected work items." | The project is linked to a Jira space or work item, or was never switched to selected work items. Only a project with no Jira link can be switched (Step 13). |
| "This Klient project syncs selected Jira work items only, so it can't be linked to a whole Jira space or work item." | A project that uses selected work items can't be linked. Link a different Klient project to the Jira space or work item (Step 13). |

## 5. Security and Scope

- **User actions run with the user's own access.** The Klient Jira Sync tab and the record actions show only the projects, tasks and fields the user can read, and linking, importing, toggling auto-sync and pushing need edit access to the record and to the fields written.
- **Background work runs in system mode.** The scheduled auto-sync and the push to Jira when a record is saved keep working regardless of who scheduled them or who edited the record.
- **Jira sees one account.** Every request to Jira runs as the service account in the `JIRA_API` Named Credential. To revoke access, revoke its API token in Atlassian Administration.
- **Other projects stay private.** When a link is refused, the other Klient project is named only if the user can see it.
- **Kill switch.** Unchecking Enable Jira Integration stops all sync; only viewing and unscheduling remain (Step 4).
