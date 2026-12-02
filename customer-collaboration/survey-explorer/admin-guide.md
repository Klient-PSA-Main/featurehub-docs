---
title: "Survey Explorer - Admin Guide"
type: "Admin Guide"
feature: "Survey Explorer"
category: "Customer Collaboration"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGW5KAO"
keywords: "survey explorer setup, survey explorer permissions, Klient Survey Explorer tab, permission set assignment, survey reporting access, Salesforce tab visibility, Klient PSA administration"
---

# Survey Explorer - Admin Guide

> Administrator setup for Survey Explorer in Klient PSA: making the Klient Survey Explorer tab visible, assigning the shipped permission sets, and confirming read access to the survey objects. No custom settings or automat

*Admin Guide · [Survey Explorer](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGW5KAO)*

---

Admin Guide

# Survey Explorer

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps

Survey Explorer is entirely additive. It ships a tab, a page, and the reporting logic behind them, and it reads the survey records your org already has. There are no custom settings to populate, no new objects or fields to configure, no flows or scheduled jobs to activate, and no email or site configuration to complete. Your whole job as an administrator is access: make the tab reachable, assign the shipped permission sets, and confirm your users can already read the survey data you expect them to analyze.

### Step 1: Confirm the Klient Survey Explorer tab is visible

▼

**Why:** Users reach every survey analysis screen from this tab and cannot open it otherwise.

The tab is labelled **Klient Survey Explorer** (API name `Survey_Insights`). Two current Klient permission sets reference it, and they do not set it the same way. That difference is what generates most "where is my tab?" questions:

- **Visible** — the tab appears in the App Launcher and in the app navigation automatically. Klient Project Management Admin Tabs (`Klient_PS2_Admin_Tabs`) sets it to Visible.
- **Available** — the user is allowed to use the tab, but it is *not* shown until they add it themselves. Klient Project Management Default Tabs (`Klient_PS2_Default_Tabs`) sets it to Available. Users on that set will not see the tab until they add it.

The tab is also granted by four older permission sets that are marked Deprecated. If your users are still on those, the tab is visible to them already and no action is needed. See Step 2 for the full list.

To review or change the setting for a given permission set:

1. Navigate to **Setup → Users → Permission Sets** and click the permission set name.
2. Click **Object Settings**, then **Tab Settings**, and locate **Klient Survey Explorer**.
3. Confirm the setting reads **Visible** for the audiences who should find the tab on their own.

If you leave a set on **Available**, tell those users how to add the tab: open the **App Launcher**, open the app they work in, then use **Edit** to personalise the app's navigation items and add **Klient Survey Explorer** to the navigation bar.

![The Tab Settings page of a Klient permission set in Salesforce Setup, with the survey tab's Available and Visible checkboxes.](https://klient.com/wp-content/uploads/2026/11/survey-explorer-permission-set-tab-settings-visibility.png)

### Step 2: Assign the permission sets

▼

**Why:** Assignment is what actually grants a user access to the Survey Explorer screens.

1. Navigate to **Setup → Users → Permission Sets** and click the permission set name.
2. Click **Manage Assignments**.
3. Click **Add Assignments** and select the users who need survey analysis.
4. Click **Assign**, then **Done**.

#### Permission sets to assign

| Permission set | Who it is for | Tab visibility |
| --- | --- | --- |
| Klient Project Management Admin Tabs (`Klient_PS2_Admin_Tabs`) | Administrators who manage the Klient PSA application | Visible |
| Klient Project Management Default Tabs (`Klient_PS2_Default_Tabs`) | General Klient PSA users who need survey analysis | Available — the user adds the tab |

Assign whichever of the two already matches the user's role rather than adding a second one purely for Survey Explorer. If you group Klient permission sets into Permission Set Groups, the tab follows the group like any other setting.

#### Older permission sets marked Deprecated

The tab is also granted, as Visible, by four older permission sets that are marked Deprecated: Klient Admin (Deprecated) (`Krow_Admin`), Klient User (Deprecated) (`Krow_User`), Klient Minimum Permission set (Deprecated) (`Krow_Mini_Permission`) and Klient Survey Scheduler (Deprecated) (`Klient_Survey_Scheduler`). If your users are still on those, the tab is visible to them already and you do not need to change anything for them. Do not assign a deprecated set to anyone new — use the two current sets above instead.

![The Current Assignments page of a Klient permission set in Salesforce Setup with the Add Assignment button.](https://klient.com/wp-content/uploads/2026/11/survey-explorer-permission-set-manage-assignments.png)

### Step 3: Verify data visibility on the survey objects

▼

**Why:** Users only see survey data they could already open, so missing access looks like missing data.

Survey Explorer respects the running user's existing sharing rules and object permissions. It never widens access and it can never show a user more than they could already see elsewhere in Salesforce. A user who cannot see an account's survey responses today will not see them on these screens either — the account simply will not appear in their figures or in the **Account** scope filter.

Confirm the users you assigned in Step 2 already have read access to the survey records they are expected to analyze:

1. Navigate to **Setup → Users → Permission Sets** and open the set assigned to the user.
2. Click **Object Settings** and review read access on **Klient Survey** (`Krow__Survey__c`), **Klient Survey Question** (`Krow__Survey_Question__c`), **Klient Survey Response** (`Krow__Survey_Response__c`) and **Klient Survey Question Response** (`Krow__Survey_Question_Response__c`).
3. If figures still look short for one user, compare their record visibility with an administrator's: open the same survey as both and check whether the missing responses belong to accounts or projects the user cannot see.

This is a verification step, not a permission-granting step. If a user genuinely should see more survey data, that is a change to your existing survey access model rather than anything specific to these screens.

## 2. Permission Configuration

### Confirm read access on the survey objects

▼

**Why:** Survey Explorer reads survey records only, so read access is all it ever requires.

Survey Explorer is strictly read-only. It never creates, edits or deletes survey data — no responses are written, no answers are modified, and nothing is removed when a user filters, sorts or exports. Create, Edit and Delete permissions on the survey objects are therefore irrelevant to it; grant them only where your other survey processes need them.

1. Navigate to **Setup → Users → Permission Sets** and open the assigned permission set.
2. Click **Object Settings** and open each survey object listed below.
3. Confirm **Read** access is enabled.

#### Object Permissions

| Object | Read | Create | Edit | Delete |
| --- | --- | --- | --- | --- |
| Klient Survey (`Krow__Survey__c`) | ✓ |  |  |  |
| Klient Survey Question (`Krow__Survey_Question__c`) | ✓ |  |  |  |
| Klient Survey Response (`Krow__Survey_Response__c`) | ✓ |  |  |  |
| Klient Survey Question Response (`Krow__Survey_Question_Response__c`) | ✓ |  |  |  |

## 3. Troubleshooting

### Common Issues

#### Issue: The Klient Survey Explorer tab does not appear

**Cause:** The user's permission set sets the tab to **Available** rather than **Visible** — Klient Project Management Default Tabs (`Klient_PS2_Default_Tabs`) does exactly that — or no permission set granting the tab is assigned to them at all.

**Solution:**

1. Navigate to **Setup → Users → Users**, open the user, and review their assigned permission sets.
2. Assign one of the two current sets listed in Step 2, choosing the one that matches the user's role. If the user is on one of the older deprecated sets, the tab is already granted and the cause is elsewhere.
3. If the assigned set leaves the tab on **Available**, ask the user to add it: **App Launcher** → open their app → **Edit** the app's navigation items → add **Klient Survey Explorer**.
4. Alternatively, set the tab to **Visible** for that permission set under **Object Settings → Tab Settings** so it appears without the user doing anything.

#### Issue: A survey shows no responses for the selected period

**Cause:** The shared **Time period** filter, or an **Account** or **Project** scope, is excluding them. These filters apply across every tab at once, so a narrow selection empties all of them together.

**Solution:**

1. Set **Time period** to **All Time** to rule the date window out first.
2. Reset **Account** to **All accounts** and **Project** to **All projects**.
3. Check **Response status** — a survey that has been sent but not answered has no **Completed** responses to show.
4. If the survey is still empty for an individual user but not for you, confirm their read access to the survey records as described in Step 3.

#### Issue: The response rate does not change when I filter by response status

**Cause:** This is by design. The response rate compares completed responses against every response in the window. A rate calculated over a status-filtered set would be meaningless — filtered to **Completed** it would always read 100%.

**Solution:** None needed. The rate always reports across all statuses, and the screen notes this while a status filter is active. Every other figure on the page does respect the status filter.

#### Issue: Answers do not appear until I expand a response

**Cause:** The selected window contains more than 10,000 answers. Above that volume answers load per response instead of all at once, which keeps the page responsive on large surveys. A notice on screen explains this while it applies.

**Solution:**

1. Narrow the **Time period** to a shorter window.
2. Or scope to a single **Account** or **Project** to reduce the number of answers in range.
3. Otherwise expand an individual response to load its answers on demand — no configuration change is required.

## 4. Deployment Checklist

### Access

- **Tab visibility reviewed** — Confirm Klient Project Management Admin Tabs shows the tab as Visible and Klient Project Management Default Tabs leaves it Available
- **Permission sets assigned** — Every user who needs survey analysis has one of the two current sets assigned
- **Available-only users briefed** — Users on Klient Project Management Default Tabs know how to add the tab themselves
- **Deprecated sets left alone** — Users already on an older deprecated set keep the tab; no one new is assigned one

### Data

- **Survey object read access confirmed** — Klient Survey, Klient Survey Question, Klient Survey Response and Klient Survey Question Response
- **Sharing expectations understood** — Users see only the survey records they could already open

### Validation

- **Spot-check one survey with known responses** — Open it and confirm the counts match what you expect
- **Test with a non-administrator** — Confirm a standard user reaches the tab and sees their own data
