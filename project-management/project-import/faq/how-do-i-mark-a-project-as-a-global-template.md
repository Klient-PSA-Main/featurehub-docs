---
title: "How do I mark a project as a Global Template?"
type: "FAQ"
feature: "Project Import"
category: "Project Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRAT0A2"
keywords: "global template, mark project as template, project template checkbox, public project template, task template checkbox, share project template, CloneTemplateProjectAPI template"
---

# How do I mark a project as a Global Template?

> Klient PSA has no Global Template setting: to make a project available as a template, check Project Template (Krow__Project_Template__c) in the Configuration section of the Klient Project, and also check Public Project T

*FAQ · [Project Import](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRAT0A2)*

---

## Question

How do I mark a project as a Global Template?

## Answer

Klient PSA has no Global Template setting: to make a project available as a template, check **Project Template** (Krow__Project_Template__c) in the **Configuration** section of the Klient Project, and also check **Public Project Template** (Krow__Public_Project_Template__c) so that other users can use it.

To reuse only the project’s tasks in other projects, check **Task Template** (Krow__Task_Template__c). These checkboxes only decide which projects Klient PSA lists as templates, for example in the **Project Import Wizard**. The **CloneTemplateProjectAPI** Apex action accepts the Id of any Klient Project, whether or not they are checked.

For example, to share an Onboarding project with your whole team, edit it, check **Project Template** and **Public Project Template**, and click **Save**. If the project has an **Organization**, only users whose Project Resource belongs to that Organization see it.

Learn more in [Project and Task Templates](https://krowsoftware.my.site.com/featurehub/article?urlName=Project-and-Task-Templates) and [Clone Template Project API](https://krowsoftware.my.site.com/featurehub/article?urlName=Clone-Template-Project-API).

Question: How do I mark a project as a Global Template? Answer: Klient PSA has no Global Template setting: to make a project available as a template, check Project Template (Krow__Project_Template__c) in the Configuration section of the Klient Project, and also check Public Project Template (Krow__Public_Project_Template__c) so that other users can use it. To reuse only the project’s tasks in other projects, check Task Template (Krow__Task_Template__c). These checkboxes only decide which projects Klient PSA lists as templates, for example in the Project Import Wizard. The CloneTemplateProjectAPI Apex action accepts the Id of any Klient Project, whether or not they are checked. For example, to share an Onboarding project with your whole team, edit it, check Project Template and Public Project Template, and click Save. If the project has an Organization, only users whose Project Resource belongs to that Organization see it. Learn more in Project and Task Templates (https://krowsoftware.my.site.com/featurehub/article?urlName=Project-and-Task-Templates) and Clone Template Project API (https://krowsoftware.my.site.com/featurehub/article?urlName=Clone-Template-Project-API).
