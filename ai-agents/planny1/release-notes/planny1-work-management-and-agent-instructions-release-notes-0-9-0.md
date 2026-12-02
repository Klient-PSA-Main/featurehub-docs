---
title: "PLANNY1 - Work Management and Agent Instructions - Release Notes - 0.9.0"
type: "Release Notes"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-08-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B9CrKAK"
keywords: "PLANNY1, Agentforce project manager, Agentforce create project, bulk task update, project assignment, Agentforce agent instructions, plain English agent rules, agent instruction date expressions, custom status field mapping, check agent instructions, AI project management agent, Klient PSA"
---

# PLANNY1 - Work Management and Agent Instructions - Release Notes - 0.9.0

> PLANNY1 0.9.0 lets the agent create and update project work by request, and lets you bound what it may see and change with plain-English rules on your own Klient PSA records.

*Release Notes · [PLANNY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B9CrKAK)*

---

Release 0.9.0

# PLANNY1: Work Management and Agent Instructions

**What changed:** Two things, and they belong together. PLANNY1 no longer only reports on your portfolio — it can change it, creating and updating project work on request. And because it can now write, you can bound exactly what it is allowed to see and touch, using plain-English rules written on your own Klient PSA records.

- **Create and update work by asking.** Create a project with its first tasks and its team in a single request. Update any field on a project or task by the label you read on the record page — your own custom fields included. Close out a whole set of tasks in one bulk change rather than task by task. Assign someone while creating or updating, hand a task over so a new owner takes it on, or take someone off a task or the whole project.
- **Bound what the agent may see and change.** Plain-English rules on a task, a project, or the PLANNY1 agent's own resource record restrict which records the agent can surface and write to. They are enforced before the agent sees any data, so an excluded project cannot be reached even by naming it directly — and writes follow the same rules as reads.
- **Write those rules the way you would say them.** *"Exclude projects that are in pipeline status"* and *"Only show billable projects"* are understood directly, and rules can refer to time — *ending in the next 30 days*, *last 60 days*, *year to date*, *overdue*. A line that cannot be turned into a rule is handed to the agent as guidance instead of quietly compiling into a rule that matches nothing.
- **Point it at your own fields, and ask when something looks wrong.** If your org tracks project state or health on its own picklist rather than the packaged one, name it and every brief, portfolio answer and rule follows it. And PLANNY1 can now report how it actually read your configuration — which lines became rules, which did not, and which field each resolved to — so a directive that is not behaving can be diagnosed by asking rather than by reading logs.

#### 🚨 Upgrade Considerations 🚨

- **Remove every topic from the agent and add them all back.** This is the one step that is easy to miss and breaks everything quietly. Upgrading the package does not refresh topics already attached to your agent — each keeps the instructions it had when it was first added, so the agent carries on behaving like the version it was built on. Remove and re-add all of the following, then commit a new version and activate it:

  - Agent Instructions
  - Attention Items
  - Bulk Update Tasks
  - Check Agent Instructions
  - Create Project
  - Create Task
  - Get Daily Brief
  - Get Week Ahead
  - PM Portfolio
  - Project Health
  - Resource Brief
  - Update Project
  - Update Task

That is 13 topics covering 15 actions. **Check Agent Instructions** is the newest, so on an older agent it will not be there to remove — add it alongside the rest. If your agent is maintained for you, raise a support case and ask for the topics to be refreshed after the upgrade.
- **Klient PSA 51.11 or above is now required** (previously 51.4). Confirm your version under **Setup → Installed Packages** before upgrading PLANNY1.
- **PLANNY1 can now write to your records.** Every write is confirmed before it runs and nothing is ever deleted, but if the agent should only reach part of your portfolio, configure Agent Instructions before rolling the upgrade out to users.
- **Assignment directives behave differently.** If you already use an *assign tasks to* directive, re-read it. It now names a **default** assignee used when a request does not say who the work is for — it no longer refuses an explicitly named person. And where both a project and the agent resource carry the directive, the project's own now wins outright instead of being combined with the agent's.
- **If your org does not use the packaged status or health fields, review your instructions.** Until now PLANNY1 read the Klient PSA fields and nothing else, so an org tracking project state on its own picklist was being filtered on a field it does not use. You can now name your own field for project status, task status, health and dates, and declare which values count as closed. An override that does not resolve to a real field is ignored and the packaged default stands, so a typo cannot break your answers.
- **The Planny Home page is no longer part of the package.** Orgs that already have it keep it — removing a page from a later version does not remove it from an existing installation. New installations place the chat component on whichever App, Home or record page suits them.
- **Changes are attributed to the person who asked.** PLANNY1 writes on the user's behalf, so the Salesforce audit trail records that user's name and timestamp on the affected records. There is no service account performing writes.

**Learn more:** [PLANNY1 Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACZNKA4)

*Release 0.9.0 — Released August 23, 2026*
