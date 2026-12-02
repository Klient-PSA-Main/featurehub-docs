---
title: "Jira Time Tracker - Admin Guide"
type: "Admin Guide"
feature: "Jira Time Tracker"
category: "Jira"
published: "2026-05-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC37KAG"
keywords: "jira time tracker admin guide, klient psa jira setup, salesforce connected app jira, forge app jira setup, jira psa admin configuration, oauth device flow jira setup"
---

# Jira Time Tracker - Admin Guide

> Setup guide for Salesforce administrators — create the Connected App, configure OAuth Device Flow, deploy the Forge app, and assign Klient PSA licenses to users.

*Admin Guide · [Jira Time Tracker](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC37KAG)*

---

Admin Guide

# Jira Time Tracker

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1: Create a Salesforce Connected App

▼

**Why:** The Connected App provides the OAuth 2.0 credentials the Jira app uses to authenticate users to your Salesforce org.

1. Log in to your Salesforce org as an administrator
2. Navigate to **Setup → App Manager**
3. Click **New Connected App**
4. Enter the following basic information:

  - **Connected App Name:** `Klient PSA Jira Time Tracker`
  - **API Name:** `Klient_PSA_Jira_Time_Tracker`
  - **Contact Email:** your admin email address

5. Under **API (Enable OAuth Settings)**, check **Enable OAuth Settings**
6. Set **Callback URL** to any valid URL (e.g., `https://login.salesforce.com`) — Device Flow does not use a callback
7. Under **Selected OAuth Scopes**, add:

  - Access and manage your data (`api`)
  - Perform requests on your behalf at any time (`refresh_token, offline_access`)

8. Click **Save**
9. After saving, copy the **Consumer Key** (Client ID) and click **Click to reveal** to copy the **Consumer Secret** (Client Secret)
10. Store these credentials securely — you will provide them to users during the Jira app setup

![Salesforce Setup Connected App configuration showing OAuth settings, selected scopes, and Device Flow checkbox enabled](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-a1-connected-app-oauth.png)

### Step 2: Enable Device Flow on the Connected App

▼

**Why:** The Jira issue panel cannot redirect browsers, so standard OAuth web server flow does not work. Device Flow is the only supported authentication method for embedded Forge apps.

1. Open the Connected App you just created in **Setup → App Manager**
2. Click **Manage**, then **Edit Policies**
3. Under **OAuth Policies**, set:

  - **Permitted Users:** All users may self-authorize
  - **IP Relaxation:** Relax IP restrictions
  - **Refresh Token Policy:** Refresh token is valid until revoked

4. Click **Save**
5. Return to the Connected App record and click **Edit**
6. Under **API (Enable OAuth Settings)**, check **Enable Device Flow**
7. Click **Save**

### Step 3: Configure OAuth Policies

▼

**Why:** Setting the refresh token to "valid until revoked" prevents users from being disconnected due to token expiration, avoiding repeated re-authentication prompts.

1. Navigate to **Setup → App Manager**
2. Find the **Klient PSA Jira Time Tracker** Connected App and click **Manage**
3. Click **Edit Policies**
4. Set **Refresh Token Policy** to **Refresh token is valid until revoked**
5. Click **Save**

### Step 4: Deploy and Install the Forge App in Jira

▼

**Why:** The Forge app must be installed in your Jira Cloud instance before the **Klient PSA Time Tracker** panel appears on Jira issues.

1. Obtain the app package from Klient PSA (contact your account manager or download from the Atlassian Marketplace)
2. Log in to your Jira Cloud instance as a Jira administrator
3. Navigate to **Jira Settings → Apps → Manage apps**
4. Install the **Klient PSA Time Tracker** app
5. After installation, open any Jira issue and confirm the **Klient PSA Time Tracker** panel appears in the issue glance view (labeled **Log Time**)

### Step 5: Assign Klient PSA Licenses to Users

▼

**Why:** Users must have an active Klient PSA license to query Salesforce projects and tasks through the app's API endpoints.

1. Navigate to **Setup → Installed Packages**
2. Find **Klient PSA** in the list and click **Manage Licenses**
3. Click **Add Assignments**
4. Search for and select the users who will log time via the Jira app
5. Click **Add**

## 2. Permission Configuration

### Verify Salesforce API Access

▼

**Why:** The app communicates with Klient PSA through Apex REST endpoints. Users must have API access and read/write permissions on the relevant Klient PSA objects.

- Users must have **API Enabled** in their Salesforce profile or permission set
- Users must have read access to **Klient Project** (`Krow__Project__c`) and **Klient Task** (`Krow__Task__c`) records
- Users must have create access to Klient PSA time entry records to log hours
- The Apex REST endpoints (`/services/apexrest/Krow/JiraAppController` and `/services/apexrest/Krow/JiraAppQuery/`) are deployed as part of the Klient PSA managed package — no additional deployment is required

Assign the appropriate Klient PSA permission set to users who need access. Contact Klient Support if you are unsure which permission set applies to your org's configuration.

## 3. Troubleshooting

### Common Issues

#### Issue: Project or task dropdown is empty

**Cause:** Projects filtered out by the **Close Time Entry** or **Archived** settings on the project record, or the user lacks Klient PSA record access.

**Solution:**

1. Navigate to the project record in Klient PSA
2. Verify that **Close Time Entry** (`Krow__Close_Time_Entry__c`) is unchecked
3. Verify that **Archived** (`Krow__Archived__c`) is unchecked
4. For tasks, verify that the task's **Close Time Entry** (`Krow__Close_Time_Entry__c`) field is also unchecked
5. Confirm the user has been assigned a Klient PSA license and has access to the project records

#### Issue: Device flow verification code expired or fails

**Cause:** The user did not complete the verification within the allowed window, or Device Flow is not enabled on the Connected App.

**Solution:**

1. Confirm **Enable Device Flow** is checked on the Connected App in **Setup → App Manager**
2. Confirm the **Refresh Token Policy** is set to **Refresh token is valid until revoked**
3. Instruct the user to complete verification within the time limit shown in the panel
4. Have the user generate a new code if the current one has expired

#### Issue: "Failed to log hours" error

**Cause:** The Apex REST endpoint rejected the time entry, typically due to a validation rule in Klient PSA or a permission issue.

**Solution:**

1. Confirm the Apex REST endpoints (`/services/apexrest/Krow/JiraAppController` and `/services/apexrest/Krow/JiraAppQuery/`) are deployed in the org — these are included in the Klient PSA managed package
2. Check that the user has create access to Klient PSA time entry records
3. Review Klient PSA validation rules on the time entry object for conditions that may block the submission
4. Verify the date is within an open period and hours is a positive number

## 4. Deployment Checklist

### Pre-Deployment

- **Connected App created** — Consumer Key and Secret ready to distribute
- **Device Flow enabled** — Checked on the Connected App OAuth settings
- **Refresh token policy set** — "Valid until revoked" configured
- **Klient PSA licenses assigned** — All intended users have active licenses

### Testing

- **Test authentication** — Complete the full device flow as an end user
- **Test project/task load** — Confirm dropdowns populate with expected data
- **Test time entry** — Log a time entry and verify it appears in Klient PSA
- **Test timesheet view** — Confirm the entry appears in the My Timesheet tab

### Go-Live

- **Distribute credentials** — Share the org URL, Client ID, and Client Secret with users via a secure method
- **Share Quick Start Guide** — Direct users to the Quick Start Guide for first-time setup instructions
- **Confirm panel visibility** — Verify the Klient PSA Time Tracker panel is visible on Jira issues for all intended users
