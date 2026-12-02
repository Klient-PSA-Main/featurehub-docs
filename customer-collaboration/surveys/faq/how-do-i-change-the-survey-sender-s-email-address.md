---
title: "How do I change the Survey sender's email address?"
type: "FAQ"
feature: "Surveys"
category: "Customer Collaboration"
published: "2026-10-15"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKZnCAO"
keywords: "survey from email, change survey email sender, generic survey sender, org wide email survey, survey reply-to address, survey configuration email, who sends the survey email, customize survey sender, surveys would stop emailing out, survey email not sending, survey sender organization-wide address"
---

# How do I change the Survey sender's email address?

> By default, Surveys are sent from the email address of the logged-in user who clicks the **Send** button. However, you can configure a generic email address to be used for all Surveys sent through Klient. **Before you st

*FAQ · [Surveys](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKZnCAO)*

---

## Question

How do I change the Survey sender's email address?

## Answer

By default, Surveys are sent from the email address of the logged-in user who clicks the **Send** button. However, you can configure a generic email address to be used for all Surveys sent through Klient.

**Before you start:** the address must be set up as an Organization-Wide Email Address and verified (**Setup > Organization-Wide Addresses**). Enter it in **Survey From Email** exactly as it appears there. If it does not match an organization-wide address, surveys are sent from the email address of the user who sends them. Nothing warns you when the address does not match: the survey still goes out, just from a different sender.

Here is how:

1. Go to **Setup**.
2. Enter **Custom Settings** in the Quick Find box.
3. Locate **Klient Configuration** in the list and click **Manage**.
4. Click **Edit**.
5. In the **Survey From Email** field, enter the desired email address.
6. Click **Save**.

> **Note:** The email address will be the same for all survey email sent from your environment. It is not a setting that users can define every time they send a survey.

> **Note:** Surveys sent automatically by the **Survey Scheduler** do not use this setting. Each schedule uses the sender selected in the Survey Scheduler wizard.

For more flexibility, a custom solution can be built using the **Survey API** and a flow. The Survey API has a variable to let you specify an OrgWideEmailAddressId to be used as the sender.
