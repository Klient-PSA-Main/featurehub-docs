---
title: "TIMEY1 - Admin Guide"
type: "Admin Guide"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-11-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATdRKAW"
keywords: "TIMEY1 admin guide, TIMEY Agent Permissions, TIMEY_Agent_Permissions, Access Agentforce Default Agent, agent permission set, agent script, Agentforce Builder, Script mode, TimeyCache, Platform Cache, Agent Instructions, AI Agent checkbox, Agent Developer Name, timeyAgent, Einstein Bots, Agentforce setup, upgrade TIMEY1, Salesforce Timesheet, AI Timesheet Assistant, Klient PSA"
---

# TIMEY1 - Admin Guide

> Admin setup guide for TIMEY1 0.8.0.3, the AI timesheet assistant: verify Klient PSA, Agentforce and Einstein Bots, install the KPSA003 package, create the TIMEY1 employee agent and load its agent script, assign TIMEY Age

*Admin Guide · [TIMEY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATdRKAW)*

---

Admin Guide

# TIMEY1

Setup, configuration, and troubleshooting guide for Salesforce administrators. TIMEY1 adds no custom objects and no custom fields: it works against your existing Klient PSA timesheet model.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Governance & Security](#governance)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1: Verify Your Klient PSA Version

▼

**Why:** TIMEY1 reads Klient PSA fields that older versions do not have, so installing on an older version fails with unresolved-dependency errors.

1. Navigate to **Setup → Installed Packages**
2. Locate **Klient PSA** in the list
3. Confirm the version number is **51.11 or higher**
4. If your version is below 51.11, upgrade Klient PSA before proceeding

TIMEY1 depends on the **Agent Instructions** (`Krow__Agent_Instructions__c`) field on Project, Task and Project Resources, and on the **AI Agent** (`Krow__AI_Agent__c`) and **Agent Developer Name** (`Krow__Agent_Developer_Name__c`) fields on Project Resources.

### Step 2: Verify Agentforce and Einstein Bots Are Enabled

▼

**Why:** TIMEY1 is an Agentforce agent, so it cannot be activated in an org where Agentforce and Einstein Bots are not turned on.

1. Navigate to **Setup → Einstein → Einstein Generative AI → Agentforce Agents** (labels vary slightly by Salesforce release — you may also see it as **Setup → Agentforce Studio**)
2. Confirm that **Agentforce (Einstein 1 AI Platform)** is turned **On**. If you can view the Agentforce Agents page, Agentforce is enabled.
3. If Agentforce is not available in your org, contact your Salesforce Account Executive to have it provisioned before proceeding — TIMEY1 cannot function without it.
4. Navigate to **Setup → Einstein Bots**, turn **Einstein Bots** on and accept the terms. If it is off, the agent can still be created in Step 4, but activating it in Step 5 fails with "bots are still being provisioned for this org".

You will also need **Agentforce usage credits** (Flex Credits), which TIMEY1 consumes each time it answers a message. Usage credits are purchased directly from Salesforce.

**Note:** Enabling Agentforce also creates the standard **Access Agentforce Default Agent** permission set, which you assign in Step 6.

### Step 3: Install the TIMEY1 Package

▼

**Why:** The package installs TIMEY1's actions, its chat component, the TIMEY Agent Permissions (`TIMEY_Agent_Permissions`) permission set your users need, the **TimeyCache** Platform Cache partition and the **TIMEY Draft Ready** notification.

1. Log in to the Klient Feature Hub, open **My Products**, find **TIMEY1** and click **Install**.
2. Log in to the Salesforce org where you want to install TIMEY1. You are taken straight to the package install page. Installing into a sandbox? Before you log in, replace login.salesforce.com with test.salesforce.com in your browser's address bar.
3. Select **Install for Admins Only** — you will give other users access with the permission sets in Step 6
4. Click **Install** and wait for the email confirmation

TIMEY1 is an extension package of Klient PSA. It adds **no objects and no fields** to your org. It does not install the agent itself, which you create in Steps 4 and 5, and it does not put the chat on any page, which you do in Step 9.

**Note:** The current package version is **0.8.0.3**, namespace `KPSA003`. Confirm that **TIMEY1** shows this version under **Setup → Installed Packages** once the install finishes.

### Step 4: Create the TIMEY1 Agent

▼

**Why:** The package does not include the agent itself, so you create it in Agentforce Studio before Step 5 loads its script.

1. Open the **App Launcher** and search for **Agentforce Studio**
2. Click **New Agent**
3. Select **Agentforce Employee Agent** from the template list — do not choose a customer-facing service agent type
4. Set **Agent Name** to **TIMEY**
5. Set **Developer Name** to **TIMEY1**
6. Click **Let's GoNote:** The Developer Name must be exactly `TIMEY1`. This is not a naming preference — the chat component finds the agent by that name, so an agent under any other name is never called. The agent resource record in Step 8, which holds your Agent Instructions, matches the same name.

TIMEY1 must be created as an **employee** agent. It runs as the signed-in user, so each person's own Klient PSA licence, profile and sharing determine what TIMEY1 can read and write for them.

**Note:** Your org already has a TIMEY1 agent from version 0.7.0.1 or earlier? Do not create a second one. Skip Steps 4 and 5 and follow Step 13.

**Note:** If you will create the agent with the Salesforce CLI (option B in Step 5), skip this step. The CLI creates the agent, with the Developer Name `TIMEY1`, from the script.

### Step 5: Load the Agent Script, Then Commit and Activate

▼

**Why:** The agent script defines TIMEY1's nine subagents and all of its actions, and an agent that is saved but never committed and activated will not respond to users.

**Where to get the script:** Salesforce cannot ship an agent script inside a managed package, so you download it separately. Sign in to the Klient Feature Hub first; the links do not work for visitors who are not signed in. These files are for TIMEY1 **0.8.0.3**: use the script that matches the package version you installed.

- [TIMEY1-0.8.0.3-agent-script.txt](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000zbaNyYAI): the script to paste in Agentforce Builder (option A)
- [TIMEY1-0.8.0.3-unpackaged.zip](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000zbeZfYAI): the same script as a Salesforce CLI project (option B)

Use **one** of the two options.

**Option A: Agentforce Builder** (the agent you created in Step 4)

1. Open **TIMEY1-0.8.0.3-agent-script.txt** in a text editor and copy all of it
2. Open the canvas dropdown at the top right of the agent screen and choose **Script mode**
3. Paste the full contents of the TIMEY1 agent script into the script editor
4. Make sure the script's actions point at the TIMEY1 package: every action target starts with `apex://KPSA003__`, for example `apex://KPSA003__Timey_LogTime` and `apex://KPSA003__Timey_GetWeekStatus` (not `apex://Timey_LogTime`)
5. Click **Save**
6. Click **Commit Version** to freeze the current script as a numbered version
7. Once the commit succeeds, click **ActivateNote:** Paste the whole file; it runs to about 3,600 lines. Once the script loads, the Explorer panel should list the nine TIMEY1 subagents: **Agent Instructions**, **Fill my timesheet**, **Calendar**, **Log Time**, **Project Management**, **Submit my timesheet**, **Task Management**, **How much did I log** and **Personal Rules**.

**Note:** Wait about 3 minutes after activating, then send TIMEY1 one test message before anyone uses it. If it answers "Unable to load agent config", commit a new version and activate that one. Never re-activate an older version: it fails with Invalid Config.

**Note:** Do not edit the script. Each upgrade replaces the whole script (Step 13), so your edits would be lost. To shape what TIMEY1 offers and logs for your organisation, use Agent Instructions (Step 11).

**Option B: Salesforce CLI** (skip Step 4)

1. Download **TIMEY1-0.8.0.3-unpackaged.zip** and unzip it
2. Open a terminal in the unzipped folder, the one that contains `sfdx-project.json`
3. Sign in to your org with the Salesforce CLI and make it the default org:

```
sf org login web --set-default
```

4. Deploy the agent script:

```
sf project deploy start --source-dir unpackaged/agent/aiAuthoringBundles/TIMEY1
```

5. Publish it. This creates the TIMEY1 agent:

```
sf agent publish authoring-bundle -n TIMEY1 --skip-retrieve
```

6. Activate the version the publish command reports. On a new agent it is 1:

```
sf agent activate --api-name TIMEY1 --version 1
```

**Note:** Then continue with Step 6. The zip's `README.txt` lists the same commands.

### Step 6: Assign the TIMEY1 Permission Sets

▼

**Why:** Each user needs three permission sets: without TIMEY Agent Permissions every TIMEY1 action fails, without **Access Agentforce Default Agent** Agentforce does not answer them, and without the agent's own permission set they cannot reach the agent at all.

1. Navigate to **Setup → Users → Users**
2. Click the name of the consultant, project manager or other user who needs TIMEY1
3. In the **Permission Set Assignments** related list, click **Edit Assignments**
4. Move **TIMEY Agent Permissions** (`TIMEY_Agent_Permissions`), **Access Agentforce Default Agent** and the TIMEY1 agent's permission set from Available to Enabled
5. Click **SaveAlso required:** Salesforce generates the agent's permission set automatically when the agent is created, and it grants access to the agent itself. Without it a user has the TIMEY1 capabilities but cannot reach the agent. Its label is TIMEY1 followed by a generated number and the word Permissions, so search the list for TIMEY1.

**Note:** You do not create **Access Agentforce Default Agent**. It is a standard Salesforce permission set that exists once Agentforce is enabled (Step 2).

#### Assign them additively, never as a replacement

TIMEY Agent Permissions grants Apex class access to TIMEY1's actions and read access to the **Agent Instructions** field on Project and Task, and nothing else. It grants **no** object permissions, **no** other field permissions and **no** elevated user permissions. Assign it alongside each user's existing Klient PSA permission set group — without their normal Klient PSA data access, TIMEY1's queries return empty and its writes fail.

**Note:** If your org gives TIMEY1 access through its own custom permission set instead of TIMEY Agent Permissions, add read access to the Project and Task **Agent Instructions** fields to it. Without them TIMEY1 cannot follow those instructions for that user.

### Step 7: Allocate Platform Cache to TIMEY1

▼

**Why:** Platform Cache holds what TIMEY1 is waiting on between its question and the user's answer: pending drafts, plans and rules waiting for a yes, and delete confirmations. **This step is required on every install.** The allocation is never there until you make it.

1. Navigate to **Setup → Platform Cache** and confirm your org has **at least 1 MB of Organization cache still free**. If every megabyte is already committed to other partitions, free some first.
2. Open the **TimeyCache** partition. It is present after the install, and its Organization capacity reads **0 MB**.
3. Allocate **at least 1 MB** of Organization cache to it
4. Click **Save**

#### 🚨 Allocate the partition — a package install does not 🚨

The partition declares 1 MB, but **that allocation does not carry across on a managed package install**. It arrives at 0 MB and has to be allocated by hand.

**An unallocated partition fails silently.** With 0 MB, writes appear to succeed and do nothing, and every read comes back empty. There is no error and nothing in the logs. Users report drafts and plans that will not confirm and deletes that keep asking, and follow-ups such as "submit it" lose track of the week they refer to.

**The Setup Audit Trail cannot tell you.** Salesforce does not log Platform Cache changes there, so read the capacity on the partition itself.

### Step 8: Create TIMEY's Agent Resource Record (Optional)

▼

**Why:** This record holds the Agent Instructions that limit which projects TIMEY1 offers and logs to; without it, nobody can set those limits.

Klient PSA represents an AI agent as a Project Resource. TIMEY1 reads its Agent Instructions from the resource record that identifies it, so you can change them later without redeploying anything. The record is optional: without it, TIMEY1 can suggest and record time on any project the user is assigned to.

1. Navigate to the **Project Resources** tab
2. Click **New**
3. Give the record a recognisable name, such as **TIMEY**
4. Check the **AI Agent** checkbox
5. Set **Agent Developer Name** to exactly `TIMEY1`
6. Leave **Agent Instructions** empty for now; Step 11 covers what to write there
7. Click **SaveNote:** The developer name must match the agent's Developer Name from Step 4 exactly, with no trailing spaces. If more than one matching record exists, TIMEY1 uses the oldest and silently ignores the rest — keep a single record.

**Note:** Deactivating this record does not switch TIMEY1's rules off. To remove a rule, clear it from the field.

**Note:** Whoever can edit this record can change what TIMEY1 offers to everyone who uses it. Restrict edit access to whoever owns your timesheet policy.

### Step 9: Add the Chat Component to Your Pages

▼

**Why:** The `timeyAgent` Lightning Web Component is TIMEY1's only user interface. Until it is on a page, users have no way in.

1. Navigate to **Setup → Lightning App Builder**
2. Open the Home page, Lightning App page or Record page where you want TIMEY1
3. In the Components panel, search for **timey**
4. Drag the **timeyAgent** component onto the page canvas
5. Click **Save** and **Activate**

The **Home page is the recommended default**, so TIMEY1 sits on the page users already open each morning. Other placements:

| Placement | Where to configure | Good for |
| --- | --- | --- |
| **Home Page** (recommended) | Lightning App Builder → Home Page | The landing page users already open daily |
| Utility Bar | App Manager → your app → Utility Items → add the timeyAgent component | Always-on access from every page in an app |
| App Page | Lightning App Builder → new App Page | A dedicated "My Timesheet Assistant" tab |
| Record Page | Lightning App Builder → record page | Embedding TIMEY1 on a Project or Timesheet record |

The component has one property, **Agentforce Agent API Name**, which defaults to `TIMEY1`. Leave it unless your agent has a different Developer Name.

**Note:** The Klient PSA home page is managed and cannot be edited. To put TIMEY1 on it, clone the page, add the component to the clone, and activate the clone as the Klient PSA app's home page.

![TIMEY1 chat welcome screen showing the agent name, tagline, and four starter buttons for filling, checking, submitting and reviewing a timesheet](https://klient.com/wp-content/uploads/2026/08/timey1-welcome-screen-starter-buttons.png)

### Step 10: Connect Each User's Calendar (Optional)

▼

**Why:** Calendar-based drafting and meeting logging read through Klient PSA's existing calendar connection.

1. Have each user connect their Google or Microsoft calendar the usual way, from their Klient PSA timesheet
2. Verify the org-level remote site settings that Klient PSA uses for Google and Microsoft are present

#### There is no TIMEY-specific calendar setup

TIMEY1 reuses Klient PSA's calendar connection and bundles no calendar client of its own. If calendar reads return nothing, the user has not connected a calendar, or the org's remote site settings are missing — it is not a TIMEY1 setting. Standard Salesforce Events are read as an additional source, so some calendar capability works even with no external calendar connected.

Without any calendar, TIMEY1 still drafts from the Klient PSA schedule and still handles logging, submitting, and every read-only report.

### Step 11: Set Agent Instructions (Optional)

▼

**Why:** By default TIMEY1 can suggest and record time on any project the user is assigned to. Agent Instructions narrow that, and are enforced in Apex before the agent sees any data.

Leave the field empty and TIMEY1 is unrestricted. Set it before rolling TIMEY1 out if the agent should only reach part of your portfolio.

1. Open the agent resource record you created in **Step 8**
2. Write your rules in **Agent Instructions** (`Krow__Agent_Instructions__c`), one per line, inside a `TIMEY1: { }` block
3. Click **Save**, then confirm the behaviour with the pilot user in **Step 12**

TIMEY1 supports exactly four directives. Values after the colon are comma-separated.

- `exclude name: Smile, Acme` — projects whose name contains any of these
- `exclude status: On Hold` — projects with any of these statuses
- `exclude health: Green` — projects with any of these health values
- `billable only` — all non-billable work

Any other line is not an error and is not guessed at: it is passed to the agent as free-text guidance. Lines starting `#` or `//` are comments.

#### 🚨 Always use a keyed block if you run more than one Klient agent 🚨

The Agent Instructions field is shared by every Klient agent, and **bare lines with no keyed block apply to whichever agent reads them**. An `exclude health: Green` written for PLANNY1 without a block also stops your whole team logging time to every healthy project in TIMEY1. Keep each agent's rules in its own block:

```
PLANNY1: {
exclude health: Green
}
TIMEY1: {
exclude name: Acme
}
```

If the field carries blocks for other agents but none for TIMEY1, TIMEY1 takes nothing from it.

A rule has one of three outcomes, depending on what the user asks for:

- **Filtered** — auto-draft, copy from schedule, schedule, work context, calendar matching and lookups never offer the project.
- **Refused** — recording new time against it, moving an existing entry onto it, creating a task on it, or updating it. The user gets a message naming the project and pointing at you; it never says the project was not found.
- **Always shown** — hours already logged, week totals, utilization and timesheet status, including on an excluded project. Hiding them would put TIMEY1's totals at odds with the real timesheet.

Correcting the hours, note or billable flag of an entry already logged to an excluded project, deleting it, and submitting a week that contains one all stay available on purpose: none of them moves time onto the project.

#### 🚨 `billable only` blocks work rather than hiding it 🚨

It is the one directive that stops time being recorded rather than keeping a project out of suggestions. Internal, administrative and other non-billable time can no longer be logged through TIMEY1 at all. Consider whether that is what you want before setting it.

The same **Agent Instructions** field exists on Project and Task records. Text written there is free-text guidance for the agent, not an enforced rule, and a task's guidance wins over its project's. Nothing written at project or task level can re-expose something the agent-level rules excluded.

**Note:** These rules apply to everyone who talks to TIMEY1. They cannot show a project to one person and hide it from another. Users can also teach TIMEY1 their own personal rules in the chat, such as which task a recurring meeting goes on; a personal rule never loosens your Agent Instructions or timesheet settings, and needs no setup.

### Step 12: Test with a Pilot User

▼

**Why:** A single pilot confirms permissions, placement, cache and calendar access before a wider rollout.

**Use a pilot user who is not an administrator.** Administrators reach the agent even when user access to it is missing, so an admin pilot passes while every other user is turned away.

1. As the pilot user, open the TIMEY1 chat and send **What can you do?** to confirm the agent responds
2. Send **How much have I logged?** to confirm read access to the timesheet model
3. Send **Fill my timesheet** and check that the draft returns rows from the schedule and, if connected, the calendar
4. Reply **yes**, then verify the entries appear on the user's timesheet in Klient PSA

If the agent replies but actions fail, re-check Step 6. If the yes is never matched to the draft, re-check Step 7. If actions succeed but no calendar rows appear, re-check Step 10.

### Step 13: Upgrade TIMEY1 to a New Version

▼

**Why:** A new version can change what TIMEY1's actions accept, and the agent uses those changes only once it runs the agent script that comes with the version.

**Where:** Salesforce, signed in as a System Administrator.

1. Log in to the Klient Feature Hub, open **My Products**, find TIMEY1 and click **Install**. Install it over the version you have, as in Step 3.
2. Open the new version's release notes. If they do not say the agent script changed, go to the last step: installing the package does not change your agent, and your current script still works.
3. If the script changed, download the new version's script from Step 5 of this guide. The links there always point to the script for the version this guide describes.
4. Open the TIMEY1 agent in Agentforce Studio and choose **Script mode** from the canvas dropdown, as in Step 5.
5. Replace the whole script with the new version's script.
6. Click **Save**, then **Commit Version**.
7. Once the commit succeeds, click **Activate**.
8. Wait about 3 minutes, then send TIMEY1 *"How much have I logged this week?"* and check that it answers.

**If you use the Salesforce CLI instead of items 4 to 7 above:** unzip the new version's zip from Step 5, open a terminal in that folder and run the deploy and publish commands from Step 5, option B. Then activate the version number that `sf agent publish authoring-bundle` reports, for example:

```
sf agent activate --api-name TIMEY1 --version 2
```

**Note:** Until the new version is activated, users keep getting the previous script. A package upgrade, even one Klient pushes to your org, never changes the agent you created.

#### 🚨 Upgrading from 0.7.0.1 or earlier 🚨

Before 0.8.0, Klient built the TIMEY1 agent in your org from topics on the previous Agentforce builder, not from a script. To move it to 0.8.0.3:

1. Install 0.8.0.3 over your current version, as in Step 3.
2. Load the 0.8.0.3 script with the Salesforce CLI (Step 5, option B). The publish adds a new version to your existing TIMEY1 agent and leaves the old version in place, inactive. Do not create a second agent.
3. Activate the new version, wait about 3 minutes and send one test message.
4. If you set up the agent's user access yourself, check Step 6: every TIMEY1 user needs all three permission sets.
5. Check Step 7: the **TimeyCache** partition still needs at least 1 MB.

Prefer that Klient does it? Open a support case, grant login access for Klient under **Setup → Users → Users → your user → Grant Account Login Access**, and note on the case that access is granted.

## 2. Governance & Security

- **Field-level security and user mode.** Every TIMEY1 class runs with sharing, and its queries and writes run in user mode, so Salesforce checks object and field access against the signed-in user on every read and write. There is no elevated service context.
- **Writes are attributed to the user.** TIMEY1 runs as an employee agent, so every create and update is logged in the Salesforce audit trail against the person who confirmed it.
- **Writes stay on the user's own timesheet.** Read-only questions can cover a colleague only where the user's existing sharing already allows it; otherwise the query returns nothing extra.
- **Confirmation before writing.** New time is shown as a draft first and saved only after the user says yes. Row changes written in the user's own words are shown as one plan and applied only after a yes, and deleting an entry asks first. A row command on a table TIMEY1 just showed, such as `#4 remove`, is itself the instruction. "Undo" takes back TIMEY1's last change to the rows for 30 minutes.
- **Submitting follows the user's request.** A week is submitted when the user asks; they can say "preview first" to review it. TIMEY1 submits the week the user is working on, or asks which week, and never submits a draft that has not been saved. Submission follows your existing Klient PSA approval routing.
- **Replies say only what happened.** TIMEY1 does not claim time was logged, changed, saved or undone unless the action it called confirms it. When it cannot confirm a change, it says so.
- **Agent Instructions are enforced in Apex.** Excluded projects are filtered out of every suggestion and refused on every write in Apex, not by asking the language model to comply. The rules fail closed, apply to everyone who uses TIMEY1, and only narrow: nothing at project or task level can re-expose a project the agent-level rules excluded.
- **Agent Instructions are not a security control.** They shape what TIMEY1 offers and acts on. Record access is still governed by sharing and field-level security, so do not use an exclusion where a sharing rule is what you need.
- **Personal rules stay personal.** Each user's rules are saved only after their yes, in their own private Salesforce File named **TIMEY Preferences - <name> (<Id>)**. A personal rule never loosens your timesheet settings or your Agent Instructions.
- **TIMEY Agent Permissions grants no record access.** It gives access to TIMEY1's actions and read access to the Agent Instructions fields, not to any project, task or timesheet. Assign it alongside the user's Klient PSA permission set group, never instead of it.
- **No data model surface.** TIMEY1 adds no custom objects and no custom fields, stores no passwords or API keys, and keeps only user preferences and short-lived working state.
- **Data stays in your org.** TIMEY1 calls no external APIs and uses no third-party storage. Because it runs on Agentforce, the Einstein Trust Layer grounds prompts only in data the user can access, and your data is not retained or used to train third-party models.
- **No conversational memory of its own.** Multi-turn state lives in Platform Cache, scoped to the user and shared between the chat panel and Slack. Clear History removes it.
- **Deterministic numbers.** Timesheet tables are built in Apex and shown as returned, so the figures a user reads cannot drift.
- **Persistent disclaimer.** The chat footer always reads "TIMEY can make mistakes. Always verify important time entries."

#### A note on static-analysis findings

Scanners that look for literal CRUD and FLS check calls flag TIMEY1's data-access paths as violations. These are false positives: security is enforced through user-mode SOQL and DML, which the platform validates at runtime.

### Settings That Affect TIMEY1

- **Timesheet configuration.** Whether a time entry needs a note or a task comes from your Klient PSA timesheet configuration. TIMEY1 honours both and asks the user accordingly.
- **Approval workflow.** Submission follows your existing Klient PSA approval routing, unchanged. TIMEY1 submits whole weeks, never individual rows.
- **Billable defaults and utilization targets.** Read from your project, task and resource records. If billable flags or a target utilization are not set, utilization reports look misleadingly low.
- **Row status.** Submitted rows are locked for editing; time logged on a submitted week is added as a new line, as on the manual timesheet. Approved rows are locked outright.

## 3. Troubleshooting

### Common Issues

#### Issue: Administrators can use TIMEY1, but other users get "Sorry, I can't assist with that" or "No access to Einstein Copilot"

**Cause:** The user is missing one of the three required permission sets, most often the agent's own permission set. Administrators reach the agent regardless, so this presents as "works for me".

**Solution:**

1. Confirm that **TIMEY Agent Permissions**, **Access Agentforce Default Agent** and the agent's TIMEY1 permission set are all assigned to the user, as in Step 6.
2. Test again as that user, not as an administrator.

#### Issue: The chat opens but the agent never replies

**Cause:** The agent has not been committed and activated, was activated only a moment ago, or its Developer Name is not exactly `TIMEY1`.

**Solution:**

1. Complete Step 5 and verify the agent shows as active under **Setup → Agentforce Agents**.
2. Confirm it was created with the Developer Name `TIMEY1` in Step 4, or that the component's **Agentforce Agent API Name** matches the name you used.
3. After activating, wait about 3 minutes before testing.

#### Issue: The agent answers "Unable to load agent config"

**Cause:** A committed version occasionally fails to load even though the commit succeeded.

**Solution:**

1. Commit a new version (or run `sf agent publish authoring-bundle` again) and activate it.
2. Do not re-activate an older version: it fails with Invalid Config.

#### Issue: The agent replies, but every action says permission denied

**Cause:** The user is missing the TIMEY Agent Permissions permission set.

**Solution:**

1. Assign it alongside the user's existing Klient PSA permission sets, as in Step 6.
2. If it is assigned and only some actions fail, your org may use a customised copy that lacks a class a later version added. Reassign the packaged permission set.

#### Issue: Queries return empty, or writes fail with object errors

**Cause:** The user lacks Klient PSA object or field access. TIMEY1 grants none of its own.

**Solution:**

1. Grant access through the user's standard Klient PSA permission sets.

#### Issue: "Field is not writeable" when logging time

**Cause:** Field-level security blocks the user from a field. TIMEY1 enforces it and will not bypass it.

**Solution:**

1. Grant the field through your Klient PSA permission sets.

#### Issue: Drafts or plans never confirm, or deletes keep asking, and no error appears anywhere

**Cause:** The `TimeyCache` partition has 0 MB allocated. Writes to it silently do nothing and reads return empty, so the user's yes is never matched to the question.

**Solution:**

1. Allocate at least 1 MB of Organization cache to the partition, as in Step 7.

#### Issue: After an upgrade, users still get the old behaviour

**Cause:** The package was upgraded but the agent still runs the previous script. A package upgrade never changes the agent.

**Solution:**

1. Load the new version's script, commit and activate it, as in Step 13.

#### Issue: Project or task Agent Instructions are ignored for some users

**Cause:** Those users get TIMEY1 access through a custom permission set that has no read access to the **Agent Instructions** field on Project and Task.

**Solution:**

1. Add read access to both fields to that permission set, or assign the packaged TIMEY Agent Permissions instead, as in Step 6.

#### Issue: Calendar features return nothing

**Cause:** The user has not connected a calendar, or the org's remote site settings used by Klient PSA are missing.

**Solution:**

1. Have the user connect their calendar from their Klient PSA timesheet.
2. Verify the org-level remote site settings for Google and Microsoft.

#### Issue: A draft expired before the user confirmed it

**Cause:** An in-chat draft is held for a few minutes only, and Clear History also discards it.

**Solution:**

1. Run the draft again. There is no second copy to recover.

#### Issue: A bulk save finished but some rows are missing

**Cause:** One or more rows failed during the background save.

**Solution:**

1. Ask TIMEY1 for the week status to see which rows did not save.
2. Log those rows again.

#### Issue: Utilization reports look far too low

**Cause:** Tasks are not flagged billable, or the resource has no target utilization set.

**Solution:**

1. Set **Billable** on the relevant tasks.
2. Set a realistic target utilization on the resource record. With neither set, utilization reports zero billable hours against a 100% target.

#### Issue: A user is told their administrator's instructions exclude a project

**Cause:** An Agent Instructions rule matches that project. This is the feature working, not a fault.

**Solution:**

1. If the exclusion is intended, nothing to do: the message already tells the user to come to you.
2. If not, review the rules on the agent resource record (Step 11). `exclude name` matches part of a name, so a short term can catch more projects than intended.

#### Issue: Nobody can log internal or administrative time

**Cause:** `billable only` is set in the Agent Instructions. It blocks logging rather than hiding projects.

**Solution:**

1. Remove the directive if non-billable time must still be recorded through TIMEY1.

#### Issue: TIMEY1 suddenly refuses projects nobody restricted for it

**Cause:** Agent Instructions written for another Klient agent as bare lines, with no keyed block, apply to whichever agent reads them.

**Solution:**

1. Wrap each agent's rules in its own block, such as `TIMEY1: { }`, as in Step 11.

## 4. Deployment Checklist

### Pre-Deployment

- **Klient PSA version confirmed at 51.11 or above** — Verify in Setup → Installed Packages before installing
- **Agentforce (Einstein 1 AI Platform) enabled in org** — Confirm Agentforce is turned On; contact your Salesforce Account Executive if unsure
- **Einstein Bots turned on** — Terms accepted in Setup → Einstein Bots, so the agent can be activated
- **Agentforce usage credits available** — Purchased from Salesforce; TIMEY1 consumes them each time it answers
- **At least 1 MB of Organization cache free** — Needed for the TimeyCache partition in Step 7
- **Timesheet configuration reviewed** — Note and task requirements, approval routing, billable flags and target utilization set
- **Pilot user identified** — A user who is not an administrator

### Post-Deployment

- **TIMEY1 package 0.8.0.3 installed** — Installation email confirmation received
- **Agent created as an Employee Agent with Developer Name TIMEY1** — Exact match required; only one TIMEY1 agent in the org
- **Agent script 0.8.0.3 loaded, committed and activated** — Its actions point at the KPSA003 package; nine subagents listed; status shows Active in Agentforce Agents
- **All three permission sets assigned to all intended users** — TIMEY Agent Permissions, Access Agentforce Default Agent and the agent's TIMEY1 permission set, alongside each user's Klient PSA permission set group
- **TimeyCache partition allocated by hand** — At least 1 MB of Organization capacity; a package install always leaves it at 0 MB
- **Agent resource record created, if you use Agent Instructions** — Project Resource with AI Agent checked and Agent Developer Name set to TIMEY1; only one such record
- **Agent Instructions reviewed** — Either deliberately empty, or written inside a `TIMEY1: { }` block
- **Chat component added to at least one page** — timeyAgent verified in Lightning App Builder and visible to end users
- **Calendars connected** — For users who need meeting-based logging
- **Pilot user tested a full cycle** — Drafted, confirmed and submitted a week as a user who is not an administrator
- **On an upgrade only** — The new version's script loaded, committed and activated on the existing TIMEY1 agent
- **Team briefed** — Users pointed at the *TIMEY1 - Quick Start Guide*
