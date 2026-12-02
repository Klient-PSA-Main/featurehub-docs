---
title: "Onboarding Wizard - Admin Guide"
type: "Admin Guide"
feature: "Onboarding Wizard"
category: "Klient PSA Basics"
published: "2026-03-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PvFKAU"
keywords: "onboarding wizard admin, Klient Admin Permission Set Group, PSA setup troubleshooting, wizard not visible"
---

# Onboarding Wizard - Admin Guide

*Admin Guide · [Onboarding Wizard](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PvFKAU)*

---

Admin Guide

# Onboarding Wizard

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

1. [Setup Steps](#setup-steps)
2. [Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

The Onboarding Wizard is largely self-service. The only administrative prerequisite is ensuring users have the correct permission set group assigned.

### Step 1: Assign Klient Admin Permission Set Group

**Why:** The Klient Admin Permission Set Group is required to access the Klient Config App and the Onboarding Wizard. Without this permission set group assigned, the wizard will not appear in the App Launcher.

1. Navigate to **Setup** → **Permission Set Groups**.
2. Click **Klient Admin**.
3. Click **Manage Assignments**.
4. Click **Add Assignments** and select the users who need to run the Onboarding Wizard.
5. Click **Assign**.

![Screenshot of Salesforce Setup showing Klient Admin Permission Set Group assignment to user](https://klient.com/wp-content/uploads/2026/07/klient-admin-permission-set-group-assignment.png) Klient Admin Permission Set Group assignment in Salesforce Setup

---

## 2. Troubleshooting

| Issue | Cause | Solution |
| --- | --- | --- |
| **Onboarding Wizard not visible in App Launcher** | The user does not have the Klient Admin Permission Set Group assigned. | Navigate to **Setup** → **Permission Set Groups** → **Klient Admin** → **Manage Assignments** → Add the affected user and click **Assign**. |
| **User needs to restart the Onboarding Wizard** | A user wants to redo their configuration from scratch. | The wizard progress is stored in a User Preference record (`User_Preference__c` with Type “Onboarding Wizard”). To reset: locate and delete the user’s preference record. The wizard will restart from the welcome screen on next access. |
| **Multi-currency options not appearing in the wizard** | The Salesforce org does not have multi-currency enabled. | Multi-currency is an org-level Salesforce setting. Navigate to **Setup** → **Company Information** and check whether **Activate Multiple Currencies** is enabled. Note: this is a Salesforce platform setting, not a Klient setting. |
