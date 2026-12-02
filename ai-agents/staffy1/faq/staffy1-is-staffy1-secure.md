---
title: "STAFFY1 - Is STAFFY1 secure?"
type: "FAQ"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000evFh0AI"
keywords: ""
---

# STAFFY1 - Is STAFFY1 secure?

> STAFFY1 runs inside your Salesforce org with sharing and field-level security enforced, writes only after you approve, stores no secrets, runs on the Einstein Trust Layer, and is backed by Klient's SOC 2 Type 2 and DPA.

*FAQ · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000evFh0AI)*

---

## Question

Is STAFFY1 secure?

## Answer

STAFFY1 runs inside your Salesforce org with sharing and field-level security enforced, writes only after you approve, stores no secrets, runs on the Einstein Trust Layer, and is backed by Klient's SOC 2 Type 2 and DPA.

STAFFY1 runs entirely inside your own Salesforce org as a Salesforce Agentforce agent, so your data stays within your Salesforce trust boundary. It calls no external APIs and uses no third-party storage.

**It sees and changes only what you already can.** Every STAFFY1 class runs with sharing. The records it names in a reply are queried as you, and its writes run as you, with fields you cannot edit removed first. To calculate free hours and utilization the same way as the Resource Planner, it reads schedules, time off, holidays and work schedules in system context; the people, projects and tasks it shows are still limited to what you can see.

**Every write needs your approval.** Changes are previewed first and saved only after you confirm. Approving proposed assignments needs a confirmation code that STAFFY1's own preview generates for that exact set, so the agent cannot approve something you have not seen. The Salesforce audit trail attributes each change to the user who approved it; there is no service account performing writes.

Because STAFFY1 is built on Agentforce it inherits the Salesforce Einstein Trust Layer: prompts are grounded only in data you can access, and your data is not retained or used to train third-party AI models. STAFFY1 adds no custom objects or fields and stores no passwords, API keys or other secrets.

Klient maintains a SOC 2 Type 2 attestation and a Data Processing Addendum (DPA). STAFFY1 0.6.0.1 was scanned with Salesforce Code Analyzer and the Force.com Security Source Scanner. The underlying Salesforce platform is independently certified to SOC 2 and ISO 27001.

An administrator can also narrow what STAFFY1 shows with Agent Instructions. Treat that as a **scoping feature, not a security control**: record access stays governed by Salesforce sharing and field-level security, so where someone must not see a record, use sharing.
