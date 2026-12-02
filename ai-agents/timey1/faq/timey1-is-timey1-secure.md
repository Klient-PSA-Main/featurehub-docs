---
title: "TIMEY1 - Is TIMEY1 secure?"
type: "FAQ"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATyPKAW"
keywords: "Salesforce Timesheet, AI Timesheet Assistant"
---

# TIMEY1 - Is TIMEY1 secure?

> TIMEY1 runs inside your Salesforce org with sharing and field-level security enforced, stores no secrets, runs on the Einstein Trust Layer, and is backed by Klient's SOC 2 Type 2, DPA, pen test, and AgentExchange securit

*FAQ · [TIMEY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATyPKAW)*

---

## Question

Is TIMEY1 secure?

## Answer

TIMEY1 runs entirely inside your own Salesforce org as a Salesforce Agentforce agent, so your data stays within your Salesforce trust boundary. TIMEY1 only ever sees and changes what the signed-in user is already allowed to see and change: all of its code runs with Salesforce sharing rules and field- and object-level security enforced in the user's own context. When it logs or submits time, it uses Klient PSA's standard timesheet and approval logic, and it reads only the user's own Salesforce events plus any calendar you've connected through Klient PSA. Because TIMEY1 is built on Agentforce, it inherits the Salesforce Einstein Trust Layer: prompts are grounded only in data the user can access, and your data is not retained or used to train the third-party AI models. TIMEY1 stores only your preferences and working state in Salesforce; it stores no passwords, API keys, or other secrets. Personal rules you ask TIMEY1 to remember are kept in a private Salesforce File named TIMEY Preferences.txt, owned by you and attached to no record; other users cannot find or open it, though a system administrator who has the file's Id can, as with any Salesforce file. Klient maintains a SOC 2 Type 2 attestation and a Data Processing Addendum (DPA), TIMEY1 has passed an independent penetration test, and it has completed the Salesforce AgentExchange security review. The underlying Salesforce platform is independently certified to SOC 2 and ISO 27001. An administrator can additionally narrow which projects TIMEY1 will suggest and record time against, using the Agent Instructions field in Klient PSA, and a user's personal rules can only narrow further, never loosen what the administrator set. Treat that as a scoping feature rather than a security control: it shapes what the agent offers and acts on, while access to the records themselves stays governed by Salesforce sharing and field-level security. Where you need someone not to reach a record at all, use a sharing rule, not an exclusion.

TIMEY1 runs entirely inside your own Salesforce org as a Salesforce Agentforce agent, so your data stays within your Salesforce trust boundary.

TIMEY1 only ever sees and changes what the signed-in user is already allowed to see and change: all of its code runs with Salesforce sharing rules and field- and object-level security enforced in the user's own context. When it logs or submits time it uses Klient PSA's standard timesheet and approval logic, and it reads only the user's own Salesforce events plus any calendar you have connected through Klient PSA.

**TIMEY1 also writes to project and task records**, not only time entries — creating projects and tasks, and updating their fields. Those writes run under the same sharing and field-level security as everything else, and the Salesforce audit trail attributes them to the user who confirmed them. There is no service account performing writes.

Because TIMEY1 is built on Agentforce it inherits the Salesforce Einstein Trust Layer: prompts are grounded only in data the user can access, and your data is not retained or used to train the third-party AI models. TIMEY1 stores only your preferences and working state in Salesforce — no passwords, API keys, or other secrets.

**Personal rules are kept in a private file.** If you ask TIMEY1 to remember rules, it keeps them in a Salesforce File named `TIMEY Preferences.txt`, owned by you and attached to no record. Other users cannot find or open it, and TIMEY1 will not show one person's rules to another. As with any Salesforce file, a system administrator who has the file's Id can open it.

Klient maintains a SOC 2 Type 2 attestation and a Data Processing Addendum (DPA), TIMEY1 has passed an independent penetration test, and it has completed the Salesforce AgentExchange security review. The underlying Salesforce platform is independently certified to SOC 2 and ISO 27001.

An administrator can additionally narrow which projects TIMEY1 will suggest and record time against, using the Agent Instructions field in Klient PSA, and a user's personal rules can only narrow further, never loosen what the administrator set. Treat that as a **scoping feature rather than a security control**: it shapes what the agent offers and acts on, while access to the records themselves stays governed by Salesforce sharing and field-level security. Where you need someone not to reach a record at all, use a sharing rule, not an exclusion.
