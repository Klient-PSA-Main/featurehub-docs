# SKILL Project1

**Category:** AI Agents · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=SKILL%20Project1)

> The Klient Project Planner is an AI project planner that builds phased and agile project plans in Klient PSA from a plain-language conversation, no manual setup.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 2 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [SKILL Project1: AI Project Planning for Salesforce PSA](feature-spotlight.md) — The Klient Project Planner is an AI project planner that builds phased and agile project plans in Klient PSA from a plain-language conversation, no manual setup

## Quick Start Guide

- [SKILL Project1 - Quick Start Guide](quick-start.md) — Get started with the Klient Project Planner: describe your project and let this AI assistant build, refine and track a full plan in Klient PSA.

## Feature Reference

- [SKILL Project1 - Feature Reference](feature-reference.md)

## Admin Guide

- [SKILL Project1 - Admin Guide](admin-guide.md)

## Release Notes

- [SKILL Project1 - Hosted Connector Fix - Release Notes - 1.1.2](release-notes/skill-project1-hosted-connector-fix-release-notes-1-1-2.md) — The skill now finds its tools when MCP Data1 is connected through claude.ai as a connector, not only on a local install.
- [SKILL Project1 - Build Any Project Plan - Release Notes - Baseline](release-notes/skill-project1-build-any-project-plan-release-notes-baseline.md) — Meet the Klient Project Planner: a conversational AI project planner for Klient PSA that builds any project plan, from phases to agile sprints.

## FAQ

- [Can SKILL Project1 assign resources or log time?](faq/can-skill-project1-assign-resources-or-log-time.md) — No. The Klient Project Planner only plans projects and tasks; assigning resources and logging time are handled by other lanes.
- [Does SKILL Project1 support agile sprints, or only phased projects?](faq/does-skill-project1-support-agile-sprints-or-only-phased-projects.md) — Both. The planner builds phased plans with parent-task phases and dependencies, and agile plans grouped by named sprints with checklist acceptance criteria.
- [How does SKILL Project1 report on project health without changing anything?](faq/how-does-skill-project1-report-on-project-health-without-changing-anyt.md) — The planner's read-only insights mode reports health, portfolio, attention items, week ahead, and briefs from the latest snapshot, without editing the plan.
- [How is SKILL Project1 different from creating projects manually in Klient PSA?](faq/how-is-skill-project1-different-from-creating-projects-manually-in-kli.md) — The Klient Project Planner builds a full project structure from a conversation, replacing the slow manual entry of phases, tasks, and links.
- [What do I need installed to use SKILL Project1?](faq/what-do-i-need-installed-to-use-skill-project1.md) — You need the Klient MCP Data 1 server (the planner drives it); then upload the skill zip in claude.ai, or unzip it into ~/.claude/skills/ for Claude Code.
- [What kinds of projects can SKILL Project1 build?](faq/what-kinds-of-projects-can-skill-project1-build.md) — The Klient Project Planner builds any kind of project in any industry, bringing the structure while you supply the content.
- [Will SKILL Project1 ever delete my project data?](faq/will-skill-project1-ever-delete-my-project-data.md) — No. The planner creates and updates only, never deletes, never sets ownership or calculated fields, and never invents content.
