---
title: "Why is % Complete 100% but the Complete checkbox not checked?"
type: "FAQ"
feature: "Project Workspace"
category: "Project Management"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000Fi5dKAC"
keywords: "complete checkbox, percent complete, % complete, task status, completed, custom status, mark complete, task completion, sprint approved"
---

# Why is % Complete 100% but the Complete checkbox not checked?

> On a Klient Task, the Complete checkbox follows the standard Completed status, not % Complete. Custom statuses leave it unchecked even at 100%.

*FAQ · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000Fi5dKAC)*

---

## Question

Why is % Complete 100% but the Complete checkbox not checked?

## Answer

On a Klient Task, the **Complete** checkbox tracks the standard **Completed** status — it is not driven by % Complete on its own. Klient keeps Status, % Complete, and the Complete checkbox in sync around the standard statuses: setting **Status = Completed** checks Complete and sets % to 100; checking **Complete** sets Status to Completed and % to 100; and moving % to 100 in the same save also checks Complete.

If you use a **custom status** (for example, “Sprint Approved”), that status is not treated as Completed, so the Complete checkbox is left **unchecked** — and if the task was already at 100%, it is not re-checked. That is why you can see **% Complete = 100 with Complete unchecked**.

**What to do:** if you rely on the Complete checkbox (for reporting or roll-ups), either move the task to the standard **Completed** status, or check **Complete** manually. Use custom statuses for workflow stages that are not the same as “done.”

**Why is % Complete 100% but the Complete checkbox not checked?**

On a Klient Task, the **Complete** checkbox tracks the standard **Completed** status — it is not driven by % Complete on its own. Klient keeps Status, % Complete, and the Complete checkbox in sync around the standard statuses: setting **Status = Completed** checks Complete and sets % to 100; checking **Complete** sets Status to Completed and % to 100; and moving % to 100 in the same save also checks Complete.

If you use a **custom status** (for example, “Sprint Approved”), that status is not treated as Completed, so the Complete checkbox is left **unchecked** — and if the task was already at 100%, it is not re-checked. That is why you can see **% Complete = 100 with Complete unchecked**.

**What to do:** if you rely on the Complete checkbox (for reporting or roll-ups), either move the task to the standard **Completed** status, or check **Complete** manually. Use custom statuses for workflow stages that are not the same as “done.”
