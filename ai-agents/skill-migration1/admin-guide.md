---
title: "SKILL Migration1 - Admin Guide"
type: "Admin Guide"
feature: "SKILL Migration1"
category: "AI Agents"
published: "2026-11-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk1N0AQ"
keywords: "data migration, PSA data migration, Salesforce data migration, migrate to Klient PSA, Certinia migration, Smartsheet migration, timesheet migration, Klient migration template, Claude Code"
---

# SKILL Migration1 - Admin Guide

> Install Python and the Salesforce CLI, add SKILL Migration1 to Claude Code, and prepare the sandbox, the loading user, the Migration Id field and the API allowance.

*Admin Guide · [SKILL Migration1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk1N0AQ)*

---

Admin Guide

# SKILL Migration1

Setup and troubleshooting for administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)
- [3. Security and scope](#security)

---

### Before You Begin: What You Need

▼

- **Claude Code** on the computer that runs the migration (Steps 1 to 3).
- **Klient PSA installed in a sandbox and in production**, same version, with onboarding setup done in production (Step 4).
- **A Salesforce System Administrator** for the loading user's access and the API allowance (Steps 5 and 7).
- **The customer's sponsor**, to approve what the migration adds to the org (Step 6).
- **An API token**, only if the data comes from Smartsheet or Asana directly (Step 8).
- **Java 11 or later**, only if a plan arrives as a Microsoft Project **.mpp** file (Step 1).

## 1. Setup Steps

### Step 1: Install Python and the Salesforce CLI (migration runner)

▼

**Why:** The migration engine runs on Python, and every read and write to Klient PSA goes through the Salesforce CLI.

**Where:** The computer that runs the migration, in a browser and then a terminal: on Windows, **PowerShell** from the Start menu; on macOS, **Terminal**.

1. Download and install Python 3.9 or later from [python.org/downloads](https://www.python.org/downloads/). On Windows, tick **Add python.exe to PATH** on the first installer screen.
2. Download and install the Salesforce CLI for your system from [developer.salesforce.com/tools/salesforcecli](https://developer.salesforce.com/tools/salesforcecli).
3. Close and reopen the terminal.
4. Check both. On Windows:

`python --version; sf --version`

On macOS:

`python3 --version; sf --version`

If either command is not found, restart the computer so the new PATH is picked up.

**Only for Microsoft Project .mpp files:** also install Java 11 or later, free from [adoptium.net](https://adoptium.net). The first .mpp file you extract installs the converter by itself. Without Java, ask the plan owner to save the plan as XML in Microsoft Project (**File > Save As > XML**) and extract that file instead.

### Step 2: Log the Salesforce CLI in to the sandbox and production (migration runner)

▼

**Why:** The migration rehearses in the sandbox and loads production, so the CLI needs both logins.

**Where:** The same terminal. Each command opens a browser: sign in as the user who will load the data.

Sandbox:

`sf org login web -a my-sandbox --instance-url https://test.salesforce.com`

Production:

`sf org login web -a my-prod`

Check that both appear:

`sf org list`

If the sandbox uses My Domain login only, replace `https://test.salesforce.com` with the sandbox's My Domain URL.

### Step 3: Add SKILL Migration1 to Claude Code (migration runner)

▼

**Why:** Claude Code loads the skill from its skills folder and uses it whenever you ask for a migration.

**Where:** The Klient Feature Hub, then the same terminal.

1. Sign in to the **Klient Feature Hub** and open **My Products**.
2. Find **SKILL Migration1** and click **Download**. Keep the zip in your **Downloads** folder.
3. Unzip it into the Claude Code skills folder. On Windows:

`Expand-Archive -Path (Get-ChildItem "$HOME\Downloads\*migration1*.zip" | Sort-Object LastWriteTime | Select-Object -Last 1).FullName -DestinationPath "$HOME\.claude\skills" -Force`

On macOS:

`mkdir -p ~/.claude/skills && unzip -o "$(ls -t ~/Downloads/*migration1*.zip | head -1)" -d ~/.claude/skills`

1. Restart Claude Code.
2. Ask Claude *"What version of SKILL Migration1 do I have?"* and check that it answers with a version number.

### Step 4: Refresh the sandbox from production after onboarding setup (Salesforce admin)

▼

**Why:** The pilot must load into the same roles, billing types and users that production has.

**Where:** Salesforce production, signed in as a **System Administrator**.

1. Check that onboarding setup is done in production: Organization, Roles, Billing Types, Expense Types, Time Off types, Holiday and Work schedules.
2. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box (top left), type **Sandboxes** and open it.
3. Click **Refresh** next to the sandbox used for the migration, and follow the screens.
4. When the refresh is complete, run the sandbox login from Step 2 again.

If you set up something new in production later (a role, a billing type), refresh again or create it in the sandbox too, before the pilot.

### Step 5: Give the loading user access (Salesforce admin)

▼

**Why:** The loading user writes every Klient PSA object and reads the org's API allowance.

**Where:** Salesforce, signed in as a **System Administrator**. Do this in the sandbox and in production.

1. Click the **gear icon** (top right) → **Setup**. In **Quick Find**, type **Users** and open it.
2. Click the name of the loading user.
3. In the **Permission Set Group Assignments** related list, click **Edit Assignments**, add the Klient PSA admin permission set group, and click **Save**.
4. Check that the user's profile, or a permission set assigned to them, includes the **View Setup and Configuration** permission.

The **Klient_Migration** permission set is added in Step 6.

### Step 6: Approve the Migration Id field (customer sponsor)

▼

**Why:** Each migrated record stores its source key, so reruns update instead of duplicating and rollback stays exact.

**Where:** Claude Code, during Stage 2 of the migration. Sandbox first; production five days before the cutover.

1. Claude lists, per Klient PSA object, whether the org already has a key field (the Klient PSA package's `Krow__Klient_Migration_Id__c`, or one from an earlier migration) that will be reused.
2. For objects without one, Claude shows what it will add: a `Klient_Migration_Id__c` text field (External ID, unique) and a `Klient_Migration` permission set for the loading user.
3. Reply *yes* to create them, or *no* to stop. Nothing is added before your yes.

After go-live and hypercare, remove the **Klient_Migration** permission set assignment. Keep the fields if more migration waves will follow.

### Step 7: Check the daily API allowance (Salesforce admin)

▼

**Why:** Large timesheet histories use many API calls; a temporary limit increase must be requested early.

**Where:** Salesforce production, signed in as a **System Administrator**.

1. Click the **gear icon** (top right) → **Setup**. In **Quick Find**, type **Company Information** and open it.
2. Note **API Requests, Last 24 Hours**: the allowance and how much is used on a normal day.
3. Compare it with the API calls Claude gives when it sizes the migration in Stage 1.

If the cutover needs more than half the allowance, ask Salesforce Support for a temporary API limit increase for the cutover dates.

### Step 8: Set the Smartsheet or Asana token (migration runner, only for those sources)

▼

**Why:** The skill reads Smartsheet or Asana directly with a token that is never typed in chat or saved.

**Where:** Smartsheet or Asana to create the token, then the terminal you start Claude Code from.

1. Create the token. Smartsheet: **Account** → **Personal Settings** → **API Access** → **Generate new access token**. Asana: **Settings** → **Apps** → **Developer apps** → **Create new token**.
2. Run the line for your source and system, and paste the token when asked. It is not shown on screen.

Smartsheet, Windows:

`$env:SMARTSHEET_TOKEN = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR((Read-Host "Smartsheet token" -AsSecureString)))`

Smartsheet, macOS:

`read -s -p "Smartsheet token: " SMARTSHEET_TOKEN && export SMARTSHEET_TOKEN`

Asana, Windows:

`$env:ASANA_TOKEN = [Runtime.InteropServices.Marshal]::PtrToStringAuto([Runtime.InteropServices.Marshal]::SecureStringToBSTR((Read-Host "Asana token" -AsSecureString)))`

Asana, macOS:

`read -s -p "Asana token: " ASANA_TOKEN && export ASANA_TOKEN`

1. Start Claude Code from this same terminal:

`claude`

The token lasts until the terminal is closed. Revoke it in Smartsheet or Asana after the migration.

## 2. Troubleshooting

| Symptom | Fix |
| --- | --- |
| `sf` or `python` is not recognized | Install it, then restart the computer (Step 1). |
| Claude does not use SKILL Migration1 when you ask for a migration | Check that `~/.claude/skills/klient-skill-migration1/SKILL.md` exists, then restart Claude Code (Step 3). |
| The checks say a role, billing type or user is missing in the sandbox | Refresh the sandbox from production, or create the value in the sandbox (Step 4). |
| "cannot read the org's API allowance (the loading user needs View Setup)" | Give the loading user View Setup and Configuration (Step 5). |
| "no Migration Id field on …" | Approve the field and the `Klient_Migration` permission set in that org (Step 6). |
| The load stops at the API reserve | Continue the next day with *"continue the migration"*, or request a temporary limit increase (Step 7). |
| "set SMARTSHEET_TOKEN in the environment" or "set ASANA_TOKEN in the environment" | Set the token, then start Claude Code from that same terminal (Step 8). |

## 3. Security and scope

- **Who writes to Klient PSA.** Every read and write runs as the user logged in to the Salesforce CLI, with that user's permissions.
- **Where the data sits.** Extracted data stays in a workspace folder on the runner's computer, outside any repository and outside OneDrive, Dropbox or iCloud. Delete it when the migration is closed.
- **What it never does.** It never stores a password or token, never writes to production before the rehearsal and cutover sign-offs, and never deletes a record without the migration's key.
- **Revoking access.** Remove the **Klient_Migration** permission set assignment and log the CLI out: `sf org logout -o my-prod`.
