---
title: "Jira Sync - eLearning"
type: "eLearning"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4ITKA0"
keywords: "Jira Sync, Salesforce Jira integration, Klient Jira Sync, Jira Cloud integration, Bidirectional Jira sync, Salesforce Jira REST API, Project sync Jira Salesforce, Jira issue sync to Salesforce, Auto-Sync Jira Klient, Account Code Mapping Jira, Jira custom field mapping Salesforce, Klient PSA Jira, Jira Epic link, Jira work item, Klient Jira Sync Admin, Jira Sync eLearning"
---

# Jira Sync - eLearning

> Interactive course on Jira Sync: the three directions of flow, bringing Jira projects and issues in, linking a Klient project to a single Jira work item such as an Epic, pushing Klient changes back out, scheduling automa

*eLearning · [Jira Sync](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4ITKA0)*

---

Jira Sync keeps Klient PSA and Jira describing the same work. Projects and issues come in from Jira, changes in Klient go back out, and Chatter conversations land as Jira comments — so delivery teams stay in Jira while the commercial record stays in Klient PSA.

It is a big integration with a lot of switches. This course walks the directions of travel first, then the controls that decide what actually moves.

## In this course you'll learn

- Which way each kind of data flows — and the one that only goes one way
- How to bring Jira projects and issues into Klient PSA
- How to link a Klient project to one Jira work item, such as an Epic, instead of a whole Jira project
- How to sync only the Jira work items you pick, from any Jira space
- What pushes back out to Jira, and what deletes
- How automatic syncing is scheduled and scoped — and who can change the schedule and the integration settings
- How fields, picklists and people are matched between the two systems
- The setup and the kill switch

## The Three Flows

Before any setting makes sense, get the directions straight.

#### Inbound — Jira to Klient

You search Jira for projects, pick the ones you want, and sync them in along with their issues. Driven from the **Klient Jira Sync** tab, and kept current by a scheduled auto-sync.

#### Outbound — Klient to Jira

Saving or deleting Klient projects and tasks pushes creates, updates and (optionally) deletes back to Jira. Driven by checkboxes on the records.

#### Chatter to Jira comments

Chatter posts and replies on a task become Jira comments. **This one is one-way only** — Jira comments do not come back into Chatter.

That last point catches teams out. If a Jira-side comment matters to the Klient record, someone has to bring it across deliberately.

## Bringing Jira Projects In

The **Klient Jira Sync** page (App Launcher → Klient Jira Sync) is where inbound work starts. It has three tabs: **Full Sync**, **Selected Work Items** and **Scheduled Job**. This lesson and the next one use **Full Sync**; the other two tabs each have their own lesson further on.

**Full Sync** shows summary cards — Total Projects, Not Yet Synced, Already Synced — and two tables splitting Jira projects into those you have brought in and those you have not.

1. **Search Jira Projects** to load what is available. **Search Since Date** with the date picker narrows to recent activity, which matters in a Jira instance with a long history: it returns up to 45 Jira projects that have issues created since the date. If you expect more, pick a later date.
2. Find the project in **Projects Not Yet Synced**.
3. **Sync Now** asks what to bring in. Choose **The whole Jira project** and click **Import Project** to create the Klient project. (The other choice, one work item in it, is the next lesson.)
4. In **Projects Already Synced**, **Sync Tasks** brings the issues in: **Sync All Tasks** imports everything, **Sync Specific Task** lets you pick.
5. **View** opens the resulting Klient project.

**Sync All Tasks** runs in the background — you see "Task Sync Started" and can carry on working. When it finishes, the totals land in the project's **Sync Message**: Created, Updated, Unchanged and Skipped, plus Failed when any task could not be saved. If Klient refuses the task assignment of an imported task, the task is still created and the message ends with the count and Klient's reason, for example "1 assignee not set (A Role is required when assigning a resource to a task.)".

Two modals give you detail before or after syncing: a **Project Summary** (the **Summary** button), and a **Task Summary** (opened by **Sync Specific Task**) with three lists for reviewing what came across — New Issues in Jira, New Tasks in Klient, and Already Synced Issues.

In the Already Synced list, the **Status** column shows the status of the Klient task and **Last Synced** shows when a sync last checked the task against Jira. A fourth list, **Linked Tasks Missing in Jira**, appears only when at least one Klient task has a broken link to Jira: the issue is not found in Jira, it moved outside the linked Jira project, it is no longer under the linked work item, another Klient task is linked to the same issue, or the Jira id on the task is not valid. Each row names the problem and has a **View** button.

### Already have a Klient project?

Link it rather than syncing a duplicate. Turn on **Enable Link to Existing Project**, click **Link to Existing** next to the Jira project, choose the Klient project and click **Next**, then link the whole Jira project (**Link Project**) or one work item in it (**Link Work Item**). The **Link Jira Project** button on the Klient project record does the same from the other side.

This is the right move when the commercial project was created in Klient first and the Jira project came later — which is the normal order in most organizations.

### What the sync works out for itself

- **Hierarchy is preserved** — the sync runs in two passes so parent and child relationships survive, rather than arriving as a flat list.
- **Issue types are detected** — Task, Epic and Sub-task are recognised and mapped appropriately.
- **Assignments are created** — when an issue's assignee matches a Klient resource, a task assignment is created automatically.
- **Scope follows the link** — a project linked to the whole Jira project gets every issue in it; a project linked to one work item gets only what sits under that item, as the next lesson explains.

## Linking to a Single Jira Work Item

Many teams keep one Jira project per customer and track each engagement as a work item inside it — an Epic, or a custom work type such as "Project". Klient matches that model: a Klient project can be linked to **one work item** instead of to the whole Jira project, so several Klient projects can share one Jira project, each with its own Epic.

A Klient project is linked to a whole Jira project **or** to one work item — never both.

### Two ways to make the link

- **Start from the Klient project** — open it, click **Link Jira Project**, select the Jira project, choose **Link to one top-level work item in it**, click **Next: Choose Work Item**, select the item and click **Link Work Item**.
- **Start from Jira** — on the **Full Sync** tab of the Klient Jira Sync page, click **Sync Now** next to the Jira project, choose **One top-level work item in it**, click **Next: Choose Work Item**, select the item and click **Create Klient Project**. The new project takes the work item's summary as its name and its description.

The list shows top-level work items first; turn on **Show sub-level work items** to also see items that sit under another item. Any work type can be linked except a sub-task.

#### What comes in

**Sync Tasks** and the scheduled auto-sync bring in everything **under** the linked work item: its children, their children, and their sub-tasks. Other work items in the Jira project are left alone.

The linked work item itself does not become a Klient task — it *is* the project. Work items connected only by issue links are not included.

#### What Klient never does in Jira

For a work-item-linked project, Klient never creates, renames or deletes the Jira project or the linked work item. Renaming or deleting the Klient project leaves Jira untouched, even when Enable Jira Project Delete is on.

Tasks created in Klient for the project are **not** created in Jira. Their Sync Message reads "Project is linked to a Jira work item - create the issue in Jira". Create the issue in Jira under the linked item, and the next task sync brings it in.

#### Rules that prevent double syncing

- A Jira project linked as a whole can't have its work items linked separately.
- A Jira project that has a linked work item can't be linked, or imported, as a whole.
- A work item can't be linked if it sits under, or above, an item already linked to another Klient project.
- A Klient project links to one Jira project or work item, and a work item to one Klient project.

When a link is refused, the message names the other Klient project only if you can see it; otherwise it says "another Klient project".

#### Where the link shows

The work item's details are stored on the Klient project in **JIRA Issue ID**, **JIRA Issue Key**, **JIRA Issue Type** and **JIRA Issue URL**. The Jira project fields stay blank.

On the **Full Sync** tab the project appears in **Projects Already Synced** with the work item key and its work type. The Jira project itself stays in **Projects Not Yet Synced**, so its other work items can still be linked to other Klient projects. To unlink, clear the four JIRA Issue fields.

*A real use case: an agency runs one Jira project per client, with an Epic per statement of work. When a new SOW is signed, the project manager clicks Sync Now, picks the new Epic and creates the Klient project from it — the delivery team keeps working in the same Jira project, and the Klient project tracks only that engagement's work.*

## Syncing Only the Work Items You Pick

The two links you have seen so far are full syncs: a Klient project linked to a whole Jira project gets every work item in it, and a project linked to one work item gets everything under that item. Some work does not divide that way: one Jira project holds the work of every customer, or one Epic holds work for several engagements. For those cases a Klient project can use **selected work items**: it holds only the Jira work items you pick by hand.

- The project is not linked to a Jira project or to a work item. Each task is linked to its own Jira work item.
- The work items can come from any **Jira space**, the name the picker uses for a Jira project.
- The same work item can have a task in several Klient projects.
- A project syncs one way or the other. A project that uses selected work items can't be linked to a whole Jira project or work item, and a linked project can't be switched to selected work items.

### Set up the project and pick the work items

1. Open a Klient project that is not linked to Jira and click the **Jira Sync** action. Under **Pick the work items yourself**, click **Use selected work items**. The project syncs selected work items from then on, with **Project auto-sync** on.
2. Click **Add Jira work items**.
3. Choose a **Jira space**. Its work items are listed oldest first, each under its parent. To narrow the list, type a key (TLE-9) or words from the summary and click **Search**.
4. Tick the work items. Ticking a parent does not tick its children: each work item is picked on its own, and sub-tasks can be picked.
5. Leave **Create parent tasks for the epic and anything above it** ticked to file each task under its Jira parents, then click **Add work items**. The result says what was done, for example "3 work items added, 1 parent task created."

You can also start from the Klient Jira Sync page. The **Selected Work Items** tab lists the projects that use selected work items, with their auto-sync state and last sync; **Work items** opens one. For another project, type at least 2 letters under **Set up another project**, click the project, then **Use selected work items**.

With **Create parent tasks for the epic and anything above it** ticked, the parents of each picked work item are created as parent tasks, so the Klient tasks nest as they do in Jira. The other children of those parents are not imported. Untick it when a work item should be added without its epic, for example a bug that belongs to another customer's epic.

Up to 100 work items can be added at a time, and the picker reads the first 500 work items of a search, so search by key or summary when a space is large.

### Keeping the picked tasks current

- **Refresh synced tasks** reads the picked work items from Jira and updates the tasks that have auto-sync on. The result says, for example, "4 tasks updated, 12 unchanged, 1 skipped, 1 no longer found in Jira."
- The **scheduled auto-sync** does the same for every project that has **Project auto-sync** on. Neither one ever imports a work item that was not picked.
- **Jira is the source** for these tasks. A task created by a pick has **Update Task In Jira** off, so edits made in Klient are not pushed to Jira.
- To remove a work item from the project, delete its Klient task.

*A real use case: a support team keeps one Jira space for every customer. A bug that affects three customers is picked into each of their Klient projects, next to the handful of work items each customer is paying for. Every project manager sees the same Jira status after each refresh, and none of them imports the rest of the space.*

## Pushing Changes Back to Jira

Outbound sync is controlled by checkboxes rather than a screen, so it happens as a side effect of ordinary work.

- **Create Project in JIRA** — creates the Jira project from the Klient project.
- **Create Task In Jira** — creates the Jira issue from a Klient task.
- **Update Task In Jira** — keeps the issue updated as the task changes. This is what makes the relationship genuinely bidirectional rather than a one-time import.

Once the boxes are ticked, saving the project or task is enough — the sync is automatic.

### What an update sends

- The task's Name, Description and Due Date, plus Status when an administrator has mapped it, and any field in a Klient-to-Jira mapping.
- **Only the fields that changed** are sent, not the whole task.
- Changes that came in from Jira are not pushed straight back out.
- Mapped fields the person saving can't read are left out of the push.
- The assignee and reporter are sent when the Jira issue is created, not on later updates.

For a project linked to a single work item, Klient never creates Jira issues for new tasks, and never changes the Jira project or the linked work item — see the previous lesson.

### Deletion is opt-in, and worth respecting

Cascading delete is **off unless explicitly enabled**, and there are two separate switches:

- **Enable Jira Issue Delete** — deleting a Klient task deletes its Jira issue, unless another Klient task is still linked to the same issue.
- **Enable Jira Project Delete** — deleting a Klient project deletes its Jira project. It never applies to a project linked to a single work item.

That default is deliberate: deleting a Klient record should not silently destroy an engineering team's work and its history. Turn either on only if your organization genuinely wants deletes to propagate, and make sure the delivery team knows.

## Keeping It Current Automatically

Rather than syncing by hand, a scheduler runs the sync on an interval, working through the linked projects one at a time so large volumes complete without hitting limits.

#### Setting the interval

The **Scheduled Job** tab of the Klient Jira Sync page shows the schedule status. One-click buttons set the cadence: **Every 15 Minutes** or **Hourly**. **Run Now** triggers an immediate pass without waiting for the next slot. One schedule serves every project that has auto-sync on, full sync and selected work items alike.

**Unschedule All** stops the schedule, and asks first: it shows how many scheduled jobs it removes and says that auto-sync stops for every project until a schedule is set up again. **Unschedule** confirms; **Keep Schedule** cancels.

The schedule is org-wide, so only users with the **Klient Jira Sync Admin** permission set (or Modify All Data) see and use these buttons. Everyone else sees the status only, with "Ask an administrator with the Klient Jira Sync Admin permission set…" where the buttons would be.

Run Now is the one to reach for when someone says "the sync isn't working" — it tells you quickly whether the problem is the schedule or the sync itself.

#### Choosing what participates

Auto-sync toggles exist **per project** and **per task**, so you can automate the projects that need it without dragging everything through every cycle.

- The project toggle is in the Projects Already Synced table, in the **Jira Sync** action on the project record, and as **Project Auto-Sync** at the top of the Task Summary.
- While Project Auto-Sync is off, **Auto-Sync All** and the per-task toggles are disabled.
- An existing task is updated from Jira only when its own Auto-Sync is on; otherwise it is counted as Skipped.
- Only one task sync runs per project at a time. A second request gets "A task sync is already running for this project. Try again once it finishes."

If one project is not updating while others are, check its own toggle before investigating the scheduler.

#### Knowing whether it ran

The **Scheduled Job** tab shows the state of the job. In the Projects Already Synced table, the **Last Auto-Sync** column shows when each project last auto-synced, or "Never"; when no schedule exists, a notice above the table says "No sync schedule is set up, so Auto-Sync does not run for any project." A **Last Auto Sync** timestamp is also tracked on the records themselves. The project's **Sync Message** holds the totals from the last task sync.

The timestamp is the more useful diagnostic day to day — it tells you whether *this* record was included, not merely whether the job ran.

## Mapping Fields and Picklists

The two systems do not name things the same way, so mapping records (Account Code Mappings on Klient Task) translate between them.

- **Direction** — each mapping declares which way it applies, so you can pull a field in without pushing it back out.
- **Picklist translation** — values are mapped with a simple line-based form. Translation can be **many-to-one** or **one-to-many**, because status models rarely line up neatly. Status and Priority sync only through a mapping like this.
- **Custom fields** — Jira custom fields are supported alongside the standard ones.
- **A default for empty values** — when the Klient side is blank, a default can be sent outbound rather than pushing nothing.

The Jira settings on a mapping — Jira Sync Direction, Jira Space Keys, Region, Practice and Jira Picklist Value Mapping — are maintained by administrators with the **Klient Jira Sync Admin** permission set. Users with only Klient Jira Sync can read them but not change them.

### Scoping, and which mapping wins

Mappings can be scoped by **region** and by **practice**, so different parts of the business can map the same field differently.

A mapping can also be limited to specific Jira spaces with **Jira Space Keys**. Enter the space keys separated by commas: **TLE, REVQ** applies the mapping to those two spaces only, **:TLE** (a colon before the key) applies it to every space except TLE, and a blank field applies it to every space. Use it when two Jira spaces have different statuses or picklist values for the same Jira field: create one mapping per space, each with its own Jira Picklist Value Mapping. The space is the one of each work item, read from its key (TLE-9 is in TLE), so a project that holds work items of several spaces uses the right mapping for each task.

Jira Space Keys ranks first: a mapping that lists the work item's space wins, then one that only excludes other spaces, then one with the field blank. Region and practice decide only between mappings of the same kind.

When several mappings could apply, **the most specific one wins**: a mapping scoped by both region and practice beats one scoped by either alone, and an unscoped mapping comes last. A region-only and a practice-only mapping rank equally, so the first one declared applies. That is the rule to remember when a field maps correctly for one team and not another — you are almost certainly looking at a more specific mapping overriding the general one.

## People, and Conversations

### Matching users

For assignments to sync, Klient has to know which Jira user is which Klient resource. A **Jira Username** field on the project resource holds the Jira account id, and a **Match with Jira User** quick action fills it in by searching Jira for the resource's name.

- **Jira to Klient** — an imported issue's assignee becomes a task assignment when it matches a project resource. The Klient **task owner** comes from the Jira **reporter**, or is the user running the sync when the reporter is not matched.
- **Klient to Jira** — the assignee and reporter are sent once, when the Jira issue is created (Create Task In Jira, or **Sync** on a Klient task in the Task Summary). One task assignment is used; where none exists, the sync falls back to the task owner rather than leaving the issue unassigned.
- Changing task assignments in Klient later does not change the Jira assignee — once the issue exists, reassign it in Jira.

Unmatched users are the usual reason an issue arrives with nobody on it — fix the match rather than assigning by hand each time. Give every project resource a **Project Role** as well: Klient requires a role on a task assignment and takes it from the resource. Without one, the task is created without its assignee and the sync result says so, for example "1 assignee not set (A Role is required when assigning a resource to a task.)".

### Chatter to Jira

Chatter posts and replies on a task can flow to Jira as comments, controlled by a **per-task toggle**. **@mentions** resolve through the project resource lookup, and HTML is stripped and reformatted so the comment renders properly in Jira rather than arriving full of markup.

Remember: this is **one-way**. Jira comments never appear in Chatter.

## Setup, Reference Fields, and the Kill Switch

### What has to exist

- A **named credential** for the Jira API — this is the connection itself.
- The **Klient Jira Sync permission set** for users who will operate it, alongside their usual Klient access — the sync screens respect each user's own access to projects, tasks and fields.
- The **Klient Jira Sync Admin permission set** for the people who manage the schedule, the integration settings and the Jira fields of mappings (System Administrators can already do this).
- A **Jira Base URL** in Krow Configuration — your Jira site address, used to build links.
- The **Klient Jira Sync tab** added to your app's navigation (it is always reachable from the App Launcher).
- On the project page layout, the **Link Jira Project** button and the **Jira Sync** quick action; optionally **Sync From Jira**, an action and Projects list button that opens the sync screen. On the project resource, **Match with Jira User**.
- Optionally, **Enable Jira Issue Delete** and **Enable Jira Project Delete** — both off by default.

### The master switch

**Enable Jira Integration** is a kill switch for the whole feature. If nothing at all is syncing — inbound, outbound, scheduled — check this before investigating anything else. It turns everything off in one place, which is exactly what you want during an incident and exactly what confuses people afterwards.

While it is off, the Klient Jira Sync tab shows "Jira Integration is Not Enabled" and refuses every sync action; only viewing and unscheduling remain, and scheduled runs do nothing.

### Reference fields you can read

The sync writes traceability back onto the records: the **Jira issue key** (for example ABC-123) and **issue URL** on the task, the **Jira project URL** on a project linked to a whole Jira project — or **JIRA Issue Key**, **Type** and **URL** on a project linked to one work item — a **sync message** on both, and the **last auto sync** timestamp.

The sync message is the first place to look when one record refuses to sync while everything else is fine. An administrator can also run a one-time backfill to populate the URL fields across existing records, converting API URLs into browsable ones.

Comments added in Jira will appear in the Chatter feed on the Klient task.

- True
- False

False. Chatter to Jira is explicitly one-way: posts and replies on a Klient task can flow out as Jira comments, but Jira comments do not come back. If a Jira-side discussion matters to the Klient record, someone has to carry it across deliberately.

A Jira project already has a matching Klient project created earlier. What should you do on the sync screen?

- Sync Now, then delete whichever duplicate you prefer
- Use **Link to Existing** to connect them instead of creating a second one
- Rename the Klient project to match the Jira key first
- Nothing — the sync detects the match automatically

Link to Existing (or the Link Jira Project button on the Klient project) exists for exactly this case, and it is the normal case: the commercial project is usually created in Klient before the Jira project exists. Syncing anyway leaves you with duplicates to reconcile.

A Klient project is linked to one Epic in a shared Jira project. What does Sync Tasks bring in?

- Every work item in the Jira project
- The Epic itself, as a single Klient task
- The work items under the Epic — its children, their children and sub-tasks — but not the Epic itself
- Only the Epic's direct children

A work-item link scopes the sync to everything under the linked item, following Jira's parent field. The linked item is the project, so it does not become a task, and the rest of the Jira project is left alone for other Klient projects.

Tasks created in Klient on a project linked to a single Jira work item are created in Jira automatically.

- True
- False

False. For a work-item-linked project, tasks created in Klient are not created in Jira. The task's Sync Message says to create the issue in Jira; once it exists under the linked item, the next task sync brings it in.

A Klient project uses selected work items. What does **Refresh synced tasks**, or the scheduled auto-sync, bring in from Jira?

- Every work item in the Jira spaces the picked work items came from
- Updates to the tasks of the picked work items only — a work item that was not picked is never imported
- The picked work items, plus every other child of the parent tasks that were created
- Nothing, until the project is linked to a Jira space

A project that uses selected work items holds only what you picked. A refresh, manual or scheduled, reads those work items from Jira and updates their tasks; it never imports anything else, not even the other children of a parent task. To bring in another work item, use Add Jira work items.

Who can change the auto-sync schedule — Every 15 Minutes, Hourly, Unschedule All and Run Now?

- Anyone with the Klient Jira Sync permission set
- Users with the Klient Jira Sync Admin permission set, or Modify All Data
- The owner of each auto-synced Klient project
- Any user who can open the Scheduled Job tab

The schedule affects the whole org, so the buttons need the Klient Jira Sync Admin permission set (or Modify All Data). Other users can open the Scheduled Job tab to see whether the job is running, but not change it.

Nothing is syncing at all — not inbound, not outbound, not the scheduled job. What do you check first?

- The per-project auto-sync toggles
- The **Enable Jira Integration** master switch
- The field mapping records
- The Jira Username on each project resource

Enable Jira Integration is a kill switch for the entire feature. Total silence across all three flows points at something global, not at per-project toggles or mappings — those would cause selective failures, not a complete stop.

A field maps correctly for one practice but not another. What is the likely explanation?

- The named credential has expired
- A more specific mapping is winning — mappings can be scoped by region and practice, and the most specific one applies
- The scheduler is running at different intervals per practice
- Custom fields cannot be mapped

Mappings can be scoped by region and practice so different parts of the business translate the same field differently, and where several could apply, the most specific wins. Behaviour that differs by team almost always traces back to that resolution rule.

Which of these does the inbound sync handle for you? Select all that apply.

- Preserving parent and child hierarchy, via a two-pass sync
- Detecting issue types — Task, Epic and Sub-task
- Creating a task assignment when the assignee matches a Klient resource
- Deleting Jira issues when the Klient task is deleted
- Bringing Jira comments into Chatter

Hierarchy, issue types and assignment creation are handled automatically on the way in. Cascading delete is outbound and off unless explicitly enabled, and Jira comments never flow back to Chatter.
