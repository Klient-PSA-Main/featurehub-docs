---
title: "Why do I see some custom settings modified by non-admin users?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLCGCA4"
keywords: "non-admin modified custom setting, who changed custom setting, project number custom setting, invoice number auto increment, last modified by user custom setting, custom setting changed by regular user, auto-increment number setting"
---

# Why do I see some custom settings modified by non-admin users?

> There are two Klient custom settings whose values can appear to be modified by non-admin users: 1. **Klient Configuration** contains a setting that stores the latest **Project Number**. Klient auto-increments this number

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLCGCA4)*

---

## Question

Some regular Klient users who don't have access to Setup appear to be the ones who last modified Klient Custom Settings. How is that possible?

## Answer

There are two Klient custom settings whose values can appear to be modified by non-admin users:

1. **Klient Configuration** contains a setting that stores the latest **Project Number**. Klient auto-increments this number when a new Klient Project is created, and the user who created the project will appear as the one who last modified the custom setting's value.

2. Similarly, **Klient Invoice** contains a setting that stores the latest **Invoice Number**. Klient auto-increments this number when a new Invoice is created, and the user who created the invoice will appear as the one who last modified the custom setting's value.
