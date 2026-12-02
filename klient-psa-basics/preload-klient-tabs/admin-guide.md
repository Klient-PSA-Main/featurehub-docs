---
title: "Preload Klient Tabs - Admin Guide"
type: "Admin Guide"
feature: "Preload Klient Tabs"
category: "Klient PSA Basics"
published: "2026-03-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MAzKAM"
keywords: "preload, admin guide, publisher layout, global action, setup, permissions, configuration"
---

# Preload Klient Tabs - Admin Guide

> Admin setup guide for Preload Klient Tabs. Add the global action to Publisher Layouts and configure permissions for your team.

*Admin Guide · [Preload Klient Tabs](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MAzKAM)*

---

Admin Guide

# Preload Klient Tabs

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

Step 1: Add Klient Preload to Publisher Layout ▼

**Why:** Makes the Klient Preload global action available to users in the Lightning Experience header, enabling one-click tab preloading.

1. Navigate to **Setup → Publisher Layouts**
2. Click **Edit** on the desired publisher layout
3. Select **Override the predefined actions** in the Salesforce Mobile and Lightning Experience Actions section
4. From the available actions palette, drag **Klient Preload** into the **Salesforce Mobile and Lightning Experience Actions** toolbar at your desired position
5. Click **Save**

![Screenshot of Salesforce Setup Publisher Layouts page showing Klient Preload being added to Mobile and Lightning Actions](https://klient.com/wp-content/uploads/2026/07/preload-klient-tabs-a1-publisher-layout-scaled.png)

## 2. Permission Configuration

Step 2: Verify Apex Class Permissions ▼

**Why:** The Preload feature relies on the `klientPreloadController` Apex class. Users must have access to this class to run the preload action.

1. There is no dedicated permission set for Preload Klient Tabs
2. The `klientPreloadController` Apex class is included in the **Klient_All_Apex_Classes_and_VF_pages** permission set
3. Verify users who need Preload have this permission set assigned: navigate to **Setup → Permission Sets → Klient_All_Apex_Classes_and_VF_pages → Manage Assignments**
4. If a user lacks permissions to specific Klient objects, those tabs will display **Insufficient Privileges** when preloaded

#### Permission Scope

Preload Klient Tabs opens all 24 Klient tabs. Users will only see data on tabs for which they have the appropriate Klient object permissions. Assign additional Klient permission sets as needed for full access.

## 3. Troubleshooting

### Common Issues

#### Issue: Browser blocks pop-ups

**Cause:** The browser's built-in pop-up blocker prevents Preload from opening new tabs.

**Solution:**

1. Open the browser's settings or address bar pop-up notification
2. Add your Salesforce domain (e.g., `yourorg.lightning.force.com`) to the list of allowed sites for pop-ups
3. Retry the Klient Preload action

#### Issue: Tabs show "Insufficient Privileges"

**Cause:** The user does not have the required Klient permission sets for those specific objects.

**Solution:**

1. Navigate to **Setup → Permission Sets**
2. Identify and assign the appropriate Klient permission sets to the affected user
3. Have the user retry the Preload action

#### Issue: Not all 24 tabs open

**Cause:** Browser pop-up settings or resource limits may restrict the number of tabs that can open simultaneously.

**Solution:**

1. Confirm pop-ups are fully allowed for your Salesforce domain (not just temporarily permitted)
2. Close unnecessary browser tabs to free resources
3. Retry the Preload action; all 24 tabs should open successfully
