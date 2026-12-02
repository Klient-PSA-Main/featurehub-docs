---
title: "GUIDY1 - Admin Guide"
type: "Admin Guide"
feature: "GUIDY1"
category: "AI Agents"
published: "2026-11-17"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dDVF0A2"
keywords: "GUIDY1, Agentforce agent, Salesforce onboarding, Klient Insights dashboard, project watch, Salesforce PSA, AI guide for Klient PSA, Agentforce PSA"
---

# GUIDY1 - Admin Guide

> Set up GUIDY1, the Agentforce guide for Klient PSA: install, activate the agent, assign permission sets and Project Resources, add the GUIDY window, turn on field history and start the watcher.

*Admin Guide · [GUIDY1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dDVF0A2)*

---

Admin Guide

# GUIDY1 - Admin Guide

Set up GUIDY1, the Agentforce guide for Klient PSA, in six steps. Then fix common issues with the troubleshooting table.

### In This Guide

- 1. Setup Steps
- 2. Troubleshooting
- 3. Security and scope

---

## 1. Setup Steps

### Step 1 — Install Klient PSA and GUIDY1 (System Administrator)

▼

**Why:** GUIDY1 runs on top of Klient PSA, so Klient PSA must be installed before GUIDY1.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box (top left), type **Installed Packages** and open it.
2. Find **Klient PSA** in the list and read its **Version Number**.
3. Log in to the Klient Feature Hub, open **My Products**, find **GUIDY1** and click **Install**.
4. Log in to the Salesforce org where you want to install GUIDY1. You are taken straight to the package install page. Installing into a sandbox? Before you log in, replace login.salesforce.com with test.salesforce.com in your browser's address bar.
5. Click **Install** and wait for the installation email from Salesforce.

If Klient PSA is missing or older than 51.13, install or upgrade Klient PSA first, then install GUIDY1.

### Step 2 — Create the GUIDY1 agent from its script (System Administrator)

▼

**Why:** Salesforce doesn't let an agent script ship inside a package, so the GUIDY1 package installs everything except the agent itself. You create the agent once, from the script Klient provides for your GUIDY1 version.

**Where:** The Klient Feature Hub (logged in), then Salesforce, signed in as a **System Administrator**.

Using the Salesforce CLI instead? Download the [GUIDY1 0.2.0.1 CLI package](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000ytmZLYAY) and follow its README, then continue at Step 3.

1. Log in to the Klient Feature Hub and download the [GUIDY1 0.2.0.1 agent script](https://krowsoftware.my.site.com/featurehub/sfc/servlet.shepherd/version/download/068JR00000ytsy8YAA). Open the file in a text editor (Notepad, TextEdit) or your browser.
2. In Salesforce, click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Agentforce Agents** and open it.
3. Click **New Agent**. If a window about the new Agentforce Builder opens, click **Create Agent**.
4. Under **Or, start with a template**, on **Agentforce Employee Agent**, click **Select**.
5. In **Name your agent**, type **GUIDY1** in **Agent Name** and **GUIDY1** in **Developer Name**, exactly as written.
6. Click **Let's Go**.
7. At the top of the builder, click **Script**.
8. Click in the script, select all of it (Ctrl+A, or Cmd+A on a Mac) and delete it.
9. Copy the whole GUIDY1 script file and paste it in. Don't change anything in it.
10. In the **Problems** panel at the bottom, check that **Errors** shows 0.
11. Click **Commit Version**.
12. Click **Activate**.

If the **Developer Name** is anything other than **GUIDY1**, the GUIDY window can't find the agent: create it again with the exact name.

A1

Pending capture

**Title:** GUIDY1 agent open in Agentforce Builder on the Script tab, with the GUIDY1 script pasted in and 0 errors

**Alt:** Agentforce Builder showing the GUIDY1 agent in the Script view, the Problems panel with 0 errors, and the Commit Version button

**Filename:** A1-guidy1-create-agent-from-script.png

**Location:** Setup → Quick Find: Agentforce Agents → New Agent → Agentforce Employee Agent → Script

### Step 3 — Assign GUIDY1 permission sets and Project Resources (System Administrator)

▼

**Why:** People need access to the agent and app, and each learner needs a Project Resource for onboarding steps.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Permission Sets** and open it.
2. Click **Klient GUIDY 1** (`Klient_GUIDY_1`).
3. Click **Manage Assignments**.
4. Click **Add Assignment**.
5. Select everyone who will use GUIDY.
6. Click **Assign**.
7. Go back to **Permission Sets** and click **New**.
8. In **Label**, type **GUIDY1 Agent Access**. Leave **License** set to **--None--**, then click **Save**.
9. On the new permission set, click **Agent Access**, then **Edit**.
10. Tick **GUIDY1** and click **Save**.
11. Click **Manage Assignments** and assign it to the same people as **Klient GUIDY 1**.
12. Go back to **Permission Sets** and click **Klient PSA - Dashboards Creator** (`Klient_Dashboard_Creator`).
13. Assign it, the same way, to everyone who will build dashboards with GUIDY.
14. Click the **App Launcher** (grid icon, top left), type **Project Resources** and open it.
15. For each learner, open their **Project Resource** record, linked to their user in the **User** (`Krow__User__c`) field.
16. Tick **Active** (`Krow__Active__c`).
17. Set **Project Role** (`Krow__Project_Role__c`).
18. Click **Save**.

If a learner has no Project Resource yet, create one linked to their user, with **Active** ticked and a **Project Role**.

A2

Pending capture

**Title:** Assigning the Klient GUIDY 1 permission set to the people who will use GUIDY in Salesforce

**Alt:** Klient GUIDY 1 permission set Current Assignments page in Setup, listing the users assigned, with the Add Assignment button

**Filename:** A2-guidy1-assign-permission-set.png

**Location:** Setup → Quick Find: Permission Sets → Klient GUIDY 1 → Manage Assignments

### Step 4 — Give people the GUIDY window (System Administrator)

▼

**Why:** The GUIDY window adds record links, screenshots, reminders and file drops to the agent conversation.

**Where:** Salesforce, signed in as a **System Administrator**.

The **Klient PSA Guidance** app already has the GUIDY window in its utility bar, and **Klient GUIDY 1** (Step 3) gives people the app. If your people work in another app, add GUIDY to that app's utility bar too:

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **App Manager** and open it.
2. Find the app your people work in.
3. Click the arrow at the end of its row and select **Edit**.
4. Click **Utility Items**.
5. Click **Add Utility Item**.
6. Select the GUIDY component: **[XXX - verify in App Manager]**.
7. Click **Save**.

### Step 5 — Turn on field history for tasks and projects (System Administrator)

▼

**Why:** Without field history, GUIDY cannot report slipped dates or status changes on watched projects.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**, then click the **Object Manager** tab.
2. Click **Klient Task** (`Krow__Task__c`).
3. Click **Fields & Relationships**.
4. Click **Set History Tracking**.
5. Tick **Due Date** (`Krow__Due_Date__c`).
6. Tick **Status** (`Krow__Status__c`).
7. Click **Save**.
8. Go back to **Object Manager** and click **Klient Project** (`Krow__Project__c`).
9. Click **Fields & Relationships**.
10. Click **Set History Tracking**.
11. Tick **Project Status** (`Krow__Project_Status__c`).
12. Click **Save**.

If the GUIDY window still shows "Turn on field history for: …", tick the fields that line names.

A3

Pending capture

**Title:** Set History Tracking on the Klient Task object with Due Date and Status ticked for GUIDY1

**Alt:** Klient Task Set History Tracking page in Object Manager with the Due Date and Status fields ticked, ready to save

**Filename:** A3-guidy1-field-history-klient-task.png

**Location:** Setup → Object Manager → Klient Task → Fields & Relationships → Set History Tracking

### Step 6 — Start the GUIDY watcher (Klient admin)

▼

**Why:** The watcher sends the project bells and the daily due-tomorrow reminders. Nothing rings until it runs.

**Where:** Salesforce, signed in as an admin with **Modify All Data** or **Customize Application**.

1. Click the **App Launcher** (grid icon, top left), type **Klient PSA Guidance** and open it.
2. Click **GUIDY** in the utility bar.
3. On the line **GUIDY watcher: off**, click **Start**.
4. Check that the line now reads **GUIDY watcher: running**.

If you see "Only a Klient admin can start or stop GUIDY's watcher.", sign in as an admin with **Modify All Data** or **Customize Application**.

A4

Pending capture

**Title:** GUIDY window admin line showing the GUIDY watcher running, with the Stop button beside it

**Alt:** GUIDY window open in the Klient PSA Guidance app, admin line reading GUIDY watcher: running with a Stop button

**Filename:** A4-guidy1-watcher-running.png

**Location:** App Launcher → Klient PSA Guidance → GUIDY (utility bar), signed in as an admin

### Upgrading GUIDY1 (System Administrator)

▼

**Why:** A package upgrade updates GUIDY1's code, but not the agent you created from its script in Step 2.

**Where:** The Klient Feature Hub (logged in), then Salesforce, signed in as a **System Administrator**.

1. After installing a new GUIDY1 version, read its release note.
2. If the release note says the agent script changed, download that version's script from this guide.
3. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Agentforce Agents** and open it.
4. Click **GUIDY1**, then **New Version**.
5. Click **Script**, replace the whole script with the new file, unchanged, and check that **Errors** shows 0.
6. Click **Commit Version**, then **Activate**.

If the release note doesn't mention the agent script, there is nothing to do: the upgrade is complete.

## 2. Troubleshooting

| Symptom | Fix |
| --- | --- |
| There is no GUIDY1 in **Agentforce Agents** after installing the package. | The package doesn't include the agent. Create it from its script (Step 2). |
| The Agentforce panel or the GUIDY window shows no GUIDY1 agent. | Check that GUIDY1 is active (Step 2) and that the person has **Klient GUIDY 1** and **GUIDY1 Agent Access** (Step 3). |
| Nobody gets GUIDY Watch bells. | Start the watcher (Step 6). The person must also follow the project, for example by asking GUIDY to "watch this project". |
| Bells arrive for blocked tasks, but not for slipped dates or status changes. | Turn on field history for **Due Date**, **Status** and **Project Status** (Step 5). |
| The GUIDY window shows "Turn on field history for: …". | Tick the fields that line names (Step 5). |
| "Your dashboards could not be listed" | Assign **Klient PSA - Dashboards Creator** to the person (Step 3). |
| "The steps are not assigned to you: no active Project Resource is linked to your user." | Link an active Project Resource with a Project Role to the person's user (Step 3). |
| "Only a Klient admin can start or stop GUIDY's watcher." | Sign in as an admin with Modify All Data or Customize Application (Step 6). |
| GUIDY is not in the utility bar of the app people use. | Have them open **Klient PSA Guidance**, or add GUIDY to their app's utility bar (Step 4). |
| "The Klient Marketplace could not be reached, so only this org's onboarding templates are offered." | In Setup, Quick Find **Remote Site Settings**, open the site for `https://klient-marketplace-a7d80393a9aa.herokuapp.com` and tick **Active**. It ships configured with GUIDY1 (Step 1). |
| "The Feature Hub could not be reached" | In Setup, Quick Find **Remote Site Settings**, open the site for `https://krowsoftware.my.site.com` and tick **Active**. It ships configured with GUIDY1 (Step 1). |

## 3. Security and scope

- **Runs as the signed-in person.** GUIDY uses that person's sharing, object and field access, and every change is recorded under their name.
- **What GUIDY writes.** Only Klient data records, accounts and contacts. It never deletes records (except removing a person's own project follow), never changes owners and never changes configuration.
- **The watcher.** It runs every 30 minutes as the admin who started it (Step 6), writes only notifications, and names only records the recipient can open. Click **Stop** on the watcher line to turn it off.
- **Revoking access.** Remove the **Klient GUIDY 1** and **GUIDY1 Agent Access** permission sets from the person (Step 3).
- **Ships configured.** Remote Site Settings for `https://krowsoftware.my.site.com` (Klient Feature Hub) and `https://klient-marketplace-a7d80393a9aa.herokuapp.com` (Klient Marketplace onboarding templates), read-only; a CSP Trusted Site for `https://klient.com` (documentation screenshots); and the custom notification type **GUIDY Watch** (desktop and mobile). Nothing to configure.
- **Customer data stays in Salesforce.** The Feature Hub and the Klient Marketplace are read-only public sources.
