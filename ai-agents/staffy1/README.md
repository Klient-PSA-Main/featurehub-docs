# STAFFY1

**Category:** AI Agents · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=STAFFY1)

> Meet STAFFY1, the Agentforce resource-management agent for Klient PSA that scans capacity, finds staffing gaps, proposes best-fit resources with reasoning, and writes assignments only after you approve them.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [eLearning](#elearning) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 4 |
| [FAQ](#faq) | 11 |

## Feature Spotlight

- [STAFFY1: AI Resource Management Assistant for Salesforce](feature-spotlight.md) — Meet STAFFY1, the Agentforce resource-management agent for Klient PSA that scans capacity, finds staffing gaps, proposes best-fit resources with reasoning, and 

## Quick Start Guide

- [STAFFY1 - Quick Start Guide](quick-start.md) — Get started with STAFFY1, the AI resource-management assistant in Klient PSA: check capacity, find and fill staffing gaps, book and change scheduled hours, staf

## eLearning

- [STAFFY1 - eLearning](elearning.md) — Interactive course on STAFFY1, the AI resource-management agent: how the chat behaves, reading capacity correctly (planned versus actual, active projects, sever

## Feature Reference

- [STAFFY1 - Feature Reference](feature-reference.md) — Complete reference for STAFFY1, the AI resource-management assistant for Klient PSA: 26 sub-features across the chat interface, capacity and trends, staffing ga

## Admin Guide

- [STAFFY1 - Admin Guide](admin-guide.md) — Admin setup guide for STAFFY1 0.6.0.1, the AI resource-management agent: verify Klient PSA, Agentforce and Einstein Bots, install the KPSA004 package, assign Kl

## Release Notes

- [STAFFY1 - Security Fixes - Release Notes - 0.6.0](release-notes/staffy1-security-fixes-release-notes-0-6-0.md) — STAFFY1 now respects each user's record access, and shows record names as plain text in the chat.
- [STAFFY1 - Scheduling and Approval Fixes - Release Notes - 0.6.0](release-notes/staffy1-scheduling-and-approval-fixes-release-notes-0-6-0.md) — STAFFY1 now books the hours and dates you ask for, and says plainly when there is nothing to approve.
- [STAFFY1 - New Agentforce Builder - Release Notes - 0.6.0](release-notes/staffy1-new-agentforce-builder-release-notes-0-6-0.md) — STAFFY1 now runs on the new Agentforce Builder. One agent script replaces the agent template and its 14 topics, so an upgrade means loading the new script, not 
- [STAFFY1 - Release Notes](release-notes/staffy1-release-notes.md) — STAFFY1 is an AI resource-management agent for Klient PSA built on Salesforce Agentforce. It reads live capacity, finds staffing gaps, proposes best-fit resourc

## FAQ

- [STAFFY1 - Are STAFFY1's capacity numbers planned hours or actual logged hours?](faq/staffy1-are-staffy1-s-capacity-numbers-planned-hours-or-actual-logged.md) — Planned. Every capacity figure STAFFY1 reports comes from schedules and looks forward. Only the variance report reads hours people actually logged on timesheets
- [STAFFY1 - Can administrators stop STAFFY1 from surfacing certain projects or resources?](faq/staffy1-can-administrators-stop-staffy1-from-surfacing-certain-project.md) — Yes. Administrators can configure standing constraints that exclude specific projects, tasks, resources, or timesheet rows from every answer STAFFY1 gives, enfo
- [STAFFY1 - Can STAFFY1 create or change records without my approval?](faq/staffy1-can-staffy1-create-or-change-records-without-my-approval.md) — No. Every STAFFY1 action that writes to Klient PSA previews the change first and applies it only after you explicitly confirm that specific preview.
- [STAFFY1 - Can STAFFY1 create projects and tasks, or only staff them?](faq/staffy1-can-staffy1-create-projects-and-tasks-or-only-staff-them.md) — Both. STAFFY1 creates projects and tasks from the chat and updates fields on projects, tasks and resource assignments, each after a preview you approve.
- [STAFFY1 - How does STAFFY1 decide which resource to propose for an open task?](faq/staffy1-how-does-staffy1-decide-which-resource-to-propose-for-an-open.md) — STAFFY1 scores candidates on four inputs: free hours, role, skills, and prior project history. It never proposes anyone already at or above 100 percent utilizat
- [STAFFY1 - How is STAFFY1 different from the Klient PSA Resource Planner?](faq/staffy1-how-is-staffy1-different-from-the-klient-psa-resource-planner.md) — The Resource Planner is a grid you read; STAFFY1 is a question you ask. Both use the same availability math, so their numbers reconcile, but they suit different
- [STAFFY1 - Is STAFFY1 secure?](faq/staffy1-is-staffy1-secure.md) — STAFFY1 runs inside your Salesforce org with sharing and field-level security enforced, writes only after you approve, stores no secrets, runs on the Einstein T
- [STAFFY1 - What is STAFFY1 and who is it for?](faq/staffy1-what-is-staffy1-and-who-is-it-for.md) — STAFFY1 is Klient PSA's AI resource-management assistant, built on Salesforce Agentforce, for resource managers, delivery leaders and project managers. It answe
- [STAFFY1 - What permissions do I need to use STAFFY1?](faq/staffy1-what-permissions-do-i-need-to-use-staffy1.md) — STAFFY1 needs three permission sets on top of your Klient PSA access: STAFFY1 Agent Access, Access Agentforce Default Agent, and the STAFFY1 agent's own generat
- [STAFFY1 - Why did STAFFY1 book a total number of hours instead of hours per day?](faq/staffy1-why-did-staffy1-book-a-total-number-of-hours-instead-of-hours.md) — Because an hours phrase with no qualifier is interpreted as a total spread across the whole period. To book a daily rate, keep the qualifier, for example "8 hou
- [STAFFY1 - Why does STAFFY1 show a lower utilization than the Resource Planner grid?](faq/staffy1-why-does-staffy1-show-a-lower-utilization-than-the-resource-pl.md) — Because STAFFY1 counts scheduled hours on active projects only (In Progress or At Risk), while the Resource Planner grid has no project-status filter at all. Th
