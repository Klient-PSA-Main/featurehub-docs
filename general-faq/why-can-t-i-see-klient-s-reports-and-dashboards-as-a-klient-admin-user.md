---
title: "Why can't I see Klient's reports and dashboards as a Klient Admin user?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxGcCAK"
keywords: "cant see klient reports, dashboards missing for admin, report folders not visible, view reports in public folders permission, share a report folder, klient dashboards access, admin cant view dashboards, reports and dashboards folder sharing"
---

# Why can't I see Klient's reports and dashboards as a Klient Admin user?

> Out of the box, the **Klient Admin** permission set group doesn't include permissions to view the reports and dashboards that come with the installation of the Klient package. Typically, only **system administrators** ha

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxGcCAK)*

---

## Question

Why can't I see Klient's reports and dashboards as a Klient Admin user?

## Answer

Out of the box, the **Klient Admin** permission set group doesn't include permissions to view the reports and dashboards that come with the installation of the Klient package. Typically, only **system administrators** have access to the public folders containing Klient reports and dashboards.

However, a system administrator can share those folders with other users using one of the two solutions below.

**1- Grant permission to view all reports and dashboard public folders.**
Either modify existing profiles, or create and assign a new permission set that includes the following system permissions:

- View Reports in Public Folders
- View Dashboards in Public Folders

**IMPORTANT:** These permissions will apply to all report and dashboard public folders, not just those that are part of the Klient package.

**2- Share Klient reports or dashboards folders.**
Using the **Share** option on a report or dashboard folder, a system administrator can individually control access to each folder:
![Share Folder (3).jpg](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMNW&feoid=00N1P00000A2Sfm&refid=0EM4z000005zHQI)

Additional information on reports sharing can be found in this [Salesforce help article](https://help.salesforce.com/s/articleView?id=sf.rd_folders_share_enhanced.htm&type=5).
