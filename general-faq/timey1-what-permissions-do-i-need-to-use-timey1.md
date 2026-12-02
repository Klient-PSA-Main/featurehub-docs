---
title: "TIMEY1 - What permissions do I need to use TIMEY1?"
type: "FAQ"
feature: ""
category: ""
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJ7NKAW"
keywords: ""
---

# TIMEY1 - What permissions do I need to use TIMEY1?

> TIMEY1 needs two permission sets on top of your existing Klient PSA access: TIMEY Agent Permissions for the agent's capabilities, and Access Agentforce Default Agent for access to the agent itself.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJ7NKAW)*

---

You need **two** permission sets on top of your normal Klient PSA access:

- **TIMEY Agent Permissions** — grants Apex class access to the TIMEY1 invocable actions and controllers, including `Timey_RememberRule` and `Timey_RowEdit`, the classes behind personal rules and plain-English row changes.
- **Access Agentforce Default Agent** — grants access to the activated TIMEY1 agent itself. This is a standard Salesforce permission set, available once Agentforce is enabled in your org; find it in the Available list by that label.

Assigning only one is the most common access problem. With only the Agentforce permission set you can open TIMEY1 but its actions fail; with only TIMEY Agent Permissions you have the underlying capabilities but cannot reach the agent.

**It is assigned additively, never as a replacement.** TIMEY Agent Permissions grants Apex class access only — no agent access, no object permissions and no field permissions. It has to sit alongside your existing Klient PSA permission sets: without your normal Klient PSA data access, TIMEY1's queries come back empty and its writes fail.

**Using the packaged permission set?** There is nothing to do: it already includes `Timey_RememberRule` and `Timey_RowEdit`. If your org assigns its own copy of TIMEY Agent Permissions instead, add Apex class access to both classes to that copy.

The symptom tells you which part is missing:

- **Administrators can use TIMEY1, but you get "Sorry, I can't assist with that" or "No access to Einstein Copilot"** — TIMEY1's setup in your org is not complete. Your administrator confirms it with Klient.
- **The chat opens but the agent never replies** — the agent is not activated, or you have no Agentforce licence.
- **The agent replies, but every action says permission denied** — TIMEY Agent Permissions is not assigned.
- **Queries come back empty, or writes fail with object errors** — your underlying Klient PSA object or field access is missing. TIMEY1 grants none of its own.

Your administrator assigns it from **Setup > Permission Sets > TIMEY Agent Permissions > Manage Assignments**.
