---
title: "Why Template Fields Are Not Copying to New Projects"
type: "FAQ"
feature: "New Project Page"
category: "Project Management"
published: "2026-02-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095bZKAQ"
keywords: "project template, fields not copying, Project_Clone, field set, Klient PSA"
---

# Why Template Fields Are Not Copying to New Projects

> Only fields included in the Project_Clone field set on Krow__Project__c are copied from the template to the new project.

*FAQ · [New Project Page](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095bZKAQ)*

---

## Question

Why are some fields from my project template not copying to the new project?

## Answer

Only fields included in the Project_Clone field set on Krow__Project__c are copied from the template to the new project. Navigate to Setup → Object Manager → Klient Project → Field Sets → Project_Clone and add any missing fields. Note that values entered directly on the New Project form always override template values for fields that appear on both. Fields that are not visible on the New Project form can still be inherited from the template if they are included in the Project_Clone field set.

FAQ article — see Question and Answer fields.
