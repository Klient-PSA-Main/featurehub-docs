---
title: "STAFFY1 - What permissions do I need to use STAFFY1?"
type: "FAQ"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000evE50AI"
keywords: ""
---

# STAFFY1 - What permissions do I need to use STAFFY1?

> STAFFY1 needs three permission sets on top of your Klient PSA access: STAFFY1 Agent Access, Access Agentforce Default Agent, and the STAFFY1 agent's own generated permission set.

*FAQ · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000evE50AI)*

---

## Question

What permissions do I need to use STAFFY1?

## Answer

Three permission sets on top of your Klient PSA access: STAFFY1 Agent Access, Access Agentforce Default Agent, and the STAFFY1 agent's own generated permission set.

You need **three** permission sets on top of your normal Klient PSA access and license:

- **STAFFY1 Agent Access** — grants Apex class access to STAFFY1's actions and chat component.
- **Access Agentforce Default Agent** — a standard Salesforce permission set, available once Agentforce is enabled in your org.
- **The STAFFY1 agent's own permission set** — Salesforce generates it when the agent is created, and it grants access to the agent itself. Its label is STAFFY1 followed by a generated number and the word Permissions.

**They are assigned additively, never as a replacement.** STAFFY1 Agent Access grants no object or field permissions. Without your normal Klient PSA data access, STAFFY1's queries come back empty and its writes fail.

The symptom tells you which part is missing:

- **Administrators can use STAFFY1, but you get "Sorry, I can't assist with that" or "No access to Einstein Copilot"** — one of the three permission sets is missing, most often the agent's own.
- **The chat opens but the agent never replies** — the agent is not activated, or was activated only a moment ago.
- **The agent replies, but every action fails** — STAFFY1 Agent Access is not assigned.
- **Replies come back with no resources or projects** — your Klient PSA license or record access is missing. STAFFY1 grants none of its own.

Your administrator assigns them under **Setup > Users > Users > your user > Permission Set Assignments**. Every step is in the STAFFY1 Admin Guide.
