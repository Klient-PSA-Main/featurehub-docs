---
title: "TOUCHY1 - How do I control TOUCHY1's tone and signature?"
type: "FAQ"
feature: "TOUCHY1"
category: "AI Agents"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aa73KAC"
keywords: "TOUCHY1, customer success AI agent, Agentforce for customer success, AI meeting prep, meeting follow-up email, transcript to action items, meeting reminder email, Klient PSA AI copilot, CSM copilot, Agentforce employee agent"
---

# TOUCHY1 - How do I control TOUCHY1's tone and signature?

> Use the Agent Instruction fields on Project, Task, Project Assignment, and Project Resource; Task-level wins.

*FAQ · [TOUCHY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aa73KAC)*

---

## Question

How do I control TOUCHY1's tone and signature?

## Answer

You steer TOUCHY1's tone, your sign-off name, and your account or project guidance with the Agent Instructions field, which exists in three places: on the Task (Details tab) for a single meeting, on the Project (Configuration tab) for a whole engagement, and on the TOUCHY1 agent resource for your global defaults. TOUCHY1 uses the first place that has rules — Task first, then Project, then the agent resource — and never combines them. On the Task and Project, wrap your rules in a TOUCHY1: { ... } block; on the agent resource, write them as plain text, and those are also the rules that apply in standalone mode. The same field controls more than wording: name the sections you want in your meeting minutes (the default is Summary, Decisions, Next Steps, Details), turn support case data back on in meeting prep briefs (it is off by default), and name a custom task status field with "task status field: Delivery_Status__c" for single-task status updates. See section 2, Writing Agent Instructions, in the TOUCHY1 Admin Guide for tested examples.

You steer TOUCHY1's tone, your sign-off name, and your account or project guidance with the **Agent Instructions** field, which exists in three places: on the Task (Details tab) for a single meeting, on the Project (Configuration tab) for a whole engagement, and on the TOUCHY1 agent resource for your global defaults.

TOUCHY1 uses the first place that has rules — Task first, then Project, then the agent resource — and never combines them. On the Task and Project, wrap your rules in a `TOUCHY1: { ... }` block; on the agent resource, write them as plain text. Those agent-resource rules are also the ones in force in standalone mode, where there is no task or project above them.

The same field controls more than wording:

- **Meeting minutes sections** — the default is Summary, Decisions, Next Steps, Details. Name a different set, or restore the Customer Success shape (Account Snapshot, Risks & Issues, Call Attendance & Roles, CRM Next Step).
- **Support case data** — off by default in meeting prep briefs; turn it back on here, or just ask for it in chat.
- **Your own task status field** — `task status field: Delivery_Status__c` targets a custom field for single-task status updates.

See [**2. Writing Agent Instructions**](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZxNKAW#instructions) in the TOUCHY1 Admin Guide for tested examples.
