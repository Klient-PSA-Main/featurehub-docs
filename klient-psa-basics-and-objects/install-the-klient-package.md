---
title: "Install the Klient Package"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKlPCAW"
keywords: "install klient psa, setup managed package, first time installation, install link salesforce, install package sandbox production, klient onboarding install, add klient to salesforce, installed packages check, installation instructions, deploy klient package, get started klient"
---

# Install the Klient Package

> The very first step of your Klient onboarding journey: installing the Klient Package in your Salesforce environment!

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKlPCAW)*

---

##### Table Of Contents

- [Overview](#AYdACARzb7W)
- [Initial Verification](#AYdACA65LyU)
- [Before You Install](#AYdACAK9YVZ)
- [How to Install](#AYdACAjkC2U)

---

# Install the Klient Package

# Overview

The very first step in becoming a Klient User is to install the **Klient Managed Package**. Doing this will provide you with the latest version of our PSA software.

# Initial Verification

First and foremost, you should make sure that Klient is not already installed in your Salesforce environment! If you are using a brand new environment that was created for you by the Klient support team, it is likely that we made the installation for you.

Here is how you can make this verification:

1. Log into your Salesforce account.
2. Click the **cog icon** in the top right corner and select **Setup**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Of7EL&d=%2Fa%2F4z000000UuEQ%2FQKGFkqlUIT2zcQcF_qHe0Xj7unDk4xYvry.rrD3QFdE&asPdf=false)

1. In the Quick Find menu, search for **Installed Packages**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Of7EV&d=%2Fa%2F4z000000UuEV%2FwfdvForcEIU1jI0aXtHcIz6ATJvCrxlVcIJ5X8yoLpE&asPdf=false)

1. In the list of Installed Packages, look for a package named **Klient PSA**.

**If Klient PSA is in the list:** Good news! The Klient Package has already been installed in your Salesforce environment. You may skip this article and proceed with the next step of your onboarding.

**If Klient PSA is NOT in the list:** Keep reading below for detailed installation instructions.

# Before You Install

Here are a few things you need to do before performing the installation:

- If you use multiple instances of Salesforce, make sure you are logged into the correct environment.
- Verify that your org has **Lightning Email Templates Folder and Enhanced Sharing** enabled. Installation will fail if this feature is not active.

![Screenshot 2025-07-10 at 3.09.50 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000gGK2c&d=%2Fa%2FN300000BUq2r%2FMh7RBhdA1.k2SLTsWeLDhfbHMMeKtprD.ExwHjSmgXM&asPdf=false)

- Access the Klient Feature Hub, where you'll find the installation link on your My Account page.

  - Log into [Klient Feature Hub](https://krowsoftware.my.site.com/featurehub/login).
  - Click your profile picture in the top right corner, then select **My Account**.
![Klient Feature Hub profile menu showing the My Account option](https://klient.com/wp-content/uploads/2026/09/how-to-upgrade-klient-psa-feature-hub-my-account-menu.png)
  - Scroll down to **Details** and find **Klient PSA Installation Links** under **Upgrade Information**.

![My Account page showing the Klient PSA Installation Links under Upgrade Information](https://klient.com/wp-content/uploads/2026/09/how-to-upgrade-klient-psa-feature-hub-upgrade-information.png)

-

  - Choose the link for the environment you are installing in (**Sandbox** or **Production**) and copy the portion that appears **after **`<your domain>`, starting with `/packaging/`.

    - Example link: https://<your domain>/<installation-path>
    - You only need: /<installation-path>

  - Open a new browser tab where you are already logged into your Salesforce org.
  - Paste the copied portion directly after your domain name in the URL bar.

**Hint**: Your Salesforce org domain name is everything that appears before the first forward slash ( / ).

# How to Install

You can install Klient in your Production environment and in Sandboxes. A [Sandbox](https://help.salesforce.com/s/articleView?id=sf.deploy_sandboxes_parent.htm&type=5) is a test environment where you can try things out before you implement them into your live Production environment. Nevertheless, installing Klient in Production does not mean that all users will instantly see all Klient components. Klient will only be visible to your Salesforce System Administrator users until licenses and permissions are assigned to other users. In other words, you are always in control of when your users can start using Klient.

If you want to test out a few processes before rolling them out to your Production environment, you can start by installing Klient in a Sandbox. However, please note that any custom settings, templates, or records created in a Sandbox cannot be imported into another environment and will need to be recreated manually in your Production environment. We therefore strongly recommend you install Klient in Production before beginning the onboarding process.

The installation process will be similar whether you install Klient in Production or in a Sandbox.

1. Open the installation link for the relevant org (**Production** or **Sandbox**) from your My Account page, as described in [Before You Install](#AYdACAK9YVZ).
2. Make sure to keep the default option to **Install for Admins Only** and click **Install**.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CRpH&feoid=00N1P00000A2Spm&refid=0EM4z000006jAEU)

1. You will be asked to **approve third-party access**. This will allow Klient to share data with the specified applications and websites in order to provide you with certain integration services. Select the websites in the list, click **Yes, grant access to these third-party websites**, then click **Continue**.

> **Note:** refusing third-party access may prevent you from using certain functionalities.

A message on the screen will indicate that the installation is in progress. It can take several minutes for the installation to complete. You will receive an email confirmation once the process is complete.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Of7Ek&d=%2Fa%2F4z000000UuEa%2F85176Pwk4iH5msKdUpzidKOjG6VL6nBlNpotp.CeJQ4&asPdf=false)

​

Once the installation is finished, remember that **only Salesforce System Administrator users** will see your Klient objects and interfaces until you configure permissions and licenses for all other users.

​
