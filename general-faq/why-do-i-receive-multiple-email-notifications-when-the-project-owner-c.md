---
title: "Why do I receive multiple email notifications when the Project Owner changes?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkHPCA0"
keywords: "duplicate email notifications, two emails when project owner changes, receiving multiple ownership emails, project transfer duplicate email, why two notifications, owner change email spam, salesforce known issue emails, project assignment notification duplicate, repeated owner change emails"
---

# Why do I receive multiple email notifications when the Project Owner changes?

> When the Owner of a Klient Project changes, a Project Assignment is created for the new owner if that Project Resource did not previously have one. If the user performing the change checks the box to notify the new owner

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkHPCA0)*

---

## Question

Why do I receive several identical email notifications when a project's ownership is transferred to me?

## Answer

When the Owner of a Klient Project changes, a Project Assignment is created for the new owner if that Project Resource did not previously have one. If the user performing the change checks the box to notify the new owner, two email notifications are sent to the new owner. This is not the expected behavior and appears to be related to a known issue of the Salesforce platform that is currently being reviewed by the Salesforce team. [Click here](https://help.salesforce.com/s/issue?id=a028c00000qPxoJAAS) for more details.

Klient is actively monitoring the resolution of the Salesforce Known Issue. In the meantime, please understand that this issue is outside of Klient's control.

> **Note:** The duplicate notifications issue only occurs if the new owner did not previously have a Project Assignment on the project being transferred. If the new project owner already has a Project Assignment, only one notification is sent, as expected.
