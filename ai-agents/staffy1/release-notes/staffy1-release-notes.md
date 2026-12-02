---
title: "STAFFY1 - Release Notes"
type: "Release Notes"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2UjKAK"
keywords: "STAFFY1, AI resource management, Salesforce resource management, Agentforce resource planning, PSA capacity planning, resource utilization Salesforce, staffing gaps, resource matching, Klient PSA agent"
---

# STAFFY1 - Release Notes

> STAFFY1 is an AI resource-management agent for Klient PSA built on Salesforce Agentforce. It reads live capacity, finds staffing gaps, proposes best-fit resources with reasoning, and writes assignments only after explici

*Release Notes · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2UjKAK)*

---

Release Baseline — New

# STAFFY1

An AI resource-management agent for Klient PSA that reads live capacity, proposes best-fit staffing, and writes assignments only after you approve them.

#### What's New

STAFFY1 is a conversational resource-management agent for Klient PSA, built on Salesforce Agentforce. Ask it who is available, where your staffing gaps are, and who should take an open task, and it answers from live schedule data rather than an overnight snapshot. It can also make the change for you: book hours, staff a project, raise a resource request, or create the assignment, always previewing the change first and writing only after your explicit approval.

### Key Capabilities

- **Capacity in plain language** — Ask who is available, at capacity, or over-allocated for any week — or across any window up to 13 weeks — and filter by role, status, free hours, or utilization threshold without building a report. Multi-week answers rank on what a person can sustain *every* week, not on a window total that one idle week can flatter.
- **Staffing gaps with a suggested next action** — Every flagged task on In Progress projects is classified as at risk, under-staffed, or over-staffed by exact hour comparison, grouped by project.
- **Best-fit matching with reasoning** — Proposes a resource per open task scored on free hours, role, skills, and project history, and never proposes anyone already at or above 100%. Match works on tasks that already exist and needs a scope — a task, a project, or an explicit "every open task".
- **Sourcing before the work exists** — State a headcount and an hours total, such as "2 Project Managers for 6 weeks, 240 hours total", and STAFFY derives the per-person weekly share and names who can sustain it every week of the window — saying so plainly when fewer people qualify than you asked for.
- **Approval-gated writes** — Booking hours, staffing a project, and creating assignments all preview first and require your explicit confirmation before anything is saved.

![STAFFY1 chat panel returning a weekly capacity table with utilization percentage, planned hours, free hours, and status per resource](https://klient.com/wp-content/uploads/2026/08/staffy1-weekly-capacity-scan-utilization-free-hours-status.png)

#### Access

Open the **STAFFY** chat component wherever your administrator has placed it, then tap a starter action or type your question. Ask **"what can you do"** to see the starter actions.

#### Upgrade Considerations

- **New permission set: STAFFY1 Agent Access (Staffy1_Agent_Access)** — Assign it to every user who should use STAFFY. Without it the agent cannot run any of its actions.
- **Field access is a separate step** — The permission set grants Apex class access only. Give administrators read and edit access to **Agent Instructions** (`Krow__Agent_Instructions__c`) on Klient Resource and Klient Project if you plan to configure standing constraints.
- **The chat component is not placed automatically** — Add the **STAFFY** component to an app page, Home page, record page, or tab so users can reach it.
- **Optional standing constraints** — STAFFY honors administrator-configured Agent Instructions that exclude data from every answer. Nothing is excluded until you configure them, so review whether your org needs any before rollout.

*Release Baseline*
