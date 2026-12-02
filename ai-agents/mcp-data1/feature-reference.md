---
title: "MCP Data1 - Feature Reference"
type: "Feature Reference"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-07-22"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASCjKAO"
keywords: "MCP for Salesforce PSA, MCP Data1, Klient PSA MCP, Model Context Protocol Salesforce, AI project management Salesforce, MCP client for Salesforce, Agentforce PSA"
---

# MCP Data1 - Feature Reference

> Complete reference for MCP Data1, the MCP for Salesforce PSA: 35 operations across projects, tasks, checklists, sections, resourcing, time, messaging, identity, and schema/generic tools — with project roles, work schedul

*Feature Reference · [MCP Data1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASCjKAO)*

---

Feature Reference

# MCP Data1

MCP Data1 is the Model Context Protocol server for Salesforce PSA, built on the Salesforce platform and usable from any MCP client and from Agentforce-style assistants to read and manage Klient projects, tasks, resourcing, and time through natural language.

Connection & Safety Model

[1.1 Sign-In](#feature-1-1) [1.2 Object Scope & Allowlist](#feature-1-2) [1.3 Declared-Intent Write Gate](#feature-1-3) [1.4 Formula & Owner Protection](#feature-1-4) [1.5 No Delete Operations](#feature-1-5) [1.6 Custom Fields](#feature-1-6)

Projects

[2.1 Find Project](#feature-2-1) [2.2 List Projects](#feature-2-2) [2.3 Project Health](#feature-2-3) [2.4 Create Project](#feature-2-4) [2.5 Update Project](#feature-2-5) [2.6 Clone Template Project](#feature-2-6)

Tasks

[3.1 Find Task](#feature-3-1) [3.2 List Tasks](#feature-3-2) [3.3 Create Task](#feature-3-3) [3.4 Update Task](#feature-3-4) [3.5 Complete Task](#feature-3-5) [3.6 Link Tasks](#feature-3-6)

Checklists & Sections

[4.1 Add Task Checklist](#feature-4-1) [4.2 Complete Checklist Item](#feature-4-2) [4.3 Create Task Section](#feature-4-3) [4.4 Add Task to Section](#feature-4-4)

Resources & Resourcing

[5.1 Create Resource](#feature-5-1) [5.2 Update Resource](#feature-5-2) [5.3 Assign to Project](#feature-5-3) [5.4 Assign to Task](#feature-5-4) [5.5 Set Weekly Schedule](#feature-5-5) [5.6 Update Project Assignment](#feature-5-6) [5.7 Update Task Assignment](#feature-5-7) [5.8 Update Weekly Schedule](#feature-5-8) [5.9 Create Work Schedule](#feature-5-9)

Time Tracking

[6.1 Add Time Entry](#feature-6-1) [6.2 Update Time Entry](#feature-6-2)

Schema & General

[7.1 Query Records](#feature-7-1) [7.2 Get Record](#feature-7-2) [7.3 Generic Create & Update](#feature-7-3) [7.4 Get Picklist Values](#feature-7-4) [7.5 Describe Klient Object](#feature-7-5)

Messaging

[8.1 Messaging Session Transcript](#feature-8-1)

Identity

[9.1 Get Current User](#feature-9-1)

---

## 1. Connection & Safety Model

### 1.1 Sign-In (Browser OAuth, Salesforce CLI Optional)

MCP Data1 connects to your Salesforce org under your own login, with no separate credential to manage.

#### What it does

The server authenticates under your own Salesforce login. A one-time browser sign-in using OAuth connects it — **no Salesforce CLI required**. Your existing Single Sign-On and Multi-Factor Authentication continue to work. (The Salesforce CLI still works as a fallback.)

#### Who it's for

Every user of an MCP client, from project managers to administrators.

#### Why use it

No separate password to store. Every operation runs as the signed-in user, so sharing rules and field-level security are honored automatically.

#### How It Works

1. Sign in once through your browser (the **login** command, OAuth) — no Salesforce CLI required.
2. MCP Data1 reuses that session for all reads and writes, refreshing it automatically.
3. Because operations run as **you**, you only see and change records your profile already permits.

### 1.2 Object Scope & Allowlist

MCP Data1 limits which objects it can touch, enforced on the server.

#### What it does

The purpose-built PSA tools write only Klient PSA records. For the general-purpose tools, writable scope is the Klient package (Krow__* objects) plus Account and Contact by default, and readable scope additionally includes User and Record Type — and an administrator can widen either per deployment.

#### Who it's for

Administrators and security teams who need predictable, bounded automation.

#### Why use it

The allowlist is enforced server-side, so the assistant cannot reach objects outside the configured scope even if asked. This is product scope rather than the security boundary — that is always the signed-in user's own Salesforce access.

#### Notes

- By default, reads are allowed on Klient objects, Account, Contact, **User**, and **Record Type**.
- By default, writes are allowed only on Klient objects, **Account**, and **Contact**.
- **Widening the scope (optional).** An administrator can open further objects for the general-purpose tools with `KLIENT_MCP_EXTRA_READABLE` and `KLIENT_MCP_EXTRA_WRITABLE`: a comma-separated list of API names, a trailing wildcard for a namespace (`MyApp__*`), or `*` for everything. Defaults are unchanged when neither is set.
- These are read from the server's environment at start-up and are never passed on a call, so **the assistant cannot widen its own scope at runtime**, however it is asked. Only whoever deploys the server can.
- Opening an object grants no access on its own — every call still runs as the signed-in Salesforce user, whose object permissions, field-level security and sharing rules decide the outcome. Note the limit: those rules are only as narrow as the profiles behind them, so a wide scope given to Salesforce administrators has no backstop.
- To write a custom field on a Klient PSA record, no scope change is needed — see **1.6 Custom Fields**.

### 1.3 Declared-Intent Write Gate

No write happens unless the call declares that it means to write.

#### What it does

Every create or update operation is refused unless the call carries an explicit **confirm** flag. It is a gate on the call, not a prompt to the end user.

#### Who it's for

Anyone making changes to live PSA data through an assistant.

#### Why use it

Prevents accidental changes: a question cannot become a write. Being shown the change and asked to approve it first is the behaviour of the assistant or skill driving the server — the Klient skills do this every time.

#### Notes

- Read operations run freely; a write without the confirm flag is rejected by the server before it reaches Salesforce.
- The assistant supplies that flag, so the gate stops accidental writes rather than replacing human review.

### 1.4 Formula/Rollup & Owner Protection

Calculated fields and record ownership are never overwritten.

#### What it does

Record ownership (OwnerId) is refused by the server, as are the protected calculated fields: schedule bill and cost rates and amounts, weekly schedule totals, and work-schedule total hours. Other formula and rollup fields are refused by Salesforce itself.

#### Who it's for

Finance and delivery teams who rely on calculated values staying accurate.

#### Why use it

Calculated fields stay authoritative and ownership stays intact, so automation never corrupts derived data.

#### Notes

- Attempting to set **OwnerId** or one of the protected calculated fields is rejected by the server, with a message naming it as calculated.
- Any other formula or rollup field is rejected by Salesforce, whose message refers to field security rather than to the field being calculated. Check whether a field is a formula before investigating permissions.
- Either way the value stays computed — nothing is silently dropped.

### 1.5 No Delete Operations

There is no way to delete records through MCP Data1.

#### What it does

The product exposes no delete operation anywhere, by design.

#### Who it's for

Administrators who want a safe automation surface.

#### Why use it

Records can be created and updated but never destroyed, so data loss through the assistant is impossible.

#### Notes

- To retire work, mark records inactive, archived, or closed using the appropriate update operation.

### 1.6 Custom Fields (extraFields)

Every tool that creates or updates a record can also write your org's own custom fields, in the same call.

#### What it does

Each create/update tool accepts an optional `extraFields` map: any other writable field on that record, keyed by Salesforce API name, including fields that are not part of the Klient managed package.

#### Who it's for

Organizations that extended the Klient objects — a Project-to-Opportunity lookup, a cost centre, a delivery region — and need those populated by the assistant.

#### Why use it

One call means the record is never briefly incomplete, and a **required** custom field is satisfied by the initial save instead of failing the create.

#### Key Parameters

- `extraFields` — an object of API name to value, e.g. `{"Opportunity__c": "006XXXXXXXXXXXX", "Cost_Center__c": "EMEA-01"}`. Optional; omit it and the tool behaves exactly as before.

#### Available On

All 15 create/update operations: Create Project, Update Project, Create Task, Update Task, Create Resource, Update Resource, Assign Resource to Project, Assign Resource to Task, Update Project Assignment, Update Task Assignment, Set Weekly Schedule, Update Weekly Schedule, Create Task Section, Add Time Entry, Update Time Entry.

#### Klient Behavior

- **Named parameters win, and a conflict is refused.** The parameters a tool names keep their validation — account lookup by name, live picklist checks, duplicate protection. Setting the same field through both a named parameter and `extraFields` with *different* values is refused and names the field, rather than one silently overriding the other. The same value through both routes is harmless.
- **Guardrails are unchanged.** Record ownership (`OwnerId`), record Ids and the protected calculated fields are refused before the call reaches Salesforce; other formula and rollup fields are refused by Salesforce itself. Everything else is left to Salesforce, which applies the signed-in user's field-level security and validation rules.
- **An unknown field fails loudly** with the Salesforce error naming the column, rather than being silently dropped.
- Use **Describe Klient Object** (7.5) to list the API names of the fields on any Klient PSA object, including your own.
- Writing a lookup to another object needs no scope change — the record you are creating is already in scope.

#### Worked Example: Linking a Project to an Opportunity

The most common use. It takes two forms, and only the second needs a setting.

- **You already have the Opportunity Id.** Nothing to configure. Pass it straight through: `createProject(name: "Acme Rollout", account: "Acme", extraFields: {"Opportunity__c": "006XXXXXXXXXXXX"}, confirm: true)`. The project is created and linked in one save, so a **required** lookup does not block it.
- **You want the assistant to find the Opportunity by name** — for example "link this project to the Acme opportunity". Reading a non-Klient object is out of the default scope, so an administrator adds **`KLIENT_MCP_EXTRA_READABLE=Opportunity`** and restarts the server (or redeploys the container). Without it the name lookup is refused, and the refusal names the setting. Adding it grants nobody any access: the read still runs as the signed-in Salesforce user under their own sharing rules. See **1.2 Object Scope** for the full syntax.

## 2. Projects

### 2.1 Find Project

Resolve a single project by Id or by name.

#### What it does

The **findProject** operation locates one project either by record Id or by exact or partial name match.

#### Who it's for

Anyone who needs to pinpoint a project before reading or changing it.

#### Why use it

Lets you refer to projects by name in conversation instead of copying record Ids.

#### Key Parameters

- Project reference (**id** or **name**) - exact or partial name match supported.
- Include archived (**includeArchived**) - widen the search to archived projects.

### 2.2 List Projects

Return a filtered list of projects.

#### What it does

The **listProjects** operation returns projects matching the filters you supply.

#### Who it's for

Project managers and resource managers reviewing portfolios.

#### Why use it

Quickly narrow to the projects that matter, such as your own active work or recently changed projects.

#### Key Parameters

- Ownership scope (**mine**) - assigned, owned, or any.
- Recently changed (**modifiedWithinDays**) - limit to projects updated in the last N days.
- Status (**status**) and account (**account**) filters.
- Result cap (**limit**).

### 2.3 Project Health

Get a project header plus an open-task rollup.

#### What it does

The **getProjectHealth** operation returns the project header along with a rollup of open tasks: status, percent complete, tasks grouped by status, and overdue count.

#### Who it's for

Project managers and executives needing a fast status read.

#### Why use it

One call gives a complete status picture without opening the project in the UI.

#### Key Parameters

- Project reference (**id** or **name**).

### 2.4 Create Project

Create a new project record.

#### What it does

The **createProject** operation creates a Project (Krow__Project__c) with the details you provide.

#### Who it's for

Project managers spinning up new engagements.

#### Why use it

Start a project from a sentence, with sensible defaults and built-in validation.

#### Key Parameters

- Name (**name**), optional account (**account**).
- Status (**status**) - defaults to "Not Started".
- Start and end dates (**startDate**, **endDate**), budget (**budget**), billable flag (**billable**).

#### Klient Behavior

- Validates the status against allowed values and refuses to create a duplicate project.

### 2.5 Update Project

Change an existing project's details.

#### What it does

The **updateProject** operation edits project fields, including archiving.

#### Who it's for

Project managers maintaining live projects.

#### Why use it

Adjust status, dates, budget, and billing without leaving the assistant.

#### Key Parameters

- Status (**status**), name (**name**), dates (**startDate**, **endDate**).
- Budget (**budget**), billable flag (**billable**), archived flag (**archived**).

### 2.6 Clone Template Project

Clone a template project, with its full task hierarchy and checklists, into a new or existing project.

#### What it does

The **cloneTemplateProject** operation copies a Klient PSA template project, including its complete task hierarchy and checklists, into a brand-new project (**newProjectName**) or into an existing one (**newProjectId**).

#### Who it's for

Project managers who start engagements from a standard template.

#### Why use it

Stand up a fully structured project from a proven template in one step, instead of rebuilding the plan by hand.

#### Key Parameters

- Template project (**templateProjectId**) - required.
- Destination - exactly one of new project name (**newProjectName**) or existing project (**newProjectId**).
- Optional account (**accountId**), owner (**ownerId**), and currency (**currencyIsoCode**).

#### Klient Behavior

- Wraps the **Krow.CloneTemplateProjectAPI** invocable through anonymous Apex.
- Cloning runs **asynchronously and in two stages** - the tasks land first and the checklists follow shortly after, so query **Krow__Task__c** and then **Krow__Task_Checklist__c** for the new project to confirm both have landed. Tasks present with no checklists yet means the clone has not finished, not that it failed.

## 3. Tasks

### 3.1 Find Task

Locate a single task by Id or name.

#### What it does

The **findTask** operation resolves one task by Id or name, optionally scoped to a project.

#### Who it's for

Anyone referencing a task before reading or editing it.

#### Why use it

Refer to tasks by name, narrowed to a project to avoid ambiguity.

#### Key Parameters

- Task reference (**id** or **name**).
- Optional project scope (**projectId**).

### 3.2 List Tasks

Return tasks, open by default.

#### What it does

The **listTasks** operation lists tasks; by default it returns open tasks, or set status to "all" for everything.

#### Who it's for

Project managers reviewing workload and progress.

#### Why use it

See what is still open at a glance, or pull the full task list when needed.

#### Key Parameters

- Status (**status**) - "all" returns every task; otherwise open tasks.
- Result cap (**limit**).

### 3.3 Create Task

Add a task or subtask to a project, optionally wiring dependencies inline.

#### What it does

The **createTask** operation creates a task on a project, optionally as a subtask of another task, with scheduling, estimate, and classification fields.

#### Who it's for

Project managers building out plans.

#### Why use it

Create a fully detailed task, including its predecessors, in a single step.

#### Key Parameters

- Name (**name**), project (**projectId**), optional parent for subtasks (**parentTaskId**).
- Scheduling: status (**status**), start (**startDate**), due (**dueDate**), duration in days (**durationDays**), estimated hours (**estimatedHours**).
- Detail: description (**description**), milestone (**milestone**), milestone payment (**milestonePayment**), sprint (**sprint**), priority (**priority**), task type (**taskType**), billable (**billable**).
- Dependencies: predecessor tasks (**predecessorTaskIds**) with lag (**lagDays**) wire dependencies inline.

### 3.4 Update Task

Edit an existing task, including progress and dependencies.

#### What it does

The **updateTask** operation changes the same fields as create, plus percent complete (**percentComplete**), and can add predecessors.

#### Who it's for

Project managers keeping plans current.

#### Why use it

Update scope, schedule, and progress in one place.

#### Key Parameters

- All create fields plus percent complete (**percentComplete**).
- Add dependencies via predecessor tasks (**predecessorTaskIds**).

#### Klient Behavior

- Changing a task's status cascades to the task's assignments.

### 3.5 Complete Task

Mark a task done and close its assignments.

#### What it does

The **completeTask** operation sets the task to Completed, percent complete to 100, and closes all of the task's assignments.

#### Who it's for

Project managers and team leads wrapping up work.

#### Why use it

One step finishes the task and its resourcing together, with no loose ends.

#### Key Parameters

- Task reference (**id** or **name**).

#### Resolving the Task

This operation changes a record, so it needs an **unambiguous** task: a task Id, or a name that matches **exactly one** task. A partial or shared name is refused and the candidate tasks are handed back to choose from — it never picks one for you. Find Task still matches loosely, which is what searching is for.

### 3.6 Link Tasks

Create a dependency between two existing tasks.

#### What it does

The **linkTasks** operation creates a finish-to-start dependency between two existing tasks, with optional lag.

#### Who it's for

Project managers sequencing work.

#### Why use it

Establish ordering between tasks that already exist.

#### Key Parameters

- Predecessor and successor task references.
- Lag (**lagDays**).

#### Klient Behavior

- Duplicate links between the same two tasks are refused.

## 4. Checklists & Sections

### 4.1 Add Task Checklist

Add ordered checklist items to a task.

#### What it does

The **addTaskChecklist** operation adds one or more ordered checklist items to a task.

#### Who it's for

Task owners breaking work into steps.

#### Why use it

Capture the steps within a task without creating separate tasks.

#### Key Parameters

- Task reference and the checklist item text, applied in order.

### 4.2 Complete Checklist Item

Check off an item by its text.

#### What it does

The **completeChecklistItem** operation checks off an item by matching its text, using a case-insensitive partial match - no record Id needed.

#### Who it's for

Anyone progressing through a task's checklist.

#### Why use it

Mark items done conversationally, by describing the item rather than its Id.

#### Key Parameters

- Task reference and item text (case-insensitive partial match).

### 4.3 Create Task Section

Create a named grouping on a project.

#### What it does

The **createTaskSection** operation creates a section on a project; sections are auto-sequenced. A section with no type is a grouping the Gantt reads — every project is created with one already, named after the project. Sections typed to a task status are the columns of that project's Kanban board.

#### Who it's for

Project managers organizing plans into phases.

#### Why use it

Group related tasks under a flat, meaningful heading. For the phases of a delivery plan, prefer parent tasks (see 3.3) — they nest, carry dates and roll up.

#### Key Parameters

- Project reference, section name, optional section type (**sectionType**).

#### Klient Behavior

- Auto-sequenced on the project; a duplicate section name is refused.

### 4.4 Add Task to Section

Place a task into a section.

#### What it does

The **addTaskToSection** operation places a task into a section in a given order.

#### Who it's for

Project managers structuring a plan.

#### Why use it

Organize existing tasks under the right phase.

#### Key Parameters

- Task reference, section reference, order within the section.

#### Klient Behavior

- Auto-sequenced. Re-adding the same task to the same section is **refused** rather than duplicated, and the response carries the Id of the existing junction record — read it as already done, not as a failure.
- Tasks attach to a section through a junction record, which is why the response returns a junction Id rather than a change on the task.

## 5. Resources & Resourcing

### 5.1 Create Resource

Create a Project Resource person record.

#### What it does

The **createResource** operation creates a Project Resource record, resolving a User.

#### Who it's for

Resource managers building the resource pool.

#### Why use it

Register a person as a resource before assigning them to work.

#### Key Parameters

- User reference, optional bill rate (**billRate**), cost rate (**costRate**), placeholder flag (**placeholder**).
- **roleName** — the project role, by name or Id, checked against your active roles. Klient requires a role before a resource can be assigned to anything, so set it here.

#### Klient Behavior

- Refuses to create a duplicate resource for the same user.

### 5.2 Update Resource

Edit a resource's details.

#### What it does

The **updateResource** operation changes a resource's name, active state, and default rates.

#### Who it's for

Resource managers maintaining the resource pool.

#### Why use it

Keep default rates and availability current.

#### Key Parameters

- Name, active flag (**active**), default bill and cost rates.

### 5.3 Assign Resource to Project

Assign a person to a project.

#### What it does

The **assignResourceToProject** operation assigns a person to a project, resolving them by name or User Id to the Project Resource.

#### Who it's for

Resource managers staffing projects.

#### Why use it

Book a person onto a project with sensible defaults pulled from the project and resource.

#### Key Parameters

- Person reference (name or User Id), role (**roleName**).
- Status (**status**) - Pipeline, Soft Booked, Booked, or Closed; defaults to Booked.
- Dates - default from the project; rates - default from the resource.

### 5.4 Assign Resource to Task

Assign a person to a task.

#### What it does

The **assignResourceToTask** operation assigns a person to a task, auto-creating the project assignment first if one does not exist.

#### Who it's for

Project managers staffing specific tasks.

#### Why use it

Put someone on a task in one step, even if they were not yet on the project.

#### Klient Behavior

- Auto-creates the Project Assignment if missing, and sets the assignment status from the task status.

#### Key Parameters

- Task reference, resource reference, optional bill and cost rates.
- **roleName** — the project role. Klient requires one, so when it is omitted the resource's own default role is used. The role is applied to the project assignment created for you as well. A resource with no role at all is refused with an explanation of what is missing.

#### Resolving the Task

This operation changes a record, so it needs an **unambiguous** task: a task Id, or a name that matches **exactly one** task. A partial or shared name is refused and the candidate tasks are handed back to choose from — it never picks one for you. Find Task still matches loosely, which is what searching is for.

### 5.5 Set Weekly Schedule

Create a week of planned hours.

#### What it does

The **setWeeklySchedule** operation creates a week of planned hours on a project or task assignment.

#### Who it's for

Resource managers planning capacity week by week.

#### Why use it

Lay down planned hours per day for a given week.

#### Key Parameters

- Assignment reference, any date in the target week, hours per day (0-24).

#### Klient Behavior

- Normalizes any date to the Monday-Sunday week. Formula rate fields are not written.

### 5.6 Update Project Assignment

Edit a project assignment.

#### What it does

The **updateProjectAssignment** operation changes status, dates, rates, and notes on a project assignment.

#### Who it's for

Resource managers maintaining bookings.

#### Why use it

Adjust a booking's terms without recreating it.

#### Key Parameters

- Status, dates, bill and cost rate, notes.

#### Klient Behavior

- Cannot move the assignment to another project; formula fields are rejected.

### 5.7 Update Task Assignment

Edit a task assignment.

#### What it does

The **updateTaskAssignment** operation changes status, dates, rates, estimated hours, and hold state on a task assignment.

#### Who it's for

Project managers managing task-level staffing.

#### Why use it

Fine-tune a task assignment's terms.

#### Key Parameters

- Status, dates, bill and cost rate, estimated hours, hold flag (**hold**).

#### Klient Behavior

- Cannot move the assignment to another task.

### 5.8 Update Weekly Schedule

Edit the hours of an existing scheduled week.

#### What it does

The **updateWeeklySchedule** operation edits the planned hours of a week that already exists.

#### Who it's for

Resource managers refining capacity plans.

#### Why use it

Tweak only the days that changed, leaving the rest of the week intact.

#### Key Parameters

- Week reference and the hours for the days you want to change.

#### Klient Behavior

- Only the days you pass change; formula totals are never written.

### 5.9 Create Work Schedule

Give a Project Resource its standard working week.

#### What it does

The createWorkSchedule operation records how many hours a resource works on each weekday, with an optional target utilization and holiday schedule.

#### Who it's for

Resource managers setting up a new person before anyone is staffed on work.

#### Why use it

Klient requires a work schedule before a resource can be assigned to a task or booked for hours. Without one, staffing fails however correct everything else is.

#### Key Parameters

- Resource reference, and hours per weekday — omitted days count as zero, maximum 24 in a day.
- Optional target utilization, as a percent (80 means 80%).
- Optional holiday schedule, by name or Id.

#### Klient Behavior

- One work schedule per resource. A second attempt is refused and returns the existing one, so it is safe to retry.
- The weekly total is calculated by Klient and is never written.
- With a project role, this is the second of the two prerequisites for staffing: create the resource with a role, give it a working week, then assign it.

#### Assignment status follows your org

Assignment and schedule status is validated against your org's own picklist at the moment of the call, not against a fixed list. The standard Klient values are Pipeline, Soft Booked, Booked and Closed; if your administrator has added others, those work here too.

## 6. Time Tracking

### 6.1 Add Time Entry

Log time on a task for a day.

#### What it does

The **addTimeEntry** operation adds a new time entry on a task for a specific day, with that day's comment. The weekly timesheet is created automatically.

#### Who it's for

Anyone recording their own time.

#### Why use it

Log time conversationally without first creating a timesheet.

#### Key Parameters

- Task reference, day, hours (0.25-24), the day's comment.

#### Klient Behavior

- The weekly timesheet is created automatically. Refuses Submitted or Approved weeks. Runs as the authenticated user.

#### Resolving the Task

This operation changes a record, so it needs an **unambiguous** task: a task Id, or a name that matches **exactly one** task. A partial or shared name is refused and the candidate tasks are handed back to choose from — it never picks one for you. Find Task still matches loosely, which is what searching is for.

### 6.2 Update Time Entry

Edit an existing time entry.

#### What it does

The **updateTimeEntry** operation edits an existing entry by its Timesheet Detail Id, overwriting that day's hours and/or comment.

#### Who it's for

Anyone correcting their logged time.

#### Why use it

Fix a day's hours or comment without recreating the entry.

#### Key Parameters

- Timesheet Detail Id, new hours and/or comment.

#### Klient Behavior

- Refuses Submitted or Approved weeks.

## 7. Schema & General

### 7.1 Query Records

Run a read-only query within the allowlisted objects.

#### What it does

The **queryRecords** operation runs a read-only SOQL query, restricted to the allowlisted objects.

#### Who it's for

Power users and administrators needing ad-hoc reads.

#### Why use it

An escape hatch for reads not covered by the purpose-built operations.

#### Key Parameters

- The query, which must target allowlisted objects only.

### 7.2 Get Record

Get a single record by Id.

#### What it does

The **getRecord** operation returns one record by Id on an allowlisted object, with an optional field list.

#### Who it's for

Anyone needing the full detail of a known record.

#### Why use it

Pull exactly the fields you need from a specific record.

#### Key Parameters

- Record Id, optional field list.

### 7.3 Generic Create and Update

Create or update any allowlisted object.

#### What it does

The **createSObject** and **updateSObject** operations create or update records on any allowlisted object.

#### Who it's for

Power users and administrators handling cases the purpose-built operations don't cover.

#### Why use it

A general-purpose write path within the safe object scope.

#### Key Parameters

- Object name, field values, and (for update) the record Id.

#### Klient Behavior

- OwnerId and the protected calculated fields are rejected by the server; other formula fields are rejected by Salesforce. The declared-intent write gate applies here as everywhere.

### 7.4 Get Picklist Values

Read live picklist values for a field.

#### What it does

The **getPicklistValues** operation returns the live picklist values for a field, straight from the org.

#### Who it's for

Anyone needing the valid choices before setting a field.

#### Why use it

Use exact, current picklist values so updates don't fail validation.

#### Key Parameters

- Object name and field name.

### 7.5 Describe Klient Object

Get an object's schema plus Klient-specific guidance.

#### What it does

The **describeKlientObject** operation returns the object schema along with Klient field traps, formula warnings, and status mappings.

#### Who it's for

Administrators and power users working with Klient objects.

#### Why use it

Understand a Klient object's fields and pitfalls before reading or writing it.

#### Key Parameters

- Object name.

## 8. Messaging

### 8.1 Messaging Session Transcript

Fetch the full transcript of any Enhanced Messaging conversation.

#### What it does

The **getMessagingSessionTranscript** operation returns the complete transcript of an Enhanced Messaging conversation - whether handled by a human Live Agent, by Agentforce, or by any other bot or agent.

#### Who it's for

Support leads, conversation designers, and administrators reviewing messaging interactions.

#### Why use it

Read an entire conversation in order, with each entry's role and timing, without piecing it together in the UI.

#### Key Parameters

- Session reference (**messagingSessionId**) - a MessagingSession Id starting **0Mw**, or a Conversation Identifier UUID.
- Raw payload (**raw**) - optional; when true, returns the raw Connect REST payload.

#### Klient Behavior

- ConversationEntry data is off-platform and not SOQL-queryable, so this operation uses the **Connect REST API**.
- Returns ordered entries with role (EndUser, Chatbot, or System), app type, message text, and timestamps.

## 9. Identity

### 9.1 Get Current User

Identify the signed-in user and their timesheet setup.

#### What it does

The **getCurrentUser** operation (read-only, no inputs) returns the authenticated Salesforce user, their active timesheet Project Resource, and its work schedule.

#### Who it's for

Anyone doing "my"-scoped work — my timesheet, my schedule, my resource — and skills that need to resolve the current user.

#### Why use it

Scope work to the current user without raw SOQL or a manual lookup, correctly in both local (single-user) and hosted (multi-user) mode.

#### Returns

- **User** — id, name, username.
- **Resource** — the active timesheet Project Resource (or null with a message if the user has none).
- **Work schedule** — planned hours per weekday plus target utilization (or null).

#### Klient Behavior

- Resolves identity per request, so it never mixes users in hosted mode.
- Edge cases (no resource, multiple active resources, no work schedule) are returned in the response rather than raised as errors.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Sign-In (browser OAuth, CLI optional) | Connection & Safety Model | Sign in under your own Salesforce login |
| 1.2 | Object Scope & Allowlist | Connection & Safety Model | Bound automation to PSA objects, widen when needed |
| 1.3 | Declared-Intent Write Gate | Connection & Safety Model | No write without a declared intent to write |
| 1.4 | Formula/Rollup & Owner Protection | Connection & Safety Model | Protect calculated fields and ownership |
| 1.5 | No Delete Operations | Connection & Safety Model | Prevent data loss by design |
| 1.6 | Custom Fields (extraFields) | Connection & Safety Model | Write your own custom fields in the same call |
| 2.1 | Find Project (findProject) | Projects | Resolve a project by Id or name |
| 2.2 | List Projects (listProjects) | Projects | Filter the project portfolio |
| 2.3 | Project Health (getProjectHealth) | Projects | Status and open-task rollup |
| 2.4 | Create Project (createProject) | Projects | Start a new project |
| 2.5 | Update Project (updateProject) | Projects | Edit or archive a project |
| 2.6 | Clone Template Project (cloneTemplateProject) | Projects | Clone a template project with its tasks and checklists |
| 3.1 | Find Task (findTask) | Tasks | Resolve a task by Id or name |
| 3.2 | List Tasks (listTasks) | Tasks | List open or all tasks |
| 3.3 | Create Task (createTask) | Tasks | Add a task or subtask with dependencies |
| 3.4 | Update Task (updateTask) | Tasks | Edit scope, schedule, and progress |
| 3.5 | Complete Task (completeTask) | Tasks | Finish a task and close assignments |
| 3.6 | Link Tasks (linkTasks) | Tasks | Create a finish-to-start dependency |
| 4.1 | Add Task Checklist (addTaskChecklist) | Checklists & Sections | Add ordered checklist items |
| 4.2 | Complete Checklist Item (completeChecklistItem) | Checklists & Sections | Check off an item by text |
| 4.3 | Create Task Section (createTaskSection) | Checklists & Sections | Create a named grouping on a project |
| 4.4 | Add Task to Section (addTaskToSection) | Checklists & Sections | Place a task into a section |
| 5.1 | Create Resource (createResource) | Resources & Resourcing | Create a Project Resource |
| 5.2 | Update Resource (updateResource) | Resources & Resourcing | Edit resource defaults |
| 5.3 | Assign to Project (assignResourceToProject) | Resources & Resourcing | Book a person onto a project |
| 5.4 | Assign to Task (assignResourceToTask) | Resources & Resourcing | Staff a task, auto-creating the booking |
| 5.5 | Set Weekly Schedule (setWeeklySchedule) | Resources & Resourcing | Plan a week of hours |
| 5.6 | Update Project Assignment (updateProjectAssignment) | Resources & Resourcing | Edit a project booking |
| 5.7 | Update Task Assignment (updateTaskAssignment) | Resources & Resourcing | Edit a task booking |
| 5.8 | Update Weekly Schedule (updateWeeklySchedule) | Resources & Resourcing | Edit hours of a planned week |
| 5.9 | Create Work Schedule | Resources & Resourcing | Give a resource its standard working week |
| 6.1 | Add Time Entry (addTimeEntry) | Time Tracking | Log time on a task for a day |
| 6.2 | Update Time Entry (updateTimeEntry) | Time Tracking | Correct a logged time entry |
| 7.1 | Query Records (queryRecords) | Schema & General | Read-only query within scope |
| 7.2 | Get Record (getRecord) | Schema & General | Fetch a single record by Id |
| 7.3 | Generic Create & Update (createSObject / updateSObject) | Schema & General | General-purpose write within scope |
| 7.4 | Get Picklist Values (getPicklistValues) | Schema & General | Read live picklist values |
| 7.5 | Describe Klient Object (describeKlientObject) | Schema & General | Schema plus Klient field traps |
| 8.1 | Messaging Session Transcript (getMessagingSessionTranscript) | Messaging | Fetch a full Enhanced Messaging transcript |
| 9.1 | Get Current User (getCurrentUser) | Identity | Identify the signed-in user and work schedule |

**Total Features: 35**
