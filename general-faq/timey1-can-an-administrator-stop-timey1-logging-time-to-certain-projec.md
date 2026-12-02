---
title: "TIMEY1 - Can an administrator stop TIMEY1 logging time to certain projects?"
type: "FAQ"
feature: ""
category: ""
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGflKAG"
keywords: ""
---

# TIMEY1 - Can an administrator stop TIMEY1 logging time to certain projects?

> Yes. Agent Instructions on the Timey agent's Project Resource record exclude projects from suggestions and refuse new time against them — but hours already logged stay fully visible.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGflKAG)*

---

## Question

Can an administrator stop TIMEY1 logging time to certain projects?

## Answer

Yes. An administrator writes rules in the Agent Instructions field on the TIMEY1 agent's Project Resource record in Klient PSA, using four directives: exclude name, exclude status, exclude health, and billable only. The rules are enforced in Apex before the agent sees any data, so an excluded project cannot be reached even by naming it directly, and they apply to everyone who talks to TIMEY1 rather than to one person. What happens is deliberately uneven. Excluded projects are filtered out of everything TIMEY1 volunteers — auto-draft, schedule, work context, calendar matching and lookups. New time against them is refused, as is moving an existing entry onto one or creating a task on one; TIMEY1 names the project and points the user at their administrator rather than saying it could not be found, because the record exists and the user may well be assigned to it. But hours already logged there are always reported in full, and deleting an entry or submitting a week that contains one both still work. That combination is on purpose: hiding logged hours would put TIMEY1's totals at odds with the real timesheet and the user would book the same work twice, and without the delete escape hatch someone could be left holding hours that are wrong, unremovable and still submitted. Users' personal rules cannot override these. A personal rule can only narrow what TIMEY1 does: a rule that would go against Agent Instructions — on the TIMEY1 agent's resource or the user's own resource — or loosen the timesheet settings is refused when it is written, with the reason, and never saved, and every rule is checked again each time it is applied. A user can ask "What are the admin rules?" to see what limits their rules. Two things to know before setting a rule. "billable only" blocks rather than hides — on a timesheet agent it stops internal and administrative time being recorded at all. And if you run more than one Klient agent, wrap each agent's rules in its own keyed block, because bare lines with no block apply to whichever agent reads them. Agent Instructions are a scoping feature, not a security control: record access itself is still governed by Salesforce sharing and field-level security.

Yes. An administrator writes rules in the **Agent Instructions** field on the TIMEY1 agent's Project Resource record in Klient PSA, using four directives:

- `exclude name`
- `exclude status`
- `exclude health`
- `billable only`

The rules are enforced in Apex before the agent sees any data, so an excluded project cannot be reached even by naming it directly, and they apply to everyone who talks to TIMEY1 rather than to one person.

What happens is deliberately uneven:

- **Filtered** — excluded projects are kept out of everything TIMEY1 volunteers: auto-draft, schedule, work context, calendar matching and lookups.
- **Refused** — new time against them, moving an existing entry onto one, or creating a task on one. TIMEY1 names the project and points the user at their administrator rather than saying it could not be found, because the record exists and the user may well be assigned to it.
- **Always shown** — hours already logged there are reported in full, and deleting an entry or submitting a week that contains one both still work.

That combination is on purpose. Hiding logged hours would put TIMEY1's totals at odds with the real timesheet and the user would book the same work twice; without the delete escape hatch someone could be left holding hours that are wrong, unremovable and still submitted.

**Users' personal rules cannot override these.** Each user can teach TIMEY1 personal rules, but a personal rule can only narrow what TIMEY1 does. A rule that would go against Agent Instructions — on the TIMEY1 agent's resource or on the user's own resource — or loosen the timesheet settings is refused when it is written, with the reason, and never saved, and every rule is checked again each time it is applied. A user can ask **What are the admin rules?** to see the Agent Instructions and timesheet settings that limit their rules.

Two things to know before setting a rule. `billable only` **blocks rather than hides** — on a timesheet agent it stops internal and administrative time being recorded at all. And if you run more than one Klient agent, wrap each agent's rules in its own keyed block, because bare lines with no block apply to whichever agent reads them.

Agent Instructions are a **scoping feature, not a security control**: record access itself is still governed by Salesforce sharing and field-level security.
