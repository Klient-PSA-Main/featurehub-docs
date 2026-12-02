---
title: "Why can't I assign the Klient User permission set group to a user?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000023RKAQ"
keywords: "permission set group failed, cannot assign permission set group, psg status not updated, permission set group error, muted permission set fix, assign users only to updated groups, permission set group stuck failed, fix psg status, permission group will not assign, update permission set group"
---

# Why can't I assign the Klient User permission set group to a user?

> If you go to **Setup > Permission Set Groups**, you should see that the status of the permission set group is **FAILED**. It needs to be updated before you can assign it to any user. A quick and easy way to do this is to

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000023RKAQ)*

---

## Question

I am trying to assign the **Klient User** permission set group to a user, but I am getting the following error message:

"You can assign users only to permission set groups that have a status of Updated."

How can I fix this?

## Answer

If you go to **Setup > Permission Set Groups**, you should see that the status of the permission set group is **FAILED**.

It needs to be updated before you can assign it to any user.

A quick and easy way to do this is to add a muted permission set into that permission set group, which will trigger a status update.

Once the status is set to **Updated**, you can delete the muted permission set ou just added, then assign the permission set group as desired.
