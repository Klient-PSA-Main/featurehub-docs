---
title: "How to Upgrade Klient PSA"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g09WCAQ"
keywords: "how to update the klient package, install the new version, upgrade sandbox first, find your current version in installed packages, upgrade production, multi step upgrade from an old version, review release notes before upgrading, system administrator upgrade, regression test after upgrade, refresh a partial sandbox"
---

# How to Upgrade Klient PSA

> Learn how to upgrade Klient PSA to a new release: prerequisites, a recommended upgrade checklist, where to find your installation links in the Klient Feature Hub, why to choose Install for Admins Only, and post-upgrade s

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g09WCAQ)*

---

##### Table Of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)

  - [Required Version](#required-version)
  - [User Permissions](#user-permissions)
  - [Existing Data](#existing-data)

- [Upgrade Checklist](#upgrade-checklist)
- [How to Upgrade Klient PSA](#how-to-upgrade)

  - [Find Your Current Version](#find-version)
  - [Upgrade the Klient Package](#upgrade-package)
  - [Why Install for Admins Only?](#admins-only)
  - [Post-Upgrade Steps](#post-upgrade)

---

# Overview

This article explains how to upgrade Klient PSA to a new version. As a System Administrator, you can upgrade your Klient package yourself in a few steps, using the installation link on your account page in the Klient Feature Hub. Before upgrading your Production environment, we strongly recommend reviewing the release notes and testing the upgrade in a Sandbox environment first.

​

# Prerequisites

## **Required Version**

You can upgrade Klient PSA from most previous versions directly to the latest release. However, if your current version is significantly out of date, a direct upgrade may skip configuration steps that run automatically during installation — which can result in missing default settings after the upgrade completes.

In those cases, a staged upgrade (upgrading through intermediate versions rather than jumping straight to the latest) ensures each step runs correctly.

If you are unsure whether your current version requires a staged upgrade path, contact [Klient Support](https://krowsoftware.my.site.com/featurehub/support) before proceeding.

## **User Permissions**

To upgrade Klient PSA, the user performing the installation must have the following Salesforce profile:

- System Administrator

##
**Existing Data**

- No existing data is required. Upgrading Klient PSA does not delete or modify existing data — it only adds new metadata (fields, components, classes) and updates existing package components.

#
Upgrade Checklist

We strongly recommend following these steps before upgrading your Production environment. Skipping Sandbox testing is the most common cause of issues after a Production upgrade.

1. **Find your current Klient PSA version** (see instructions below).
2. **Review the Release Notes** for all versions between your current version and the target version. Release Notes are published on the [Klient Feature Hub](https://krowsoftware.my.site.com/featurehub/release-notes). Pay special attention to any required post-upgrade actions.
3. **Refresh your Sandbox** to ensure it matches your Production data and configuration. See [Refresh Your Sandbox](https://help.salesforce.com/s/articleView?id=sf.data_sandbox_refresh.htm&type=5) on Salesforce Help for guidance.
4. **Install the new version in your Sandbox** using the installation link from your account page in the Klient Feature Hub.
5. **Perform regression testing in your Sandbox**. Test all Klient functionalities your organization uses, from the perspective of each user profile, to verify that permissions and workflows continue to work as expected.
6. **Resolve any issues** found during testing. Contact Klient Support if needed.
7. **Schedule and perform the Production upgrade** during a maintenance window when user impact is minimal.

​

# How to Upgrade Klient PSA

## Find Your Current Version

1. Log into your Salesforce environment and navigate to **Setup**.
2. In the Quick Find box, search for `Installed Packages`.

![Salesforce Setup Quick Find showing Installed Packages](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Oeyhp&d=%2Fa%2F4z000000UuDI%2FTd0pvckE1WGI43bjML_S_esFaKXsWwY7IAFAppBb5WM&asPdf=false)

1. Locate **Klient PSA** in the list and note the value in the **Version Number** column.

![Installed Packages list showing Klient PSA version number](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Oeyhu&d=%2Fa%2F4z000000UuDN%2FlDTvZpf2WO3cKdXC10AsSBuXbZ35DPumFGZgUXmcLtc&asPdf=false)

Once you know your current version, review all [Release Notes](https://krowsoftware.my.site.com/featurehub/release-notes) from newer versions. The Release Notes describe new features, platform enhancements, and any actions you need to take before or after upgrading.

​

## Upgrade the Klient Package

1. Log into the [Klient Feature Hub](https://krowsoftware.my.site.com/featurehub/login).
2. Click your **profile picture** in the top-right corner, then select **My Account**.

![Klient Feature Hub profile menu showing the My Account option](https://klient.com/wp-content/uploads/2026/09/how-to-upgrade-klient-psa-feature-hub-my-account-menu.png)

1. Scroll down to **Details** and find **Klient PSA Installation Links** under **Upgrade Information**.

![My Account page showing the Klient PSA Installation Links under Upgrade Information](https://klient.com/wp-content/uploads/2026/09/how-to-upgrade-klient-psa-feature-hub-upgrade-information.png)

1. Choose the link for the environment you are upgrading (**Sandbox** or **Production**) and copy the part that comes after `<your domain>`, starting with `/packaging/`.
2. Open a new browser tab where you are already logged into that Salesforce environment, and paste the copied part directly after your domain name in the address bar.
**Hint:** your Salesforce domain is everything in the address bar before the first single forward slash (`/`).

> **Note:** Always install in your Sandbox first and complete regression testing before upgrading your Production environment.

1. Select **Install for Admins Only** (see why below).
2. Click **Install**.
3. Click **Done**.

The installation process runs in the background. Salesforce will send you an email notification once the installation is complete.

​

## Why Install for Admins Only?

Klient gives users access to its objects through permission sets. If you choose another option, Salesforce adds Klient permissions to every existing profile, which makes access and visibility impossible to manage precisely.

This option only affects how the upgrade touches your existing profiles. Once the upgrade is installed, everyone keeps using Klient according to their own permission sets.

​

## Post-Upgrade Steps

After the installation completes successfully:

1. **Check the Release Notes** for any post-upgrade actions specific to the version you installed (e.g., new permission assignments, data migrations, or configuration changes).
2. **Verify the installation** by navigating to **Setup** → **Installed Packages** and confirming the new version number for Klient PSA.
3. **Communicate changes to your users**. Inform your team about new features, changed behaviors, or any action they need to take.

​

If you encounter any issues during or after the upgrade, contact [Klient Support](https://krowsoftware.my.site.com/featurehub/support) for assistance.
