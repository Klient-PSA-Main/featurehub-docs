---
title: "PLANNY1 - Brief Rules and Task Dependencies - Release Notes - 0.11.0"
type: "Release Notes"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-09-11"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJlhKAG"
keywords: "PLANNY1, task dependencies, predecessor successor, finish-to-start, chain tasks, subtasks, brief rules, how the briefs work, overdue threshold, Agentforce project manager, Klient PSA"
---

# PLANNY1 - Brief Rules and Task Dependencies - Release Notes - 0.11.0

> PLANNY1 0.11.0 publishes the rules behind its briefs in a How the briefs work panel, and creates, chains, nests and removes task dependencies on request.

*Release Notes · [PLANNY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJlhKAG)*

---

Release 0.11.0 — Update

# PLANNY1: Brief Rules and Task Dependencies

**What changed:** PLANNY1 now shows you the rules behind the briefs it writes, and it can build task dependencies instead of only reporting them.

- **A How the briefs work panel.** Open it from the help button in the chat header or the link under the starter chips. Its four tabs match the four starter chips — Morning Brief, Night Recap, Week Ahead and Priority List — and each pairs the rules that shape that brief with a sample of what they produce. It describes configuration only and never reads your records.
- **The published thresholds are the thresholds in force.** The panel reads the same values the briefs run on, so it cannot drift from them: overdue work is named once it is more than 30 days late, reworded to "close or reschedule" past 90 days, and capped at 5 named tasks per project. It also explains why a count occasionally carries a trailing "+", as in "24+ overdue".
- **Task dependencies, in one request.** Ask PLANNY1 to make one task wait for another and it creates the dependency. It can chain a run of tasks in order and nest subtasks in the same call that creates the project. Finish-to-start, start-to-start, finish-to-finish and start-to-finish are all supported, with optional lag days.
- **Direction you can check, and refusals that explain themselves.** Every dependency is confirmed in words that name both roles — "Raise walls now waits for Pour foundation (finish-to-start)" — so a reversed link is obvious straight away. PLANNY1 refuses a task depending on itself, a negative lag, an unrecognised dependency type, and a dependency that would loop back on work already upstream. Asking for a predecessor as though it were a field no longer writes a task name into display text: PLANNY1 explains that a dependency is a separate record and writes nothing.

#### 🚨 Upgrade Considerations 🚨

- **Re-activate the agent.** PLANNY1 gains a Link Tasks action and topic. Re-activate the agent after upgrading so dependency requests reach it.
- **Refresh the permission set.** Re-assign or refresh the **Klient PLANNY 1** permission set so users pick up access to the capabilities added in this release.
- **Removing a dependency needs delete access.** Creating and changing dependencies needs only the permission set. Removing one requires delete access to task dependency records, which the **Klient PLANNY 1** permission set does not grant — it must come from the user's own profile or another permission set. Without it, PLANNY1 replies that you do not have permission to remove task dependencies and changes nothing.
- **A retired field is no longer reachable by nickname.** The deprecated **Predecessor** lookup on Task can no longer be set by the word "predecessor" alone. Naming the field by its API name outright still resolves it. Any saved instruction or habit relying on the short name should be updated.

**Learn more:** [PLANNY1 Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ACW9KAO)

*Release 0.11.0 — Released September 11, 2026*
