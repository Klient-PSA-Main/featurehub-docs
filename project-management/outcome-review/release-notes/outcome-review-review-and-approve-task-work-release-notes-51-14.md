---
title: "🔥 Outcome Review - Review and Approve Task Work - Release Notes - 51.14"
type: "Release Notes"
feature: "Outcome Review"
category: "Project Management"
published: "2026-11-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjr0AA"
keywords: "Outcome Review, task approval workflow, review queue, approve and reject work, Salesforce approval queue, human-in-the-loop approval, Klient PSA approvals, release 51.14"
---

# 🔥 Outcome Review - Review and Approve Task Work - Release Notes - 51.14

> Outcome Review puts all the task work waiting for sign-off, whether a person or an AI agent did it, in one queue, so you can approve or reject it without hunting through tasks and inboxes for what still needs a decision.

*Release Notes · [Outcome Review](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cfjr0AA)*

---

Release 51.14 — New

# 🔥 Outcome Review: Review and Approve Task Work

Outcome Review puts all the task work waiting for sign-off, whether a person or an AI agent did it, in one queue, so you can approve or reject it without hunting through tasks and inboxes for what still needs a decision.

- **See what needs a decision first** — The Review Queue opens on your own pending reviews, highest priority first, showing how long each has waited and when its task is due. Filter by status, reviewer and project from one bar, and search by task name or review number.
- **Decide with the full picture** — Read the proposed solution next to the task, the steps approving starts and the agent session behind it, or full screen in Focus Mode. If the proposed solution changed after the review was raised, **See what changed** shows the edited lines.
- **A clear record of every decision** — Approve, reject or comment, and each note is added to the review’s history with your name and the time. Decisions are final, and the review shows the result once your automation carries it out.
- **Less tidying up** — Reviews whose task is already closed drop to the bottom of the queue, and **Dismiss** clears them.
- **Reviewers know when it’s their turn** — Whoever is assigned a review, including through **Reassign**, gets a Salesforce Chatter @mention.

![Klient PSA Review Queue opened on the reviewer's own pending reviews, with the Priority, Pending Review, Me and All projects menus in one bar and a High-priority review expanded to show its proposed solution, task description, next step and If you approve steps above the Reject, Comment and Approve buttons](https://klient.com/wp-content/uploads/2026/11/klient-psa-outcome-review-queue-pending-review-expanded-scaled.png)

**Where to find it:** the Review Queue is on the **Outcome Review** tab (App Launcher → **Outcome Review**), and Focus Mode opens on each Outcome Review record or from **⋯ → Focus mode** on an open queue card.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** reviews appear only when something creates them, so build a Flow or other automation that creates an Outcome Review when work needs sign-off, and optionally one that acts on the decision and records how it went in Execution Status.
- **Admin action:** add the Outcome Review tab to the navigation of the apps your reviewers use, because it is not added to any app automatically.
- **Admin action:** only if your org grants access through its own custom permission sets, add Outcome Review access to them.

*Release 51.14 — November 11, 2026*
