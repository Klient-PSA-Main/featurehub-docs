---
title: "TOUCHY1 - What permissions do I need to use TOUCHY1?"
type: "FAQ"
feature: "TOUCHY1"
category: "AI Agents"
published: "2026-08-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aa8fKAC"
keywords: "TOUCHY1, customer success AI agent, Agentforce for customer success, AI meeting prep, meeting follow-up email, transcript to action items, meeting reminder email, Klient PSA AI copilot, CSM copilot, Agentforce employee agent"
---

# TOUCHY1 - What permissions do I need to use TOUCHY1?

> TOUCHY1 requires two permission sets on top of your existing Klient PSA access: TOUCHY for the agent's capabilities, and Agentforce Agent TOUCHY1 Permissions for access to the agent itself.

*FAQ · [TOUCHY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aa8fKAC)*

---

## Question

TOUCHY1 - What permissions do I need to use TOUCHY1?
## Answer

You need two permission sets on top of your normal Klient PSA access. TOUCHY (API name KPSA002__TOUCHY) grants the agent's capabilities: the TOUCHY1 custom fields and the Apex classes behind its actions. Access Agentforce Default Agent grants access to the activated TOUCHY1 agent itself — it is a standard Salesforce permission set, available once Agentforce is enabled in your org, so find it in the Available list by that label. Assigning only one is the most common access problem: with only the Agentforce permission set you can open TOUCHY1 but its actions fail; with only TOUCHY you have the underlying capabilities but cannot reach the agent. Neither grants base object access or tab and app visibility, so both are added on top of your existing Klient PSA access rather than replacing it. Your administrator assigns them from Setup > Users > [your user] > Permission Set Assignments > Edit Assignments.

You need **two** permission sets on top of your normal Klient PSA access:

- **TOUCHY** (API name `KPSA002__TOUCHY`) — grants the agent's capabilities: the TOUCHY1 custom fields and the Apex classes behind its actions.
- **Access Agentforce Default Agent** — grants access to the activated TOUCHY1 agent itself. This is a standard Salesforce permission set, available once Agentforce is enabled in your org; find it in the Available list by that label.

Assigning only one is the most common access problem. With only the Agentforce permission set you can open TOUCHY1 but its actions fail; with only TOUCHY you have the underlying capabilities but cannot reach the agent.

Neither permission set grants base object access or tab and app visibility, so both are added *on top of* your existing Klient PSA access rather than replacing it. Your administrator assigns them from **Setup > Users > [your user] > Permission Set Assignments > Edit Assignments**.
