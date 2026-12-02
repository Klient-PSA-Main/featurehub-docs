---
title: "Why Some Users Cannot See the New Project Button"
type: "FAQ"
feature: "New Project Page"
category: "Project Management"
published: "2026-02-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095YLKAY"
keywords: "new project button, permissions, permission set group, muting permission set, Klient PSA"
---

# Why Some Users Cannot See the New Project Button

> The New Project button visibility is controlled by the Create permission on the Krow__Project__c object.

*FAQ · [New Project Page](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095YLKAY)*

---

## Question

Why can't some users see the New Project button in Klient PSA?

## Answer

The New Project button visibility is controlled by the Create permission on the Krow__Project__c object. Klient PSA manages object permissions through its managed permission sets, not through profiles. To restrict project creation for specific users, create a custom Permission Set Group that includes Klient's out-of-the-box permission sets, then add a Muting Permission Set that mutes the Create permission on Krow__Project__c. Assign this custom Permission Set Group to users who should not create projects. Important: only mute the permissions explicitly instructed. Muting other object or field permissions can break Klient functionality.

FAQ article — see Question and Answer fields.
