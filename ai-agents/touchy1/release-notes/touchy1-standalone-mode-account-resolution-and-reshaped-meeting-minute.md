---
title: "TOUCHY1 - Standalone Mode, Account Resolution, and Reshaped Meeting Minutes - Release Notes - TOUCHY1 0.9.0"
type: "Release Notes"
feature: "TOUCHY1"
category: "AI Agents"
published: "2026-08-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B9ETKA0"
keywords: "TOUCHY1, standalone mode, Project Resource chat, multi-project meeting minutes, account resolution, wrong customer in brief, project lookup by account, archived projects, meeting minutes sections, support case data opt-in, custom task status field, task status field directive, canceled tasks overdue, Agentforce customer success, Klient PSA AI copilot"
---

# TOUCHY1 - Standalone Mode, Account Resolution, and Reshaped Meeting Minutes - Release Notes - TOUCHY1 0.9.0

> TOUCHY1 0.9.0 runs standalone from the agent's Project Resource record, resolves the right account deterministically, reshapes meeting minutes, and turns support case data off by default.

*Release Notes · [TOUCHY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B9ETKA0)*

---

Release TOUCHY1 0.9.0 — Update

# TOUCHY1: Standalone Mode, Account Resolution, and Reshaped Meeting Minutes

**What changed:** TOUCHY1 is no longer tied to a single record page, and it no longer guesses which customer or project you mean. You can now run it from the TOUCHY1 agent's own Project Resource record for calls that cover several projects, meeting minutes come back in a general-purpose shape that suits a workshop or a PM call as well as a CSM check-in.

- **Standalone mode** — the TOUCHY1 chat component now sits on the **Project Resource** and **Project** record pages as well as the Task. Placed on the TOUCHY1 agent's own resource record it runs with no project or task scope: upload one transcript covering several projects, and TOUCHY1 tracks which project each action item belongs to and syncs each one to its own project.
- **It asks instead of guessing** — with no record page to read, TOUCHY1 asks which project or account to use rather than acting on an assumed one.
- **Better project search** — look up projects within a parent account (or list all of an account's projects), archived projects are left out by default, and your words are matched in any order: "Smile Manufacturing" now finds "Smile - Manufacturing & Commissioning".
- **Reshaped meeting minutes** — minutes default to **Summary**, **Decisions**, **Next Steps**, and **Details**. The Customer Success sections (Account Snapshot, Risks & Issues, Call Attendance & Roles, CRM Next Step) are still available whenever you ask for them, and can be made your default through Agent Instructions.
- **Your own status field** — Agent Instructions can name the field your org uses for task status (**task status field: Delivery_Status__c**), by API name or by the label on the page layout. If the field cannot be found, or you lack access to it, TOUCHY1 asks rather than writing to the standard Status field.

#### 🚨 Upgrade Considerations 🚨

- **Klient PSA 51.11 (Summer 2026) or above is now required.** TOUCHY1 0.9.0 is built against Klient PSA 51.11, and the installation will fail on an org running an earlier version. Check your installed version in **Setup > Installed Packages** before upgrading.
- **Remove every topic from the agent, then add them all back.** This is the step that is easiest to miss: installing the package updates the topics and actions it ships, but an agent that is already activated keeps serving its previous topic instructions, and committing a new version on its own does not refresh them. In **Agentforce Studio**, open the TOUCHY1 agent, remove all eight topics — **Touchpoint Action Items**, **Touchpoint Conversation**, **Touchpoint Create Project**, **Touchpoint Execute Actions**, **Touchpoint Meeting Prep**, **Touchpoint Project Management**, **Touchpoint Reminder Email**, and **Touchpoint Task Management** — then add them all back from the package, commit a new version, and activate it. Six of the eight changed in 0.9.0 (every topic except Touchpoint Conversation and Touchpoint Reminder Email), but removing and re-adding the whole set is the reliable path. Until you do, standalone mode and the reshaped minutes will not take effect.
- **Add the chat component to the new pages.** Installing the package makes **TOUCHY1** available on the **Project Resource** and **Project** record pages, but it does not place it. To use standalone mode, edit the Project Resource Lightning record page and drop the TOUCHY1 component on it, then open the TOUCHY1 agent's own Project Resource record to work with no project scope.
- **Meeting minutes look different by default.** Minutes now return Summary, Decisions, Next Steps, and Details, and the Next Steps table no longer has an Accountable column. If your team relies on the Customer Success shape, set it as your default in the **Agent Instructions** field on the TOUCHY1 agent resource — see [TOUCHY1 - Agent Instructions](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B77pKAC) for the exact wording.
- **Permission sets unchanged.** Users still need both **TOUCHY** and **Agentforce Agent TOUCHY1 Permissions**. The upgrade extends the TOUCHY permission set to the new class automatically, so no reassignment is needed.
- **Field access for standalone mode.** Make sure users can see **Agent Instructions** on the Project Resource, along with **AI Agent** and **Agent Developer Name**, and that exactly one Project Resource named **Touchy** is marked as the AI Agent with Agent Developer Name set to TOUCHY1.

**Learn more:** [TOUCHY1 Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZu9KAG) · [TOUCHY1 - Agent Instructions](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B77pKAC)

*Release TOUCHY1 0.9.0 — August 23, 2026*
