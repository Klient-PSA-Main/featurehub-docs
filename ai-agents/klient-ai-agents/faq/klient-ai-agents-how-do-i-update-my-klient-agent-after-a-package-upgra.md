---
title: "Klient AI Agents - How do I update my Klient agent after a package upgrade?"
type: "FAQ"
feature: "Klient AI Agents"
category: "AI Agents"
published: "2026-11-18"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eUKL0A2"
keywords: "update agent, upgrade agent, agent script, package upgrade, new version, commit version, activate agent, GUIDY1, PLANNY1, SCOPEY1, TOUCHY1, Agentforce Builder"
---

# Klient AI Agents - How do I update my Klient agent after a package upgrade?

> A package upgrade updates the agent’s code, but not the agent you created from its script. If the release note says the agent script changed, download the new script from the agent’s Admin Guide, paste it into a new vers

*FAQ · [Klient AI Agents](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eUKL0A2)*

---

## Question

How do I update my Klient agent after a package upgrade?

## Answer

GUIDY1, PLANNY1, SCOPEY1 and TOUCHY1 run on an agent script, and Salesforce doesn’t let an agent script ship inside a package. A package upgrade therefore updates the agent’s code, but not the agent you created from its script during setup. After each upgrade, read the release note of the new version. If it says the agent script changed: download the new script from the agent’s Admin Guide; in Setup, open Agentforce Agents, click your agent, then New Version; on the Script tab, replace the whole script with the new file, unchanged, and check that Errors shows 0; click Commit Version, then Activate. If the release note doesn’t mention the agent script, there is nothing to do. Keep the agent’s Developer Name as it is: the agent’s other parts find it by that name.

A package upgrade updates the agent’s code, but not the agent you created from its script. If the release note says the agent script changed, download the new script from the agent’s Admin Guide, paste it into a new version of the agent, then commit and activate it. Otherwise there is nothing to do.

**Why:** GUIDY1, PLANNY1, SCOPEY1 and TOUCHY1 run on an agent script, and Salesforce doesn't let an agent script ship inside a package. A package upgrade updates the agent's code, but not the agent you created from its script during setup.

**Where:** The Klient Feature Hub (logged in), then Salesforce, signed in as a **System Administrator**.

Using the Salesforce CLI instead? Download the CLI package from the agent's Admin Guide and follow its README.

1. After installing the new version of the agent's package, open its release note on the Feature Hub.
2. If the release note doesn't mention the agent script, stop here: the upgrade is complete.
3. Open the agent's Admin Guide and download the agent script for the new version.
4. In Salesforce, click the **gear icon** (top right) → **Setup**. In the **Quick Find** box, type **Agentforce Agents** and open it.
5. Click your agent, then **New Version**.
6. At the top of the builder, click **Script**.
7. Select all of the script (Ctrl+A, or Cmd+A on a Mac), delete it, and paste the whole new script. Don't change anything in it.
8. In the **Problems** panel at the bottom, check that **Errors** shows 0.
9. Click **Commit Version**.
10. Click **Activate**.

If the new version doesn't behave as expected, open the agent, pick the previous version in the version menu at the top, and click **Activate**.

Keep the agent's **Developer Name** as it is. The agent's window and actions find it by that name.
