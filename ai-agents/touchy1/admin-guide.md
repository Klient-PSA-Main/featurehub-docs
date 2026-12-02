---
title: "TOUCHY1 - Admin Guide"
type: "Admin Guide"
feature: "TOUCHY1"
category: "AI Agents"
published: "2026-11-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZxNKAW"
keywords: "TOUCHY1 setup, TOUCHY1 admin guide, KPSA002 package, Employee Agent template, Agentforce agent script, TOUCHY permission sets, Agentforce activation, customer success AI agent, Klient PSA 51.6, agent instructions"
---

# TOUCHY1 - Admin Guide

> Admin setup guide for the TOUCHY1 Customer Success copilot: verify Klient PSA 51.11+ and Agentforce, install the KPSA002 package, create the TOUCHY1 agent yourself from Klient's Agent Script (replacing any older Klient-b

*Admin Guide · [TOUCHY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZxNKAW)*

---

Admin Guide

# TOUCHY1

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Writing Agent Instructions](#instructions)
- [3. Governance & Security](#governance)
- [4. Upgrade Notes by Version](#upgrades)
- [5. Troubleshooting](#troubleshooting)
- [6. Deployment Checklist](#checklist)

---

## 1. Setup Steps

Step 1: Verify Klient PSA Version ▼

**Why:** TOUCHY1 requires Klient PSA v51.11 (Summer 2026) or above. Installing on an older version will result in missing objects and fields that TOUCHY1 depends on, causing runtime errors.

1. Navigate to **Setup > Installed Packages**
2. Locate **Klient PSA** in the list
3. Confirm the version number is **51.11 or higher**
4. If your version is below 51.11, upgrade Klient PSA before proceeding

Step 2: Ensure Agentforce Is Enabled ▼

**Why:** TOUCHY1 is an Agentforce Employee Agent. Agentforce must be turned on *before* the package is installed, or the agent components will fail to deploy or activate.

1. Navigate to **Setup > Einstein > Einstein Generative AI > Agentforce Agents** (labels vary slightly by Salesforce release — you may also see it as **Setup > Agentforce Studio**)
2. Confirm that **Agentforce (Einstein 1 AI Platform)** is turned **On**. If you can view the Agentforce Agents / Agent Builder page, Agentforce is enabled.
3. If Agentforce is not available in your org, contact your **Salesforce Account Executive** to have it provisioned before proceeding — TOUCHY1 cannot function without it.

Step 3: Install the TOUCHY1 Package ▼

**Why:** Deploys the Apex action and controller classes, the four Lightning web components (touchy1AgentChat, generateMeetingPrep, meetingPrepPreviewModal, emailComposer), and the TOUCHY permission set to your org. The Agent Instructions fields the agent reads are part of Klient PSA itself, not this package.

1. Log in to the **Klient Feature Hub**, open **My Products**, find **TOUCHY1** and click **Install**.
2. Log in to the Salesforce org where you want to install TOUCHY1. You are taken straight to the package install page. Installing into a sandbox? Before you log in, replace `login.salesforce.com` with `test.salesforce.com` in your browser's address bar.
3. Select **Install for Admins Only** (you will assign access to other users via permission sets in Step 5)
4. Click **Install** and wait for the email confirmation

**Note:** The current package version is **ver 0.12.0.2**, namespace `KPSA002`.

Step 4: Create the TOUCHY1 Agent from Klient's Agent Script ▼

**Why:** The TOUCHY1 agent itself is not part of the package — Salesforce cannot package an Agent Script agent, so you build it inside your org from the Agent Script Klient supplies. TOUCHY1 is built in Salesforce's Agentforce Builder as an Agent Script agent (type: Agentforce Employee Agent): a router hands each message to one of eight subagents, the same eight capabilities as before, which call the TOUCHY1 Apex actions. Your admin creates it once — no support case is needed — and after that updates it from each new script Klient ships, as described below.

**Before you start:** the TOUCHY1 Agent Script needs TOUCHY1 **ver 0.12.0.2** or later; on an older package, a question about a task or project field can clear that field. Check **Setup > Installed Packages**; if TOUCHY1 shows an earlier version, upgrade it first with Step 3. On an older version the script does not save.

1. Download [TOUCHY1-0.12.0.2-agent-script.txt](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068JR00000zGaNl&d=%2Fa%2FJR000005nIde%2FLiozc2wbwrur4lde_PEaxcBKVm1CofLtyR2EvPNmf0c&asPdf=false) (the TOUCHY1 Agent Script for ver 0.12.0.2), open it and copy all of its text.
2. In **Setup**, open **Agentforce Agents** and create a new agent named `TOUCHY1`, with the API name `TOUCHY1`.
3. Open the agent in **Agentforce Builder**, replace its script with the text you copied, and save it.
4. **Publish** (commit) a version, then **Activate** it.
5. Send the agent one test message before users rely on it. A newly published version can, rarely, fail to load ("Unable to load agent config"); publishing again and activating the new version fixes it.

**Note:** Admins who use the Salesforce CLI can skip the builder (items 2 to 4 above). Download [TOUCHY1-0.12.0.2-unpackaged.zip](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068JR00000zGaPN&d=%2Fa%2FJR000005nL3d%2FWuk4u1LOwCMsB9M3AeMNfQJb0w3Xbsze5CJ_HpJ1SC0&asPdf=false), unzip it, open a terminal in the unzipped folder, and run these three commands in order. They run against your CLI's default org.

```
sf project deploy start --source-dir unpackaged/main/default/aiAuthoringBundles/TOUCHY1
```

```
sf agent publish authoring-bundle -n TOUCHY1 --skip-retrieve
```

```
sf agent activate --api-name TOUCHY1 --version <n>
```

In the last command, `<n>` is the version number the publish command reports. Then send the agent one test message, as above.

**Note:** The name matters. The agent's API name must be `TOUCHY1`, because the Klient PSA chat component finds the agent by that name — the same value you bind to the AI agent Project Resource in Step 7. If the agent has any other API name, the chat cannot reach it.

**Note:** You can do Steps 5 to 9 before or after you create the agent. Permission sets, the chat panel, the agent resource, calendars and Agent Instructions are all yours to configure, and none of them need the agent to exist yet.

#### Already running the TOUCHY1 agent Klient built for you?

Orgs set up before ver 0.10.0.2 have a TOUCHY1 agent that Klient built in the previous agent builder. A second agent cannot use the API name `TOUCHY1` while that one exists, so replace it once:

1. Upgrade TOUCHY1 to **ver 0.12.0.2** or later (Step 3).
2. Download the TOUCHY1 Agent Script (step 1 above) so it is ready to copy.
3. In **Setup > Agentforce Agents**, open the existing **TOUCHY1** agent and **Deactivate** it.
4. **Delete** the old TOUCHY1 agent.
5. Create TOUCHY1 again from the Agent Script, publish, activate and test it, exactly as in steps 2–5 above.

Nothing you configured is lost. Agent Instructions live on your Klient Tasks, Projects and the Touchy Project Resource, not inside the agent, and the chat component, both permission sets and the Touchy Project Resource keep working because the new agent has the same name. CSMs cannot use TOUCHY1 between deleting the old agent and activating the new one, so plan the switch for a quiet moment.

#### 🚨 After every package upgrade, update the agent 🚨

Installing a new TOUCHY1 package version updates the Apex actions and the chat panel, but not the agent your users talk to: TOUCHY1 keeps running the script you last published. Read the release note for the version you installed. **If it says the TOUCHY1 Agent Script changed:**

1. Download the script for the new version from Step 4 of this guide (the link there is always the current version).
2. Open **TOUCHY1** in Agentforce Builder, replace its whole script with the new one, and save it. With the CLI, download the zip from Step 4 instead and run its three commands again.
3. **Publish** a new version, then **Activate** it.
4. Send it one test message before telling users the new behaviour is available.

Until that is done, the new release's behaviour does not reach your users, even though Setup > Installed Packages shows the new version. **If the release note does not say the script changed**, TOUCHY1 needs nothing. You no longer remove and re-add topics, and no support case is needed.

Step 5: Assign Both Permission Sets ▼

**Why:** TOUCHY1 needs **two** permission sets. With only the Agentforce permission set, the user can open TOUCHY1 but its actions fail. With only TOUCHY, the user has the capabilities but cannot reach the agent.

1. Navigate to **Setup > Users > Users**
2. Click the name of the CSM who needs TOUCHY1
3. In the **Permission Set Assignments** related list, click **Edit Assignments**
4. Move **TOUCHY** (API name `KPSA002__TOUCHY`) and **Access Agentforce Default Agent** from **Available Permission Sets** to **Enabled Permission Sets**
5. Click **SaveNote:** You do not create the second permission set. **Access Agentforce Default Agent** is a standard Salesforce permission set that exists once Agentforce is enabled in the org (Step 2) — find it in the Available list by that label.

**Note:** TOUCHY grants no object-level CRUD and no tab or app visibility — it is purely additive. Assign it alongside the user's existing Klient PSA permission sets, never as a replacement. The agent runs in user mode and can only touch what the running user already can.

**What TOUCHY grants:** Read and Edit field-level security on the AI Agent fields of the Project Resource, plus access to the TOUCHY Apex classes.

- `Krow__Project_Resources__c.Krow__AI_Agent__c`
- `Krow__Project_Resources__c.Krow__Agent_Developer_Name__c`
- `Krow__Project_Resources__c.Krow__Agent_Instructions__c`

The Agent Instructions fields on the Task (`Krow__Task__c.Krow__Agent_Instructions__c`) and the Project (`Krow__Project__c.Krow__Agent_Instructions__c`) are Klient PSA fields. Verify users have field-level access to them — if their Klient PSA permission sets do not already include these fields, grant Read and Edit via field-level security. Users who manage the agent resource also need access to **Agent Instructions**, **AI Agent**, and **Agent Developer Name** on the Project Resource, which the TOUCHY permission set grants.

![Salesforce Setup Permission Set Assignments for a CSM showing TOUCHY enabled alongside Access Agentforce Default Agent](https://klient.com/wp-content/uploads/2026/08/touchy1-permission-sets-touchy-access-agentforce-default-agent.png)

Step 6: Add TOUCHY1 to the Klient Task Page ▼

**Why:** Places the touchy1AgentChat Lightning Web Component where CSMs use it. On the Klient Task it works within that task's scope.

1. Navigate to **Setup > Lightning App Builder**
2. Open the Lightning record page for **Krow__Task__c**
3. In the **Components** panel, search for **TOUCHY1**
4. Drag the component onto the page canvas
5. Click **Save** and **ActivateNote:** The chat panel ships with its own **Meeting Prep** and **Send Reminder Email** quick-action pills built in. Those appear automatically.

**Standalone mode:** for calls that cover several projects at once, CSMs open the TOUCHY1 agent's own Project Resource record (the one registered in step 7) and chat there instead. With no task or project to read, TOUCHY1 asks which project or account to use instead of assuming one, and transcripts uploaded to that record can cover several projects — each action item is synced to the project it belongs to. Instructions written on that resource record are the defaults for standalone work.

![TOUCHY1 chat panel on a Klient Task showing Meeting Prep and Send Reminder Email quick actions with an attached meeting transcript listed under Meeting Transcripts](https://klient.com/wp-content/uploads/2026/07/touchy1-chat-panel-with-transcript-1.png)

Step 7: Register the AI Agent Resource ▼

**Why:** Represents TOUCHY1 in Klient PSA as a Project Resource bound to the agent you activated. This record also holds the agent's global default instructions (used when neither the Task nor the Project has rules), so it must exist before you configure instructions. Create exactly ONE such resource — named Touchy — for the whole org; a second active TOUCHY1 resource makes it ambiguous which defaults apply.

1. Open or create a **Krow__Project_Resources__c** record for TOUCHY1
2. Check **`Krow__AI_Agent__c`** to mark it as an AI agent rather than a person
3. Set **`Krow__Agent_Developer_Name__c`** to `TOUCHY1`

**Note:** The Developer Name must be exactly `TOUCHY1`, matching the agent you created in Step 4, or instructions and agent binding will not resolve.

Step 8: Connect Calendars for Reminder Emails ▼

**Why:** The Meeting Reminder Email capability reads the user's connected calendar through Klient PSA's managed calendar integration. Without a connected calendar it returns an error and produces no draft.

1. Each CSM connects their **Google** or **Microsoft** calendar in Klient PSA
2. Make calendar connection part of CSM onboarding for TOUCHY1

**Note:** This applies only to Meeting Reminder Email. TOUCHY1's other capabilities work without a connected calendar, so do not block users from the agent while a calendar is pending.

Step 9: Configure Agent Instructions ▼

**Why:** Instructions shape how TOUCHY1 writes — tone, the CSM's sign-off name and signature, and account- or project-specific guidance. They are injected into the agent's prompt. One field exists in three places, and TOUCHY1 uses the first place that has rules.

The field is Agent Instructions (`Krow__Agent_Instructions__c`), a Klient PSA Long Text Area present on `Krow__Task__c` (Details tab), `Krow__Project__c` (Configuration tab), and `Krow__Project_Resources__c` (AI Agent section of the TOUCHY1 resource). If the field is not visible on a record page, add it to that object's page layout. Field-level security on all three is granted by the TOUCHY permission set — see Step 5.

**What to do**

1. Confirm the field is on the page layout of each of the three objects your team will use.
2. Write your organisation's baseline rules as plain text on the TOUCHY1 agent resource — tone, sign-off, and any standing defaults. These apply everywhere until a Project or Task overrides them.
3. Leave the Task and Project fields empty until a specific engagement or meeting needs different rules. Remember that rules are never combined: the first level with rules wins outright.

**Examples**

A baseline to type on the TOUCHY1 agent resource, as plain text with no wrapper:

```
Write in a warm, concise, professional tone.
Keep customer-facing emails to a few short paragraphs.
Sign all customer emails as "Jordan Lee, Customer Success Manager, Klient".
```

The same kind of rule on a Project, where the field is shared with other agents and so needs the wrapper:

```
TOUCHY1: {
This account prefers updates focused on milestone progress rather than hours.
Always reference the current phase by name.
}
```

A Task's rules replace the Project's outright rather than adding to them, so repeat on the Task anything you still want.

For the full reference — formatting, precedence, the tested rule catalogue, the limits, and copy-and-paste blocks — see [**2. Writing Agent Instructions**](#instructions).

## 2. Writing Agent Instructions

TOUCHY1 can be steered without code. You type plain-English rules into the **Agent Instructions** field on a Task, a Project, or the TOUCHY1 agent resource, and TOUCHY1 follows them when it writes meeting prep, generates action items, creates or updates tasks and projects, and assigns resources.

This section covers where to put those rules, how to format them, which ones work, and which ones do not.

### Where to Write Instructions

There is one field, **Agent Instructions** (`Krow__Agent_Instructions__c`), available in three places — on the Task, on the Project, and on the Project Resource. It is part of Klient PSA itself (the `Krow__` namespace) — the TOUCHY1 package adds no fields of its own. Use the place that matches how widely the rule should apply. If you do not see the field on a record page, ask your Salesforce administrator to add it to that object's page layout and grant you field-level access to it (and, for the agent resource, to the **AI Agent** and **Agent Developer Name** fields).

#### On a Task

For a single meeting or a one-off. Highest priority. The field is on the task's **Details** tab.

![Klient Task Details tab showing the Agent Instructions field with a TOUCHY1 rules block](https://klient.com/wp-content/uploads/2026/08/touchy1-agent-instructions-task-details-field.png)

#### On a Project

For a whole engagement. Applies to every task in the project. The field is on the project's **Configuration** tab.

![Klient Project Configuration tab showing the Agent Instructions field with a TOUCHY1 rules block](https://klient.com/wp-content/uploads/2026/08/touchy1-agent-instructions-project-configuration-field.png)

#### On the TOUCHY1 Agent Resource

Your global defaults. Applies everywhere unless a Task or Project has rules. The field is in the **AI Agent** section of the TOUCHY1 Project Resource record.

**One agent resource only:** create exactly one Project Resource for the agent — named **Touchy**, with **AI Agent** checked and **Agent Developer Name** set to `TOUCHY1`. TOUCHY1 reads its global defaults from that single resource; if more than one active TOUCHY1 resource exists, it is ambiguous which one's instructions apply.

![AI Agent section of the TOUCHY1 Project Resource showing AI Agent checked, Agent Developer Name TOUCHY1, and plain-text Agent Instructions](https://klient.com/wp-content/uploads/2026/08/touchy1-agent-resource-ai-agent-section.png)

**Standalone mode uses this record.** When you work from the TOUCHY1 agent's own resource record — no task, no project — the instructions on that record are the ones in force, written as plain text with no wrapper. There is no Task or Project above it to take precedence, so these rules are the defaults for every unscoped conversation.

### How to Write It

Task and Project records are shared with other agents, so wrap your rules in a TOUCHY1 block:

```
TOUCHY1: {
Assign every task you create to "Resource 2".
Keep Recommended Next Steps to a maximum of 3 bullets.
}
```

The TOUCHY1 agent resource belongs only to TOUCHY1, so no wrapper is needed. Just write the rules:

```
Write dates as DD-MMM-YYYY.
Order Recommended Next Steps by urgency.
```

Keep each rule on its own line, short, and phrased as an instruction.

### Which Rule Wins

TOUCHY1 checks the **Task** first, then the **Project**, then the **agent resource**, and uses the FIRST place that has rules. Rules are never combined.

This matters: if you put a rule on the Task, the Project and resource rules are ignored completely. Repeat anything you still want.

- An empty `TOUCHY1: { }` block counts as no rules, so TOUCHY1 moves on to the next level.
- Another agent's block, such as `PLANNY1: { }`, is ignored by TOUCHY1.

### Rules That Work

#### Set a default assignee

```
Assign every task you create to "Resource 2" unless I name someone else.
```

Tested and confirmed: every task TOUCHY1 created was assigned to Resource 2, including tasks created from meeting action items.

#### Add a heading, tag, or line

```
Begin the insights section with "QBR FOCUS" on its own line.
```

#### Limit or order a list

```
Keep Recommended Next Steps to 3 bullets, ordered by urgency.
```

#### Set tone, language, and formats

```
Write in British English.
Write dates as DD-MMM-YYYY.
```

#### Ask for an extra callout

```
Always call out budget risk when hours exceed the estimate.
Mention the renewal date whenever it falls within 90 days.
```

#### Set defaults for new projects

```
Create every new project as billable, set its status to Planned, and start the project name with the account name.
```

#### Steer resource assignment

```
Always add Roxane Green when you assign resources to a project, and use the role QA unless I name another.
```

#### Guard bulk updates

```
Only ever bulk-update overdue tasks, and ask me to confirm before any bulk change.
```

#### Set defaults for new tasks

```
Create new tasks as Not Started with Medium priority unless I say otherwise.
```

#### Use your own task status field

```
TOUCHY1: {
task status field: Delivery_Status__c
closed task statuses: Shipped, Abandoned
not started statuses: Backlog
}
```

If your org tracks task status in a custom field instead of the standard **Status**, name it once and TOUCHY1 targets it when you change a single task's status. Give it the API name or the label as it appears on your page layout — either resolves, and field-level security is enforced either way. The directive form shown here is shared with the other Klient agents, so the same line works across them; plain prose (`use Delivery Status for status`) also works.

If the field cannot be found, or you do not have access to it, TOUCHY1 asks you rather than quietly writing to the standard field. Writing a status into the wrong field is worse than one question. See section 5 for what this override does *not* cover.

#### Change the meeting-minutes sections

```
TOUCHY1: {
For meeting minutes use these sections in this order:
Summary, Decisions, Risks & Issues, Next Steps.
Skip the Details section.
}
```

Meeting Minutes default to **Summary**, **Decisions**, **Next Steps**, and **Details** — a shape that fits a CSM check-in, a requirements workshop, or a multi-project PM call equally well. Name a different set, in the order you want it, to override that default.

To bring back the older Customer Success shape as your standing default:

```
TOUCHY1: {
For meeting minutes, include Account Snapshot (What's Working Well /
What's Not Working Well), Risks & Issues, Call Attendance & Roles,
CRM Next Step, and Next Steps.
}
```

Account Snapshot, Risks & Issues, Call Attendance & Roles, and CRM Next Step remain available at any time without an instruction — just ask for the section by name in chat.

#### Turn support case data back on

```
Include the support case history in every meeting prep brief.
```

Case counts are off by default: the Account Overview and the Meeting Prep Brief carry no case numbers unless they are asked for. Put the rule above on the agent resource to have them in every brief, or simply ask for the case history in chat when you want it for one meeting.

#### Shape the follow-up email

```
Greet by first name, keep the email under 120 words, and sign off as The Klient Team.
```

### Rules That Will Not Work

#### Hiding or excluding information

```
Do not include the Signature milestone.   <-- this will be ignored
```

Meeting prep is built in two parts. The factual sections (Account Overview, Project Status, Recent Activity) are generated directly from Salesforce data and are always shown in full. Instructions cannot remove a milestone, a task, or a contact from them.

Support case data is the exception, and it is an opt-in rather than a suppression: case counts are not printed at all unless you ask for them, either in chat or through the rule in section 4.

If information genuinely must be hidden, that requires a change to the package, not an instruction.

#### Applying your custom status field everywhere

Naming a `task status field` covers single-task status updates. It does not extend to:

- **bulk status changes** ("mark every overdue task as done"), which write the packaged `Krow__Status__c`;
- the status TOUCHY1 **displays** when it lists a project's tasks;
- **open, overdue, and closed** calculations, which read the packaged field.

TOUCHY1 tells you when a request falls into one of those cases rather than claiming it wrote your custom field. Honouring a custom status field everywhere needs a configuration change in the package, not an instruction.

#### Inventing information

TOUCHY1 will not make up figures or contradict the data on the records, whatever the instruction says.

#### Reminder emails

The meeting reminder email drafted from a calendar link is the one flow that does not apply Agent Instructions. Everywhere else — meeting prep, action items, task creation and updates (including bulk updates), project creation and updates, and resource assignment — your rules apply.

### Tips

- Say what you DO want, not what you do not want. "Always add..." works; "Never show..." does not.
- Put the rule at the narrowest level that should own it.
- Remember rules are not combined across levels.
- Edits take effect immediately. TOUCHY1 re-reads the field on every message, so an updated rule applies from your next message with no page refresh.
- Instructions steer TOUCHY1; they do not stop it from asking. Where a project, an account, or a status field genuinely cannot be resolved, it asks — no instruction turns that into a guess.
- Do not leave test text in the field. If TOUCHY1 posts to Chatter while a stray note is active, that text is saved into the post and will reappear in future meeting prep.

### Copy-and-Paste Examples

#### On a Task, before a QBR

```
TOUCHY1: {
This is a QBR. Begin the insights section with "QBR FOCUS".
Keep Recommended Next Steps to 3 bullets, ordered by urgency.
Assign any task you create to "Resource 2".
}
```

#### On a Project, for the whole engagement

```
TOUCHY1: {
Always call out budget risk when hours exceed the estimate.
Mention the go-live date in the risk summary.
Assign resources to this project with the role QA.
}
```

#### On the TOUCHY1 agent resource, as global defaults

```
Write in British English and format dates as DD-MMM-YYYY.
Order Recommended Next Steps by urgency.
Keep the insights section to at most 5 bullets.
```

#### On the TOUCHY1 agent resource, for standalone multi-project work

```
task status field: Delivery_Status__c
For meeting minutes use Summary, Decisions, Next Steps, Details.
Group the Details bullets by project when a call covers more than one.
Include the support case history in meeting prep briefs.
```

## 3. Governance & Security

- **Field-level security and user mode.** All actions enforce FLS and run in user mode. There is no elevated service context.
- **Confirmation before every write.** Create task, update project/task, update task assignment, update task field, post to Chatter, and send email all require explicit user confirmation in the chat.
- **Halt-and-ask on ambiguity.** Smart-update actions stop and ask when a record, field, or picklist value is ambiguous rather than guessing.
- **No escalation, internal-only.** The agent never escalates to a human and is for internal use only.

## 4. Upgrade Notes by Version

Each entry lists what an existing org has to do *after* installing that version. Upgrading across several versions means applying every entry between your current version and the target.

### Re-Activating the Agent After an Upgrade

TOUCHY1's subagents and actions come from its Agent Script, so a new action or rule reaches it only through the new script Klient ships with that version. Installing the package is not enough: follow the upgrade callout in Step 4 before telling users a new capability is available.

### Version 0.12.0 — Questions Without Changes, the Task You Name and Date Warnings

#### Required after upgrade

- **Paste the 0.12.0.2 Agent Script.** Upgrade the package to ver 0.12.0.2 first, then paste the TOUCHY1 Agent Script from Step 4 into TOUCHY1, publish, activate and send it one test message. The script needs ver 0.12.0.2: on an older package, a question about a task or project field can clear that field.
- **No change to Agent Instructions, permission sets or the chat panel.**

#### Behaviour administrators should know about

| Behaviour | Detail |
| --- | --- |
| Questions about a field | A question that names a task or project field without a new value is answered with the current value; nothing is written. Clearing a field takes an explicit request. |
| Named tasks | A task you name is found by its exact name, also on another project or with no page open. When two tasks share the name, TOUCHY1 lists them with their parent task and due date and writes nothing until the user picks. |
| Dates Klient moves | TOUCHY1 says when Klient will move a weekend date to a working day, when a later task due date will push out the project end date and project assignment end dates, and when the first subtask resets its parent task. |
| Create Project | An account the user names is used ahead of the account of the open task. |

### Version 0.11.0 — Named Project Tasks, Project Status and Pasted Transcripts

#### Required after upgrade

- **Nothing separately.** The 0.11.0 agent changes ship in the 0.12.0.2 Agent Script; follow the 0.12.0 entry.

#### Behaviour administrators should know about

| Behaviour | Detail |
| --- | --- |
| Tasks of a named project | Listing a named project's tasks works with no record page open; when the project is not found, TOUCHY1 says so instead of reporting no tasks. |
| Project status | "Status" of a project means Project Status. |
| Pasted transcripts | Transcript text pasted into the chat is used for action items; an attached file is read only when nothing is pasted. |

### Version 0.10.0 — TOUCHY1, Built from an Agent Script

#### Required after upgrade

- **Create TOUCHY1 from the Agent Script.** TOUCHY1 is now built in Agentforce Builder as an Agent Script agent, and the package does not install it. If your org has the TOUCHY1 agent Klient built for you, deactivate and delete it first, then create TOUCHY1 from the script — see **Already running the TOUCHY1 agent Klient built for you?** in Step 4. Otherwise create it as described in Step 4. The script needs TOUCHY1 ver 0.10.0.2 or later; the current script needs ver 0.12.0.2.
- **Keep the API name TOUCHY1.** The chat panel, both permission sets and the Touchy Project Resource keep working without changes because the new agent has the same name.
- **No change to Agent Instructions.** They live on your Klient Tasks, Projects and the Touchy Project Resource, not inside the agent.

#### Behaviour administrators should know about

| Behaviour | Detail |
| --- | --- |
| Chatter icon | ☎️ marks only meeting notes, such as minutes or a call summary. Text a user typed is posted exactly as written. Before 0.10.0, every Chatter post started with ☎️. |
| Where Chatter posts go | Posts go to the linked Account's feed by default, and to the task's own feed when the user says *on this task*. Before, *post this on this task* went to the Account's feed. |
| Attached transcripts | *Which transcripts are attached?* lists every transcript on the task. Before, TOUCHY1 named only one. |
| Named records | A task, account or project the user names is the one TOUCHY1 uses, even when another record is open. Before, a named record could be swapped for the open one. |
| A person's rate on a project | A bill or cost rate set for a person *on a project* changes their Project Assignment, and only for people already on the project. Klient PSA then moves that person's task assignments to the new rate and resets everyone else's task-level rates on the project; TOUCHY1 puts those back within a minute or two, and its reply names the people whose rates are kept. |
| Relative date changes | *Extend the end date by two weeks* or *move the start back 3 days* counts from the project's current date, not from today. The reply gives the old and the new date. |
| Completing or cancelling many tasks | Marking a set of tasks Completed or Canceled on the open project asks first: TOUCHY1 lists the tasks and warns that completing a phase or parent task also completes its subtasks. A project the user names, a single named task and other statuses are updated without asking. |

#### Where TOUCHY1 differs from the agent Klient built

| Behaviour | Detail |
| --- | --- |
| Who creates it | Your admin, from the Agent Script (Step 4). Klient built the earlier agent on a support case. |
| Upgrades | Paste the new version's script, then publish and activate (the upgrade callout in Step 4). The earlier agent needed all eight topics removed and added back. |
| Long replies | Come back whole. The earlier agent cut a reply off at about 4,000 characters. |

## 5. Troubleshooting

### Common Issues

#### Issue: The agent exists but never responds

**Cause:** The agent has been created but no version is active yet.

**Solution:**

1. Open **Agentforce Studio** and check whether **TOUCHY1** shows as **Active**.
2. If it does not, open **TOUCHY1** in **Agentforce Builder**, publish a version if none exists, and **Activate** it — see Step 4.

#### Issue: A new release's behaviour has not reached users

**Cause:** The package is upgraded, but TOUCHY1 still runs the Agent Script you last published. Installing the package does not change the agent.

**Solution:**

1. Replace the agent's script with the one Klient ships with the release, then publish, activate and send one test message — see the callout under Step 4. No support case is needed.
2. Until that is done, expect the previous release's behaviour even though Setup > Installed Packages shows the new version.

#### Issue: Creating the agent fails because the API name TOUCHY1 is already in use

**Cause:** The TOUCHY1 agent Klient built for your org before ver 0.10.0.2 still exists.

**Solution:**

1. Deactivate and delete the old TOUCHY1 agent, then create it again from the Agent Script — see **Already running the TOUCHY1 agent Klient built for you?** in Step 4.

#### Issue: Saving the TOUCHY1 Agent Script fails with a validation error on its actions

**Cause:** The org runs a TOUCHY1 version older than the script. The current script calls the actions as they are in 0.12.0.2, including ones that earlier versions do not have.

**Solution:**

1. Upgrade TOUCHY1 to the current version (Step 3), then paste the script into TOUCHY1 again and save.

#### Issue: The user cannot see or launch the agent

**Cause:** The **Access Agentforce Default Agent** permission set is missing.

**Solution:**

1. Assign it in addition to **TOUCHY** — both are required, see Step 5.

#### Issue: The agent responds but its actions fail

**Cause:** The **TOUCHY** permission set is missing, or the running user lacks field-level security on the field being written.

**Solution:**

1. Verify the TOUCHY permission set is assigned.
2. Grant the missing FLS through the user's base Klient PSA access — TOUCHY grants no object CRUD.

#### Issue: Instructions on a record are ignored

**Cause:** The AI agent Project Resource is not bound correctly, or a higher-priority source is being used instead — TOUCHY1 uses the FIRST place that has rules (Task, then Project, then the agent resource) and never combines levels.

**Solution:**

1. Confirm `Krow__Agent_Developer_Name__c` is exactly `TOUCHY1` and `Krow__AI_Agent__c` is checked — see Step 7.
2. Check whether an earlier source has rules — a TOUCHY1 block on the Task silences the Project and resource rules entirely; on Task and Project the rules must sit inside a `TOUCHY1: { ... }` block.

#### Issue: "No transcript found"

**Cause:** The capability needs a transcript on the Task.

**Solution:**

1. Attach a TEXT/TXT file to the Task so the agent can read it.

#### Issue: Reminder email has no attendees

**Cause:** The user's calendar is not connected, or the meeting uses an unsupported link.

**Solution:**

1. Have the CSM connect their Google or Microsoft calendar in Klient PSA — see Step 8.

#### Issue: Multiple matches, or the agent keeps asking

**Cause:** A name or value is ambiguous, so the agent halts rather than guessing.

**Solution:**

1. Be more specific in the request, or run the action from the relevant Task record so the agent has concrete context.

## 6. Deployment Checklist

### Pre-Deployment

- **Klient PSA version confirmed at v51.11 or above** — Verify in Setup > Installed Packages before installing
- **Agentforce (Einstein 1 AI Platform) enabled in org** — Confirm Agentforce is turned On before installing TOUCHY1; contact your Salesforce Account Executive if unsure
- **TOUCHY1 package ver 0.12.0.2 or later installed** — Installation email confirmation received
- **TOUCHY1 Agent Script downloaded from the link in Step 4** — Needed to create the agent in Step 4; no support case is needed
- **Users have base Klient PSA access** — TOUCHY is additive and grants no object CRUD or app visibility of its own

### Post-Deployment

- **TOUCHY1 agent created from the Agent Script and Active** — API name `TOUCHY1`, published, activated and answering a test message; any older Klient-built TOUCHY1 agent deleted first, see Step 4
- **Both permission sets assigned to all intended users** — TOUCHY and Access Agentforce Default Agent, verified in Setup > Users > [user] > Permission Set Assignments
- **TOUCHY1 chat component added to the Krow__Task__c record page** — Verified in Lightning App Builder
- **Standalone mode tested** — Open the Touchy agent resource record, ask for something spanning two projects, and confirm TOUCHY1 asks which project to use rather than assuming one
- **AI agent Project Resource registered** — exactly one, named Touchy, with `Krow__AI_Agent__c` checked and `Krow__Agent_Developer_Name__c` set to TOUCHY1
- **Baseline agent instructions configured** — Tone and sign-off set on the Touchy agent resource
- **Calendars connected for reminder email users** — Google or Microsoft calendar linked in Klient PSA
- **Tested as a CSM, not as a System Administrator** — Admin access masks missing permission sets; confirm the agent responds and prompts for confirmation before writes
- **After each later package upgrade, agent updated when the script changed** — If the release note says the TOUCHY1 Agent Script changed, paste the new script from Step 4 into TOUCHY1, then publish, activate and send a test message; see the callout in Step 4
