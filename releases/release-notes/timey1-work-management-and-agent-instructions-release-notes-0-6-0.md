---
title: "TIMEY1 - Work Management and Agent Instructions - Release Notes - 0.6.0"
type: "Release Notes"
feature: ""
category: ""
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGcXKAW"
keywords: ""
---

# TIMEY1 - Work Management and Agent Instructions - Release Notes - 0.6.0

> TIMEY1 0.3.0 creates and updates the projects and tasks it records time against, and lets you bound which projects it may suggest and log to — while always reporting hours you have already logged.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BGcXKAW)*

---

Release 0.6.0

# TIMEY1: Work Management and Agent Instructions

TIMEY1 can now create and update the project work it records time against — and you can bound exactly which projects it is allowed to suggest and log to.

#### What's New

**Two things, and they belong together.** TIMEY1 no longer only fills timesheets — it can create and update the projects and tasks behind them. And because it can now write to your project data, you can bound what it is allowed to reach, using rules written on the TIMEY1 agent's own resource record in Klient PSA.

### Key Capabilities

- **Create projects and tasks by asking.** Create a project with its first tasks in a single request, add a task or a subtask to an existing project, and assign someone while you do it. A project TIMEY1 creates comes with a project assignment, so you can book time to it straight away — which a project created any other way than through the New Project screen cannot do.
- **Update any project or task field by its label.** Say *"mark project Apollo as complete"* or *"set estimated hours to 20 and the due date to 2026-02-15"*, and TIMEY1 resolves the field, validates the value against the picklist and writes it. Your own custom fields are reachable the same way. Where a name, a field or a value is ambiguous, TIMEY1 shows the options and asks rather than guessing.
- **Bound what TIMEY1 may suggest and log to.** Rules on the TIMEY1 agent's Project Resource record — `exclude name`, `exclude status`, `exclude health` and `billable only` — keep excluded projects out of everything TIMEY1 volunteers, and stop it recording time against them however it is asked. They are enforced in Apex before the agent sees any data, so an excluded project cannot be reached by naming it directly.
- **Hours you already logged are never hidden.** This is where TIMEY1 differs from the other Klient agents. Week status, totals, utilization and time-entry queries always report in full, including on an excluded project — otherwise TIMEY1's totals would disagree with your real timesheet and you would book the same work twice. Deleting an entry and submitting a week both stay available for the same reason.
- **TIMEY1 knows what day it is.** It now takes the current date and your org's week-start day from the platform at the start of every conversation instead of inferring them, so *today*, *yesterday*, *this week* and *last week* resolve against the real calendar in your own time zone.

### Fixes

- **"Log my meetings" returns your meetings.** The phrase was being rewritten into a full timesheet fill before the agent ever saw it, so it returned the wrong table.
- **Tables are shown as calculated.** Work context, week status and time-entry results are rendered exactly as TIMEY1 built them rather than being reworded, so the figures cannot drift.
- **Projects you are assigned to at project level are found.** TIMEY1 previously located your work through task assignments alone, so a project you were on without a task assignment was invisible to it.
- **A project TIMEY1 creates can be logged to by whoever created it.**
- **The calendar features agree with each other** about which projects can be saved to, and no longer raise an error immediately after an upgrade.
- **Cache keys resolve correctly in an installed package.** They were built against a fixed namespace that is only correct in the org the package is built in.
- **TIMEY1 reports what Klient PSA actually stored.** A successful save was being treated as proof the value stuck. Klient PSA owns some fields: clearing a due date puts one straight back, a due date before the task's start date is clamped to the start date, and a task on a non-billable project cannot be made billable. TIMEY1 used to confirm the value that was requested — it now reports the value the record holds, and says plainly when a write did not take.
- **Field updates that worked are no longer reported as failures.** A safety check that catches the agent inventing a success only recognised timesheet saves, so a genuine *"Successfully updated…"* for a project or task field was discarded and replaced with *"I wasn't able to complete that action"* — while the field had in fact changed.
- **A calendar draft with some unplaceable meetings can now be saved.** When any meeting could not be matched, the matched ones were shown as "ready to log" but never staged, so confirming reported an expired preview. The matched meetings now save, and the unmatched ones stay a separate question.

#### 🚨 Upgrade Considerations 🚨

- **Remove every topic from the agent and add them all back.** This is the one step that is easy to miss and breaks everything quietly. Upgrading the package does not refresh topics already attached to your agent — each keeps the instructions it had when it was first added, so the agent carries on behaving like the version it was built on. Remove and re-add all eight — **Agent Instructions**, **Auto Draft**, **Calendar**, **Log Time**, **Project Management**, **Submit Timesheet**, **Task Management**, **Timesheet Overview** — then commit a new version and activate it. Agent Instructions, Project Management and Task Management are new in this release, so on an existing agent there will be nothing to remove — add them alongside the rest.
- **Klient PSA 51.11 or above is now required.** The Agent Instructions fields TIMEY1 reads ship in the Klient PSA base package at 51.11. Confirm your version under **Setup → Installed Packages** before upgrading TIMEY1.
- **Allocate Platform Cache after installing.** TIMEY1 ships a 1 MB `TimeyCache` partition, but a managed package install does not carry that allocation across to your org — it arrives at 0 MB. Go to **Setup → Platform Cache**, find `TimeyCache` and allocate at least 1 MB of org cache. Your org must have at least 1 MB of Organization cache still free to give it: if every megabyte is already committed to other partitions, free some first. The partition metadata does install — you will see `TimeyCache` listed with both its Organization and Session rows — but the capacity behind it does not come with it. An unallocated partition fails silently rather than loudly: writes appear to succeed and do nothing, reads come back empty, and the symptom is drafts that will not confirm. Verify this one rather than assuming it.
- **TIMEY1 can now write to your projects and tasks.** Previously it only wrote time entries. If the agent should reach only part of your portfolio, configure Agent Instructions before rolling this upgrade out to users.
- **Klient PSA requires a role on a project assignment.** A project TIMEY1 creates needs a role it can resolve for the team member it puts on the project. Where there is none to resolve, the project is still created and the team assignment comes back as a warning.
- **If you already use Agent Instructions for another Klient agent, check the format.** Instructions written as bare lines, without a keyed block, apply to whichever agent reads them — so a rule written for PLANNY1 or TOUCHY1 will also restrict TIMEY1 from this release onward. Wrap each agent's rules in its own block:

```
PLANNY1: {
exclude status: Pipeline
}
TIMEY1: {
exclude name: Acme
}
```

- **`billable only` behaves differently on a timesheet agent.** It is the one directive that blocks rather than hides: on TIMEY1 it means internal, administrative and other non-billable time can no longer be recorded through the agent at all. Consider whether that is what you want before setting it.
- **Changes are attributed to the person who asked.** TIMEY1 writes on the user's behalf, so the Salesforce audit trail records that user's name and timestamp on the affected records. There is no service account performing writes, and field-level security and sharing are enforced against the running user on every read and write.
- **No data model changes.** TIMEY1 still adds no custom objects or fields, and upgrading leaves time already logged untouched.

#### Good to Know

- Nothing is saved or submitted without your explicit confirmation — every write stages a preview first, and cancelling discards it. This is enforced in TIMEY1's own logic rather than left to the language model.
- Every read and write runs as you, in user mode, so TIMEY1 can only see and change what you are already allowed to. The Salesforce audit trail records your name against the change; there is no service account.
- TIMEY1 reports what the record actually holds after a write, not what was asked for. Where Klient PSA overrides, clamps or refuses a value, TIMEY1 names the value that was stored and says the change did not take.
- Hours you have already logged are always reported in full, including on a project your administrator has excluded. Hiding them would put TIMEY1's totals at odds with your real timesheet.
- The figures cannot drift. Work context, week status and time-entry tables are calculated in Apex and echoed verbatim by the agent rather than reworded.

#### Learn more

[TIMEY1 Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATbpKAG) — section 8 covers work management, section 9 covers Agent Instructions in full.

*Release 0.6.0 — Released September 10, 2026*
