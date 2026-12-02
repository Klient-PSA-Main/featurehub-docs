---
title: "What is the “Klient Admin” user (psusername+…@klient.com) in my Salesforce org, and can I deactivate it?"
type: "FAQ"
feature: "User Management"
category: "Klient PSA Basics"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dFvF0AU"
keywords: "Klient Admin user, psusername, Klient Support user, remove Klient user, deactivate Klient Admin"
---

# What is the “Klient Admin” user (psusername+…@klient.com) in my Salesforce org, and can I deactivate it?

> The Klient Admin user is for paid Professional Services work only. You can deactivate it once that work is finished, after checking scheduled jobs and dashboards.

*FAQ · [User Management](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dFvF0AU)*

---

## Question

What is the “Klient Admin” user (psusername+…@klient.com) in my Salesforce org, and can I deactivate it?

## Answer

If your company has bought paid services from Klient, such as a paid implementation or custom development, our Professional Services team will have asked you to create a System Administrator user for them. Its address looks like psusername+yourcompany@klient.com, and it usually appears as “Klient Admin”. This user is not needed to install or upgrade Klient PSA. Klient Support doesn’t need it for your cases either: when we need to look at something, we ask you to grant us temporary login access.

**Yes, you can deactivate it** once the paid work is finished. Before you do:

- **Scheduled jobs.** This user may have scheduled some of Klient’s background jobs while setting up your org. A scheduled job runs as the user who scheduled it, and it quietly stops once that user is deactivated. In Setup, search **Scheduled Jobs** and look at the **Submitted By** column. If any job shows Klient Admin, delete it and schedule it again under one of your own admins.
- **Dashboards.** A dashboard whose running user is deactivated shows no data. Check whether any dashboard runs as Klient Admin.
- **Freeze first if you want a safety net.** Salesforce doesn’t let you delete a user, only deactivate it. Go to **Setup > Users**, open the user and click **Freeze**. This blocks the login and can be undone in one click.
- **Free the licence.** Once the user is deactivated, remove its Klient licence under **Setup > Installed Packages > Manage Licenses**.

The [User Deactivation Checklist](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-psa-user-deactivation-checklist) covers each of these steps in full. If you buy paid services from us again, we may ask you to reactivate the user.

If your company has bought paid services from Klient, such as a paid implementation or custom development, our Professional Services team will have asked you to create a System Administrator user for them. Its address looks like psusername+yourcompany@klient.com, and it usually appears as “Klient Admin”. This user is not needed to install or upgrade Klient PSA. Klient Support doesn’t need it for your cases either: when we need to look at something, we ask you to grant us temporary login access.

**Yes, you can deactivate it** once the paid work is finished. Before you do:

- **Scheduled jobs.** This user may have scheduled some of Klient’s background jobs while setting up your org. A scheduled job runs as the user who scheduled it, and it quietly stops once that user is deactivated. In Setup, search **Scheduled Jobs** and look at the **Submitted By** column. If any job shows Klient Admin, delete it and schedule it again under one of your own admins.
- **Dashboards.** A dashboard whose running user is deactivated shows no data. Check whether any dashboard runs as Klient Admin.
- **Freeze first if you want a safety net.** Salesforce doesn’t let you delete a user, only deactivate it. Go to **Setup > Users**, open the user and click **Freeze**. This blocks the login and can be undone in one click.
- **Free the licence.** Once the user is deactivated, remove its Klient licence under **Setup > Installed Packages > Manage Licenses**.

The [User Deactivation Checklist](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-psa-user-deactivation-checklist) covers each of these steps in full. If you buy paid services from us again, we may ask you to reactivate the user.
