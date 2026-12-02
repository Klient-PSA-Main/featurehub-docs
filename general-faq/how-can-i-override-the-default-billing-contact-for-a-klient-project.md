---
title: "How can I override the default Billing Contact for a Klient Project?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI5KCAW"
keywords: "change billing contact project, billing contact reverts, disable contact auto populated, primary contact overriding, billing contact wrong, set different billing contact, klient configuration contact setting, billing contact keeps changing, project contact automation, override billing contact"
---

# How can I override the default Billing Contact for a Klient Project?

> Upon creation, the **Billing Contact** field of a Klient Project is automatically populated with the **Primary Contact** of the related Account. This automation is always executed by the system, meaning that if you try t

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI5KCAW)*

---

## Question

How can I override the default Billing Contact for a Klient Project?

## Answer

Upon creation, the **Billing Contact** field of a Klient Project is automatically populated with the **Primary Contact** of the related Account. This automation is always executed by the system, meaning that if you try to modify the Billing Contact of a project, it will always revert back to the contact marked as the **Primary Contact** for the Account.

A System Administrator can disable this automation by going to **Setup **> **Custom Settings** > **Klient Configuration** > **Manage **> **Edit**, then checking the box next to **Disable Contact Auto Populated**.

When **Contact Auto Populated **is disabled, Klient no longer retrieves a default Billing Contact when new projects are created. Keep in mind that disabling **Contact Auto Populated** will not change the contacts already set for existing Klient Projects. It will, however, allow users to manually set a different contact on those projects.
