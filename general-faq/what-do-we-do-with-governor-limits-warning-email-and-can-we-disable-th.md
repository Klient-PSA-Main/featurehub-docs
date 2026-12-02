---
title: "What do we do with governor limits warning email and can we disable them ?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIFUCA4"
keywords: "apex cpu limit email, soql query limit warning, governor limit warning email, disable apex warning emails, number of soql queries warning, apex resource warnings, stop warning emails, too many soql queries, send apex warning emails, salesforce limit notification, aura operation warning, 59 out of 100 soql"
---

# What do we do with governor limits warning email and can we disable them ?

> Following certain actions, some users report getting a warning email similar to : *Operation: /aura By user/organization: xxxxxxxxxxxxxxxxx/xxxxxxxxxxxxxxxxx Caused the following Apex resource warnings: Krow:Number of SO

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIFUCA4)*

---

## Question

What do we do with governor limits warning email and can we disable them ?

## Answer

Following certain actions, some users report getting a warning email similar to :

*Operation: /aura

By user/organization: xxxxxxxxxxxxxxxxx/xxxxxxxxxxxxxxxxx

Caused the following Apex resource warnings:

Krow:Number of SOQL queries: 59 out of 100

(these emails can be disabled from the user detail page for this user)*

This is simply a warning that you are closing in on a governor limit. But its not rare that we are around 59 out 100 in SOQL.

Usually this gets worse if customer add any custom triggers and code that are counting against the same governor limits.
Per example, if you would make a trigger on Invoice Line Items, this would impact our governor limits while generating invoices.

For now no issue on your end yet, simply a warning.
If the value keeps getting closer to the 100 limit, then you should review the user action that led to this email and then see debug logs to see if any customization is interfering with Krow standard operations.

These emails can be disabled by going into your profile and unchecking "Send Apex Warning Emails"
