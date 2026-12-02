---
title: "SCOPEY1 - Admin Guide"
type: "Admin Guide"
feature: "SCOPEY1"
category: "AI Agents"
published: "2026-11-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AyyzKAC"
keywords: "SCOPEY1 admin guide, Klient SCOPEY 1, Klient_SCOPEY_1, Access Agentforce Default Agent, agent permission set, permission sets, agent resource record, default style, house style levels, AI Agent checkbox, Agent Developer Name, Agent Instructions, requirement standards, Einstein Bots, Agentforce setup, upgrade SCOPEY1, Klient PSA"
---

# SCOPEY1 - Admin Guide

> Admin setup guide for the SCOPEY1 AI business analyst agent: verify Klient PSA, Agentforce and Einstein Bots, install the KPSA005 package, create and activate the agent, assign Klient SCOPEY 1 (Klient_SCOPEY_1), Access A

*Admin Guide · [SCOPEY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AyyzKAC)*

---

Admin Guide

# SCOPEY1

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Governance & Security](#governance)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1: Verify Your Klient PSA Version

▼

**Why:** SCOPEY1 reads and writes Klient PSA fields that older versions do not have, so installing on an older version causes runtime errors.

1. Navigate to **Setup → Installed Packages**
2. Locate **Klient PSA** in the list
3. Confirm the version number is **51.11 or higher**
4. If your version is below 51.11, upgrade Klient PSA before proceeding

SCOPEY1 depends on the **Agent Instructions** (`Krow__Agent_Instructions__c`) field on Project, Task and Project Resources, and on the **AI Agent** (`Krow__AI_Agent__c`) and **Agent Developer Name** (`Krow__Agent_Developer_Name__c`) fields on Project Resources.

### Step 2: Verify Agentforce and Einstein Bots Are Enabled

▼

**Why:** SCOPEY1 is an Agentforce agent, so it cannot be activated in an org where Agentforce and Einstein Bots are not turned on.

1. Navigate to **Setup → Einstein → Einstein Generative AI → Agentforce Agents** (labels vary slightly by Salesforce release — you may also see it as **Setup → Agentforce Studio**)
2. Confirm that **Agentforce (Einstein 1 AI Platform)** is turned **On**. If you can view the Agentforce Agents page, Agentforce is enabled.
3. If Agentforce is not available in your org, contact your Salesforce Account Executive to have it provisioned before proceeding — SCOPEY1 cannot function without it.
4. Navigate to **Setup → Einstein Bots**, turn **Einstein Bots** on and accept the terms. If it is off, the agent can still be created in Step 4, but activating it in Step 5 fails with "bots are still being provisioned for this org".

You will also need **Agentforce usage credits**, which SCOPEY1 consumes at roughly 20 per scoping cycle. Usage credits are purchased directly from Salesforce.

### Step 3: Install the SCOPEY1 Package

▼

**Why:** The package installs SCOPEY1's actions, its chat component and the Klient SCOPEY 1 (`Klient_SCOPEY_1`) permission set your users need.

1. Log in to the Klient Feature Hub, open **My Products**, find **SCOPEY1** and click **Install**.
2. Log in to the Salesforce org where you want to install SCOPEY1. You are taken straight to the package install page. Installing into a sandbox? Before you log in, replace login.salesforce.com with test.salesforce.com in your browser's address bar.
3. Select **Install for Admins Only** — you will give other users access with the Klient SCOPEY 1 permission set in Step 6
4. Click **Install** and wait for the email confirmation

SCOPEY1 is an extension package of Klient PSA. It adds **no objects and no fields** to your org. It does not install the agent itself, which you create in Steps 4 and 5, and it does not put the chat on any page, which you do in Step 8.

### Step 4: Create the SCOPEY1 Agent

▼

**Why:** The package does not include the agent itself, so you create it in Agentforce Studio before Step 5 loads its script.

1. Open the **App Launcher** and search for **Agentforce Studio**
2. Click **New Agent**
3. Select **Agentforce Employee Agent** from the template list — do not choose a customer-facing service agent type
4. Set **Agent Name** to **SCOPEY**
5. Set **Developer Name** to **SCOPEY1**
6. Click **Let's GoNote:** The Developer Name must be exactly `SCOPEY1`. This is not a naming preference — the chat component finds the agent by that name, so an agent under any other name is never called. The agent resource record in Step 7, which holds the default house style, matches the same name, and that is what keeps each Klient agent reading only its own standard.

SCOPEY1 must be created as an **employee** agent. It runs as the signed-in user, so each person's own Klient PSA licence, profile and sharing determine what SCOPEY1 can read and write for them.

**Note:** If you will create the agent with the Salesforce CLI (option B in Step 5), skip this step. The CLI creates the agent, with the Developer Name `SCOPEY1`, from the script.

### Step 5: Load the Agent Script, Then Commit and Activate

▼

**Why:** The agent script defines SCOPEY1's single analyst topic and all four actions, and an agent that is saved but never committed and activated will not respond to users.

**Where to get the script:** Salesforce cannot ship an agent script inside a managed package, so you download it separately. Sign in to the Klient Feature Hub first; the links do not work for visitors who are not signed in. These files are for SCOPEY1 **0.4.0.1**: use the script that matches the package version you installed.

- [SCOPEY1-0.4.0.1-agent-script.txt](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000ytCe3YAE): the script to paste in Agentforce Builder (option A)
- [SCOPEY1-0.4.0.1-unpackaged.zip](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000ytZ4MYAU): the same script as a Salesforce CLI project (option B)

Use **one** of the two options.

**Option A: Agentforce Builder** (the agent you created in Step 4)

1. Open **SCOPEY1-0.4.0.1-agent-script.txt** in a text editor and copy all of it
2. Open the canvas dropdown at the top right of the agent screen and choose **Script mode**
3. Paste the full contents of the SCOPEY1 agent script into the script editor
4. Make sure the script's four actions point at the SCOPEY1 package: `apex://KPSA005__Scopey_Read`, `apex://KPSA005__Scopey_Save_Project`, `apex://KPSA005__Scopey_Save_Tasks` and `apex://KPSA005__Scopey_Save_Instructions` (not `apex://Scopey_Read` and so on)
5. Click **Save**
6. Click **Commit Version** to freeze the current script as a numbered version
7. Once the commit succeeds, click **ActivateNote:** Paste the whole file. The Explorer panel should list a single **SCOPEY Analyst** topic once the script loads; seeing only one entry is correct.

**Note:** Until the agent is activated, users see a "not configured" message instead of a response. If you later edit the script, you must commit a new version and activate it again for the change to reach users.

**Option B: Salesforce CLI** (skip Step 4)

1. Download **SCOPEY1-0.4.0.1-unpackaged.zip** and unzip it
2. Open a terminal in the unzipped folder, the one that contains `sfdx-project.json`
3. Sign in to your org with the Salesforce CLI and make it the default org:

```
sf org login web --set-default
```

4. Deploy the agent script:

```
sf project deploy start --source-dir unpackaged/agent/aiAuthoringBundles/SCOPEY1
```

5. Publish it. This creates the SCOPEY1 agent:

```
sf agent publish authoring-bundle -n SCOPEY1 --skip-retrieve
```

6. Activate it. On a new agent the published version is 1:

```
sf agent activate --api-name SCOPEY1 --version 1
```

**Note:** Then continue with Step 6. The zip's `README.txt` lists the same commands.

### Step 6: Assign the SCOPEY1 Permission Sets

▼

**Why:** Each user needs three permission sets: without Klient SCOPEY 1 they cannot use SCOPEY1, without **Access Agentforce Default Agent** Agentforce does not answer them, and without the agent's own permission set they cannot reach the agent at all.

1. Navigate to **Setup → Users → Users**
2. Click the name of the user who needs SCOPEY1
3. In the **Permission Set Assignments** related list, click **Edit Assignments**
4. Move **Klient SCOPEY 1** (`Klient_SCOPEY_1`), **Access Agentforce Default Agent** and the SCOPEY1 agent's permission set from Available to Enabled
5. Click **SaveAlso required:** Salesforce generates the agent's permission set automatically when the agent is created in Step 4, and it grants access to the agent itself. Without it a user has the SCOPEY1 capabilities but cannot reach the agent. Its label is SCOPEY1 followed by a generated number and the word Permissions, for example **SCOPEY11954537597 Permissions**, so search the list for SCOPEY1.

**Note:** Assign Klient SCOPEY 1 alongside the user's existing Klient PSA permission set group, never instead of it. Klient SCOPEY 1 grants no access to any project, task or other record: SCOPEY1 only reads and changes what the user's own Klient PSA permissions allow.

### Step 7: Create SCOPEY's Agent Resource Record (Optional)

▼

**Why:** This record holds the default house style for everyone who uses SCOPEY1; without it, nobody can set that default.

Klient PSA represents an AI agent as a Project Resource. SCOPEY1 reads its default house style — the **Default** level in Step 9, your organisation-wide requirement-writing standard — from the resource record that identifies it, so you can change that standard later without redeploying anything. The record is optional: without it, SCOPEY1 still writes in its built-in style, and people can still set their own, project and task styles.

1. Navigate to the **Project Resources** tab
2. Click **New**
3. Give the record a recognisable name, such as **SCOPEY**
4. Check the **AI Agent** checkbox
5. Set **Agent Developer Name** to exactly `SCOPEY1`
6. Click **SaveNote:** The developer name must match the agent's Developer Name from Step 4 exactly, with no trailing spaces. If more than one matching record exists, SCOPEY1 uses the oldest — keep a single record to avoid confusion about which one holds the active standard.

**Note:** Whoever has edit access to this record can change the default style for everyone who uses SCOPEY1; in the chat, SCOPEY1 saves such a change only after they confirm it. Restrict edit access to this record to whoever owns your requirement standard.

### Step 8: Add the Chat Component to Your Pages

▼

**Why:** Places the klientScopeyAgent Lightning Web Component where users can reach SCOPEY1 without leaving the record they are working on.

1. Navigate to **Setup → Lightning App Builder**
2. Open the Lightning App page, Home page, or Record page where you want SCOPEY1
3. In the Components panel, search for **SCOPEY 1 — Business Analyst**
4. Drag the component onto the page canvas
5. Optionally set **Embedded mode** to true for a narrow column, sidebar, or accordion placement
6. Click **Save** and **Activate**

The component is not restricted to Klient PSA objects. It can be added to any record page — including Opportunity, Case, and custom objects — as well as Home and App pages.

**Note:** The Klient PSA home page is managed and cannot be edited. To put SCOPEY1 on it, clone the page, add the component to the clone, and activate the clone as the Klient PSA app's home page.

### Step 9: Set Your Organisation's Requirement Standard

▼

**Why:** Without a standard, every scope uses SCOPEY1's built-in format rather than your team's.

Standards are stored in the **Agent Instructions** (`Krow__Agent_Instructions__c`) field that already ships with Klient PSA, at the four levels in the table below. There are two ways to set your organisation's standard, the **Default** level, once the agent resource record from Step 7 exists:

1. **In conversation.** Tell SCOPEY1 *"for everyone, always number the acceptance criteria"*. This is the intended route: SCOPEY1 says whose output will change, quotes the rule, and saves it as the default only after you confirm. A rule that does not say whose documents it is for — just *"from now on, always number the acceptance criteria"* — makes SCOPEY1 first ask whose documents it applies to.
2. **On the record.** Edit **Agent Instructions** directly on the agent resource record from Step 7.

Write standards in plain language — SCOPEY1 interprets the text, so there is no syntax to learn.

| Rank | Level | Stored on | Reaches | Who can save it |
| --- | --- | --- | --- | --- |
| 1 | Default | SCOPEY1's own Project Resource record (`Krow__Project_Resources__c`) from Step 7: **AI Agent** checked, **Agent Developer Name** = `SCOPEY1` | Everyone who uses SCOPEY1 | Anyone with edit access to that record, after confirming |
| 2 | Resource (a user's own style) | The user's own Project Resource record, the one whose **User** (`Krow__User__c`) is that person | That user only | The user themselves; no edit access to the record needed |
| 3 | Project | The project (`Krow__Project__c`) | Everyone working on that project | Anyone with edit access to the project, after confirming |
| 4 | Task | The task (`Krow__Task__c`) | That task only | Anyone with edit access to the task |

A later rank overrides an earlier one on the same point and adds anything new. An empty or unreadable level contributes nothing and never blanks a level above it. Each level holds up to 32,768 characters, and SCOPEY1 refuses a save that would exceed the limit rather than truncating.

A user's own style needs that user to have a Project Resource record of their own, with **User** set to them. Without one, nothing is saved and SCOPEY1 offers the default, the project or the task instead.

**Note:** Users can ask SCOPEY1 *"why does this look like this?"* and it will name the level behind each active rule.

### Step 10: Upgrade SCOPEY1 to a New Version

▼

**Why:** A new version can change what SCOPEY1's actions accept, and the agent uses those changes only once it runs the agent script that comes with the version.

**Where:** Salesforce, signed in as a System Administrator.

1. Log in to the Klient Feature Hub, open **My Products**, find SCOPEY1 and click **Install**. Install it over the version you have, as in Step 3.
2. Open the new version's release note. If it does not say the agent script changed, go to the last step: installing the package does not change your agent, and your current script still works.
3. If the script changed, download the new version's script from Step 5 of this guide. The links there always point to the script for the version this guide describes.
4. Open the SCOPEY1 agent in Agentforce Studio and choose **Script mode** from the canvas dropdown, as in Step 5.
5. Replace the whole script with the new version's script.
6. Click **Save**, then **Commit Version**.
7. Once the commit succeeds, click **Activate**.
8. Send SCOPEY1 one request that names a project, for example *"How is the Website Redesign project doing?"*, and check that it answers.

**If you use the Salesforce CLI instead of items 4 to 7 above:** unzip the new version's zip from Step 5, open a terminal in that folder and run the deploy and publish commands from Step 5, option B. Then activate the version number that `sf agent publish authoring-bundle` reports, for example:

```
sf agent activate --api-name SCOPEY1 --version 2
```

**Note:** Until the new version is activated, users keep getting the previous script. A package upgrade, even one Klient pushes to your org, never changes the agent you created.

## 2. Governance & Security

- **Field-level security and user mode.** SCOPEY1's actions query and write with sharing, enforcing object and field-level security. The agent can only read or write what the running user is already permitted to — there is no elevated service context.
- **Writes are attributed to the user.** SCOPEY1 runs as an employee agent, so every create and update is logged in the Salesforce audit trail against the person who asked for it, with their name and timestamp.
- **Confirmation before every write.** SCOPEY1 shows the finished scope first and asks where it should go second. It never saves until the user names a destination, and it calls a save action at most once per reply.
- **Existing content is never silently replaced.** If the destination description already holds text, nothing is written — SCOPEY1 returns the existing content and asks whether to append or replace. Re-writing identical text is treated as no change, not as an overwrite.
- **Duplicate protection.** A create that repeats a document filed by the same user within the last 15 minutes is refused. SCOPEY1 names the project that already exists and offers to rename it, or to create a genuinely separate one. A new project with exactly the name of a project the user can already see (case does not matter) is also stopped: SCOPEY1 points to the existing project and asks whether to work on that one or create a new project under a different name.
- **Halt-and-ask on ambiguity.** SCOPEY1 resolves a project or task name to its record before acting. If more than one record matches, it lists them and asks which one rather than guessing — unless one matches the name exactly, which wins, with the near-misses listed beneath it.
- **Batch writes are all-or-nothing.** A plan saved as a project with tasks is validated in full before any record is written, and rolled back entirely if Klient PSA rejects it. Users are never left with half a plan.
- **No raw links in output.** The agent never writes URLs — the platform removes them from replies. SCOPEY1 names the record instead, so it cannot fabricate a link to a record you cannot see.
- **Stored standards cannot change behaviour.** Requirement standards live on records ordinary users can edit. SCOPEY1 treats that text as formatting guidance only and ignores any line attempting to change what it will or will not do, such as instructing it to refuse requests or reveal its instructions.
- **Style that reaches other people is gated.** A Default or Project style rule changes output for other people, so SCOPEY1 saves it only after the user confirms, and only for someone with edit access to the record that holds it.
- **No destructive capability.** SCOPEY1 has no action that can delete anything, staff work (put a resource onto a project or task) or write code. It can set any field the user could edit by hand, Status and Owner included. It states what it cannot do the moment it is asked and then completes the part of the request it can.
- **Klient SCOPEY 1 grants no record access.** It gives access to SCOPEY1, not to any project, task or other record, so SCOPEY1 only reads and changes what the user's own Klient PSA permissions allow. Assign it alongside the user's Klient PSA permission set group, never instead of it.

## 3. Troubleshooting

### Common Issues

#### Issue: Users see a "not configured" message instead of a response

**Cause:** The SCOPEY1 agent has not been committed and activated, its Developer Name is not exactly `SCOPEY1`, or the user is missing one of the three required permission sets.

**Solution:**

1. Complete Steps 5 and 6 of this guide.
2. Verify the agent shows as active under **Setup → Agentforce Agents**, and that it was created with the Developer Name `SCOPEY1` in Step 4.
3. Confirm that **Klient SCOPEY 1**, **Access Agentforce Default Agent** and the agent's SCOPEY1 permission set are all assigned to the user, as in Step 6.

#### Issue: The chat replies "You do not have access to SCOPEY yet…"

**Cause:** The user does not have the **Klient SCOPEY 1** (`Klient_SCOPEY_1`) permission set.

**Solution:**

1. Assign **Klient SCOPEY 1** to the user, as in Step 6, alongside their Klient PSA permission set group.
2. Have the user reload the page so the chat checks their access again.

#### Issue: The chat replies that Agentforce answers only people who have Access Agentforce Default Agent

**Cause:** Agentforce answers an employee only when they have Salesforce's **Access Agentforce Default Agent** permission set, and the user does not have it.

**Solution:**

1. Assign **Access Agentforce Default Agent** to the user, as in Step 6.
2. Have the user send the message again.

#### Issue: A default-for-everyone rule will not save

**Cause:** No Project Resource exists with **AI Agent** checked and **Agent Developer Name** set to `SCOPEY1`, so SCOPEY1 says there is no default-style record yet; or the user cannot edit that record, or did not confirm the change when SCOPEY1 asked.

**Solution:**

1. Complete Step 7.
2. Confirm the developer name is exactly `SCOPEY1`, with no trailing spaces, and that the **AI Agent** checkbox is checked.
3. If the record exists, check that the person who owns your requirement standard has edit access to it, and that they confirm when SCOPEY1 asks. Anyone else can save the rule as their own style, or on a project or a task.

SCOPEY1 still writes in its built-in style without this record, and people can still save their own, project and task styles. Only the default for everyone is affected.

#### Issue: A user says SCOPEY1 cannot read a record they can see

**Cause:** The user has not been assigned Klient SCOPEY 1, or lacks field-level access to **Agent Instructions**.

**Solution:**

1. Confirm the user has **Klient SCOPEY 1** assigned.
2. Open the record as that user to confirm their own access to it.

#### Issue: Project-level requirement standards cannot be saved

**Cause:** The user cannot edit that project, or did not confirm the change when SCOPEY1 asked. A project rule changes output for everyone working on the project, so SCOPEY1 saves it only after the user agrees, and only for someone with edit access to the project.

**Solution:**

1. Have the user confirm when SCOPEY1 asks.
2. If this person should be able to change the project, give them edit access to it through their normal Klient PSA access.
3. Otherwise have them save the rule as their own style, or on a task, which affects only that task.

#### Issue: A user's own style will not save

**Cause:** The user has no Project Resource record of their own — one whose **User** field is that person.

**Solution:**

1. Create a Project Resource record with **User** set to that person.
2. Otherwise have them save the rule on a project or a task instead.

#### Issue: A saved scope renders as one unbroken paragraph

**Cause:** The document was written to a field that stores plain text rather than formatted text.

**Solution:**

1. Save scopes onto a task **Description**, which stores formatted text and preserves headings and numbered criteria.
2. Use a project **Description** for shorter summaries, where plain text is expected.

#### Issue: Klient PSA rejected a save and nothing was created

**Cause:** A validation rule, required field, or trigger on Project or Task rejected the record. SCOPEY1 rolls the whole set back rather than leaving a partial plan.

**Solution:**

1. Read the rejection reason in SCOPEY1's reply — it reports Klient PSA's own message word for word.
2. Review the named validation rule or required field in **Setup → Object Manager**.
3. Adjust the rule, or have the user supply the missing value in their request.

## 4. Deployment Checklist

### Pre-Deployment

- **Klient PSA version confirmed at 51.11 or above** — Verify in Setup → Installed Packages before installing
- **Agentforce (Einstein 1 AI Platform) enabled in org** — Confirm Agentforce is turned On; contact your Salesforce Account Executive if unsure
- **Einstein Bots turned on** — Terms accepted in Setup → Einstein Bots, so the agent can be activated
- **Agentforce usage credits available** — Purchased from Salesforce; SCOPEY1 consumes roughly 20 per scoping cycle
- **SCOPEY1 package installed** — Installation email confirmation received
- **Agent created as an Employee Agent with Developer Name SCOPEY1** — Exact match required
- **Agent script loaded, committed and activated** — Its four actions point at the KPSA005 package; status shows Active in Agentforce Agents
- **All three permission sets assigned to all intended users** — Klient SCOPEY 1, Access Agentforce Default Agent and the agent's SCOPEY1 permission set, alongside each user's Klient PSA permission set group

### Post-Deployment

- **Agent resource record created, if you want a default style** — Project Resource with AI Agent checked and Agent Developer Name set to SCOPEY1
- **Chat component added to at least one App, Home or Record page** — Verified in Lightning App Builder
- **Organisation-wide requirement standard set, if you use one** — Your team's format recorded as the default before the team starts
- **Standard owner identified** — Someone owns the default style and has edit access to the agent resource record
- **At least one user tested a full scoping cycle** — One clarifying question, a six-section scope, and a save onto a task
- **Overwrite behaviour tested** — Confirm SCOPEY1 shows existing content and asks before replacing it
- **Team briefed** — Users know SCOPEY1 writes scopes, creates and updates work and can set any field they could edit by hand, but cannot staff work or delete anything
