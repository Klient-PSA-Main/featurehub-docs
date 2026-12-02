---
title: "MCP Data1 - eLearning"
type: "eLearning"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-06-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASELKA4"
keywords: "MCP for Salesforce PSA, MCP Data1, Klient PSA MCP, AI project management Salesforce, Model Context Protocol Salesforce"
---

# MCP Data1 - eLearning

> Interactive course on MCP Data1: the one-time browser sign-in, whose Salesforce permissions apply, the four things the server will not do (object scope, no write without a declared intent, ownership and protected calcula

*eLearning · [MCP Data1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASELKA4)*

---

MCP Data1 connects an AI assistant — Claude, Cursor, VS Code Copilot, any MCP-compatible client — to your Klient PSA data in Salesforce. You describe what you want in plain language and the server performs the operation: find a project, clone a template, create tasks, staff them, log time.

The interesting half is not what it can do. It is what it deliberately cannot, and whose permissions it runs under. Those two things are what make it reasonable to point an assistant at live PSA data.

## In this course you'll learn

- How you connect, and whose Salesforce permissions apply
- The four things the server will not do, whatever it is asked
- What the 34 operations cover across projects, tasks, resourcing and time
- How to write your org's own custom fields in the same call
- The schema tools that turn a failing update into one that works

## What MCP Data1 is

MCP Data1 is a **Model Context Protocol server**. It runs on your machine (or a server you control), speaks to your AI client on one side and to Salesforce on the other, and exposes **34 operations** that an assistant can call on your behalf.

The distinction that matters is against a *generic* Salesforce MCP server. A generic server exposes raw record create, read and update, and leaves the data model to the AI — which then gets Klient PSA operations wrong in ways that look successful. MCP Data1 carries the Klient model inside it: status cascades, creation-order rules, the field traps, protection for the calculated fields, live picklist validation. Your assistant describes the intent; the server gets the operation right.

### The 34 operations, grouped

- **Projects (6)** — find, list, health, create, update, clone from template
- **Tasks (6)** — find, list, create, update, complete, link
- **Checklists (2)** — add items to a task, check one off
- **Sections (2)** — create a section, place a task in it
- **Resources (2)** — create and update a Project Resource
- **Resourcing (6)** — assign to project, assign to task, set and update a weekly schedule, update either assignment
- **Time (2)** — add and update a time entry
- **General (6)** — SOQL query, get record, generic create and update, picklist values, describe object
- **Identity (1)** — who am I
- **Messaging (1)** — fetch an Enhanced Messaging transcript

### The server and the skills are two different products

MCP Data1 is the **engine**. The Klient **skills** — SKILL Project1, SKILL Assignment1, SKILL Time1 — are conversational playbooks that drive it: they know how a good project plan is shaped, or how to fill a timesheet honestly, and they call this server for every read and write.

The dependency runs one way. A skill is **inert** without the server; the server works perfectly well on its own with a capable assistant. If a Klient skill appears to do nothing at all, the connection to this server is the first thing to check.

## Connecting

Connecting is a one-time setup with four steps. There is no license key to enter at runtime and no daily re-login — the stored token refreshes itself.

### What you need first

- **Node.js 18+** — check with **node --version**
- A Salesforce org with the **Klient PSA managed package** installed
- A Salesforce user with **API Enabled** on their profile
- For the recommended sign-in: a **Consumer Key** from your admin, created once for the whole company

### The four steps

1. **Install the files.** Extract the product zip into a folder such as **klient-mcp** in your home directory. The zip is flat — the **.mjs** file sits at the top level.
2. **Authenticate.** Pick one of the two routes below.
3. **Register the server** with your AI client, using the full path to the **.mjs** file.
4. **Verify** with a read-only call.

### Two authentication routes

#### Option A — browser sign-in, no Salesforce CLI (recommended)

A one-time browser sign-in. Set the Consumer Key and your My Domain as environment variables, then run the server's **login** command. You sign in as **yourself**, so your own Salesforce permissions apply.

Expect **Logged in as you@company.com**. The token is stored on your machine only, in a **credentials** file under your home directory — nothing is sent to Klient. To switch users, run **login** again.

The Consumer Key comes from an **External Client App** your administrator creates once. It is a **public PKCE client**, so there is deliberately **no client secret** to distribute.

#### Option B — through the Salesforce CLI

Log in with the Salesforce CLI, then point the server at that org alias with the **KLIENT_MCP_ORG** environment variable in your MCP config.

This is the **alternative** for MCP Data1, and still the standard path for MCP Admin 1 and MCP Knowledge 1. If an Option A login already exists, it takes precedence and the CLI is used only as a fallback.

### Registering it with your AI client

Add the server to your client's MCP configuration with the full path to the **.mjs** file. Two details are easy to get wrong:

- **The config key differs by client.** Claude Desktop, Claude Code and Cursor use **mcpServers**; VS Code and Visual Studio Copilot use **servers**.
- **The server name must be exactly **klient-mcp-data1 — the Klient skills look it up by that name. Rename it and the skills stop finding their tools.

With Option A, no **env** block is needed at all. With Option B, add **KLIENT_MCP_ORG**. Restart the client afterwards.

### Verifying

Run the **.mjs** file directly first. It should print **MCP Data 1 started — 34 tools**; that confirms the install without restarting your client. Then, in your client's agent mode, ask for a **read-only** call — "run getCurrentUser", or find a project you know exists. A result means you are connected.

💡 Verify with a read, never a write. A write test succeeds by creating a real record in your org, which someone then has to find and clean up.

## Whose permissions apply

This is the single most important property of the product, and the one worth being able to state out loud when someone asks whether it is safe.

**Every action runs as the authenticated Salesforce user.** Not a service account. Not a shared integration user. Not the package's system context.

- **Your SSO and MFA still apply.** Connecting an assistant does not create a bypass around your organisation's authentication — you go through the same login your browser does.
- **Sharing rules and field-level security fully apply.** Whatever you can see and change in Salesforce, the assistant can; whatever you cannot, it cannot.
- **Everything is auditable.** Changes land on Projects, Tasks, assignments and timesheets where humans already look, stamped with the user who made them.

It holds even when an administrator deploys the server centrally for a team rather than on each machine: every caller still presents their **own** Salesforce token, so a shared server never becomes a shared login.

The consequence is worth stating plainly: **the assistant inherits your access rather than being granted its own.** There is no new privilege to review, because no new privilege was created. What you review instead is who you gave the Consumer Key to.

## What the server will not do

Four limits are built into the server itself. They are enforced by the server, not by asking the assistant nicely — so no amount of prompting talks it out of them.

#### 1. A bounded object scope

By default the generic tools reach the **Klient package objects** (every **Krow__** object), plus **Account** and **Contact** for writes, and additionally **User** and **Record Type** for reads.

Anything else is refused, and the refusal names both what *is* in scope and the fact that the list **can be extended for your deployment**.

Worth being precise about who can extend it, because it is the difference between a real limit and a suggestion. The list is read from the server's **configuration where it is launched** — an environment variable in the MCP entry your admin sets up. It is **not** a parameter the assistant can pass on a call, so **the assistant cannot widen its own scope at runtime**, however it is asked. Only whoever deploys the server can.

And whatever the list says, every call still runs as you — so your own Salesforce permissions are what finally decide what happens.

The purpose-built tools — create a task, assign a resource, log time — are Klient-specific regardless and are unaffected by any of this.

#### 2. No write without a declared intent to write

Reads run freely. A create or an update is **refused outright unless the call declares that it means to write** — so a write cannot happen by accident, or as a side effect of a question you only meant as a question.

Be precise about what this is, because the name invites a wrong reading: **it is a gate on the call, not a prompt to you.** The assistant is what supplies that declaration.

Whether you are shown a change and asked before it is saved is decided by the skill or assistant driving the server. The Klient skills do ask, every time, and show you the exact record they are about to write. The server's job is to make an accidental write impossible; asking you is the skill's job.

#### 3. Calculated fields and ownership are protected

**Record ownership cannot be changed** — that is refused by the server with a message telling you to change it in Salesforce directly.

The **calculated fields most worth protecting are refused the same way**: schedule bill and cost rates and amounts, weekly schedule totals, and a work schedule's total hours. Those are the numbers finance relies on, and an assistant cannot overwrite one with a plausible-looking value.

Other formula fields are not on that list, and a write to one is refused by **Salesforce** instead. The result is the same — the value stays computed — but the message you get back talks about field security rather than saying the field is calculated. If a write fails with something about read/write access on a field, check whether the field is a formula before you go looking at permissions.

#### 4. No delete operations

There are none. Not gated behind a confirmation, not restricted to certain objects — simply **absent from the toolset**. All 34 operations read, create or update.

So the worst an assistant can do is create something you did not want, or update something incorrectly. Both are visible and both are reversible. Nothing disappears.

## Projects, tasks, sections and checklists

These are the operations most conversations actually use. All of them work from **descriptions rather than record Ids** — you can say "the design review task on the Northwind project" instead of looking anything up first.

### Projects

- **Find a project** by Id, exact name, or partial name.
- **List projects** by filter — yours (assigned, owned, or either), modified within the last N days, by status, or by account.
- **Check project health** — status, percent complete, tasks by status, overdue count.
- **Create a project** on an account. It resolves the account name, validates the status against the live picklist, and **refuses a duplicate**.
- **Update a project** — status, dates, budget, billable, archived.
- **Clone a template project** into a new or existing project.

The standout is the clone. It copies a template's **complete task hierarchy and its checklists**, so starting an engagement from your standard template becomes a sentence rather than an afternoon. It runs asynchronously, and in two stages — the tasks appear a moment after the call returns, and the checklists follow shortly after them. A project that shows tasks but no checklists yet has not failed; it has not finished.

### Tasks

- **Find a task** by Id or name, optionally scoped to a project.
- **List tasks** — open ones by default, with closed statuses excluded unless you ask for them.
- **Create a task or subtask**, with milestone, sprint, duration in days, priority, task type, billable, milestone payment and estimated hours — and predecessors, which wires the dependencies in the same call.
- **Update a task.** A status change **cascades to its assignments** rather than leaving them stale.
- **Complete a task** — which also closes the task's assignments, and tells you how many it closed. That is the cascade a naive update misses.
- **Link tasks** — a finish-to-start dependency with optional lag in days, for wiring tasks that already exist.

💡 Completing a task and setting its status to Completed are not the same operation. The dedicated complete closes the assignments with it, which is what keeps utilisation reporting honest.

### Sections and checklists

#### Sections — and why the name may look unfamiliar

A **section** is a named grouping that belongs to a project. The same object does two different jobs, which is why the word may not match anything you consciously use:

- A section with **no type** is a grouping in the project's plan — what the Gantt reads to order things. Every project is created with one already, named after the project itself.
- A section **typed to a task status** — Not Started, Working, Priority, Completed — is a **column of that project's Kanban board**. Those are created with the project too, which is why an org has thousands of them.

Creating a section through the assistant makes the **first** kind, sequenced after the ones already there. Tasks are attached to it through a separate junction record — which is why adding a task returns a junction Id rather than changing the task.

💡 For the phases of a delivery plan, prefer **parent tasks** — they nest, carry dates and roll up. Reach for a section when you want a flat label over a list, not a level of hierarchy.

#### Checklists

Add ordered checklist items to a task, and check one off.

Completing an item works **by its text** — a partial match, with no record Id needed. You say "mark the security review done" and it finds the item. That sounds minor and is not: it is the difference between a tool you use and one you give up on.

#### Both refuse duplicates rather than making them

Sections are **auto-sequenced**, and a second section with the same name — or a task added to a section it is already in — comes back as a **refusal carrying the Id of the record that already exists**. Nothing is duplicated and nothing is reordered, so re-running a plan is safe.

Just do not read that refusal as a failure: it is the server telling you the work was already done.

## Resourcing and time

The remaining operations staff the plan and record work against it — which is what lets an assistant take a cloned template project all the way to a staffed, scheduled plan with time logged on it.

#### Project Resources — the people

A **Project Resource** is the person record work is assigned to and time is logged by. Two operations: **create** one — it resolves the Salesforce User behind it and refuses a duplicate — and **update** one: name, active flag, default bill and cost rates.

This is the person, not their involvement in any particular project. That comes next.

#### Assignments — putting a person on the work

Two levels, and they nest. A **project assignment** puts a resource on a project; a **task assignment** puts them on one task within it.

- **Assign to a project** — creates the project assignment.
- **Assign to a task** — creates the task assignment, and **auto-creates the project assignment if it is missing**, telling you it did. So you can go straight to the task without setting up the project level first.
- **Update either assignment** — status, dates, rates, estimated hours, hold.

A project assignment cannot be moved to a different project — that would silently rewrite history.

#### Weekly schedules — planned hours

**Set a weekly schedule** of planned hours on either kind of assignment, and **update** an existing scheduled week.

- Updating a scheduled week changes **only the days you pass**; the rest of the week is left alone.
- The schedule's computed rate and total fields are protected, so they stay computed.

Planned hours are not logged time — these are what someone is *booked* to do, which is what the time-tracking skill reads when it drafts a week for you.

#### Time

**Add a time entry** on a task for a day, with that day's comment. The weekly timesheet and its per-day splits are **created automatically** — you never have to make the timesheet first.

**Update a time entry** by its Id to overwrite that day's hours and/or comment.

There is no delete, consistent with the no-delete limit: a wrong entry is corrected by **updating** it, not by removing it and logging again.

## Writing your org's own custom fields

Every operation that creates or updates a record also accepts an **extra fields** map: any other writable field on that record, addressed by its Salesforce API name — **including the custom fields your org added**.

So a project can be created *and* linked to its opportunity and stamped with a cost centre in a single call, rather than a create followed by a patch.

- The record is **never briefly incomplete** — no window where automation or a colleague sees a half-built project.
- A create still works when one of those custom fields is **required**. Split across two calls, the create would simply fail.
- The limits above do not move: ownership and the protected calculated fields are refused here exactly as everywhere else.
- **Ask the server for the API names** — describe the Klient object and it lists them, so you are not guessing at spelling or namespace.

## The schema tools that keep updates from failing

Six general operations sit alongside the PSA-specific ones. Two of them are the difference between an update that works and one that keeps bouncing.

#### Get picklist values — the one worth knowing by name

Returns the **live** picklist values for a field, straight from your org.

**Guessed picklist values are the most common cause of a failed update.** Statuses, project types, billing types and sprint names are org-specific: your "Ready for QA" may be "In Review" or may not exist at all. Reading the real values first, then setting the field, turns a validation error into a change that works.

You get some of this for free: reject a bad value and the error itself lists the valid ones. But reading first is quicker than failing first.

#### Describe a Klient object

Returns the object's schema **plus the Klient-specific knowledge**: the field traps, which fields are calculated and therefore unwritable, and how statuses map. This is where the extra-fields API names come from too.

#### Get current user — who am I

Returns the signed-in user, **their timesheet Project Resource**, and that resource's **work schedule** — per-weekday standard hours and target utilisation.

It is the **only** operation that can identify the authenticated user; a SOQL query has no way to ask "who am I". That is why the time-tracking skill can fill a timesheet without interviewing you about who you are or how long your day is.

#### Query records, and get a record

SOQL reads and single-record reads across the objects in scope, for everything the purpose-built tools do not cover — snapshots, timesheet splits, assignment schedules.

You never write the SOQL yourself; the assistant composes it and the server checks every object it targets against the scope list before running it.

#### Generic create and update

Create or update a record on any object in scope, for the cases with no purpose-built tool. Ownership and the protected calculated fields are refused here exactly as everywhere else.

**Prefer the purpose-built tool whenever one exists.** The generic pair does exactly what you ask; the purpose-built ones also carry the cascades, the resolution and the duplicate refusal that the generic ones cannot know about.

#### Get a messaging session transcript

Fetches the full transcript of an **Enhanced Messaging** conversation — whether it was handled by a live agent, by Agentforce, or by another bot — by its MessagingSession Id or its conversation UUID.

Useful to support leads and conversation designers reviewing how an interaction actually went, rather than how it was summarised.

## Best practices

#### Prefer the purpose-built operation over the generic one

Both belong to MCP Data1 — the choice is between the **specific** operation and the **general** one, and the specific one is almost always right.

- **Complete task** closes the task *and* its assignments, and reports how many it closed. A generic **update** that just sets the status field to Completed changes only that field — the assignments stay open, and utilisation reporting quietly goes wrong.
- **Assign to a task** creates the project assignment underneath if it is missing. A generic create makes the task assignment and nothing else.

The general create and update exist for the cases with no specific operation. Reaching for them when a specific one exists gives up the cascades and the resolution that are the reason to use this server at all.

#### Correct a record, do not re-create it

With no delete operation, a duplicate created by "fixing" something the wrong way is permanent. When something is wrong, update it. This matters most with time entries, where a second entry silently double-counts the day.

#### Upgrade by replacing one file

Drop the new **.mjs** in place of the old one, keeping the same filename, and restart your client. Your authentication carries over — there is no re-install and no second sign-in.

Worth doing deliberately rather than never: an old copy left in place keeps running, and simply has fewer operations than the current one.

## FAQ

#### I'm getting **invalid_client** when I run the login command. What should I do?

The External Client App has **Require Secret** switched on. It must be **off** — this is a public PKCE client and there is deliberately no secret. Your administrator changes it on the app; the Admin Guide has the exact setting.

#### I'm getting **redirect_uri_mismatch** during sign-in.

The External Client App's callback URL has to match exactly, character for character, including the port and the path. A trailing slash or a different port is enough to break it. The Admin Guide gives the literal value to paste.

#### The login page opens but rejects me, or signs me into the wrong org.

Set the login URL environment variable to your **My Domain** before running login. Without it, sign-in goes to the generic Salesforce login rather than your org.

#### I installed it, but no tools show up in my AI client.

Three things to check, in order:

- The **full path** to the **.mjs** file in the config — on Windows the backslashes must be escaped.
- The right config key for your client — **mcpServers** or **servers**.
- That you **restarted** the client afterwards.

Running the **.mjs** directly is the fastest way to separate the two possibilities: if it prints **MCP Data 1 started — 34 tools**, the install is fine and the problem is in the client's config.

#### Startup prints warnings about **punycode** and capabilities. Is something wrong?

No. **punycode** is an internal **Node.js** module — the way non-English characters are encoded in domain names — and recent Node versions print a deprecation notice about it whenever anything loads it. It has nothing to do with Klient, your org or your data, and you will see similar notices from other Node tools.

The line that matters is the one reporting the server started with 34 tools.

#### It says an object is "out of scope for this Klient MCP product". Is that a bug?

No — that is the object scope doing its job, and the message names what *is* in scope. If the workflow genuinely needs that object, an administrator can add it to the deployment's list. If it does not, the refusal is the correct outcome.

#### A write failed saying to check the security settings on a field. Is it a permissions problem?

Often it is not. That wording is Salesforce's standard message, and it is also what you get when the field is a **formula or rollup** — something computed, which nothing can write. Check whether the field is calculated before you start editing profiles and permission sets.

#### Is it safe to point at our production org?

Yes, and the reasons are the four limits above plus the identity model: it runs under your own login with your own permissions, cannot delete, cannot change ownership, and will not write at all unless the call declares that it means to.

The residual risk is an unwanted create or an incorrect update by someone who already had permission to make it — both visible and reversible, and both something that user could have done by hand.

## Additional resources

- [MCP Data1 — Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=mcp-data1-quick-start)
- [MCP Data1 — Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=mcp-data1-admin-guide) (the External Client App, extending the object scope, and the hosted deployment track)
- [MCP Data1 — Feature Reference](https://krowsoftware.my.site.com/featurehub/article?urlName=mcp-data1-feature-reference) (all 34 operations in full)
- [SKILL Project1 — eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=skill-project1-elearning) (the planning skill built on this server)
- [SKILL Time1 — eLearning](https://krowsoftware.my.site.com/featurehub/elearning?urlName=skill-time1-elearning) (the time-tracking skill built on this server)

Whose permissions apply when an assistant makes a change through MCP Data1?

- A dedicated integration user configured by an administrator
- Your own — it authenticates under your Salesforce login, with your SSO and MFA still in force
- A shared service account with elevated access
- The Klient package's system context

Sign-in is a one-time browser OAuth under your own login. The assistant inherits exactly your access, so it cannot see or change anything you could not.

If you ask the assistant to delete a duplicate task, it will delete it once you confirm.

- True
- False

There are no delete operations at all — they are absent from the toolset, not merely gated. The worst outcome is an unwanted create or an incorrect update, both visible and reversible.

If you ask the assistant to reach an object outside the configured scope, it can widen the scope itself to get the job done.

- True
- False

The scope list is read from the server's configuration where it is launched, not from anything passed on a call — so the assistant cannot widen its own reach at runtime. Extending it is a deployment change, made by whoever set the server up.

An update to a picklist field keeps failing validation. What is the most efficient fix?

- Use the generic update operation instead of the object-specific one
- Read the live picklist values for that field, then set it to an exact one
- Describe the Klient object to see its field types
- Re-authenticate to refresh the session

Guessed picklist values are the most common cause of a failed update, because statuses and types are org-specific. Reading the current values straight from the org means you set something that actually exists rather than something plausible.

You want to start a new engagement from your standard template, complete with its task structure. What does MCP Data1 offer?

- Create the project, then create each task one at a time
- Clone the template project — it copies the full task hierarchy and checklists into a new or existing project
- Query the template's records, then use the generic create
- Link tasks to rebuild the hierarchy after creating the project

The clone brings across the complete task hierarchy *and* the checklists. It runs asynchronously and in two stages, so tasks appear first and checklists follow — a project showing tasks but no checklists yet has not failed.

Which of these does MCP Data1 refuse to write? Select all that apply.

- Protected calculated fields, such as schedule bill and cost rates
- Record ownership
- Objects outside the deployment's configured scope
- Task due dates
- Time entries

The numbers finance relies on stay computed, ownership stays intact, and the object scope is checked before the call reaches Salesforce. Ordinary editable data — task dates, time entries — is fair game, though nothing is written unless the call declares that it means to write.

Put the steps of a first-time MCP Data1 install in order.

- Extract the product zip into a folder on your machine
- Sign in to Salesforce in the browser using the Consumer Key from your admin
- Register the server in your AI client's MCP configuration, using the full path to the file
- Restart the client and confirm the connection with a read-only call

Files, then authentication, then registration, then verification. Authenticating before you register means the client finds a server that is already signed in, so the first tool call works rather than prompting mid-conversation.

Match each operation to the job it does.

- Get picklist valuesRead a field's live values before setting it
- Clone template projectCopy a template's task hierarchy and checklists into a project
- Complete taskClose a task and its assignments together
- Get current userIdentify the signed-in user and their timesheet resource
- Describe Klient objectList a record's field API names and which of them are computed

The first three are the ones that most often turn a failing conversation into a working one: read the picklist before writing, clone rather than rebuild, and complete rather than set a status.
