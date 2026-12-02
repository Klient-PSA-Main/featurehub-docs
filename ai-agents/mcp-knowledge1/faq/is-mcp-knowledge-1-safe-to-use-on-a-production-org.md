---
title: "Is MCP Knowledge 1 safe to use on a production org?"
type: "FAQ"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-06-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZEDKA4"
keywords: "MCP Knowledge1 production safe, no hard delete, archive Knowledge article, field-level security, runs as signed-in user, Salesforce Knowledge governance"
---

# Is MCP Knowledge 1 safe to use on a production org?

> Yes. MCP Knowledge 1 is read and write only with no hard delete, archives to retire articles, and runs as you with your field-level security and sharing.

*FAQ · [MCP Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZEDKA4)*

---

## Question

Is MCP Knowledge 1 safe to use on a production org?

## Answer

Yes. MCP Knowledge 1 is read and write only, with no hard delete; retiring an article is done by archiving it, which is reversible, rather than destroying data. Every operation runs as you, the signed-in user, so it is bound by your field-level security and sharing and can only do what you could do by hand. It uses standard Lightning Knowledge fields and the supported publish, version, and archive flows, so it respects the governance Knowledge already enforces. As of version 1.0.1, publishing and archiving use the Salesforce Knowledge Management REST API instead of anonymous Apex, so they need no execute-anonymous access and no Author Apex permission — just your standard Knowledge permissions. For example, archiving an outdated article retires it from your channels while keeping the version history intact.

Question: Is MCP Knowledge 1 safe to use on a production org? Answer: Yes. MCP Knowledge 1 is read and write only, with no hard delete; retiring an article is done by archiving it, which is reversible, rather than destroying data. Every operation runs as you, the signed-in user, so it is bound by your field-level security and sharing and can only do what you could do by hand. It uses standard Lightning Knowledge fields and the supported publish, version, and archive flows, so it respects the governance Knowledge already enforces. As of version 1.0.1, publishing and archiving use the Salesforce Knowledge Management REST API instead of anonymous Apex, so they need no execute-anonymous access and no Author Apex permission — just your standard Knowledge permissions. For example, archiving an outdated article retires it from your channels while keeping the version history intact.
