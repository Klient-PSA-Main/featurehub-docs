---
title: "Why are some users not receiving email notifications?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI55CAG"
keywords: "emails not sending, approval email not received, user not getting notifications, verified email address, unverified email salesforce, notification email missing, why no email approval, user verified email field, email not delivered to users, some users no email"
---

# Why are some users not receiving email notifications?

> There could be many reasons for an automated email not to be sent as expected. One of them is that Salesforce requires the sender of an email – in this casem the user who triggers the automatic email notification – to ha

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI55CAG)*

---

## Question

Automatic email notifications such as approval requests are typically sent as expected, but some specific users do not receive them. How can I fix this?

## Answer

There could be many reasons for an automated email not to be sent as expected. One of them is that Salesforce requires the sender of an email – in this casem the user who triggers the automatic email notification – to have a valid, verified email address on their account, otherwise Salesforce will not send the email.

The verification of a user's email address usually happens when they first logs into Salesforce. In some cases, though, a user may end up with an unverified email address. A System Administrator can create a Users list view or report and check the field **User Verified Email** to ensure that all active users have a verified email address.
