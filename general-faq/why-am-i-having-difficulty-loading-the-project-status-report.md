---
title: "Why am I having difficulty loading the Project Status Report?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000TWogCAG"
keywords: "project status report not loading, status report wont open, guest user license for report, site url custom setting, project status report error, report page blank, percent complete field set error, external status report broken, status report permissions"
---

# Why am I having difficulty loading the Project Status Report?

> Here are potential reasons why your **Project Status Report** might not load properly: - **The guest user isn’t assigned a Klient license:** Make sure the user trying to access the Project Status Report has a Klient lice

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000TWogCAG)*

---

## Question

Why am I having difficulty loading the Project Status Report?

## Answer

Here are potential reasons why your **Project Status Report** might not load properly:

- **The guest user isn’t assigned a Klient license:** Make sure the user trying to access the Project Status Report has a Klient license assigned to their Salesforce account.
- **The user doesn't have the appropriate permissions: **Verify that the user has **Read** Permission on the following objects:

  - Klient Project, including all Klient Project related fields
  - Account

- **The Site URL custom setting has not been defined:** You need to add your site URL in the **Project Settings** custom settings so that the Project Status Report URL diplays on the Project Details page.

  - Go to **Setup > Custom Settings > Project Settings > Manage > Edit** and add the URL under **Site URL**.

- **The Project Status Report field set includes % Complete:** Since this Klient Project field is already included in the Project Status Report header, adding it to the field set may cause some errors.

  - Go to **Setup > Object Manager > Klient Projects > Field Sets > Project Status Report** and remove **% Complete** from the field set.
