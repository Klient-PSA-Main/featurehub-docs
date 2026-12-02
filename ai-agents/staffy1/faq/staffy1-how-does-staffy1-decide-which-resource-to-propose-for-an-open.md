---
title: "STAFFY1 - How does STAFFY1 decide which resource to propose for an open task?"
type: "FAQ"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2mTKAS"
keywords: "STAFFY1 match, resource matching, best fit resource, skills matching, resource proposal scoring, AI staffing recommendation"
---

# STAFFY1 - How does STAFFY1 decide which resource to propose for an open task?

> STAFFY1 scores candidates on four inputs: free hours, role, skills, and prior project history. It never proposes anyone already at or above 100 percent utilization.

*FAQ · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2mTKAS)*

---

## Question

How does STAFFY1 decide which resource to propose for an open task?

## Answer

STAFFY1 scores candidates on four inputs: free hours, role, skills and prior project history. It never proposes anyone already at or above 100 percent utilization.

STAFFY1 scores candidate resources on four inputs and returns the best fit with its reasoning in plain language:

- **Free hours** remaining in the target window.
- **Role** — the resource's project role compared with the role the task calls for.
- **Skills** — their skills and certifications compared with the skills the task requires.
- **Project history** — whether they have worked on that project before, which reduces ramp-up time.

**One hard rule sits above the scoring:** STAFFY1 never proposes anyone already at or above 100 percent utilization, so a match can never create a new over-allocation.

**Match needs a scope.** It works on tasks that already exist: name a task, name a project, or ask explicitly for every open task. Given none of the three it explains what it needs rather than sweeping the portfolio, because an unscoped sweep returns the oldest overdue work instead of an answer. Its capacity check is always a single week, so a request with a headcount, an hours total or a multi-week span belongs to the capacity scan instead.

Because the reasoning is shown with each proposal, you can tell whether a suggestion rests on availability or on genuine fit. If you do not like a proposal, ask for someone else and STAFFY1 returns the next-best candidate, excluding everyone it has already suggested for that task. You can also name required skills or exclude specific people up front.

Proposals are read-only, so nothing is written until you approve. Before committing a batch, run a conflict check, which tests whether filling one gap breaks coverage somewhere else.
