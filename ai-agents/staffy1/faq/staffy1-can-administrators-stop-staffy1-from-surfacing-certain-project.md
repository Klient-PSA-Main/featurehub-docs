---
title: "STAFFY1 - Can administrators stop STAFFY1 from surfacing certain projects or resources?"
type: "FAQ"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2o5KAC"
keywords: "STAFFY1 agent instructions, data exclusions, AI governance, restrict agent data, admin constraints, Agentforce governance"
---

# STAFFY1 - Can administrators stop STAFFY1 from surfacing certain projects or resources?

> Yes. Administrators can configure standing constraints that exclude specific projects, tasks, resources, or timesheet rows from every answer STAFFY1 gives, enforced inside the actions rather than in the conversation.

*FAQ · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2o5KAC)*

---

## Question

Can administrators stop STAFFY1 from surfacing certain projects or resources?

## Answer

Yes. Administrators can set Agent Instructions that exclude specific projects, tasks, resources or timesheet rows from every answer STAFFY1 gives, enforced inside the actions rather than in the conversation.

**Yes.** Administrators can set standing constraints, called Agent Instructions, that exclude specific data from every answer STAFFY1 gives, organisation-wide.

Constraints can target:

- **Projects** — by name, status, health or billable flag.
- **Tasks** — specific tasks, or tasks with a given status.
- **Resources** — specific people.
- **Timesheet rows** — which rows count when actual or logged hours are added up, for example billable or approved rows only.

**Enforcement happens inside the actions, not in the conversation.** A user cannot rephrase a question, ask about the excluded project directly, or request a portfolio-wide report to get around a constraint. Instructions are read in system context, so they hold even for users whose own record access is narrower. STAFFY1 does not disclose the instruction text and does not tell users that filtering occurred.

Constraints are written in the Agent Instructions field: agent-wide on STAFFY1's own resource record, or scoped to one project on that project's own record, where a rule can also target that project's tasks and resources. Write them inside a `STAFFY1: { }` block, because the field is shared with other Klient agents. Nothing is excluded until an administrator configures it, so a new installation applies no additional filtering.

**This is separate from Salesforce sharing**, which still applies underneath. A user always sees only the projects, tasks and resources their Klient PSA access allows; Agent Instructions narrow that further, never widen it. Because constraints affect every user, test them in a sandbox before rollout.
