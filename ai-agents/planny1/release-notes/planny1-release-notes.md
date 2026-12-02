---
title: "PLANNY1 - Release Notes"
type: "Release Notes"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-10-07"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACUXKA4"
keywords: "PLANNY1, Agentforce project manager, Agentforce PSA agent, Agentforce portfolio management, Agentforce morning brief, Agentforce project health, Agentforce Klient PSA, AI project management agent, Salesforce Agentforce agent, project risk Agentforce"
---

# PLANNY1 - Release Notes

*Release Notes · [PLANNY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACUXKA4)*

---

Release Baseline — New

# PLANNY1

An Agentforce-native AI project manager agent that reads your live Klient PSA data and surfaces ranked, actionable project risks every morning before you have to go looking.

#### What's New

PLANNY1 is a new Agentforce-native AI agent built directly into Klient PSA that delivers automated daily portfolio briefs, attention item reports, and resource summaries drawn from your live project data. Project managers receive ranked, urgency-scored summaries every morning and evening so critical risks and blockers surface before they become problems. PLANNY1 responds to natural language queries and can scope its analysis to a single project, a team member, or the full portfolio.

### Key Capabilities

- **Automated Morning and Night Briefs** — Daily portfolio summaries delivered to Salesforce, email, and Slack, ranked by urgency so project managers start every day knowing what to act on first.
- **Attention Items on Demand** — Ranked list of overdue tasks, blocked work, escalated issues, and high-risk items for any project, with a specific recommended action for each.
- **Week Ahead Planning** — All tasks due in the next 7 days across every active project, grouped by project with blocking relationship flags.
- **Resource Briefs for Team Members** — Personal task brief scoped to each team member's assignments, with overdue alerts and dependency warnings.

![PLANNY 1 Agentforce agent morning brief showing project portfolio health summary with ranked urgent items in Klient PSA](https://klient.com/wp-content/uploads/2026/07/planny1-morning-brief-agentforce-portfolio-urgency-1.png)

#### Access

PLANNY1 is accessible wherever the klientPlannyAgent component is placed: App Launcher pages, Home pages, or directly on Project and Task record pages. The component's Agent API Name property selects the agent the chat talks to: set it to PLANNY1_NB.

#### 🚨 Upgrade Considerations 🚨

- **Klient PSA v51.4 or above is required.** Verify your installed version in Setup > Installed Packages before installing PLANNY1.
- **New permission set: Klient_PLANNY_1.** Assign to all users who should interact with PLANNY1 or receive scheduled briefs.
- **Agentforce bot template activation required.** The Planny_Agent_v1_Template must be activated in Agentforce Setup before the agent can respond to queries.
- **From PLANNY1 0.15.0.1, PLANNY1 is set up as PLANNY1_NB.** Create the agent from the [PLANNY1_NB Agent Script](https://drive.google.com/file/d/1rgZ_fxm6G4AtlR9gS7DifaOUU2ZdxSUv/view?usp=sharing), then publish and activate it in Agentforce Builder. The bot template applies to the legacy PLANNY1 agent. See the PLANNY1 Admin Guide.
- **Scheduled reports require Apex setup.** Morning (8am UTC) and night (6pm UTC) reports must be enabled by your Salesforce admin via Anonymous Apex. See the PLANNY1 Admin Guide for the schedule commands.

*Release Baseline*
