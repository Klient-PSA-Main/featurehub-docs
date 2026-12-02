---
title: "TOUCHY1 - Release Notes"
type: "Release Notes"
feature: "TOUCHY1"
category: "AI Agents"
published: "2026-08-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZpJKAW"
keywords: "TOUCHY1, TOUCHY1 release notes, baseline release, Klient PSA 51.6, customer success AI agent, Agentforce for customer success, AI meeting prep, meeting follow-up email, transcript to action items, meeting reminder email, Klient PSA AI copilot"
---

# TOUCHY1 - Release Notes

> Baseline release of TOUCHY1, the Agentforce-native Customer Success copilot on the Klient Task: meeting prep briefs, transcript-to-follow-up, reminder emails, and Project/Task updates. Requires Klient PSA 51.6+, Agentfor

*Release Notes · [TOUCHY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZpJKAW)*

---

Release Baseline — New

# TOUCHY1

An Agentforce-native Customer Success copilot built for Customer Success Managers (CSMs). It lives right on the Klient Task record and helps you prepare for customer meetings, turn transcripts into follow-ups and action items, draft reminder emails, and update Projects and Tasks — all in a concise, no-nonsense colleague tone, and confirming every write before it makes one.

#### What's New

This baseline release introduces TOUCHY1 as your internal Customer Success copilot. Available now to CSMs, TOUCHY1 brings meeting preparation, transcript analysis, email drafting, and PSA updates together in a single chat experience on the Klient Task, with a guiding focus on clarity first, brevity always, and customer impact over hype. It is an internal tool only: never customer-facing, and it never escalates to a human.

### Key Capabilities

- **Meeting Prep Brief** — Generates a read-only customer meeting-prep document covering Account Overview, agent-reasoned Insights & Recommended Actions (risk level plus next steps), Project Status, and Case Insights.
- **Action Items from Transcript** — Reads a transcript or minutes file attached to the Task and produces Meeting Minutes, a Follow-up Email, Account Snapshot, Call Attendance & Roles, Next Step, and To-Dos. French sources keep the customer email in French while internal sections stay in English.
- **Meeting Reminder Email** — Drafts a short reminder email from a meeting URL, pulling attendees and agenda from your connected Google or Microsoft calendar.
- **Project Management** — Updates existing Projects and Project Assignments by field label, confirming before it writes. It cannot create or delete.
- **Task Management** — Updates existing Tasks and Task Assignments and lists a project's tasks, including positional references like "the 2nd task."
- **Execute Actions** — Performs user-approved actions: sending follow-up emails, posting a call summary to Chatter, updating a task field, and syncing action items into project tasks.

![TOUCHY1 meeting prep brief showing an account overview plus insights and recommended actions with a risk level](https://klient.com/wp-content/uploads/2026/07/touchy1-meeting-prep-brief-insights-1.png)

#### Where You'll Find It

TOUCHY1 appears as a chat panel (`touchy1AgentChat`) on the Klient Task (`Krow__Task__c`) record page, with quick-action pills for **Meeting Prep** and **Send Reminder Email**. When a transcript file is attached, transcript pills appear for **Meeting Minutes**, **Action Items**, and **Send Follow Up Email**, alongside free-text chat. An **Email Composer** modal lets you edit and send follow-up or reminder drafts launched from chat.

#### 🚨 Upgrade Considerations 🚨

- **Klient PSA v51.6 or above is required.** Verify your installed version in Setup > Installed Packages before installing TOUCHY1.
- **Agentforce must be enabled before installing.** TOUCHY1 is an Agentforce Employee Agent; installing into an org without Agentforce causes the agent components to fail to deploy or activate.
- **Two permission sets are required, not one.** Assign both **TOUCHY** and **Agentforce Agent TOUCHY1 Permissions** to every CSM. Neither grants base object access, so both are added on top of existing Klient PSA access.
- **The agent must be created and activated in Agentforce Studio.** Create it from the standard Agentforce Employee Agent template, load the TOUCHY1 agent script in Script mode, then commit a version and activate. Both the Agent Name and Developer Name must be exactly `TOUCHY1`, because the Klient PSA chat component resolves the agent by that name.
- **Chat component placement is required.** Add `touchy1AgentChat` to the `Krow__Task__c` record page. The component is restricted to that page and will not function elsewhere.
- **Calendar connection needed for reminder emails.** Each CSM connects a Google or Microsoft calendar in Klient PSA. Without it, the Meeting Reminder Email capability returns an error and produces no draft. TOUCHY1's other five capabilities are unaffected.

#### Good to Know

- Nothing is sent, posted, or written without your explicit confirmation — ambiguous updates pause and ask first.
- All write actions respect field-level security and run in user mode, so TOUCHY1 can only do what you are already allowed to do.
- TOUCHY1 never deletes records. It creates and updates only.
- TOUCHY1 is an internal-only copilot: it never hands off to a human, and transcript, contact, and account data are treated as sensitive.

*Release Baseline*
