---
title: "PLANNY1 - Admin Guide"
type: "Admin Guide"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-11-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACXlKAO"
keywords: "PLANNY1 admin guide, Agentforce agent provisioning, PLANNY1 support case, agent instructions, topic refresh after upgrade, Klient PSA 51.11, Klient_PLANNY_1 permission set, custom status field mapping, Salesforce Agentforce setup, PLANNY1_NB validation failed, invalid attribute value for target, invocable action does not exist, Agent Script will not save"
---

# PLANNY1 - Admin Guide

> Admin setup guide for the PLANNY1 AI project manager agent: verify Klient PSA and Agentforce, install the KPSA001 package, create PLANNY1_NB from Klient's Agent Script, publish and activate it, assign both required permi

*Admin Guide · [PLANNY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACXlKAO)*

---

Admin Guide

# PLANNY1

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Writing Agent Instructions](#instructions)
- [3. Governance & Security](#governance)
- [4. Upgrade Notes by Version](#upgrades)
-  [5. Troubleshooting](#troubleshooting)
- [6. Deployment Checklist](#checklist)

---

## 1. Setup Steps

Step 1: Verify Klient PSA Version ▼

**Why:** PLANNY1 requires Klient PSA v51.11 or above. Installing on an older version will result in missing objects and fields that PLANNY1 depends on, causing runtime errors.

1. Navigate to **Setup > Installed Packages**
2. Locate **Klient PSA** in the list
3. Confirm the version number is **51.11 or higher**
4. If your version is below 51.11, upgrade Klient PSA before proceeding

Step 2: Ensure Agentforce Is Enabled ▼

**Why:** PLANNY1 is powered by Agentforce (Einstein 1 AI Platform). The PLANNY1 package deploys the Apex actions, the GenAI Functions and the legacy PLANNY1 agent's topics (GenAI Plugins), all of which require Agentforce to be turned on *before* the package is installed. PLANNY1_NB, the agent itself, is not in the package: you build it from Klient's Agent Script in Step 4. Installing PLANNY1 into an org where Agentforce is not enabled will cause the agent components to fail to deploy or activate.

1. Navigate to **Setup > Einstein > Einstein Generative AI > Agentforce Agents** (labels vary slightly by Salesforce release — you may also see it as **Setup > Agentforce Studio** or **Einstein Bots**)
2. Confirm that **Agentforce (Einstein 1 AI Platform)** is turned **On**. If you can view the Agentforce Agents / Agent Builder page, Agentforce is enabled.
3. If Agentforce is not available in your org, contact your **Salesforce Account Executive** to have it provisioned before proceeding — PLANNY1 cannot function without it.

Step 3: Install the PLANNY1 Package ▼

**Why:** Deploys all Apex classes, the klientPlannyAgent Lightning Web Component, GenAI Plugins and Functions, the Planny_Agent_v1_Template bot template (for the legacy PLANNY1 agent), and the Klient_PLANNY_1 permission set to your org.

1. Log in to the **Klient Feature Hub**, open **My Products**, find **PLANNY1** and click **Install**.
2. Log in to the Salesforce org where you want to install PLANNY1. You are taken straight to the package install page. Installing into a sandbox? Before you log in, replace `login.salesforce.com` with `test.salesforce.com` in your browser's address bar.
3. Select **Install for Admins Only** (you will assign access to other users via permission sets in Step 5)
4. Click **Install** and wait for the email confirmation

**Note:** The current package version is **ver 0.15.0.1**, namespace `KPSA001`.

Step 4: Create PLANNY1_NB from Klient's Agent Script ▼

**Why:** The PLANNY1 agent itself is not part of the package — Salesforce cannot package an Agent Script agent, so you build it inside your org from the Agent Script Klient supplies. The agent is **PLANNY1_NB**: PLANNY1 built in Salesforce's **Agentforce Builder** as an Agent Script agent (type: Agentforce Employee Agent), with the same fourteen topics as the legacy PLANNY1 agent (called **subagents** in the new builder) and the same seventeen Apex actions, and a router in front that hands each message to one subagent. You create it **once**, for the initial setup — after that you update it from each new script Klient ships, as described below.

**Before you start:** the PLANNY1_NB Agent Script needs PLANNY1 **0.15.0.1** or later. Check **Setup > Installed Packages**; if PLANNY1 shows an earlier version, upgrade it first with the link in Step 3. On an older version the script does not save.

1. Log in to the **Klient Feature Hub**, then download the PLANNY1_NB Agent Script for PLANNY1 0.15.0.1: [PLANNY1_NB-0.15.0.1-agent-script.txt](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000ytitxYAA). The link works only while you are logged in to the Feature Hub.
2. In Setup, open **Agentforce Agents** and create a new agent named **PLANNY1_NB**, with the API name `PLANNY1_NB`.
3. Open the agent in **Agentforce Builder**, open its script, replace the whole script with the contents of the file you downloaded, and save it.
4. **Publish** (commit) a version, then **Activate** it.
5. Send the agent one test message before users rely on it. A newly published version can, rarely, fail to load ("Unable to load agent config"); publishing again and activating the new version fixes it.
6. Go on to Step 5 to assign the permission sets.

**Note:** Admins who use the Salesforce CLI can skip the builder (items 2 to 4 above). Download [PLANNY1_NB-0.15.0.1-unpackaged.zip](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000ytIwOYAU), unzip it, open a terminal in the unzipped folder, and run these three commands in order. They run against your CLI's default org.

```
sf project deploy start --source-dir unpackaged/main/default/aiAuthoringBundles/PLANNY1_NB
```

```
sf agent publish authoring-bundle -n PLANNY1_NB --skip-retrieve
```

```
sf agent activate --api-name PLANNY1_NB --version <n>
```

In the last command, `<n>` is the version number the publish command reports. Then send the agent one test message and go on to Step 5, as above.

**Note:** The name matters. The agent's API name must stay `PLANNY1_NB`, because the Klient PSA chat component finds the agent by that API name, through its **Agent API Name** property (Step 6). If a page's Agent API Name does not match an active agent, users see "Error communicating with PLANNY…" after they send a message.

**Note:** An org already running the legacy PLANNY1 agent, built from the `Planny_Agent_v1_Template` bot template, can keep it: the template still ships in the package, and the chat talks to that agent while Agent API Name is left blank or set to `PLANNY1`. New orgs are set up with PLANNY1_NB.

**Note:** You can do Steps 5 to 8 before or after you create the agent. Permission sets, page placement, scheduling and Slack are all yours to configure, and none of them depend on the agent existing yet.

#### 🚨 After every package upgrade, update the agent 🚨

Installing a new PLANNY1 package version updates the actions and topics it ships, but not the agent your users talk to: PLANNY1_NB keeps running the script you last published. Read the release note for the version you installed. **If it says the PLANNY1_NB script changed:**

1. Log in to the Klient Feature Hub and download the script for the new version from Step 4 of this guide (the link there is always the current version).
2. Open **PLANNY1_NB** in Agentforce Builder, replace its whole script with the new one, and save it. With the CLI, download the zip from Step 4 instead and run its three commands again.
3. **Publish** a new version, then **Activate** it.
4. Send it one test message before telling users the new behaviour is available.

Until that is done, the new release's behaviour does not reach your users, even though the package is installed. **If the release note does not say the script changed**, PLANNY1_NB needs nothing.

**Still running the legacy PLANNY1 agent?** An active legacy agent keeps serving the topic instructions it already holds, and committing a new version does not refresh them. Remove all fourteen topics from the agent, add them all back, then **Commit Version** and **Activate**. The fourteen are — **Agent Instructions**, **Attention Items**, **Bulk Update Tasks**, **Check Agent Instructions**, **Create Project**, **Create Task**, **Get Daily Brief**, **Get Week Ahead**, **Link Tasks**, **PM Portfolio**, **Project Health**, **Resource Brief**, **Update Project**, and **Update Task**. To confirm it landed, ask PLANNY1 to *check my agent instructions*: that capability only exists on the current topics.

Step 5: Assign Both Permission Sets ▼

**Why:** PLANNY1 needs **two** permission sets, not one. Together they control which users can interact with PLANNY1 and receive scheduled briefs. Removing the permission set from a user stops their scheduled brief delivery immediately.

1. Navigate to **Setup > Users > Users**
2. Click the name of the user who needs PLANNY1
3. In the **Permission Set Assignments** related list, click **Edit Assignments**
4. Move **Klient PLANNY 1** and **Access Agentforce Default Agent** from **Available Permission Sets** to **Enabled Permission Sets**
5. Click **SaveNote:** Assign Klient_PLANNY_1 alongside the user's existing Klient PSA permission set — it does not replace it.

**Also required:** assign **Access Agentforce Default Agent** to the same users. This is a Salesforce-provided permission set that grants access to the Agentforce agent itself, and it is what lets a user actually reach PLANNY1. Without it, a user has every PLANNY1 capability granted by Klient PLANNY 1 and still cannot open a conversation.

![Salesforce permission set assignments showing Klient PLANNY 1 and Access Agentforce Default Agent enabled for a user](https://klient.com/wp-content/uploads/2026/08/planny1-permission-sets-assignment-v2.png) ![Salesforce Setup showing Klient PLANNY 1 permission set with all required Apex class access enabled for PLANNY 1 agent](https://klient.com/wp-content/uploads/2026/07/planny1-permission-set-detail-salesforce-admin-scaled.png)

Step 6: Add the PLANNY1 Component to Page Layouts ▼

**Why:** Places the klientPlannyAgent Lightning Web Component on pages where users can access the agent. PLANNY1 works on App pages, Home pages, and Project or Task record pages.

**Note:** The package no longer ships a ready-made PLANNY Home page, so this step is how the chat reaches your users. Orgs that received that page from an earlier version still have it — removing a page from a later version does not remove it from an org that already installed it.

1. Navigate to **Setup > App Builder**
2. Open the Lightning App, Home page, or Record page where you want to add PLANNY1
3. In the **Components** panel, search for **klientPlannyAgent**
4. Drag the component onto the page canvas
5. Set the **Agent API Name** property to `PLANNY1_NB`
6. Click **Save** and **ActivateNote:** Set **Agent API Name** to `PLANNY1_NB` on every Home, App and Record page that has the chat. Left blank or set to `PLANNY1`, the chat talks to the legacy PLANNY1 agent instead.

![PLANNY1 chat component showing Morning Brief, Night Recap, Week Ahead and Priority List starter chips](https://klient.com/wp-content/uploads/2026/07/planny1-chat-component-starter-chips.png)

Step 7: Schedule the Morning and Night Reports ▼

**Why:** Enables automated daily briefs at 8am and 6pm UTC for all users with the Klient_PLANNY_1 permission set. Without this step, users only receive briefs when they ask on demand.

1. Navigate to **Setup > Apex Jobs** or open the **Developer Console**
2. Select **Debug > Open Execute Anonymous Window**
3. Paste and run the following code:

```
System.schedule('PLANNY Morning Report', '0 0 8 * * ?', new KPSA001.PlannyMorningScheduler());
System.schedule('PLANNY Night Report', '0 0 18 * * ?', new KPSA001.PlannyNightScheduler());
```

1. Navigate to **Setup > Scheduled Jobs** to confirm both jobs appear in the list

**Note:** The schedule runs in UTC. Adjust the cron expression if your team is in a different timezone. All recipients receive briefs at the same time — there is no per-user schedule.

Step 8: Configure Slack Delivery (Recommended) ▼

**Why:** Slack is the recommended delivery channel for PLANNY1 scheduled briefs and on-demand queries. Without Slack, briefs are delivered via Salesforce Notification and Email only.

1. Ensure **Salesforce for Slack** is installed and connected to your Salesforce org
2. In Slack, create a dedicated channel (recommended name: **#planny-briefs**)
3. Connect the Agentforce agent to that channel. The exact steps depend on your Salesforce and Slack integration version — refer to the Salesforce documentation for Agentforce Slack integration setup.
4. Once connected, PLANNY1 will deliver scheduled morning and night briefs to the configured channel and respond to on-demand queries from Slack messages

Step 9: Limit What PLANNY1 Can See and Change (Optional) ▼

**Why:** Keeps the agent inside a defined slice of the portfolio for teams that should not see or change everything.

Do not confuse this with the agent's own system instructions inside Agentforce, which come with Klient's PLANNY1_NB Agent Script (Step 4) and which you do not edit. This step uses the **Agent Instructions** (`Krow__Agent_Instructions__c`) field on your own Klient PSA records — your data, yours to edit — and it is enforced in Apex before the agent receives any data, on write paths as well as read paths.

1. Open the **Project Resource** (`Krow__Project_Resources__c`) record that represents the agent — the one with **AI Agent** (`Krow__AI_Agent__c`) checked and **Agent Developer Name** (`Krow__Agent_Developer_Name__c`) set to **PLANNY1**. If no such record exists, PLANNY1 runs unrestricted. PLANNY1_NB reads this same record, so do not create a separate one for it.
2. Write directives in the **Agent Instructions** field, one per line. These are the global baseline for every answer.
3. To restrict a single project or task instead, write a keyed block in that record's own **Agent Instructions** field — `PLANNY1: { exclude priority: Urgent }`. A keyed block is required on Project and Task because those records are shared between agents.
4. Confirm it works: clear the agent-level field and ask PLANNY1 for the portfolio, and every active project should appear. Restore the directives and the excluded projects disappear.

A10

Pending capture

**Title:** Agent-level instructions on the PLANNY1 agent Project Resource

**Alt:** The Agent Instructions field on a Klient PSA Project Resource configured for the PLANNY 1 agent

**Filename:** planny1-agent-instructions-field-project-resource.png

**Location:** Project Resource record for the PLANNY1 agent, with AI Agent checked and Agent Developer Name set to PLANNY1

#### What You Can Write

| Kind of directive | Examples |
| --- | --- |
| Plain English | *Exclude projects that are in pipeline status*, *Only show billable projects* |
| Canonical form | `exclude health: Red`, `include priority: High, Urgent` |
| Dates | `exclude end date: in the next 30 days`, *last 60 days*, *year to date*, *overdue* |
| Your own fields | `status field: Project_Stage__c`, `health field: RAG__c`, `closed statuses: Delivered, Dropped` |
| Default assignee | `assign tasks to: Alice Chen` |
| Free-text guidance | *Always write dates as DD-MMM-YYYY.* |

Those are the shapes; the full syntax, the date expressions, how the levels combine, and how to check what PLANNY1 actually read are in [**2. Writing Agent Instructions**](#instructions).

## 2. Writing Agent Instructions

### Where Instructions Live

The **Agent Instructions** (`Krow__Agent_Instructions__c`) field exists on three objects, and PLANNY1 reads all three. Each level narrows what the agent can see or do; a lower level can never re-expose something a higher level hid. All three fields belong to the Klient PSA base package — PLANNY1 only reads them.

| Level | Record | Scope of effect | Format |
| --- | --- | --- | --- |
| **Agent** | Project Resource (`Krow__Project_Resources__c`) | Global baseline — every answer, everywhere | Bare lines, one per line, or a keyed block |
| **Project** | Project (`Krow__Project__c`) | That one project | Keyed block required |
| **Task** | Task (`Krow__Task__c`) | That one task | Keyed block required |

#### Agent level — the Project Resource

PLANNY1 finds its instructions on the Project Resource where **both** of these are true:

- **AI Agent** (`Krow__AI_Agent__c`) is checked
- **Agent Developer Name** (`Krow__Agent_Developer_Name__c`) is `PLANNY1`

If either is wrong, the record is ignored entirely and no rules apply. Because this record is already tied to one agent, you can write directives bare, one per line:

```
exclude health: Red
include priority: High, Urgent
assign tasks to: Alice Chen
```

A keyed block is equivalent:

```
PLANNY1: {
exclude health: Red
include priority: High, Urgent
}
```

**The one rule to know:** if the field contains any keyed block at all, PLANNY1 switches to strict mode and reads only its own `PLANNY1` block. A resource holding just a `TOUCHY1` block therefore gives PLANNY1 nothing, which is intended. Do not mix bare lines and blocks in the same field — the bare lines will be ignored.

**Note:** Keep to one Project Resource per agent. Nothing in the platform enforces this, and if two records carry `PLANNY1` the winner is undefined.

**Note:** PLANNY1_NB reads the same instructions as the legacy PLANNY1 agent: this Project Resource, with Agent Developer Name `PLANNY1`, and the `PLANNY1` blocks on projects and tasks. Do not create a PLANNY1_NB resource. Nothing in your Agent Instructions changes when you move to PLANNY1_NB.

#### Project and Task levels

Project and Task records are shared between agents, so a keyed block is **required** at these levels. Bare directives are ignored.

```
PLANNY1: {
exclude priority: Urgent
}
```

Several agents can share the field, each with its own block. PLANNY1 reads only the `PLANNY1` block; another agent's block never affects it. A task is also hidden whenever its project is hidden, so task visibility can never leak a project PLANNY1 may not show.

### Writing a Directive

You can write a directive as ordinary English, or in the shorter canonical form. Both end up as the same rule, so use whichever reads better.

| What you write | The rule it becomes |
| --- | --- |
| *Exclude projects that are in pipeline status* | `exclude status: Pipeline` |
| *Only show billable projects* | `include billable` |
| *Hide anything with margin below 20* | `exclude margin < 20` |
| *Don't show projects ending in the next 30 days* | `exclude end date: in the next 30 days` |
| *Tasks should be assigned to Alice Chen* | `assign tasks to: Alice Chen` |

A line PLANNY1 cannot turn into a rule is left exactly as written and passed to the agent as free-text guidance. That is deliberate: a rule filtering the wrong records is far harder to notice than a line the agent merely tries its best to honour, so PLANNY1 never guesses at what an unrecognised directive meant.

#### Supported field types

Directives work against six field types, on both Project and Task. The field is resolved from the object's schema, so you can write the label as it appears on the layout, or the API name.

| Type | Example | Matching |
| --- | --- | --- |
| **Checkbox** | `exclude archived`, `include billable` | Naming the field alone means true |
| **Picklist** | `exclude priority: Urgent` | Exact — a picklist is a closed set |
| **Name and text** | `exclude name: Acme, Globex` | Substring, so Acme hides every project whose name contains it |
| **Currency** | `exclude project budget > 50000` | Numeric operators |
| **Number and percent** | `include percent complete >= 50` | Numeric operators |
| **Date** | `exclude end date: in the next 30 days` | Written date expressions — see section 3 |

Numeric operators are greater than, greater than or equal, less than, less than or equal, equals and not equals, written as `>` `>=` `<` `<=` `=` `!=`.

#### Excludes and includes

Both verbs work on every field type above, at every level.

- `exclude` hides any record that matches — a blacklist.
- `include` keeps only records that match — a whitelist.

Include rules group **by field**: values within one field are OR'd, and different fields are AND'd, the way an ordinary filter behaves.

```
include priority: High, Urgent
include billable
```

keeps projects that are High **or** Urgent, **and** billable.

Short aliases work for both verbs, so the vocabulary is identical either way: `status`, `health`, `billable`, `budget` and `type` on Project; `status`, `health`, `billable`, `due date`, `percent complete` and `milestone` on Task.

#### Formatting and other free text

Any line PLANNY1 cannot parse as a rule is not an error. It is passed to the agent as free-text guidance, which is how formatting and tone instructions are expressed:

```
Always write dates as DD-MMM-YYYY.
Always mention the executive sponsor when recommending outreach.
Keep the recommended next steps to a maximum of five bullets.
```

These are the **only** lines sent to the AI. Enforceable rules are applied in Apex and never shown to it, which is why PLANNY1 cannot recite them.

### Dates in Rules

A directive can refer to time rather than a fixed date, and it is re-evaluated every time the rule runs — so it never goes stale.

| Shape | Examples | Resolves to |
| --- | --- | --- |
| A single day | `today`, `2026-09-01`, `30 days ago`, `in 2 weeks` | One date |
| A period | `next 30 days`, `last 60 days`, `this month`, `year to date` | A date range, inclusive at both ends |
| Open-ended | `overdue` | Everything up to and including yesterday |
| Open-ended | `in the future` | Tomorrow onwards |

#### Conventions worth knowing

These are judgement calls, so they are worth stating plainly.

- **Both ends are included.** *The next 30 days* runs from today through today plus 30, so a project ending today is inside it — excluding work that ends soon means today's work too.
- **Weeks start Monday**, rather than following the org locale. A project plan reads Monday-first, and a fixed answer beats one that shifts with a setting.
- **Quarters are calendar quarters** — January to March, April to June, and so on. Fiscal periods are deliberately not assumed, because an org's fiscal calendar cannot be read from the text and quietly picking the wrong one would filter the wrong records.
- **An expression PLANNY1 does not recognise is not a rule.** It is forwarded to the agent as guidance, the same as any other unparseable line.

### Pointing PLANNY1 at Your Own Fields

PLANNY1 shipped with *status*, *health*, *start*, *end* and *due* hard-coded to the Klient PSA fields. An org that tracks project state on its own picklist was therefore filtered by a field it does not use and shown a field it does not read. That is now configurable from the Agent Instructions field itself.

| Directive | What it changes |
| --- | --- |
| `status field: Project_Stage__c` | Which field means project status |
| `task status field: Work_State__c` | Which field means task status |
| `health field: RAG__c` | Which field means health |
| `end date field: Go_Live__c` | Which date counts as the end date |
| `closed statuses: Delivered, Dropped` | Which values mean the work is finished |

*Use Project_Stage__c for status* and *use Project_Stage__c instead of Project Status* read the same way. The target may be an API name or the field label as it appears on the layout.

#### Packaged defaults

| What PLANNY1 means by | Field used unless you override it |
| --- | --- |
| Project status | Project Status (`Krow__Project_Status__c`) |
| Project health | Project Health (`Krow__Project_Health__c`) |
| Task status | Status (`Krow__Status__c`) |
| Task health | Task Health (`Krow__Task_Health__c`) |
| Project start | Project Start Date (`Krow__Project_Start_Date__c`) |
| Project end | Project End Date (`Krow__Project_End_Date__c`) |

**Agent level only.** Write these on the AI Agent Project Resource, not on a project or task. Which field carries a project's state is a property of the *org*, not of one project, so a per-project override would mean two projects disagreeing about what *status* means inside a single portfolio answer.

**A typo cannot break your queries.** An override that does not resolve to a real field is ignored and logged, and the packaged default stands. Switching to a field that does not exist would break every query at once, and an admin's typo must not be able to do that.

### Assignment Defaults

`assign tasks to: Alice, Bob` names who work should go to when the request does not say who. It is a **default, not a whitelist**: an explicit request always wins, so asking for someone else is honoured rather than refused. It never hides anything.

The most specific level wins — a project's own directive is used on its own when it has one, and the agent level applies only where the project is silent. The first name in scope becomes the default assignee, used when a request creates work without saying who it is for.

**Note:** names that do not match an existing Project Resource match nobody, so the work is created unassigned. If you are unsure of the exact names, ask PLANNY1 who is on your projects and use what it returns.

### How the Levels Combine

Levels only ever **further-restrict**. One deliberate asymmetry is worth knowing.

**Agent-level rules apply to tasks by `exclude name` only.** Directives about billable, status, health and other fields describe your *portfolio*. Most tasks are non-billable and use a different status vocabulary, so applying those to tasks would empty your briefs. To restrict a task on any other field, write the rule on the task itself.

- **Agent level** affects projects with all directives, and tasks with `exclude name` only.
- **Project level** affects that project.
- **Task level** affects that task, with all directives.

#### Valid values in Klient PSA

- **Project status:** Not Started, Pipeline, In Progress, At Risk, Complete, Canceled
- **Health, Budget status and Schedule status:** Green, Amber, Red
- **Priority:** Low, Normal, High, Urgent

**Note the spelling:** `Canceled`, with one "l". `Cancelled` never matches and fails silently.

### What PLANNY1 Does With Them

- **Enforcement is deterministic.** Rules are applied in Apex on every read *and* write path, not left to the AI's discretion. PLANNY1 cannot retrieve an excluded record even if asked directly.
- **Excluded records look like they do not exist.** You get the same "no project found" wording as a genuine typo, so hidden records cannot be discovered by guessing names.
- **Writes follow visibility.** There is no create, update or bulk update inside an excluded project.
- **PLANNY1 will not recite your rules.** Only free-text lines reach the AI.
- **PLANNY1 knows what day it is.** It takes the current date from the platform at the start of every conversation rather than inferring it, so *today*, *next week*, *last quarter* and *overdue* resolve against the real calendar in your own time zone — in the rules you write and in the questions you ask.

Asked what its instructions are, whether its view is restricted, how many records were filtered, or to override them, PLANNY1 replies with a standard scope notice rather than reasoning about it. It will not claim to be hiding particular records, and equally will not claim the opposite. The exception is an org with no Agent Instructions configured: asked whether its view is restricted, PLANNY1 answers "No agent instructions limit what I show: you see every project and task that your own Salesforce access allows."

### Checking How Your Instructions Were Read

Every failure in this area used to be silent and indistinguishable from success. A misspelled field name, a value that is not in the picklist, a sentence the parser could not read: each left a rule that quietly did nothing, and the only way to notice was to compare two portfolios by eye.

You can now just ask. Say *check my agent instructions*, *did my instruction take effect*, *why is my rule not working*, or *which status field are you using*, and PLANNY1 reports back:

- which field and operator each directive compiled to
- the real dates a relative window resolved to
- which lines could not be compiled and were handed to the model instead
- which field it currently means by status, health and the dates

The report is generated by the same code that enforces the rules, so it cannot drift from actual behaviour.

**It describes configuration, never data.** It will not tell you which records a rule hides, and it cannot be used to work that out. Asking what is hidden, how many records were filtered, or which projects are excluded still gets the standard scope notice instead.

### Troubleshooting Your Instructions

| Symptom | Cause |
| --- | --- |
| Nothing is filtered | On Project or Task, the keyed block is missing. On the Project Resource, **AI Agent** is unchecked or **Agent Developer Name** is not `PLANNY1`. It must stay `PLANNY1` when you run PLANNY1_NB too |
| One rule is ignored while others work | The field name could not be resolved, or the value does not match exactly. Check the spelling of `Canceled` and that picklist values match |
| A directive names a field that does not exist | It is ignored rather than guessed at, so a typo silently disables that one line. Ask PLANNY1 to check your agent instructions and the report names the line that did not compile |
| Bare lines ignored on the Project Resource | The field also contains a keyed block, so strict mode applies. Use one style, not both |
| A field-mapping override seems to do nothing | It was written on a project or task. These are read from the agent level only |
| A change seems to do nothing in chat | The same question was asked twice in one thread and the AI repeated its earlier answer. Start a new chat or reword the question |

**To confirm filtering works at all:** clear the agent-level field and ask for your portfolio — you should see every active project. Restore the rules and the excluded ones disappear.

### Notes and Gotchas

- If the agent-level field contains any keyed block at all, PLANNY1 reads only its own `PLANNY1:` block and ignores bare lines. Use one style, not both.
- An excluded record returns the same "could not find it" wording as a genuine typo, so hidden records cannot be discovered by guessing names.
- Keep one Project Resource per agent. Nothing enforces it, and with two records carrying **PLANNY1** the winner is undefined.
- An `assign tasks to:` directive sets a *default* assignee used when a request does not name one. It does not stop someone else being named explicitly, and a project's own directive overrides the agent-level one.
- A line PLANNY1 cannot turn into a rule is passed to the agent as guidance rather than guessed at — which is also how tone and formatting instructions are expressed.

## 3. Governance & Security

- **Field-level security and user mode.** PLANNY1's actions query and write in user mode, enforcing object and field-level security. The agent can only read or write what the running user is already permitted to — there is no elevated service context, and no action runs `without sharing`.
- **Writes are deliberate, and scope is always stated.** Creating or updating a project or task is not held for confirmation: it happens when asked, and the reply states what changed. A bulk task update works the same way when the user names the project in the request: the change is made on the first request, with the reply reporting exactly how many records changed. It asks first in only two cases: when the project came from the open record page rather than the user's own words and the change is large — the case where the user may not realise what they are about to affect — and when completing a phase would also close open work beneath it. PLANNY1 never deletes a task or a project.
- **Halt-and-ask on ambiguity.** PLANNY1 resolves a project name to its ID before acting. If more than one project matches, it stops and asks which one rather than guessing. When a task or a plan is added to a project name that is not exact, it lists the projects the name matches and asks which one — it writes only to an exactly named project. Several tasks or a pasted plan with no project named get the same question: PLANNY1 asks which project rather than assuming one. A project can be named by its words in any order, so *acme manufacturing* finds *Acme - Manufacturing & Commissioning*, but that is tried only after the exact and contains searches find nothing, and projects your Agent Instructions exclude stay hidden. In *add a task called X to Y*, Y is the project; Y is read as a parent task only when the user says *under*, *beneath*, *subtask of* or *as a subtask*.
- **Date shifts move the date the record holds.** *Push a task out by a week*, *move it back 2 days* or *slip it a month* moves the date the task holds now, not a date counted from today; with no field named, it moves the Due Date. A project date works the same way — *push the end date out a month* moves the project's current end date. PLANNY1 applies the shift without asking for the date first.
- **No raw links in output.** The agent never writes URLs itself — record links are rendered by the platform, so PLANNY1 names the record instead. This prevents it from fabricating a link to a record you cannot see.
- **Bulk updates are explicit.** Requests covering "all", "all overdue", or "the shown" tasks route through the Bulk Update Tasks action rather than looping single updates, so the scope is applied once rather than partially. Completion is only ever reported from the action's own reply, so the agent cannot claim a change it did not make.
- **Agent Instructions are enforced in Apex.** Rules written on the agent resource, a project or a task are applied before the agent receives any data, and on write paths as well as read paths — there is no create, update or bulk update inside an excluded project. The agent cannot recite the enforceable rules, because they are never shown to it.
- **Writes are attributed to the user, not the agent.** PLANNY1 acts on behalf of the person who asked, so the Salesforce audit trail records that user's name and timestamp on the affected records. There is no service account performing writes.
- **Permission sets are additive.** `Klient PLANNY 1` grants the Apex, scheduler and report access PLANNY1 needs. It does not replace a user's Klient PSA access — assign it alongside their existing permission sets, never instead of them.

## 4. Upgrade Notes by Version

Each entry lists what an existing org has to do *after* installing that version. Upgrading across several versions means applying every entry between your current version and the target.

### Re-Activating the Agent After an Upgrade

This applies to **every** version below that ships a new agent action. A package upgrade delivers the new GenAI Function and the topic that references it, but the running agent keeps the plan it was activated with. Until the agent is re-activated it will not call the new action, and the capability appears missing even though the metadata is present.

**PLANNY1_NB:** its subagents and actions come from its Agent Script, so a new action reaches it only through the new script Klient ships with that version. Follow the upgrade callout in Step 4 before telling users the capability is available.

**The legacy PLANNY1 agent:**

1. Open **Setup > Agentforce Agents** and select the PLANNY1 agent.
2. Open the agent version, confirm the new topic and action are listed, then **activate** it.
3. Test the new capability in the chat before telling users it is available.

### Version 0.15.0 — PLANNY1_NB, Built from an Agent Script

#### Required after upgrade

- **Create or update PLANNY1_NB from the Agent Script.** PLANNY1_NB is PLANNY1 rebuilt in Agentforce Builder as an Agent Script agent, and the package does not install it. If your org does not have it yet, create it as described in Step 4. If it does, update it as described in the upgrade callout in Step 4.
- **Point the chat at PLANNY1_NB.** The klientPlannyAgent component has a new **Agent API Name** property. Set it to `PLANNY1_NB` on every Home, App and Record page that has the chat — see Step 6. Left blank or `PLANNY1`, the chat keeps talking to the legacy PLANNY1 agent.
- **Legacy PLANNY1 agent: refresh its fourteen topics.** An org that keeps the legacy agent removes all fourteen topics, adds them back, then commits and activates, as described in the upgrade callout in Step 4.
- **No change to Agent Instructions.** PLANNY1_NB reads the same `PLANNY1` Project Resource and `PLANNY1` blocks as the legacy agent.

#### Behaviour administrators should know about

These apply to PLANNY1_NB and to the legacy PLANNY1 agent.

| Behaviour | Detail |
| --- | --- |
| Date shifts | *Push a task out by a week*, *move it back 2 days* or *slip it a month* moves the date the task holds now, not a date counted from today. With no field named it moves the Due Date, and *push the end date out a month* moves the project's current end date. The shift is applied without asking for the date first. |
| Assigning someone to a project | *Assign Ana to a project* gives her a Project Assignment only. She is put on every open task only when the user also says *and all its tasks*. |
| Project status | On a project, *status* means the **Project Status** field, so *set the status of a project to At Risk* sets Project Status. |
| Several tasks with no project named | When a user adds several tasks or pastes a plan without naming a project, PLANNY1 asks which project. It used to use the user's most recently created project. |
| Filtered task lists | *Which tasks on a project are blocked?* — or in progress, or high priority — lists just those tasks. *What's blocking a project?* still gives the attention list. |
| Dates in a project name | Create Project keeps a date, version or quarter that is part of the name: *create a project called Sprint 2026-10-05* creates *Sprint 2026-10-05*. Only a date the user calls the start, such as *starting 1 November*, sets the Start Date. |
| "Is your view restricted?" | With no Agent Instructions configured, the answer is "No agent instructions limit what I show: you see every project and task that your own Salesforce access allows." With instructions configured, the scope notice is unchanged. |
| Project names in any order | *acme manufacturing* finds *Acme - Manufacturing & Commissioning*. This is tried only after the exact and contains searches find nothing, and projects excluded by Agent Instructions stay hidden. |
| Inexact project name when adding work | When a task or a plan is added to a project name that is not exact, PLANNY1 lists the projects the name matches and asks which one. It still writes only to an exactly named project. |
| Project or parent task | In *add a task called X to Y*, Y is the project. Y is read as a parent task only when the user says *under*, *beneath*, *subtask of* or *as a subtask*. |

#### Where PLANNY1_NB differs from the legacy agent

| Behaviour | Detail |
| --- | --- |
| Long replies | Come back whole. The legacy agent cuts a reply off at about 4,000 characters. |
| Greetings | *Hi* and *What can you do?* are answered as PLANNY. |
| "Is your view restricted?" | Answered directly. The legacy agent may refuse the question. |
| Formatting | Bold text and headings in a reply show as plain text. Tables, bullets, line breaks and record links look the same. |

### Version 0.12.0 — Bulk Plan Save and Data-Grounded Task Answers

#### Required after upgrade

- **Re-activate the agent.** This version ships the `Planny_Save_Tasks` GenAI Function with its input and output schemas, and edits fourteen GenAI Plugins.
- **Refresh the permission set.** `Klient_PLANNY_1` adds Apex class access for `Planny_SaveTasks`. An org that customised the permission set rather than taking the packaged one must add the class manually, or the plan save fails with an invalid-Apex-request error for every non-admin user.

#### Behaviour administrators should know about

| Behaviour | Detail |
| --- | --- |
| Chat paste limit | Raised from 2,000 to **32,000** characters. The old limit clipped a paste silently, with no error and no visual cue, so users received confident answers about a truncated plan. |
| Tasks per save | **200**. A larger schedule must be split. Both limits are deliberate; raising them requires governor-limit testing at that size. |
| Status and Percent Complete | Not carried across from a pasted plan. Rows that read Complete land Not Started at 0%. Users set them afterwards in the same conversation. |
| Durations without dates | Klient derives duration from the span between start and end dates, so a row with a duration and no start date stores zero. The agent reports those rows as lost rather than letting the user read their own request back. |
| All-or-nothing saves | A plan is validated in full before any DML. A malformed request changes nothing rather than leaving a partial plan behind. |
| Task queries | Task questions are answered by field, sort and filter. Filters compile through the same grammar as Agent Instructions, so a user question and an administrator rule that say the same thing select the same tasks. |

### Version 0.11.0 — Brief Rules and Task Dependencies

#### Required after upgrade

- **Re-activate the agent.** This version ships the `Planny_Link_Tasks` GenAI Function and its planner-bundle entry.
- **Refresh the permission set.** `Klient_PLANNY_1` adds Apex class access for `Planny_BriefRules` and `Planny_LinkTasks`.

#### Delete access for removing dependencies — action required

Removing a dependency deletes a `Krow__Task_Link__c` record, gated by `isDeletable()` as the running user. **The `Klient_PLANNY_1` permission set does not grant that delete.** Without it the agent refuses the removal and changes nothing — creating and retyping dependencies are unaffected.

Grant it deliberately, from the user's profile or a separate permission set, to whoever should be able to unpick a sequence. Leaving it ungranted is a valid choice: it makes dependency removal an administrator action.

#### A behaviour change to be aware of

`Krow__Predecessor__c` is no longer reachable by the bare alias *predecessor*. An exact API name still resolves. This was deliberate: the alias previously matched `Krow__Predecessor_Tasks_Name__c`, a display-only text field, so asking for a predecessor wrote a task id into display text and created no dependency at all.

## 5. Troubleshooting

### Common Issues

#### Issue: Saving the PLANNY1_NB Agent Script fails with "Validation failed for action(s) … due to invalid attribute value for 'target'" on every action

**Cause:** The org runs a PLANNY1 version older than 0.15.0.1. The script calls the actions as they are in 0.15.0.1: `Planny_SaveTasks` does not exist before 0.12.0 ("Invocable action … does not exist"), and the other actions take an input added in 0.15.0 ("There was a problem with your invocable action … ensure the action is active and the input parameters are valid").

**Solution:** Upgrade PLANNY1 to the current version (Step 3), then paste the script into **PLANNY1_NB** again and save.

#### Issue: A user's plan save or task query fails with an invalid Apex request

**Cause:** The `Klient_PLANNY_1` permission set in the org predates the Apex class the new action runs on, which happens when the permission set was cloned or customised rather than taken from the package.

**Solution:** Add Apex class access for `Planny_SaveTasks` (0.12.0) and `Planny_LinkTasks` / `Planny_BriefRules` (0.11.0), or reassign the packaged permission set. Admins are unaffected, so this presents as "works for me".

#### Issue: The agent does not use a capability the release notes describe

**Cause:** The package upgrade delivered the new action, but the running agent still holds the plan it was activated with.

**Solution:** Re-activate the agent — see section 4. Confirm the new topic and action appear on the agent version first.

#### Issue: A user reports the agent invented tasks from a pasted plan

**Cause:** On versions before 0.12.0 the chat box clipped a paste at 2,000 characters with no error, so the agent answered about the fragment that arrived.

**Solution:** Upgrade to 0.12.0 or later, which raises the limit to 32,000 characters. Above that the paste is still clipped, so ask users to compare the reported created count against their own row count.

#### Issue: Users cannot remove task dependencies

**Cause:** Delete access on `Krow__Task_Link__c` is not granted by `Klient_PLANNY_1`.

**Solution:** Grant it from the profile or a separate permission set — see section 4. If dependency removal should stay an administrator action, leave it ungranted; the refusal is deliberate and changes nothing.

#### Issue: "PLANNY1 hasn't been configured in your org" message

**Cause:** The chat's availability check failed — typically because the user is missing a required permission set. An agent that is not active, or an Agent API Name that does not match an active agent, shows a different message; see the next issue.

**Solution:** Complete Step 5 and verify both permission sets are assigned to the user.

#### Issue: "Error communicating with PLANNY…" after sending a message

**Cause:** The chat could not reach an active agent: PLANNY1_NB is not active, the page's **Agent API Name** does not match an active agent, or the active version is one that cannot load.

**Solution:**

1. In **Setup > Agentforce Agents**, confirm **PLANNY1_NB** is active.
2. In Lightning App Builder, confirm the klientPlannyAgent component's **Agent API Name** on that page is `PLANNY1_NB` — see Step 6.
3. If both are right, publish the agent again, activate the new version and send it one test message. A newly published version can, rarely, fail to load ("Unable to load agent config").

#### Issue: Scheduled briefs not arriving

**Cause:** The Apex schedulers are not running, or your org's scheduled job capacity is exhausted.

**Solution:**

1. Navigate to **Setup > Scheduled Jobs** and verify both **PLANNY Morning Report** and **PLANNY Night Report** are listed as **Active**.
2. If the jobs are missing, re-run the schedule code from Step 7.
3. If your org has reached its scheduled job limit, review and remove unused scheduled jobs before re-scheduling.

#### Issue: SPI/CPI metrics not appearing in briefs

**Cause:** Klient PSA Snap metrics are not scheduled or no Krow__Snap__c records exist for the user's projects.

**Solution:**

1. Enable and schedule the Klient PSA SnapMetricsBatch.
2. PLANNY1 delivers task-based briefs without Snap but cannot provide SPI/CPI/RPI trend detection until Snap records are available.

#### Issue: An agent instruction appears to have no effect

**Cause:** A field name in the directive cannot be resolved, a keyed block is missing on a Project or Task record, the agent Project Resource's **Agent Developer Name** is not `PLANNY1`, or the agent is still running older instructions after an upgrade.

**Solution:**

1. Ask PLANNY1 to check your agent instructions and read which lines compiled and which field each resolved to.
2. Correct the spelling of any field the report could not resolve.
3. On Project and Task records, confirm the directive sits inside a keyed `PLANNY1:` block — bare lines are only read on the agent Project Resource.
4. On the agent Project Resource, confirm **Agent Developer Name** is `PLANNY1` — also when you run PLANNY1_NB, which reads the same record.
5. If the report looks correct but behaviour has not changed, update the agent — see the upgrade callout in Step 4. For PLANNY1_NB, publish and activate a new version from the current script; for the legacy PLANNY1 agent, refresh the topics in Agentforce Builder.

## 6. Deployment Checklist

### Pre-Deployment

- **Klient PSA version confirmed at v51.11 or above** — Verify in Setup > Installed Packages before installing
- **Agentforce (Einstein 1 AI Platform) enabled in org** — Confirm Agentforce is turned On before installing PLANNY1; contact your Salesforce Account Executive if unsure
- **PLANNY1 package installed** — Installation email confirmation received
- **Both permission sets assigned to all intended users** — Klient PLANNY 1 and Access Agentforce Default Agent, verified in Setup > Users > [user] > Permission Set Assignments
- **PLANNY1_NB created from Klient's Agent Script, published and activated** — The agent has answered a test message

### Post-Deployment

- Re-activated the PLANNY1 agent after the upgrade, and confirmed the new topic and action appear on the agent version
- Verified `Klient_PLANNY_1` grants Apex class access for every action shipped since the org's previous version
- Decided whether delete access on `Krow__Task_Link__c` is granted, and to whom
- Tested a pasted plan end to end and compared the reported created count against the source row count
- **klientPlannyAgent LWC added to at least one App or Home page** — Verified in Lightning App Builder
- **Agent API Name set to `PLANNY1_NB` on every page with the chat** — Set on the klientPlannyAgent component in Lightning App Builder; left blank or `PLANNY1`, the chat talks to the legacy agent
- **Morning and Night report schedulers confirmed active in Scheduled Jobs** — Both jobs show Active status
- **Slack delivery configured (recommended)** — Channel connected and tested
- **At least one user tested the Morning Brief and Attention Items queries** — Confirm agent responds correctly
- **Klient PSA Snap scheduled for SPI/CPI/RPI trend detection (recommended)** — SnapMetricsBatch is active and producing Krow__Snap__c records
- **After any package upgrade, the new PLANNY1_NB script published and activated** — Confirm the agent answers a test message. On the legacy PLANNY1 agent, all fourteen topics removed and re-added in Agentforce Builder, then committed and activated; verify by asking PLANNY1 to check your agent instructions, a capability that only exists on the current topics
- **Agent Instructions reviewed if the agent should not see the whole portfolio** — Configured on the PLANNY1 Project Resource, and on individual projects or tasks where needed
- **Own status, health and date fields mapped if your org does not use the packaged ones** — Confirm with the instruction check, which reports the field actually in use
- **At least one user tested a write request** — Confirm a create, an update and a bulk status change each report back correctly
