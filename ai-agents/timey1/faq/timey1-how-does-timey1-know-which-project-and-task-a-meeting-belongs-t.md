---
title: "TIMEY1 - How does TIMEY1 know which project and task a meeting belongs to?"
type: "FAQ"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATqLKAW"
keywords: "Salesforce Timesheet, AI Timesheet Assistant"
---

# TIMEY1 - How does TIMEY1 know which project and task a meeting belongs to?

> Timey matches meeting subjects to your active projects and tasks and learns from your corrections; unmatched meetings use a default you choose.

*FAQ · [TIMEY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATqLKAW)*

---

## Question

How does TIMEY1 know which project and task a meeting belongs to?

## Answer

TIMEY1 matches each meeting's subject against your active projects and tasks, and it learns from your corrections over time. Meetings it can't match go to a default project and task you choose, and personal events are skipped.

TIMEY1 matches each meeting's subject against your active projects and tasks, and it learns from your corrections — correct a match once and the same meeting subject maps that way next time.

**Sprints.** When the same task name sits on several projects, as it does across sprints, the project that started most recently wins — by the end of the week for a draft, or by the meeting's day when you log meetings. An exact task name on a project that has started comes before a mapping TIMEY1 learned by itself, and a remembered mapping follows the current sprint: it is skipped while its project has not started yet, and once a newer sprint has started it uses the task of the same name there, or leaves the meeting Not matched if there is none. Projects that have ended are left out.

Meetings it cannot match are not guessed at. You can send them to a default project and task you choose, or place them yourself afterwards. A default is used only when it names both a project and a task that exists on it, and exactly one of your projects fits; otherwise the meetings stay **Not matched**. Naming a destination without naming a meeting fills only the meetings nothing else matched, while a rule that names a meeting moves that meeting even if it had matched. Either way they stay a separate question from the meetings that did match, which save normally.

**Your own rules.** You can also tell TIMEY1 once where meetings always go, as a personal rule — for example *put standups on Daily Scrum in the current sprint*, which follows each new sprint, or one that sends meetings it cannot match to a project or task. The reply says when a rule placed a meeting, for example *Placed by your rules: Standup → Project > Task*.

Personal events are skipped.
