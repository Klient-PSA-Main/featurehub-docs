---
title: "How should I use the Klient Preload Global Action?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000001CC1KAM"
keywords: "klient preload global action, preload klient tabs, speed up klient in the morning, slow loading at start of day, add preload to global actions menu, publisher layout preload, faster klient loading, preload cache tabs"
---

# How should I use the Klient Preload Global Action?

> > **Note:** The **Klient Preload** Global Action is available as of **Klient v49.3**. We designed a workaround for users of earlier Klient versions. [Click here](https://krowsoftware.my.site.com/customer/s/article/Why-do

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000001CC1KAM)*

---

## Question

What is the purpose of the **Klient Preload** tool available in the **Global Actions** menu?

## Answer

>

**Note:** The **Klient Preload** Global Action is available as of **Klient v49.3**. We designed a workaround for users of earlier Klient versions. [Click here](https://krowsoftware.my.site.com/customer/s/article/Why-does-Salesforce-take-longer-to-load-at-the-beginning-of-each-day-and-how-can-I-speed-it-up) to learn more.

Whenever you launch a Klient login session in your computer browser, Salesforce retrieves some component data and stores it in your browser's cache to improve performance. This means that new pages can take a few extra seconds to load at the beginning of your work day. However, the loading speed greatly improves as you go back to content that is already stored in your cache.

To help you make your navigation smoother, we designed the **Klient Preload** Global Action, which opens all essential Klient tabs at once in your Salesforce environment. By using this tool first thing in the morning, you can preload all your data in the system and accelerate loading times for your entire work session.

## Configuration

First of all, you must add Klient Preload to your environment's Global Action menu:

1. Navigate to **Setup > Publisher Layouts**.
2. Click **Edit** next to the desired Publisher Layout in the list.
3. Under **Salesforce Mobile and Lightning Experience Actions**, click **Override the predefined actions**.

!

1. Select **Mobile & Lightning Actions** in the top section.
2. Drag and drop **Klient Preload** at the desired spot under **Salesforce Mobile and Lightning Experience Actions**.

![Image](https://krowsoftware.file.force.com/sfc/dist/version/renditionDownload?rendition=ORIGINAL_Gif&versionId=068N300000ACdBO&operationContext=DELIVERY&contentId=05TN300000D1IFP&page=0&d=/a/N3000000AC1V/n5r2.sluThEcsKIlnZWG4pWD57tAMtmUGfN66Q7I2zA&oid=00D1a000000ZDhf&dpt=null&viewId=)

1. Click **Save**.

## Preload Tabs

You are now ready to preload essential Klient Tabs:

1. In the top right corner of the screen, open the **Global Actions** menu.
2. Select **Klient Preload**.
3. When a warning message appears, click **OK**.

!

The following Klient tabs will open in your environment:

- Accounts list view - Recently Viewed
- Klient Project creation page
- Record page of the last viewed Klient Project
- Resource Plan of the last viewed Klient Project
- Resource Planner
- Resource Request
- Project Workspace of the last viewed Klient Project
- Record page of the last viewed Klient Task
- My Timesheets
- Timesheet Mass Approval
- Proposal list view - Recently Viewed
- Record page of the last viewed Proposal
- Import Proposal from Project
- Generate Invoices
- Invoice list view - Recently Viewed
- Invoice PDF of the last viewed Invoice
- Invoice Workspace of the last viewed Invoice
- Project Resources list view
- Global Kanban
- Project Kanban of the last viewed Klient Project

### **Good to know:**

- If a user does not have the required permissions to access one or several of the preloaded tabs, an **Insufficient Privileges** message will display on the relevant pages.
- Since this Global Action opens many different tabs, it is recommended to launch it in a separate browser window to avoid disrupting your workflow.
- You may close any unnecessary preloaded tab without affecting the loading speed, because the data still remains stored in your browser's cache for your entire login session.
