---
title: "Why am I getting a connection error when trying to view the Workspace?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL26CAG"
keywords: "workspace will not load, refused to connect workspace, greyed out workspace, gantt not loading, workspace blank screen, clickjack error, visualforce refused to connect, trusted domains workspace, workspace connection error, cannot open workspace, gantt2 not displaying, krow.vf.force.com error"
---

# Why am I getting a connection error when trying to view the Workspace?

> When clickjack protection on Visualforce pages is enabled, your org's domain must be added to the list of trusted domains for Visualforce pages to display properly. This includes the **Gantt2** Visualforce lightning comp

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL26CAG)*

---

## Question

When I try to view the Workspace, the screen is greyed out and shows an error with the message ***krow.vf.force.com refused to connect***. What should I do?

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMId&feoid=00N1P00000A2Sfn&refid=0EM4z000005RRSM)

## Answer

When clickjack protection on Visualforce pages is enabled, your org's domain must be added to the list of trusted domains for Visualforce pages to display properly. This includes the **Gantt2** Visualforce lightning component that can be added to Klient Projects and Proposals Lightning pages.

1. Go to **Setup **> **Session Settings**.
2. Under **Clickjack Protection**, if both *clickjack protection for customer Visualforce pages* settings are checked, your Salesforce org domain name must be added to the list of trusted domains.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMId&feoid=00N1P00000A2Sfm&refid=0EM4z000005RRTK)

1. Under **Trusted Domains for Inline Frames**, click **Add Domain**.
2. Enter the domain of your Salesforce org and click **Save**.

  - Typically, your org domain looks like: https://*yourcompanyname*.lightning.force.com. It appeart in your browser's URL bar when you are logged into your Salesforce org.

3. Click **Save **again at the bottom of the **Session Settings** page.
