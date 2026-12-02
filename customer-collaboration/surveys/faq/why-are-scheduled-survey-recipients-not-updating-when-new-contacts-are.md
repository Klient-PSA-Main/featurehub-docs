---
title: "Why are Scheduled Survey recipients not updating when new Contacts are added?"
type: "FAQ"
feature: "Surveys"
category: "Customer Collaboration"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIgkCAG"
keywords: "survey recipients not created, new contact no survey, change data capture survey, account contact role survey, cdc setup, survey not sent to contact, missing survey recipient, scheduled survey new contact fix"
---

# Why are Scheduled Survey recipients not updating when new Contacts are added?

> You need to change the Data Capture for **Account** and **Account Contact Role**: 1. Navigate to Setup > Change Data Capture. 2. Under **Available Entities**, select **Account**, then click the right arrow to move it und

*FAQ · [Surveys](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIgkCAG)*

---

## Question

When I add a new Contact with the proper contact Role, Scheduled Survey recipients are not updated accordingly. How can I fix this?

## Answer

You need to change the Data Capture for **Account** and **Account Contact Role**:

1. Navigate to Setup > Change Data Capture.
2. Under **Available Entities**, select **Account**, then click the right arrow to move it under **Selected Entities**.
3. Repeat the previous step for **Account Contact Role**.
4. Click **Save**.

![Image_2021-09-15_10-06-00.png](https://krowsoftware--c.na152.content.force.com/sfc/servlet.shepherd/version/download/0684z00000BdCJd?asPdf=false&operationContext=CHATTER)

Once that is done, Survey Recipients will be automatically created for new contacts. To create the missing recipients for existing Contacts, edit or save the desired contact (we used the **Description **field for our testing) and the missing recipients will be created.
