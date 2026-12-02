---
title: "STAFFY1 - New Agentforce Builder - Release Notes - 0.6.0"
type: "Release Notes"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ev4P0AQ"
keywords: ""
---

# STAFFY1 - New Agentforce Builder - Release Notes - 0.6.0

> STAFFY1 now runs on the new Agentforce Builder. One agent script replaces the agent template and its 14 topics, so an upgrade means loading the new script, not removing and re-adding topics.

*Release Notes · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ev4P0AQ)*

---

Release 0.6.0 — Update

# STAFFY1: New Agentforce Builder

STAFFY1 now runs on the new Agentforce Builder. One agent script replaces the agent template and its 14 topics, so an upgrade means loading the new script, not removing and re-adding topics.

- The script comes from the Klient Feature Hub. Paste it into Agentforce Builder, or deploy it with the Salesforce CLI.
- The 14 topics are now 14 subagents with the same names, backed by the same 30 actions.
- The chat component calls the agent by the same name, STAFFY1, so pages that already show STAFFY need no change.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** load the STAFFY1 0.6.0.1 agent script, then commit and activate it, using the Salesforce CLI on 0.3.0.1 or earlier so it becomes a new version of your existing agent.
- **Admin action:** give every STAFFY1 user the agent's generated STAFFY1 permission set and Access Agentforce Default Agent, alongside STAFFY1 Agent Access.
- **Admin action:** turn on Einstein Bots under Setup → Einstein Bots if it is off, because activating the agent fails without it.

*Learn more: [STAFFY1 Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2bBKAS) (Steps 4, 5 and 11) and [STAFFY1 Agent Script Files](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000esuX0AQ)*

*Release 0.6.0*
