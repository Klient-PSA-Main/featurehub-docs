---
title: "STAFFY1 - Admin Guide"
type: "Admin Guide"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-11-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2bBKAS"
keywords: "STAFFY1 admin guide, STAFFY1 setup, Staffy1_Agent_Access permission set, Agentforce activation, agent instructions, Lightning App Builder component, Klient PSA licenses, AI agent governance"
---

# STAFFY1 - Admin Guide

> Admin setup guide for STAFFY1 0.6.0.1, the AI resource-management agent: verify Klient PSA, Agentforce and Einstein Bots, install the KPSA004 package, assign Klient PSA licenses, create the STAFFY1 employee agent and loa

*Admin Guide · [STAFFY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2bBKAS)*

---

Admin Guide

# STAFFY1

Setup, configuration, and troubleshooting guide for Salesforce administrators. STAFFY1 adds no custom objects and no custom fields: it works against your existing Klient PSA resource-management model.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Governance & Security](#governance)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1: Verify Your Klient PSA Version

▼

**Why:** STAFFY1 reads Klient PSA fields that older versions do not have, so installing on an older version fails with unresolved-dependency errors.

1. Navigate to **Setup → Installed Packages**
2. Locate **Klient PSA** in the list
3. Confirm the version number is **51.11 or higher**
4. If your version is below 51.11, upgrade Klient PSA before proceeding

STAFFY1 depends on the **Agent Instructions** (`Krow__Agent_Instructions__c`) field on Project and Project Resources, and on the **AI Agent** (`Krow__AI_Agent__c`) and **Agent Developer Name** (`Krow__Agent_Developer_Name__c`) fields on Project Resources.

### Step 2: Verify Agentforce and Einstein Bots Are Enabled

▼

**Why:** STAFFY1 is an Agentforce agent, so it cannot be activated in an org where Agentforce and Einstein Bots are not turned on.

1. Navigate to **Setup → Einstein → Einstein Generative AI → Agentforce Agents** (labels vary slightly by Salesforce release — you may also see it as **Setup → Agentforce Studio**)
2. Confirm that **Agentforce (Einstein 1 AI Platform)** is turned **On**. If you can view the Agentforce Agents page, Agentforce is enabled.
3. If Agentforce is not available in your org, contact your Salesforce Account Executive to have it provisioned before proceeding — STAFFY1 cannot function without it.
4. Navigate to **Setup → Einstein Bots**, turn **Einstein Bots** on and accept the terms. If it is off, the agent can still be created in Step 4, but activating it in Step 5 fails with "bots are still being provisioned for this org".

You will also need **Agentforce usage credits** (Flex Credits), which STAFFY1 consumes each time it answers a message. Usage credits are purchased directly from Salesforce.

**Note:** Enabling Agentforce also creates the standard **Access Agentforce Default Agent** permission set, which you assign in Step 6.

### Step 3: Install the STAFFY1 Package

▼

**Why:** The package installs STAFFY1's actions, its chat component and the STAFFY1 Agent Access (`Staffy1_Agent_Access`) permission set your users need.

1. Log in to the Klient Feature Hub, open **My Products**, find **STAFFY1** and click **Install**.
2. Log in to the Salesforce org where you want to install STAFFY1. You are taken straight to the package install page. Installing into a sandbox? Before you log in, replace login.salesforce.com with test.salesforce.com in your browser's address bar.
3. Select **Install for Admins Only** — you will give other users access with the permission sets in Step 6
4. Click **Install** and wait for the email confirmation

STAFFY1 is an extension package of Klient PSA. It adds **no objects and no fields** to your org. It does not install the agent itself, which you create in Steps 4 and 5, and it does not put the chat on any page, which you do in Step 8.

**Note:** The current package version is **0.6.0.1**, namespace `KPSA004`. Confirm that **STAFFY1** shows this version under **Setup → Installed Packages** once the install finishes.

![Salesforce Setup Installed Packages page listing the STAFFY1 package by Klient Inc. with version 0.6, packaging model 2GP and namespace prefix KPSA004, above Klient PSA 51.14.1, with the description AI resource management Agentforce agent for Klient PSA](https://klient.com/wp-content/uploads/2026/12/staffy1-installed-packages-setup.png)

### Step 4: Create the STAFFY1 Agent

▼

**Why:** The package does not include the agent itself, so you create it in Agentforce Studio before Step 5 loads its script.

1. Open the **App Launcher** and search for **Agentforce Studio**
2. Click **New Agent**
3. Select **Agentforce Employee Agent** from the template list — do not choose a customer-facing service agent type
4. Set **Agent Name** to **STAFFY1**
5. Set **Developer Name** to **STAFFY1**
6. Click **Let's GoNote:** The Developer Name must be exactly `STAFFY1`. This is not a naming preference — the chat component finds the agent by that name, so an agent under any other name is never called. The agent resource record in Step 7, which holds your Agent Instructions, matches the same name.

STAFFY1 must be created as an **employee** agent. It runs as the signed-in user, so each person's own Klient PSA license, profile and sharing determine what STAFFY1 can read and write for them.

**Note:** Your org already has a STAFFY1 agent created from the STAFFY1 template (package 0.3.0.1 or earlier)? Do not create a second one. Skip Steps 4 and 5 and follow Step 11.

**Note:** If you will create the agent with the Salesforce CLI (option B in Step 5), skip this step. The CLI creates the agent, with the Developer Name `STAFFY1`, from the script.

### Step 5: Load the Agent Script, Then Commit and Activate

▼

**Why:** The agent script defines STAFFY1's 14 subagents and all of its actions, and an agent that is saved but never committed and activated will not respond to users.

**Where to get the script:** Salesforce cannot ship an agent script inside a managed package, so you download it separately. Sign in to the Klient Feature Hub first; the links do not work for visitors who are not signed in. These files are for STAFFY1 **0.6.0.1**: use the script that matches the package version you installed.

- [STAFFY1-0.6.0.1-agent-script.txt](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000zscI7YAI): the script to paste in Agentforce Builder (option A)
- [STAFFY1-0.6.0.1-unpackaged.zip](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000zsn3qYAA): the same script as a Salesforce CLI project (option B)

Use **one** of the two options.

**Option A: Agentforce Builder** (the agent you created in Step 4)

1. Open **STAFFY1-0.6.0.1-agent-script.txt** in a text editor and copy all of it
2. Open the canvas dropdown at the top right of the agent screen and choose **Script mode**
3. Paste the full contents of the STAFFY1 agent script into the script editor
4. Make sure the script's actions point at the STAFFY1 package: every action target starts with `apex://KPSA004__`, for example `apex://KPSA004__StaffyCapacityScanAction` and `apex://KPSA004__StaffyMatchAction` (not `apex://StaffyCapacityScanAction`)
5. Click **Save**
6. Click **Commit Version** to freeze the current script as a numbered version
7. Once the commit succeeds, click **ActivateNote:** Paste the whole file; it runs to about 2,700 lines. Once the script loads, the Explorer panel should list the 14 STAFFY1 subagents: STAFFY Agent Instructions, STAFFY Approve and Audit, STAFFY Assignment Lifecycle, STAFFY Capacity, STAFFY Entity Detail, STAFFY Full Review, STAFFY Help and Getting Started, STAFFY Match, STAFFY Resource Requests, STAFFY Risks and Rebalancing, STAFFY Schedule Hours, STAFFY Staffing Gaps, STAFFY Trends and Actuals and STAFFY Update Records.

**Note:** Wait about 3 minutes after activating, then send STAFFY1 one test message before anyone uses it. If it answers "Unable to load agent config", commit a new version and activate that one. Never re-activate an older version: it fails with Invalid Config.

**Note:** Do not edit the script. Each upgrade replaces the whole script (Step 11), so your edits would be lost. To shape what STAFFY1 shows for your organisation, use Agent Instructions (Step 9).

**Option B: Salesforce CLI** (skip Step 4)

1. Download **STAFFY1-0.6.0.1-unpackaged.zip** and unzip it
2. Open a terminal in the unzipped folder, the one that contains `sfdx-project.json`
3. Sign in to your org with the Salesforce CLI and make it the default org:

```
sf org login web --set-default
```

4. Deploy the agent script:

```
sf project deploy start --source-dir unpackaged/agent/aiAuthoringBundles/STAFFY1
```

5. Publish it. This creates the STAFFY1 agent:

```
sf agent publish authoring-bundle -n STAFFY1 --skip-retrieve
```

6. Activate the version the publish command reports. On a new agent it is 1:

```
sf agent activate --api-name STAFFY1 --version 1
```

**Note:** Then continue with Step 6. The zip's `README.txt` lists the same commands.

### Step 6: Assign the STAFFY1 Permission Sets

▼

**Why:** Each user needs three permission sets: without STAFFY1 Agent Access every STAFFY1 action fails, without Access Agentforce Default Agent Agentforce does not answer them, and without the agent's own permission set they cannot reach the agent at all.

1. Navigate to **Setup → Users → Users**
2. Click the name of the resource manager, delivery leader, project manager or other user who needs STAFFY1
3. In the **Permission Set Assignments** related list, click **Edit Assignments**
4. Move **STAFFY1 Agent Access** (`Staffy1_Agent_Access`), **Access Agentforce Default Agent** and the STAFFY1 agent's permission set from **Available** to **Enabled**
5. Click **SaveAlso required:** Salesforce generates the agent's permission set automatically when the agent is created, and it grants access to the agent itself. Without it a user has the STAFFY1 capabilities but cannot reach the agent. Its label is STAFFY1 followed by a generated number and the word Permissions, so search the list for STAFFY1.

**Note:** You do not create Access Agentforce Default Agent. It is a standard Salesforce permission set that exists once Agentforce is enabled (Step 2).

#### Assign them additively, never as a replacement

STAFFY1 Agent Access grants Apex class access to STAFFY1's actions and chat component, and nothing else. It grants no object permissions, no field permissions and no elevated user permissions. Assign it alongside each user's existing Klient PSA permission sets — without their normal Klient PSA data access, STAFFY1's queries return empty and its writes fail.

**Note:** Every STAFFY1 user also needs a Klient PSA license. Assign it under **Setup → Installed Packages → Klient PSA → Manage Licenses** if the user does not already work in Klient PSA. STAFFY1 has no license of its own.

### Step 7: Create STAFFY's Agent Resource Record (Optional)

▼

**Why:** This record holds the Agent Instructions that keep projects, tasks, resources or timesheet rows out of STAFFY1's answers; without it, nobody can set those limits.

Klient PSA represents an AI agent as a Project Resource. STAFFY1 reads its Agent Instructions from the resource record that identifies it, so you can change them later without redeploying anything. The record is optional: without it, STAFFY1 can report on everything each user's Klient PSA access allows.

1. Navigate to the **Project Resources** tab
2. Click **New**
3. Give the record a recognisable name, such as **STAFFY**
4. Check the **AI Agent** checkbox
5. Set **Agent Developer Name** to exactly `STAFFY1`
6. Leave **Agent Instructions** empty for now; Step 9 covers what to write there
7. Click **SaveNote:** The developer name must match the agent's Developer Name from Step 4 exactly, with no trailing spaces. If more than one matching record exists, STAFFY1 uses the most recently modified one and ignores the rest — keep a single record. This record is configuration, not a person: it is never staffed and never appears in a capacity report.

**Note:** Only the administrators who write the rules need access to the Agent Instructions, Agent Developer Name and AI Agent fields. STAFFY1 Agent Access deliberately does not include them, and end users do not need them: STAFFY1 reads the instructions in system context.

**Note:** Whoever can edit this record can change what STAFFY1 shows to everyone who uses it. Restrict edit access to whoever owns your resourcing policy.

### Step 8: Add the Chat Component to Your Pages

▼

**Why:** The `staffyAgent` Lightning Web Component is STAFFY1's only user interface. Until it is on a page, users have no way in.

1. Navigate to **Setup → Lightning App Builder**
2. Open the Home page, Lightning App page or Record page where you want STAFFY1
3. In the Components panel, search for **staffy**
4. Drag the **staffyAgent** component onto the page canvas
5. Click **Save and Activate**

![Lightning App Builder editing the Staffing Assistant app page, with the staffyAgent component highlighted in the Components panel and the STAFFY1 chat on the canvas showing its welcome message, five starter buttons and the review-before-approving disclaimer](https://klient.com/wp-content/uploads/2026/12/staffy1-app-builder-add-chat-component.png)

The Home page is the recommended default, so STAFFY1 sits on the page resource managers already open each morning. Other placements:

| Placement | Where to configure | Good for |
| --- | --- | --- |
| **Home Page** (recommended) | Lightning App Builder → Home Page | The landing page users already open daily |
| App Page | Lightning App Builder → new App Page | A dedicated staffing assistant tab |
| Record Page | Lightning App Builder → record page | Keeping STAFFY1 in context on a Project or Resource record |

The component has one property, **Agent API Name**, which defaults to `STAFFY1`. Leave it unless your agent has a different Developer Name.

**Note:** The Klient PSA home page is managed and cannot be edited. To put STAFFY1 on it, clone the page, add the component to the clone, and activate the clone as the Klient PSA app's home page.

### Step 9: Set Agent Instructions (Optional)

▼

**Why:** By default STAFFY1 reports on every project, task and resource the user can see. Agent Instructions narrow that, and are enforced in Apex before the agent sees any data, so a user cannot rephrase a question to get around them.

Leave the field empty and STAFFY1 is unrestricted. Set it before rolling STAFFY1 out if the agent should only reach part of your portfolio or team.

1. Open the agent resource record you created in Step 7
2. Write your rules in **Agent Instructions** (`Krow__Agent_Instructions__c`), one per line, inside a `STAFFY1: { }` block
3. Click **Save**, then confirm the behaviour with the pilot user in Step 10

Each directive names what it acts on — `project`, `task`, `resource` or `timesheet` — and works against any field on that object, by its label or API name. For example:

- `exclude projects status: Pipeline` — keep pipeline projects out of every answer
- `exclude Roxanne Green resource` — never propose or count this person
- `exclude Acme Onboarding project` — keep one project out of everything
- `exclude tasks status is On Hold` — hide tasks that are on hold
- `include billable timesheets` — only count billable timesheet rows
- `billable only` — leave out non-billable projects

Leave the object word off and STAFFY1 assumes project: `exclude Ben Gray` looks for a project named Ben Gray and changes nothing. Write `exclude Ben Gray resource`. A line STAFFY1 cannot turn into a rule is not guessed at: it is passed to the agent as free-text guidance. The full grammar is in section 9, Agent Instructions, of the [STAFFY1 Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2ZZKA0).

#### 🚨 Always use a keyed block if you run more than one Klient agent 🚨

The Agent Instructions field is shared by every Klient agent, and bare lines with no keyed block apply to whichever agent reads them. An `exclude health: Green` written for PLANNY1 without a block also hides every healthy project from STAFFY1. Keep each agent's rules in its own block:

```
PLANNY1: {
exclude health: Green
}
STAFFY1: {
exclude name: Acme
}
```

If the field carries blocks for other agents but none for STAFFY1, STAFFY1 takes nothing from it.

The same Agent Instructions field on a **Project** record scopes a rule to that project, and it is enforced, not just guidance. A project rule covers the project and everything reached through it, so `exclude tasks status is On Hold` written there hides that project's on-hold tasks, and `exclude this project` hides the project from STAFFY1 entirely. On Project records, always write the rules inside a `STAFFY1: { }` block. STAFFY1 does not read the Agent Instructions field on Task records.

**Note:** These rules apply to everyone who talks to STAFFY1. They cannot show a project to one person and hide it from another. STAFFY1 does not show the instruction text and does not tell users that filtering occurred. Instructions are loaded once per conversation, so a change does not affect a session that is already open.

#### Test constraints before rollout

Because constraints apply to every answer for every user, verify the effect in a sandbox first. Run a capacity scan and a staffing gap report before and after, and confirm only the intended data disappeared.

### Step 10: Test with a Pilot User

▼

**Why:** A single pilot confirms permissions, placement and data access before a wider rollout.

Use a pilot user who is **not** an administrator. Administrators reach the agent even when user access to it is missing, so an admin pilot passes while every other user is turned away.

1. As the pilot user, open the STAFFY1 chat and send **What can you do?** to confirm the agent responds
2. Send **Show team capacity this week** and confirm resources appear with utilization figures
3. Send **Find staffing gaps** and confirm flagged tasks return
4. Book hours on a test task, check the preview, approve it, then verify the record in Klient PSA

If the agent replies but actions fail, re-check Step 6. If it returns no resources or projects, see Troubleshooting.

### Step 11: Upgrade STAFFY1 to a New Version

▼

**Why:** A new version can change what STAFFY1's actions accept, and the agent uses those changes only once it runs the agent script that comes with the version.

**Where:** Salesforce, signed in as a System Administrator.

1. Log in to the Klient Feature Hub, open **My Products**, find **STAFFY1** and click **Install**. Install it over the version you have, as in Step 3.
2. Open the new version's release notes. If they do not say the agent script changed, go to the last step: installing the package does not change your agent, and your current script still works.
3. If the script changed, download the new version's script from Step 5 of this guide. The links there always point to the script for the version this guide describes.
4. Open the STAFFY1 agent in Agentforce Studio and choose **Script mode** from the canvas dropdown, as in Step 5.
5. Replace the whole script with the new version's script.
6. Click **Save**, then **Commit Version**.
7. Once the commit succeeds, click **Activate**.
8. Wait about 3 minutes, then send STAFFY1 "Show team capacity this week" and check that it answers.

If you use the Salesforce CLI instead of items 4 to 7 above: unzip the new version's zip from Step 5, open a terminal in that folder and run the deploy and publish commands from Step 5, option B. Then activate the version number that `sf agent publish authoring-bundle` reports, for example:

```
sf agent activate --api-name STAFFY1 --version 2
```

**Note:** Until the new version is activated, users keep getting the previous script. A package upgrade, even one Klient pushes to your org, never changes the agent you created.

#### 🚨 Upgrading from 0.3.0.1 or earlier 🚨

Before 0.4.0, Klient shipped a STAFFY1 template, and you created the agent from it with 14 topics on the previous Agentforce builder. Removing and re-adding the topics after an upgrade no longer applies. To move to 0.6.0.1:

1. Install 0.6.0.1 over your current version, as in Step 3.
2. Load the 0.6.0.1 script with the Salesforce CLI (Step 5, option B). The publish adds a new version to your existing STAFFY1 agent and leaves the old version in place, inactive. Do not create a second agent.
3. Activate the new version, wait about 3 minutes and send one test message.
4. Check Step 6: every STAFFY1 user needs all three permission sets.

Prefer that Klient does it? Open a support case, grant login access for Klient under **Setup → Users → Users → your user → Grant Account Login Access**, and note on the case that access is granted.

## 2. Governance & Security

- **Sharing and user mode.** Every STAFFY1 class runs with sharing. The records STAFFY1 names in a reply are queried in user mode, and its creates, updates and deletes run as the user with fields the user cannot edit stripped first, so Salesforce checks object and field access against the signed-in user.
- **Capacity totals use complete schedule data.** To calculate free hours and utilization the same way as the Resource Planner, STAFFY1 reads schedules, time off, holidays and work schedules in system context. The people, projects and tasks it shows are still queried as the user.
- **One write goes through Klient PSA's own planner.** Adding a resource to a task while booking hours uses the Resource Planner's own action, so hour splits and rollups match a booking made in the planner. That action runs in system context, so STAFFY1 first checks that the user can edit the task, and refuses when it cannot confirm it.
- **Writes are attributed to the user.** STAFFY1 runs as an employee agent, so every create and update is logged in the Salesforce audit trail against the person who approved it.
- **Approval before writing.** Every action that changes Klient PSA shows a preview first and applies it only after the user confirms. Approving proposed assignments needs a confirmation code that STAFFY1's own preview generates for that exact set of proposals, so the agent cannot approve something the user has not seen.
- **Replies say only what happened.** The agent script forbids STAFFY1 from saying a record was created, changed, booked or removed unless the action it called returned that it was, and from writing any person, project, figure or table row an action did not return.
- **Agent Instructions are enforced in Apex.** Excluded records are filtered inside the actions, not by asking the language model to comply. The rules are read in system context, so they hold for users with narrower record access, and nothing at project level can re-expose what the agent-level rules excluded. Only a line STAFFY1 cannot turn into a rule is left to the agent, as guidance.
- **Agent Instructions are not a security control.** They shape what STAFFY1 shows. Record access is still governed by sharing and field-level security, so do not use an exclusion where a sharing rule is what you need.
- **STAFFY1 Agent Access grants no record access.** It gives access to STAFFY1's Apex classes only, not to any project, task, resource or timesheet. Assign it alongside the user's Klient PSA permission sets, never instead of them.
- **No data model surface.** STAFFY1 adds no custom objects and no custom fields, and stores no passwords or API keys.
- **Data stays in your org.** STAFFY1 calls no external APIs and uses no third-party storage. Because it runs on Agentforce, the Einstein Trust Layer grounds prompts only in data the user can access, and your data is not retained or used to train third-party models.
- **Deterministic numbers.** Capacity, gap and match tables are built in Apex and shown as returned, so the figures a user reads cannot drift.
- **Persistent disclaimer.** The chat footer always reads "STAFFY1 can make mistakes. Review before approving assignments."

#### A note on static-analysis findings

Scanners that look for literal CRUD and FLS check calls flag some of STAFFY1's data-access paths as violations. These are false positives: security is enforced through user-mode SOQL and DML, which the platform validates at runtime.

### Settings That Affect STAFFY1

- **Project status.** Capacity counts projects that are In Progress or At Risk. Staffing Gaps, Match and Conflict Alert use In Progress projects only. Archived projects and projects excluded from the planner are always ignored.
- **Work schedules, time off and holidays.** Read from your Klient PSA records to calculate each resource's available hours.
- **Target utilization.** STAFFY1 uses raw work-schedule capacity unless the user asks to apply target utilization.
- **Estimated hours on tasks.** The under-staffed and over-staffed comparison in gap reports depends on them.
- **Week start day.** Taken from your Klient PSA configuration.

## 3. Troubleshooting

### Common Issues

#### Issue: Administrators can use STAFFY1, but other users get "Sorry, I can't assist with that" or "No access to Einstein Copilot"

**Cause:** The user is missing one of the three required permission sets, most often the agent's own permission set. Administrators reach the agent regardless, so this presents as "works for me".

**Solution:**

1. Confirm that **STAFFY1 Agent Access**, **Access Agentforce Default Agent** and the agent's STAFFY1 permission set are all assigned to the user, as in Step 6.
2. Test again as that user, not as an administrator.

#### Issue: The chat opens but the agent never replies

**Cause:** The agent has not been committed and activated, was activated only a moment ago, or its Developer Name is not exactly `STAFFY1`.

**Solution:**

1. Complete Step 5 and verify the agent shows as active under **Setup → Agentforce Agents**.
2. Confirm it was created with the Developer Name `STAFFY1` in Step 4, or that the component's Agent API Name matches the name you used.
3. After activating, wait about 3 minutes before testing.

#### Issue: The agent answers "Unable to load agent config"

**Cause:** A committed version occasionally fails to load even though the commit succeeded.

**Solution:**

1. Commit a new version (or run `sf agent publish authoring-bundle` again) and activate it.
2. Do not re-activate an older version: it fails with Invalid Config.

#### Issue: The agent replies, but every action fails

**Cause:** The user is missing the STAFFY1 Agent Access permission set.

**Solution:**

1. Assign it alongside the user's existing Klient PSA permission sets, as in Step 6.
2. If it is assigned and only some actions fail, your org may use a customised copy that lacks a class a later version added. Reassign the packaged permission set.

#### Issue: Users cannot find STAFFY anywhere in the app

**Cause:** The chat component has not been added to a page, or the page it sits on is not activated for the user's app or profile.

**Solution:**

1. Open Lightning App Builder for the page you intended to use and confirm the staffyAgent component is on it.
2. Click **Activation** and confirm the page is assigned to the apps and profiles the affected users have.

#### Issue: After an upgrade, users still get the old behaviour

**Cause:** The package was upgraded but the agent still runs the previous script. A package upgrade never changes the agent.

**Solution:**

1. Load the new version's script, commit and activate it, as in Step 11.

#### Issue: The agent responds but returns no resources or projects

**Cause:** Either the user lacks Klient PSA record access, or there is no data in scope. STAFFY1 counts only active projects, meaning a status of In Progress or At Risk, and always ignores archived projects and projects excluded from the planner.

**Solution:**

1. Confirm the user has a Klient PSA license and their normal Klient PSA permission sets.
2. Open the Klient PSA Resource Planner as that user and confirm they can see the resources in question.
3. Check that the relevant projects have a Project Status of In Progress or At Risk and are not archived.
4. Review the Agent Instructions (Step 9) for an exclusion that covers the missing data.

#### Issue: STAFFY's utilization figures do not match the Resource Planner grid

**Cause:** This is expected in one specific case. STAFFY1 counts scheduled hours on active projects only, meaning In Progress or At Risk, while the Resource Planner grid applies no project-status filter at all.

**Solution:**

1. Read the Basis line printed under the capacity table, which restates exactly what was counted.
2. Ask STAFFY for the affected person's detail card to list the projects and tasks behind their number, and look for a project outside In Progress and At Risk.
3. Update the project status if the work should be counted as live, or accept the difference as intended scoping.
4. Confirm whether target utilization is in play. STAFFY1 uses raw work-schedule capacity unless the user asks to apply target utilization.

#### Issue: A task does not appear in the staffing gap report but the resource shows as busy

**Cause:** Staffing Gaps, Match and Conflict Alert select tasks from In Progress projects only, whereas capacity also counts At Risk projects. So At Risk work raises someone's utilization without being flagged as a gap.

**Solution:**

1. Check the project's status. If it is At Risk, the behaviour is by design.
2. Confirm the task has estimated hours set.
3. Move the project to In Progress if it should be included in gap reporting.

#### Issue: An agent instruction does not appear to be taking effect

**Cause:** The resource record is not being matched, the rule sits outside the `STAFFY1: { }` block, or the directive has no object word and is read as a project name.

**Solution:**

1. Confirm Agent Developer Name is exactly `STAFFY1`, with no leading or trailing spaces, AI Agent is checked, and only one such record exists.
2. Confirm the rule is inside the `STAFFY1: { }` block and names its object, for example `exclude Ben Gray resource`.
3. Start a new conversation. Instructions are loaded once per conversation, so an open session will not pick up a change.

#### Issue: STAFFY1 suddenly hides projects nobody restricted for it

**Cause:** Agent Instructions written for another Klient agent as bare lines, with no keyed block, apply to whichever agent reads them.

**Solution:**

1. Wrap each agent's rules in its own block, such as `STAFFY1: { }`, as in Step 9.

#### Issue: Hours were booked as a total instead of a daily rate

**Cause:** An hours phrase with no qualifier is interpreted as a total spread across the period. "8 hours" is a total, while "8 hours a day" is a daily rate.

**Solution:**

1. Ask the user to check the week-by-week preview before confirming, which shows exactly how hours will land.
2. Correct the booking by asking STAFFY to change the affected week to the intended number.
3. Coach users to keep the qualifier, for example "4 hours every day" or "20h/week".

## 4. Deployment Checklist

### Pre-Deployment

- **Klient PSA version confirmed at 51.11 or above** — Verify in Setup → Installed Packages before installing
- **Agentforce (Einstein 1 AI Platform) enabled in org** — Confirm Agentforce is turned On; contact your Salesforce Account Executive if unsure
- **Einstein Bots turned on** — Terms accepted in Setup → Einstein Bots, so the agent can be activated
- **Agentforce usage credits available** — Purchased from Salesforce; STAFFY1 consumes them each time it answers
- **Klient PSA licenses assigned** — Every intended STAFFY1 user has one
- **Project data reviewed** — Project statuses, work schedules, estimated hours and target utilization set
- **Pilot user identified** — A user who is not an administrator

### Post-Deployment

- **STAFFY1 package 0.6.0.1 installed** — Installation email confirmation received
- **Agent created as an Employee Agent with Developer Name STAFFY1** — Exact match required; only one STAFFY1 agent in the org
- **Agent script 0.6.0.1 loaded, committed and activated** — Its actions point at the KPSA004 package; 14 subagents listed; status shows Active in Agentforce Agents
- **All three permission sets assigned to all intended users** — STAFFY1 Agent Access, Access Agentforce Default Agent and the agent's STAFFY1 permission set, alongside each user's Klient PSA permission sets
- **Agent resource record created, if you use Agent Instructions** — Project Resource with AI Agent checked and Agent Developer Name set to STAFFY1; only one such record
- **Agent Instructions reviewed** — Either deliberately empty, or written inside a `STAFFY1: { }` block and tested in a sandbox
- **Chat component added to at least one page** — staffyAgent verified in Lightning App Builder and visible to end users
- **Pilot user tested a full cycle** — Capacity scan, staffing gaps, and one write previewed, approved and verified, as a user who is not an administrator
- **On an upgrade only** — The new version's script loaded, committed and activated on the existing STAFFY1 agent
- **Team briefed** — Capacity is planned hours, every write needs approval, and users are pointed at the STAFFY1 - Quick Start Guide
