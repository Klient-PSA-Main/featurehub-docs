---
title: "Why do I need to enter a verification code in Salesforce?"
type: "FAQ"
feature: "Jira Time Tracker"
category: "Jira"
published: "2026-05-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC9ZKAW"
keywords: "jira time tracker verification code, device flow authentication jira, why verification code jira salesforce"
---

# Why do I need to enter a verification code in Salesforce?

> Because the app runs inside a Jira panel and cannot use standard browser redirects, it uses a code-based verification you complete once in Salesforce.

*FAQ · [Jira Time Tracker](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC9ZKAW)*

---

## Question

Why do I need to enter a verification code in Salesforce?

## Answer

The Jira Time Tracker runs inside a Jira issue panel, which means it cannot redirect your browser to Salesforce for a standard login. Instead, it uses a method called Device Flow: the app generates a short code and a URL, you open that URL in Salesforce and enter the code, and Salesforce grants the app access to your account. This is a one-time step — after you complete it, your session is stored securely and refreshes automatically. You only need to go through verification again if you manually disconnect or your organization's session policy requires it.

Question: Why do I need to enter a verification code in Salesforce? Answer: The Jira Time Tracker runs inside a Jira issue panel, which means it cannot redirect your browser to Salesforce for a standard login. Instead, it uses a method called Device Flow: the app generates a short code and a URL, you open that URL in Salesforce and enter the code, and Salesforce grants the app access to your account. This is a one-time step — after you complete it, your session is stored securely and refreshes automatically. You only need to go through verification again if you manually disconnect or your organization's session policy requires it.
