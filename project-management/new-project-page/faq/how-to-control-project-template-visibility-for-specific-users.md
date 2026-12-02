---
title: "How to Control Project Template Visibility for Specific Users"
type: "FAQ"
feature: "New Project Page"
category: "Project Management"
published: "2026-11-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095ZxKAI"
keywords: "project templates, template visibility, organization, Klient PSA"
---

# How to Control Project Template Visibility for Specific Users

> Template visibility is controlled by the Organization field on the template's Klient Project, matched against the Organization on each user's Project Resource record. A public template with a blank Organization is shown 

*FAQ · [New Project Page](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095ZxKAI)*

---

## Question

How do I control which project templates are visible to specific users?

## Answer

Template visibility is controlled by the **Organization** field on the template's Klient Project and on each user's Project Resource record (Krow__Project_Resources__c). A public template (**Public Project Template** checked) whose Organization is blank is shown to every user. A public template with an Organization is shown only to users whose Project Resource record has the same Organization.

To make a template visible to all users, clear the **Organization** field on the template's Klient Project. To show it to one business unit or team, set the template's Organization to theirs and make sure Organization is filled in on those users' Project Resource records. A template with Public Project Template unchecked is shown only to its owner. This does not depend on your sharing settings, so no separate permission configuration is needed.

FAQ article — see Question and Answer fields.
